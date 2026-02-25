# Technical Requirements — Generative UX

Version: 0.1 | Date: 2026-02-22

---

## 1. Overview

Generative UX is a **backend service** that produces safe, token-driven HTML interfaces (Generative Components) and streams them to a thin client renderer via gRPC. All business logic — intent parsing, LLM reasoning, component generation, validation, and sanitization — runs server-side in the Agent Router pipeline. The client receives only pre-validated, ready-to-render GC payloads and streams user events back.

The system must work across three client runtimes: **Web**, **Mobile (PWA)**, and **Electron**.

---

## 2. System components

| Component                    | Responsibility                                                                       |
| ---------------------------- | ------------------------------------------------------------------------------------ |
| HTML Runtime                 | **Render only**: mount pre-validated GC into the DOM; capture and stream events back |
| Edge Gateway                 | gRPC relay only; forwards AgentInput to Agent Router, StreamEnvelope to runtime      |
| **Agent Router**             | **Server-side entry point; sequences sub-agent calls for every user interaction**    |
| Input Agent                  | Normalize raw user input; enrich and validate AgentInput fields; detect intent type  |
| Component Generator Agent    | Consume AgentInput, call LLM + Tools, produce GenerativeComponent candidate          |
| Design Theme Validator Agent | Validate every GC candidate before delivery; return `ValidationFeedback` on failure  |
| LLM + Tools                  | Natural-language reasoning and external data access                                  |
| Plugin Host                  | Manage device capability plugins (audio, camera, BT, NFC)                            |
| Design System                | Per-application tokens, utility classes, compiled light/dark themes                  |
| Proto Contracts              | Machine-readable contracts (proto/gcp.proto, proto/agent.proto)                      |

---

## 3. Agent requirements

### 3.0 Agent Router and sub-agent pipeline

All processing runs **server-side** inside the Agent Router. The Edge Gateway and HTML Runtime carry no business logic — they are transport and rendering layers only.

For every user interaction the Agent Router calls sub-agents in this sequence:

```
AgentInput (from Edge Gateway)
        ↓
① Input Agent
   Normalize user input, enrich AgentInput, detect intent
        ↓  enriched AgentInput
② Component Generator Agent
   Call LLM + Tools → GenerativeComponent candidate
        ↓  GC candidate
③ Design Theme Validator Agent
   Validate → PASS or FAIL
        ↓ PASS              ↓ FAIL
  StreamEnvelope.gc    ValidationFeedback
  → Edge Gateway       → Agent Router → repeat ② (max N retries)
  → HTML Runtime
```

Rules:

- Sub-agents are internal callees of the Agent Router — not independently addressable services.
- The Agent Router owns all state threading between sub-agents (AgentInput enrichment, ValidationFeedback attachment, seq increment).
- The Component Generator Agent MUST NOT send output directly to the runtime.
- The Design Theme Validator Agent MUST inspect every candidate before forwarding.
- After `ValidationFeedback.max_attempts` failures the Agent Router MUST emit `Error(ERR_VALIDATION)` upstream.

### 3.1 Input

The Agent MUST accept inputs serialized as `AgentInput` (defined in `proto/agent.proto`).

Required fields in every `AgentInput`:

| Field                 | Type                         | Required    | Notes                                                    |
| --------------------- | ---------------------------- | ----------- | -------------------------------------------------------- |
| `session_id`          | string                       | YES         | Unique user/connection session                           |
| `trace_id`            | string                       | YES         | Distributed trace correlation                            |
| `connection_meta`     | `ConnectionMeta`             | YES         | Platform, viewport, locale                               |
| `auth`                | `Auth`                       | YES         | Short-lived token + scopes                               |
| `user_input`          | `UserInput`                  | YES         | Latest user event                                        |
| `history`             | repeated `Event`             | YES         | Recent event/output history                              |
| `components_state`    | map<string,`ComponentState`> | YES         | Active component state keyed by data-ai-id               |
| `global_state`        | Struct                       | YES         | App-level state                                          |
| `available_plugins`   | repeated string              | YES         | Initialized plugins                                      |
| `ui_constraints`      | `UIConstraints`              | YES         | Runtime-enforced HTML limits                             |
| `security_policy`     | `SecurityPolicy`             | YES         | Sanitizer/validation policy                              |
| `tool_providers`      | repeated `ToolProvider`      | RECOMMENDED | External tool endpoints                                  |
| `tool_results`        | map<string,Value>            | RECOMMENDED | Results from prior tool calls                            |
| `telemetry_settings`  | Struct                       | RECOMMENDED | Observability config                                     |
| `retry_policy`        | `RetryPolicy`                | REQUIRED    | Retry/backoff on ERR_VALIDATION / ERR_PLUGIN             |
| `validation_feedback` | `ValidationFeedback`         | CONDITIONAL | Present only on regeneration requests from the Validator |

