# Agent — Input Contract

## Purpose

- Define the exact inputs the **Component Generator Agent** and **Design Theme Validator Agent** expect to receive, and how they collaborate before any `GenerativeComponent` is delivered to the runtime.

## Scope

- This document covers the two-agent pipeline, input contracts for each agent, the validation feedback loop, and the proto messages involved. It is _not_ the `GenerativeComponent` output schema — that lives in `proto/gcp.proto` and `GenerativeComponentProtocol.md`.

---

## Two-agent architecture

Generative UX introduces two cooperating agents between the LLM and the HTML Runtime:

```
AgentInput (from runtime/gateway)
        ↓
┌─────────────────────────┐
│  Component Generator    │  ← Consumes AgentInput, calls LLM + Tools,
│  Agent                  │    produces GenerativeComponent candidate
└──────────┬──────────────┘
           │  GenerativeComponent candidate
           ↓
┌─────────────────────────┐
│  Design Theme Validator │  ← Validates styling, token compliance,
│  Agent                  │    GCP contract, accessibility
└──────────┬──────────────┘
           │
      ┌────┴────┐
      │         │
   PASS       FAIL
      │         │
      ↓         ↓
  Deliver   ValidationFeedback
  to        → back to Component
  Runtime     Generator Agent
              (max N retries)
```

### Component Generator Agent

- Responsibility: consume `AgentInput`, query LLM + Tools, and produce a `GenerativeComponent` candidate.
- Input type: `AgentInput` (proto/agent.proto) — full contract below.
- On regeneration (after validator rejection): receives the same `AgentInput` plus a `validation_feedback` field describing what failed and what must change.
- Output: `GenerativeComponent` candidate sent to the Design Theme Validator Agent (not directly to the runtime).

### Design Theme Validator Agent

- Responsibility: inspect every `GenerativeComponent` candidate before delivery and either approve or reject with structured feedback.
- Input: `GenerativeComponent` candidate + `ValidationContext` (design token allowlist, GCP rules, accessibility rules, security policy).
- Output: `ValidationResult` — either `PASS` (forward to runtime) or `FAIL` (return `ValidationFeedback` to Component Generator Agent).
- Max retry budget: configurable (e.g., 3 attempts); after exhaustion emit `Error(ERR_VALIDATION)` upstream.

#### What the Design Theme Validator Agent checks

| Category             | Rules                                                                                                          |
| -------------------- | -------------------------------------------------------------------------------------------------------------- |
| **Token compliance** | All class names must come from the design token allowlist; no raw hex colors, arbitrary CSS, or inline styles  |
| **GCP contract**     | Required `data-ai-*` attributes present on interactive elements; no `<script>`, `<iframe>`, or inline handlers |
| **Structure**        | DOM nesting ≤ 12 levels; node count ≤ `ui_constraints.max_nodes`                                               |
| **Accessibility**    | `metadata` must include `role` and `aria-label` for interactive components                                     |
| **Security**         | No forbidden tags or attributes per `security_policy`                                                          |
| **Mobile**           | Touch targets ≥ 44 × 44 px; no fixed widths; no hover-only interactions                                        |

#### ValidationFeedback fields

When validation fails the validator sends a `ValidationFeedback` back to the Component Generator Agent:

| Field          | Type                 | Description                            |
| -------------- | -------------------- | -------------------------------------- |
| `component_id` | string               | ID of the rejected component           |
| `attempt`      | int32                | Which attempt this is (1-based)        |
| `max_attempts` | int32                | Max retries allowed                    |
| `violations`   | repeated `Violation` | Structured list of failures            |
| `suggestions`  | repeated string      | Actionable fix hints for the generator |

Each `Violation`:

| Field              | Type   | Description                                                                  |
| ------------------ | ------ | ---------------------------------------------------------------------------- |
| `category`         | string | `token` \| `gcp` \| `structure` \| `accessibility` \| `security` \| `mobile` |
| `element_selector` | string | Offending element (`data-ai-id` or CSS selector)                             |
| `message`          | string | Human-readable description                                                   |
| `severity`         | string | `error` \| `warning`                                                         |

---

## Component Generator Agent — input contract

### Agent input type

- The Component Generator Agent expects inputs serialized as the `AgentInput` protobuf message defined in `proto/agent.proto`. See `proto/agent.proto` for exact field names and types.
- On regeneration after validator rejection, `AgentInput` will additionally carry a populated `validation_feedback` field (see §11 below).

### 1) Session & connection context (required)

### 2) User intent and input (required)

- `user_input` (object): the latest user event(s) that triggered orchestration. Contains:
  - `type`: `voice` | `text` | `gesture` | `touch` | `system`.
  - `content`: string (raw text or transcription) or structured object for non-text modalities.
  - `input_id`: optional id correlating to UI control (e.g., `data-ai-id`).
  - `timestamp`.
- `history` (array): recent event history (UI events, agent outputs) to provide context for stateful decisions. Each entry is an `Event` protobuf-like object (`type`, `component_id`, `payload`, `timestamp`, `trace_id`).

### 3) Component & application state (required)

- `components_state` (map): lightweight state snapshots reported by the renderer for active components: keyed by `data-ai-id` and containing `value`, `dirty`, `lastSeq`.
- `global_state` (map): app-level state the agent may read or update (e.g., auth status, form models, conversation state).

### 4) Tooling & external data (optional but recommended)

- `tool_providers` (list): available tools the agent can call (name, endpoint, auth requirements, rate limits). Examples: `fetch_user_profile`, `payment_api`, `knowledge_base_search`, `llm`.
- `tool_results` (map): recent outputs from tools invoked during orchestration (structured results the agent can reference).

