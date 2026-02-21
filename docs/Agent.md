# Agent — Input Contract

## Purpose

- Define the exact inputs the Agent Orchestrator expects to receive so it can
  generate or update `GenerativeComponent` payloads deterministically.

## Scope

- This document describes the runtime, event, tool, and contextual data the
  Agent requires as input. It is _not_ the `GenerativeComponent` output
  schema — that lives in `proto/gcp.proto` and `GenerativeComponentProtocol.md`.

## Agent input type

- The Agent expects inputs serialized as the `AgentInput` protobuf message
  defined in `proto/agent.proto`. Implementations should populate `AgentInput`
  (session, user_input, components_state, etc.) and send it to the orchestrator
  as the canonical input representation. See `proto/agent.proto` for exact
  field names and types.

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

## Agent input checklist (before deciding a response)

1. Verify `session_id` and `auth` validity and scopes.
2. Apply `ui_constraints` and `security_policy` to candidate outputs.
3. Reconcile `components_state` and `history` to determine minimal diffs.
4. If external data is required, call `tool_providers` and record `tool_results`.
5. If plugin capability is required and not in `available_plugins`, include `PluginRequirement` in `GenerativeComponent.plugins` (with `CAP_REQUIRED`/`CAP_OPTIONAL`) and wait for `PluginInitResponse`.
6. Emit `StreamEnvelope` with `gc` or `patch`, include `session_id`, `trace_id`, and incremented `seq`.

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