#### 3.1.1 UserInput types

The `user_input.type` field maps to the `InputType` enum:

| Enum      | Description            |
| --------- | ---------------------- |
| `TEXT`    | Typed text             |
| `VOICE`   | Transcribed audio      |
| `GESTURE` | Gesture event          |
| `TOUCH`   | Touch/tap              |
| `SYSTEM`  | System/lifecycle event |

#### 3.1.2 ComponentState fields

All field names are snake_case (proto canonical form):

| Field      | Type                  | Notes                             |
| ---------- | --------------------- | --------------------------------- |
| `value`    | google.protobuf.Value | Current field value               |
| `dirty`    | bool                  | Modified since last agent update  |
| `last_seq` | int64                 | Last known component seq received |

### 3.2 Processing checklist

Before emitting a response the agent MUST:

1. Verify `session_id` and `auth` validity and scopes.
2. Apply `ui_constraints` and `security_policy` to all candidate HTML.
3. Reconcile `components_state` and `history` to compute minimal diffs.
4. Call required `tool_providers` and store results in `tool_results`.
5. Declare required plugins via `GenerativeComponent.plugins` and await `PluginInitResponse` before assuming availability.
6. Emit a `StreamEnvelope` with `session_id`, `trace_id`, and incremented `seq`.

### 3.3 Design Theme Validator Agent requirements

The Validator Agent MUST:

1. Receive every `GenerativeComponent` candidate from the Component Generator Agent before it is delivered to the runtime.
2. Check all six validation categories (see table below) and aggregate violations.
3. Emit `PASS` if there are no `error`-severity violations.
4. Emit `FAIL` + `ValidationFeedback` if any `error`-severity violations are found.
5. Include `suggestions` (free-text) to guide correction.
6. Enforce the retry budget: if `attempt >= max_attempts`, forward `Error(ERR_VALIDATION)` upstream instead of retrying.
7. Emit a `Telemetry` envelope after every candidate inspection (pass or fail).

#### Validation categories

| Category             | Rules                                                                                                      |
| -------------------- | ---------------------------------------------------------------------------------------------------------- |
| **Token compliance** | All class names from design token allowlist; no raw hex, arbitrary CSS, or inline styles                   |
| **GCP contract**     | Required fields present (`id`, `version`, `html`, `seq`); `data-ai-id` on all interactive elements         |
| **Structure**        | No `<script>`, `<iframe>`, `<style>` tags; no inline event handlers; nesting ≤ 12                          |
| **Accessibility**    | Interactive elements have labels; touch targets ≥ 44 × 44 px; no hover-only interactions                   |
| **Security**         | No forbidden tags/attributes from `security_policy`; no external resource references not in `allowlist`    |
| **Mobile**           | No fixed widths; no scroll traps; no hover-only interactions; node count within `ui_constraints.max_nodes` |

#### `ValidationFeedback` message fields

| Field          | Type                 | Notes                                    |
| -------------- | -------------------- | ---------------------------------------- |
| `component_id` | string               | ID of the rejected `GenerativeComponent` |
| `attempt`      | int32                | Which attempt this is (1-indexed)        |
| `max_attempts` | int32                | Budget before escalation                 |
| `violations`   | repeated `Violation` | Structured list of failures              |
| `suggestions`  | repeated string      | Free-text corrective hints               |