### 5) Plugin/capability availability (required)

- `available_plugins` (list): which plugins the runtime has already initialized and are currently available (e.g., `audio.capture`, `camera`, `bluetooth`). For plugins not available, agent may request initialization in `GenerativeComponent.plugins` and await `PluginInitResponse`.

### 6) Configuration & constraints (required)

- `ui_constraints` (object): runtime-enforced limits the agent must respect (max_nodes, max_nesting, allowed_tags, allowed_classes, timeout_ms_for_updates).
- `security_policy` (object): sanitizer/validation policy summary the agent must follow (forbidden tags, attribute allowlist, CSP directives, secrets handling rules).

### 7) Observability & correlation (recommended)

- `trace_id` (string): correlate logs across orchestrator and runtime.
- `telemetry_settings` (object): what telemetry to emit and at what granularity.

### 8) Error & retry semantics (required)

- `retry_policy` (object): how the agent should retry transient failures for tool calls or when runtime returns `ERR_VALIDATION` or `ERR_PLUGIN`.

### 9) Expected agent outputs (for clarity)

- `primary`: a `GenerativeComponent` or `ComponentPatch` wrapped in a `StreamEnvelope` (see `proto/gcp.proto`).
- `side_effects`: tool calls (API requests), telemetry events, and plugin init requests.

### 10) Minimal runtime-to-agent event examples the agent will receive (protobuf mapping)

- `StreamEnvelope.event` — user interactions: `type`, `component_id`, `payload` (e.g., `ui.input` with field value).
- `StreamEnvelope.plugin_init_resp` — reply indicating plugin availability.
- `StreamEnvelope.error` — failure details.

### 11) Validation feedback (present on regeneration, optional)

- `validation_feedback` (`ValidationFeedback`): populated only when this `AgentInput` is a regeneration request triggered by the Design Theme Validator Agent rejecting a prior candidate.
  - `component_id` (string): which component was rejected.
  - `attempt` (int32): attempt number (1-based).
  - `max_attempts` (int32): retry budget.
  - `violations` (repeated `Violation`): structured failures — each has `category`, `element_selector`, `message`, `severity`.
  - `suggestions` (repeated string): actionable fix hints the generator MUST address in the next candidate.
- If `validation_feedback` is present, the Component Generator Agent MUST:
  1. Read all `violations` and `suggestions`.
  2. Produce a corrected `GenerativeComponent` that resolves every `error`-severity violation.
  3. MUST NOT repeat the same violations on the next attempt.
  4. If `attempt >= max_attempts`, escalate with `Error(ERR_VALIDATION)` upstream rather than retrying.

## Component Generator Agent — checklist (before emitting a candidate)

1. Verify `session_id` and `auth` validity and scopes.
2. If `validation_feedback` is present, read all `violations` and `suggestions` before generating.
3. Apply `ui_constraints` and `security_policy` to candidate outputs.
4. Use design token utility classes only; no raw CSS or hex colors.
5. Ensure all interactive elements carry `data-ai-id`, and `data-ai-action` / `data-ai-input` where applicable.
6. Include `metadata.role` and `metadata.aria-label` for every interactive component.
7. Reconcile `components_state` and `history` to determine minimal diffs.
8. Call required `tool_providers` and store results in `tool_results`.
9. Declare required plugins in `GenerativeComponent.plugins`; await `PluginInitResponse` before assuming capability.
10. Send candidate to Design Theme Validator Agent (not directly to runtime).
11. On validator `PASS`: emit `StreamEnvelope.gc` with `session_id`, `trace_id`, and incremented `seq`.
12. On validator `FAIL` (within retry budget): revise and resubmit candidate.
13. On validator `FAIL` (budget exhausted): emit `Error(ERR_VALIDATION)` upstream.

## Design Theme Validator Agent — checklist

1. Receive `GenerativeComponent` candidate and `ValidationContext` (token allowlist, GCP rules, security policy).
2. Run all validation categories: token compliance, GCP contract, structure, accessibility, security, mobile.
3. If all checks PASS: forward `GenerativeComponent` to runtime via `StreamEnvelope.gc`.
4. If any `error`-severity violation exists: construct `ValidationFeedback` (component_id, attempt, max_attempts, violations, suggestions) and return to Component Generator Agent.
5. Increment attempt counter; if `attempt >= max_attempts`: emit `Error(ERR_VALIDATION)` upstream and halt delivery.
6. Emit `Telemetry` with validation outcome, violation categories, and latency.

Example input payload (JSON-like)

```
{
  "session_id": "sess-42",
  "trace_id": "trace-ab12",
  "connection_meta": { "platform": "web", "viewport": { "w": 390, "h": 844 } },
  "auth": { "token": "ey...", "scopes": ["user:read"] },
  "user_input": { "type": "text", "content": "Sign me in with username and password", "timestamp": "..." },
  "history": [
    { "type": "ui.input", "component_id": "input_username", "payload": { "value": "yuri" }, "timestamp": "..." },
    { "type": "ui.input", "component_id": "input_email", "payload": { "value": "yuri@example.com" }, "timestamp": "..." }
  ],
  "components_state": {
    "input_username": { "value": "yuri", "dirty": true, "lastSeq": 3 },
    "input_password": { "value": "", "dirty": false, "lastSeq": 3 },
    "input_email": { "value": "yuri@example.com", "dirty": true, "lastSeq": 3 }
  },
  "available_plugins": [ "audio.capture" ],
  "ui_constraints": { "max_nodes": 2000, "allowed_tags": ["div","span","button","input"] },
  "security_policy": { "forbidden_tags": ["script","iframe"] }
}
```
