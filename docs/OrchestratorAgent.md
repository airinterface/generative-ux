# Agent Router

## Purpose

The Agent Router is the **server-side entry point** for every user interaction. It receives `AgentInput` from the Edge Gateway and sequences calls to a pipeline of specialized sub-agents to produce a validated `GenerativeComponent` for delivery to the HTML Runtime.

The Edge Gateway and HTML Runtime are pure transport/rendering layers. All business logic — input normalization, LLM reasoning, component generation, and design validation — runs server-side inside the Agent Router's sub-agent pipeline.

## Sub-agents

| Sub-agent                        | Responsibility                                                                                                    |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Input Agent**                  | Normalize raw user input; enrich and validate `AgentInput` fields; detect intent type                             |
| **Component Generator Agent**    | Call LLM + Tools; produce a `GenerativeComponent` candidate from `AgentInput`                                     |
| **Design Theme Validator Agent** | Validate the GC candidate against design token allowlist, GCP contract, accessibility, security, and mobile rules |
| **Sanitizer** (pipeline step)    | Strip forbidden tags, inline styles, and disallowed attributes from GC HTML before delivery                       |

Sub-agents are internal callees — they are not independently addressable services. The Agent Router calls them in sequence and owns all retry, error escalation, and state threading between them. The client receives only a fully validated, sanitized GC payload and renders it as-is.

## Scope

This document covers:

- Agent Router responsibilities and what it does NOT do.
- Sub-agent call sequence and routing rules.
- Validation retry-loop management.
- Plugin lifecycle coordination.
- Auth, seq, and session management.
- Error escalation policy.

It is _not_ the Component Generator Agent input contract (see `docs/Agent.md`) or the GCP output schema (see `docs/GenerativeComponentProtocol.md`).

---

## Architecture position

```
                         ┌──────────────────────┐
                         │    Edge Gateway       │  relay only
                         │  (gRPC / HTTP2)       │
                         └──────────┬───────────┘
                                    │  AgentInput
                                    ▼
                    ┌───────────────────────────────┐  SERVER
                    │          Agent Router          │
                    │                               │
                    │  ① Input Agent                │
                    │      ↓  enriched AgentInput    │
                    │  ② Component Generator Agent  │
                    │      ↓  GC candidate           │
                    │  ③ Design Theme Validator      │
                    │      ↓ PASS     ↓ FAIL         │
                    │  ④ Sanitizer  ValidationFeedback│
                    │      ↓        → repeat ② (retry)│
                    │  emit GC                       │
                    └──────────────┬────────────────┘
                                   │  StreamEnvelope.gc
                         ┌─────────▼─────────┐
                         │    Edge Gateway   │
                         └─────────┬─────────┘
                                   │
                         ┌─────────▼─────────┐
                         │    HTML Runtime   │
                         └───────────────────┘
```

---

## Responsibilities

### 1. AgentInput routing

- Receive serialized `AgentInput` from the Edge Gateway on the `Orchestrator.Bind` gRPC stream.
- Validate that `session_id`, `trace_id`, `auth.token`, and `auth.scopes` are present and non-empty.
- Call **Input Agent** to normalize and enrich the raw input before passing to the Component Generator Agent.
- The Agent Router MUST NOT modify `history`, `components_state`, or `global_state`; it passes them through verbatim.

### 2. Validation retry loop

```
attempt = 0
loop:
  send AgentInput (with validation_feedback if attempt > 0) to Generator Agent
  gc_candidate = Generator Agent output
  result = Validator Agent inspect(gc_candidate)
  if result == PASS:
    forward gc_candidate to runtime via StreamEnvelope.gc
    break
  else:
    attempt += 1
    if attempt >= validation_feedback.max_attempts:
      emit Error(ERR_VALIDATION) to runtime
      break
    attach ValidationFeedback to AgentInput.validation_feedback
    continue loop
```

Rules:

- `max_attempts` is sourced from `RetryPolicy` configuration (default: 3).
- Each retry MUST carry the same `session_id` and `trace_id` as the original request.
- Each retry increments `StreamEnvelope.seq` as normal so the runtime does not see a gap.
- The Orchestrator MUST log each `ValidationFeedback` payload for observability (omit `auth.token` from logs).

### 3. seq management

- The Orchestrator owns `StreamEnvelope.seq` increment per session.
- Starts at 0 for a new session.
- Increments by 1 for every `StreamEnvelope` emitted to the runtime, regardless of message type.
- The runtime MAY reject out-of-order `seq` with a `Nack`; the Orchestrator MUST reconcile and retransmit.