#### `Violation` message fields

| Field              | Type   | Notes                                                                      |
| ------------------ | ------ | -------------------------------------------------------------------------- |
| `category`         | string | One of: `token`, `gcp`, `structure`, `accessibility`, `security`, `mobile` |
| `element_selector` | string | CSS selector or data-ai-id path identifying the offending element          |
| `message`          | string | Human-readable description of the violation                                |
| `severity`         | string | `error` (blocking) or `warning` (non-blocking)                             |

### 3.4 Output

The agent MUST emit one of the following via `StreamEnvelope` (on the `Orchestrator.Bind` gRPC stream):

| Output type                                 | When to use                        |
| ------------------------------------------- | ---------------------------------- |
| `StreamEnvelope.gc` (`GenerativeComponent`) | Initial render or full replacement |
| `StreamEnvelope.patch` (`ComponentPatch`)   | Incremental DOM update             |
| `StreamEnvelope.event` (`Event`)            | Agent-initiated event (rare)       |
| `StreamEnvelope.ack` (`Ack`)                | Delivery confirmation              |
| `StreamEnvelope.error` (`Error`)            | Failure notification               |
| `StreamEnvelope.telemetry` (`Telemetry`)    | Observability data                 |

---

## 4. Generative Component requirements

### 4.1 Required fields

Every `GenerativeComponent` the agent emits MUST include:

| Field       | Type                         | Required  | Notes                                         |
| ----------- | ---------------------------- | --------- | --------------------------------------------- |
| `id`        | string                       | YES       | Stable; MUST match `data-ai-id` inside `html` |
| `version`   | string                       | YES       | e.g. `gcp.v1`                                 |
| `html`      | string                       | YES       | Sanitized HTML fragment                       |
| `metadata`  | map<string,Value>            | YES       | Accessibility hints, layout hints             |
| `resources` | repeated `Resource`          | AS NEEDED | External asset URIs                           |
| `plugins`   | repeated `PluginRequirement` | AS NEEDED | Required device capabilities                  |
| `seq`       | int64                        | YES       | Component-local patch ordering                |

### 4.2 HTML contract

Every interactive element inside `html` MUST carry:

| Attribute        | Required for             |
| ---------------- | ------------------------ |
| `data-ai-id`     | All interactive elements |
| `data-ai-action` | Clickable elements       |
| `data-ai-input`  | Text/form inputs         |
| `data-ai-audio`  | Audio trigger elements   |

Rules:

- `data-ai-id` must be globally unique per screen, stable across updates, and deterministic.
- No `<script>` tags, inline event handlers (`onclick`, etc.), inline styles, or `<style>` blocks.
- No `<iframe>` tags.
- No Node.js APIs or Electron IPC access.

### 4.3 Styling rules

- MUST use design token utility classes only (e.g., `surface-primary`, `p-md`, `rounded-md`).
- MUST NOT use raw hex colors, arbitrary CSS, or inline styles.
- Token categories: background (`bg-*`), spacing (`p-*`, `m-*`), radius (`rounded-*`), typography (`text-*`), layout (`stack-v`, `stack-h`).

### 4.4 Mobile requirements

Generated components MUST:

- Avoid fixed widths.
- Support touch targets ≥ 44 × 44 px.
- Avoid hover-only interactions.
- Limit DOM nesting depth to ≤ 12 levels.
- Avoid scroll traps.

---

## 5. Sequencing & ordering requirements

| Rule                                                                  | Owner   |
| --------------------------------------------------------------------- | ------- |
| Increment `StreamEnvelope.seq` per session per envelope               | Agent   |
| Increment `GenerativeComponent.seq` per component update              | Agent   |
| Reject out-of-order `StreamEnvelope.seq` with `Error(ERR_VALIDATION)` | Runtime |
| Emit `Ack` on successful receipt of envelope                          | Runtime |
| On `ERR_VALIDATION` (out-of-order seq), reconcile state and retry     | Agent   |

---

## 6. Plugin lifecycle requirements

