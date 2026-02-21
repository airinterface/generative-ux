# 🧩 Generative Component Protocol (GCP)

This document defines the required lifecycle and interface that **all AI-generated UI elements must follow**, even when rendered as raw HTML.

The goal is to guarantee:

- consistent event routing
- safe rendering
- predictable agent feedback
- mobile performance
- Electron security

---

# 🎯 Design Goals

Every generated component must be:

- 🔐 safe (no inline JS)
- 🎨 token-driven
- 📡 observable
- 🔁 updateable
- 🧹 disposable

---

# 🧠 Component Lifecycle

All components implicitly follow this lifecycle:

```text
GENERATED
   ↓
SANITIZED
   ↓
MOUNTED
   ↓
HYDRATED (event delegation active)
   ↓
INTERACTIVE
   ↓
STATE REPORTED
   ↓
UPDATED (optional loop)
   ↓
DISPOSED
```

---

# 📐 Required Component Contract

## 1️⃣ Identity (REQUIRED)

Every interactive element must include:

```html
data-ai-id="unique_id"
```

### Rules

- must be globally unique per screen
- must be stable across updates when possible
- must be deterministic

---

## 2️⃣ Action Contract (for clickable elements)

Clickable elements MUST include:

```html
data-ai-action="action_name"
```

### Example

```html
<button
  class="btn-primary"
  data-ai-id="btn_continue"
  data-ai-action="submit_form"
>
  Continue
</button>
```

---

## 3️⃣ Input Contract (for user entry)

Inputs MUST include:

```html
data-ai-input="field_name" data-ai-id="input_email"
```

### Example

```html
<input
  class="input"
  data-ai-input="email"
  data-ai-id="input_email"
  placeholder="Enter email"
/>
```

---

## 4️⃣ Audio Trigger Contract (optional but supported)

If a component triggers audio capture:

```html
<button data-ai-action="audio.start" data-ai-audio="mic" data-ai-id="btn_mic">
  🎤
</button>
```

---

# 🎨 Styling Rules (MANDATORY)

## ❌ Forbidden

- inline styles
- raw hex colors
- arbitrary CSS
- style tags

## ✅ Required

Components must use token utility classes:

### Example

```html
<div class="surface-primary p-md rounded-md"></div>
```

---

## Token class categories

| Category   | Example    |
| ---------- | ---------- |
| background | bg-primary |
| spacing    | p-md       |
| radius     | rounded-md |
| typography | text-body  |
| layout     | stack-v    |

---

# 📡 Event Semantics

All user interactions normalize into this model.

---

## UI Action Event

```json
{
  "type": "ui.action",
  "action": "submit_form",
  "element_id": "btn_continue"
}
```

---

## UI Input Event

```json
{
  "type": "ui.input",
  "field": "email",
  "element_id": "input_email",
  "value": "user@example.com"
}
```

---

## Audio Event

```json
{
  "type": "audio.turn.start"
}
```

---

# ⚛️ Hydration Rules

Because HTML is streamed dynamically:

- NO per-element listeners
- MUST rely on root delegation
- MUST work after partial updates
- MUST tolerate DOM replacement

---

# 🧹 Disposal Rules

When a component disappears:

The client runtime MUST:

- remove any local state
- cancel pending debounces
- release audio resources
- stop timers

---

# 📱 Mobile Requirements

Generated components must:

- avoid fixed widths
- support touch targets ≥ 44px
- avoid hover-only UX
- avoid deep nesting (>12)
- avoid scroll traps

---

# 🔐 Electron Security Requirements

Generated components MUST NOT:

- include `<script>`
- include inline handlers
- access Node APIs
- access Electron IPC
- embed iframes

Renderer enforces sanitization before mount.

---

# 🧪 Validation Checklist (Runtime)

Before mounting any generated HTML, the runtime must verify:

- [ ] allowed tags only
- [ ] required data-ai-\* attributes present
- [ ] no inline handlers
- [ ] no style tags
- [ ] class names from allowlist
- [ ] depth within limit
- [ ] node count within limit

Reject payload if any check fails.

---

# 🚀 Agent Prompt Requirements

The agent MUST be instructed:

> You are generating safe mobile-first HTML.
>
> Follow the Generative Component Protocol.
>
> Never output inline styles or scripts.
>
> Always include required data-ai-\* attributes for interactive elements.
>
> Always use token utility classes.

---

# 🧭 Future Extensions

Planned support:

- form grouping contract
- accessibility metadata
- focus management
- gesture events
- multi-modal components
- collaborative cursors

## 🧾 Proto schema

The canonical protobuf schema for the Generative Component Protocol is available in the repository: [proto/gcp.proto](proto/gcp.proto).

This file defines the machine-readable contract used between the Agent Orchestrator and the HTML Runtime, including messages for `GenerativeComponent`, `ComponentPatch`, `Event`, `StreamEnvelope`, plugin negotiation (`PluginInitRequest` / `PluginInitResponse`), acknowledgement (`Ack`), and `Error` codes. Use this `.proto` as the source of truth for implementation and code generation.

### Protobuf messages for common orchestrator actions

Below are the canonical protobuf messages (from `proto/gcp.proto`) that the agent and runtime should exchange for common operations.

- Generate (agent → runtime):
  - `StreamEnvelope` with `gc` (`GenerativeComponent`) — fields: `id`, `version`, `html` (sanitized fragment), `metadata`, `resources`, `plugins` (`PluginRequirement[]`), `seq`.
  - For incremental updates use `StreamEnvelope` with `patch` (`ComponentPatch`) — `ops` contain `INSERT/UPDATE/REPLACE/DELETE` operations targeting `selector` (data-ai-id or CSS-like selector).

- Register / negotiate plugin (agent ↔ runtime):
  - Agent declares required plugins in `GenerativeComponent.plugins` (`PluginRequirement` entries).
  - Runtime requests plugin init via `StreamEnvelope.plugin_init` (`PluginInitRequest`) — includes `plugin_name`, `params`, `session_id`.
  - Runtime/host responds with `StreamEnvelope.plugin_init_resp` (`PluginInitResponse`) indicating `success` or returning an `Error`.

- Output (runtime → agent):
  - `StreamEnvelope` with `event` (`Event`) — fields: `id`, `session_id`, `component_id`, `type` (e.g. `UI_ACTION`, `UI_INPUT`, `AUDIO`, `PLUGIN`), `payload` (structured `google.protobuf.Struct`), `timestamp`, `seq`, `trace_id`.
  - For delivery confirmations use `StreamEnvelope.ack` (`Ack`).
  - For failures use `StreamEnvelope.error` (`Error`) with `ErrorCode` (e.g. `ERR_VALIDATION`, `ERR_PLUGIN`, `ERR_AUTH`).
  - Observability data may be emitted via `StreamEnvelope.telemetry` (`Telemetry`).

Use `StreamEnvelope.session_id`, `trace_id`, and `seq` across all messages for ordering and correlation.

---

**This protocol ensures that even fully dynamic UI remains observable, secure, and controllable by the agent runtime.**