### 4. Plugin lifecycle coordination

1. **Declaration** — Component Generator Agent declares `PluginRequirement` entries in `GenerativeComponent.plugins`.
2. **Forwarding** — Orchestrator forwards the GC to the runtime (after Validator PASS).
3. **Plugin init** — Runtime issues `PluginInitRequest` to the plugin host; the Orchestrator receives the `PluginInitResponse` on the reverse stream and appends it to `AgentInput.available_plugins` for the next request.
4. **Failure handling**:
   - `CAP_REQUIRED` failure → Orchestrator instructs Generator Agent to degrade UI.
   - `CAP_OPTIONAL` failure → Orchestrator allows the Generator Agent to proceed with fallback rendering.

### 5. Auth token lifecycle

- The Orchestrator MUST validate `auth.expires_at` before processing every `AgentInput`.
- If the token is expired or within a configurable refresh window, Orchestrator MUST trigger a token refresh before forwarding.
- On `ERR_AUTH` from any downstream agent or service, Orchestrator retries once after token refresh, then escalates.
- `auth.token` MUST NOT be logged or included in `Telemetry` payloads.

### 6. Telemetry relay

- Orchestrator forwards `Telemetry` envelopes from both agents to the Edge Gateway unchanged.
- Orchestrator MUST emit its own `Telemetry` entries for:
  - Total latency from `AgentInput` receipt to `StreamEnvelope.gc` delivery.
  - Number of validation retries per request.
  - Plugin init success/failure counts per session.
  - `ERR_VALIDATION` escalation events.

---

## Error escalation policy

| Condition                                 | Orchestrator action                                                                              |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Validator FAIL, `attempt >= max_attempts` | Emit `Error(ERR_VALIDATION)` with `component_id` and final `violations` list                     |
| `ERR_AUTH` from generator or tools        | Refresh token once, retry; on second failure emit `Error(ERR_AUTH)`                              |
| `ERR_PLUGIN` (`CAP_REQUIRED`)             | Instruct regeneration with plugin-absent constraints; on second failure emit `Error(ERR_PLUGIN)` |
| Out-of-order `seq` from runtime `Nack`    | Reconcile seq, retransmit affected envelope                                                      |
| Generator timeout                         | Emit `Error(ERR_VALIDATION)` with message "generator_timeout"                                    |

---

## What the Agent Router does NOT do

- It does NOT run LLM inference — that is the Component Generator Agent's responsibility.
- It does NOT produce `GenerativeComponent` HTML.
- It does NOT validate design tokens or GCP structure — that is the Validator Agent's responsibility.
- It does NOT normalize or interpret raw user input — that is the Input Agent's responsibility.
- It does NOT store persistent session state beyond the current gRPC stream lifetime.

---

## Proto references

| Message               | File                | Used for                                               |
| --------------------- | ------------------- | ------------------------------------------------------ |
| `AgentInput`          | `proto/agent.proto` | Input from gateway → Orchestrator → Generator Agent    |
| `ValidationFeedback`  | `proto/agent.proto` | Retry loop: Validator → Orchestrator → Generator Agent |
| `StreamEnvelope`      | `proto/gcp.proto`   | All messages on the gRPC stream                        |
| `GenerativeComponent` | `proto/gcp.proto`   | GC candidate output                                    |
| `Error`               | `proto/gcp.proto`   | Escalation to runtime                                  |
| `Telemetry`           | `proto/gcp.proto`   | Observability relay                                    |

---

## Checklist — Agent Router implementation

- [ ] Validates `session_id`, `trace_id`, `auth` on every `AgentInput` received.
- [ ] Calls Input Agent first; uses enriched AgentInput for all downstream sub-agent calls.
- [ ] Forwards verbatim `history`, `components_state`, `global_state` to sub-agents.
- [ ] Routes GC candidate through Validator before delivery.
- [ ] Manages validation retry loop with `max_attempts` guard.
- [ ] Attaches `ValidationFeedback` to `AgentInput` on every retry.
- [ ] Emits `Error(ERR_VALIDATION)` when retry budget is exhausted.
- [ ] Increments `StreamEnvelope.seq` monotonically per session.
- [ ] Handles `PluginInitResponse` and updates `available_plugins` for subsequent inputs.
- [ ] Validates and refreshes auth token before forwarding.
- [ ] Emits Agent Router-level `Telemetry` (latency, retry count, plugin stats).
- [ ] Never logs `auth.token` or includes it in `Telemetry` payloads.