### 6.1 Steps

1. **Declaration** — Agent adds `PluginRequirement` entries to `GenerativeComponent.plugins` with `CAP_REQUIRED` or `CAP_OPTIONAL` and a human-readable `reason`.
2. **Initialization** — Runtime (or plugin host) receives the component, issues `PluginInitRequest` to the plugin subsystem.
3. **Response** — Plugin subsystem replies; runtime forwards `PluginInitResponse` to agent via `StreamEnvelope.plugin_init_resp`.
4. **Agent action**:
   - `CAP_REQUIRED` + failure → agent MUST NOT assume capability; degrade UI or retry per `retry_policy`.
   - `CAP_OPTIONAL` + failure → agent presents fallback UI.
5. **Disposal** — When component is disposed, runtime MUST release plugin resources (cancel audio streams, release camera, stop BLE scan).

### 6.2 Plugin capability IDs

| ID              | Capability                |
| --------------- | ------------------------- |
| `audio.capture` | Microphone / AudioWorklet |
| `camera`        | Device camera             |
| `bluetooth`     | BLE scan/connect          |
| `nfc`           | NFC read/write            |

### 6.3 Consent

Runtime MUST enforce user-consent flows for sensitive device capabilities before issuing `PluginInitRequest`. Agent MUST NOT assume a capability is available without a successful `PluginInitResponse`.

---

## 7. HTML Runtime requirements

The HTML Runtime is a **thin render-only client**. It receives pre-validated, pre-sanitized `GenerativeComponent` payloads from the backend and renders them. It performs no validation, no sanitization, and no business logic.

### 7.1 Component lifecycle

```
RECEIVED → MOUNTED → HYDRATED → INTERACTIVE → STATE REPORTED → UPDATED* → DISPOSED
```

All validation and sanitization happened server-side before the GC was delivered. The client mounts whatever it receives.

### 7.2 Hydration rules

- NO per-element event listeners.
- MUST use root-delegated event listeners only.
- MUST work after partial DOM updates.
- MUST tolerate full DOM replacement.

### 7.3 Disposal rules

On component disposal the runtime MUST:

- Remove all local component state.
- Cancel pending debounces and timers.
- Release audio and plugin resources.

### 7.4 Layout

The GC root container MUST center components in the viewport:

```css
.gc-root {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100vh;
  width: 100vw;
}
```

### 7.5 Electron

Components rendered in Electron MUST NOT access Node.js APIs or Electron IPC. The renderer process MUST run with `nodeIntegration: false` and `contextIsolation: true`. No additional client-side sanitization is required — GC payloads are validated server-side.

---

## 8. Event requirements

All user interactions MUST be normalized through the `Event` message and streamed via `StreamEnvelope.event`:

| EventType   | Trigger                    |
| ----------- | -------------------------- |
| `UI_ACTION` | Button click, tap          |
| `UI_INPUT`  | Field value change         |
| `AUDIO`     | Audio capture / VAD events |
| `PLUGIN`    | Plugin-generated events    |
| `SYSTEM`    | Lifecycle / heartbeat      |

Required `Event` fields: `id`, `type`, `session_id`, `component_id`, `payload` (Struct), `timestamp`, `trace_id`, `seq`.

---

## 9. Security requirements

- `auth.token` MUST be short-lived; MUST NOT be logged or included in telemetry.
- All HTML sanitization and GCP validation MUST happen **server-side** in the Agent Router pipeline before any GC is emitted. The client performs no sanitization.
- CSP directives from `security_policy.csp_directives` MUST be applied at the Edge Gateway or server response headers.
- `security_policy.forbidden_tags` and `allowed_attributes` MUST be enforced by the backend sanitizer (`/app/agent/pipeline/sanitizer.ts`).

---

## 10. Observability requirements

Every `StreamEnvelope` MUST carry `session_id` and `trace_id` for end-to-end correlation. The agent and runtime SHOULD emit `Telemetry` envelopes with:

- Component mount/dispose timing.
- Event-to-response latency.
- Plugin init success/failure counts.
- Validation rejection reasons.

---

## 11. Error & retry requirements

| Error code       | Meaning                      | Agent action                                |
| ---------------- | ---------------------------- | ------------------------------------------- |
| `ERR_VALIDATION` | Bad HTML or out-of-order seq | Reconcile state, fix payload, retry         |
| `ERR_AUTH`       | Auth failure                 | Refresh token, retry once, then escalate    |
| `ERR_PLUGIN`     | Plugin init failed           | Degrade UI or retry per `retry_policy`      |
| `ERR_RATE_LIMIT` | Too many requests            | Back off per `retry_policy.base_backoff_ms` |

`RetryPolicy` fields: `max_retries`, `base_backoff_ms`, `retry_on` (list of error code labels).

---

## 12. gRPC & transport requirements

- Primary stream: `Orchestrator.Bind(stream StreamEnvelope) returns (stream StreamEnvelope)` — bidirectional.
- Audio stream: gRPC bidirectional stream (separate from UI stream).
- Gateway edge: HTTP/2.
- All messages use the `StreamEnvelope` oneof to avoid separate RPC methods per message type.

---

## 13. Design system requirements

Full specification: see `docs/DesignTokens.md`.

The framework does **not** ship a built-in design system. Every application MUST supply its own compiled design system by registering a `DesignSystemManifest` with `DesignTokenProvider` at startup. `DesignTokenProvider` is the single owner of all design system state; `ConfigProvider` handles only application configuration.

### 13.1 Token structure

Tokens are organized in three tiers (W3C DTCG JSON format):

| Tier          | Location (within app design system) | Purpose                                                                                                   |
| ------------- | ----------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Primitive** | `tokens/primitive/`                 | Raw values: colors, spacing, radius, typography, elevation, duration. Never used directly as class names. |
| **Semantic**  | `tokens/semantic/`                  | Context-mapped roles: `surface.*`, `text.*`, `border.*`, `action.*`. Vary per theme.                      |
| **Component** | `tokens/component/`                 | Per-component design decisions: `btn.*`, `input.*`, `card.*`. Reference semantics.                        |

Theme overrides (light/dark) live in `tokens/themes/` and replace semantic values at build time.

### 13.2 Build outputs

Each application's design system build MUST produce:

| Output                | Purpose                                                               |
| --------------------- | --------------------------------------------------------------------- |
| `dist/tokens.css`     | CSS custom properties for all primitive + semantic + component tokens |
| `dist/utilities.css`  | All generated utility classes                                         |
| `themes/light.css`    | Semantic value overrides scoped to `.theme-light`                     |
| `themes/dark.css`     | Semantic value overrides scoped to `.theme-dark`                      |
| `dist/allowlist.json` | Auto-generated list of all valid utility class names                  |

### 13.3 `DesignSystemManifest` registration

- The application MUST call `DesignTokenProvider.register(manifest)` during bootstrap, before any gRPC stream is opened.
- The manifest MUST include: `id`, `version`, `css` URLs (tokens, utilities, light theme, dark theme), and `allowlist: string[]` sourced from the app's built `dist/allowlist.json`.
- On registration, `DesignTokenProvider` MUST populate `UIConstraints.allowed_classes` from `manifest.allowlist` and pass the allowlist to the Design Theme Validator Agent's `ValidationContext`.
- The framework MUST NOT read any design system file from a hardcoded path.
- Multiple applications running on the same gateway instance MUST each register their own manifest; the gateway routes each session's `UIConstraints` from the session's registered design system.

### 13.4 CSS injection

- The HTML runtime host MUST inject CSS using `manifest.css` URLs provided by `DesignTokenProvider.get()`.
- Stylesheet URLs MUST NOT be hardcoded in `index.html` or any framework file.

### 13.5 Runtime theme switching

- `ThemeRuntime.ts` switches themes by toggling `theme-light` ↔ `theme-dark` on `#gc-root`.
- Theme switching MUST NOT remount any `GenerativeComponent`.
- No JavaScript or dynamic style injection is permitted inside GC HTML.

---

## 14. DesignTokenProvider requirements

- `DesignTokenProvider` is located at `/app/provider/DesignTokenProvider.ts`.
- It is the **sole owner** of design system state in the framework. No other provider or module may store or derive design system information.
- Consumers: HTML Runtime (`ThemeRuntime.ts`), Edge Gateway (to build `UIConstraints`), Design Theme Validator Agent (to load `ValidationContext`).

**Required methods:**

| Method                                           | Description                                                                                                                                   |
| ------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `register(manifest: DesignSystemManifest): void` | Register the application's design system. MUST be called before any gRPC stream is opened. Throws if called more than once without `reset()`. |
| `get(): DesignSystemManifest`                    | Return the active manifest. Throws if not yet registered.                                                                                     |
| `getAllowlist(): string[]`                       | Return the active class allowlist. Used to populate `UIConstraints.allowed_classes`.                                                          |
| `reset(): void`                                  | Clear the registered manifest. For testing only.                                                                                              |

---

## 15. ConfigProvider requirements

- `ConfigProvider` focuses on **application configuration only** — feature flags, environment variables, gateway endpoints, logging levels, and service-level settings.
- `ConfigProvider` is located at `/app/provider/ConfigProvider.ts`.
- `ConfigProvider` MUST NOT store, read, or expose any design system data. Delegate all design system concerns to `DesignTokenProvider`.
- Consumers include: gateway, agent orchestrator, runtime (for non-design config).

**Required methods:**

| Method                                | Description                                                                                 |
| ------------------------------------- | ------------------------------------------------------------------------------------------- |
| `getUIConstraints(): UIConstraints`   | Return `UIConstraints` — reads `allowed_classes` from `DesignTokenProvider.getAllowlist()`. |
| `getSecurityPolicy(): SecurityPolicy` | Return the active security policy.                                                          |
| `get(key: string): unknown`           | Generic config value accessor.                                                              |

---

## 15. Proto contracts

| File                | Package              | Purpose                                                           |
| ------------------- | -------------------- | ----------------------------------------------------------------- |
| `proto/gcp.proto`   | `generativeux.gcp`   | GC payload, event, ack, error, stream envelope, plugin, telemetry |
| `proto/agent.proto` | `generativeux.agent` | AgentInput and supporting types                                   |

All proto files MUST use proto3 syntax, include package declarations, and import `google/protobuf/struct.proto` and `google/protobuf/timestamp.proto` as required.

---

## 16. Non-functional requirements

| Requirement              | Target                                                   |
| ------------------------ | -------------------------------------------------------- |
| Touch target size        | ≥ 44 × 44 px                                             |
| DOM nesting depth        | ≤ 12 levels                                              |
| Max nodes per component  | Configurable via `ui_constraints.max_nodes`              |
| Component update timeout | Configurable via `ui_constraints.timeout_ms_for_updates` |
| Auth token lifetime      | Short-lived (implementation-defined); never logged       |
| Seq ordering             | Monotonically increasing per session                     |

---

## 17. Roadmap (future requirements)

- Accessibility metadata layer (ARIA, focus rules in `GenerativeComponent.metadata`)
- Focus management across component updates
- Offline event queue
- Multimodal inputs (gesture, combined voice + touch)
- Collaborative sessions (multi-user cursors)
- Edge agent execution
- Form grouping contract
- Gesture events
- Collaborative cursors

---

## 18. Reference documents

| Document                           | Location                                  |
| ---------------------------------- | ----------------------------------------- |
| Generative Component Protocol      | `docs/GenerativeComponentProtocol.md`     |
| Plugin Base Component Architecture | `docs/PluginBaseComponentArchitecture.md` |
| Agent Input Contract               | `docs/Agent.md`                           |
| Agent Router                       | `docs/OrchestratorAgent.md`               |
| Example Apps                       | `docs/ExampleApps.md`                     |
| GCP Proto                          | `proto/gcp.proto`                         |
| Agent Input Proto                  | `proto/agent.proto`                       |
| Design Token Specification         | `docs/DesignTokens.md`                    |
