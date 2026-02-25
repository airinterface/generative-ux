# Example Apps — Data Collection Loop

End-to-end flows showing the core Generative UX interaction pattern:

1. **Client declares intent** — what data it wants to collect and the rules for it.
2. **Agent generates a form component** and streams it to the client.
3. **Client renders the HTML** and captures user input.
4. **Client sends collected input back** to the agent.
5. **Agent checks completeness**:
   - _Not enough_: agent streams back an updated component with missing/invalid fields highlighted.
   - _Enough_: agent streams a result back to the client.
6. **Client renders the result**.

The client performs no validation, no business logic. It renders what it receives and forwards what the user typed.

---

## Interaction flow

```
CLIENT                         BACKEND (Agent Router pipeline)
  │                                         │
  │  ① AgentInput { intent, no user data }  │
  │ ───────────────────────────────────────►│
  │                                         │  Input Agent → enriched AgentInput
  │                                         │  Component Generator → GC (form)
  │                                         │  Validator → PASS
  │                                         │  Sanitizer → clean GC
  │  ② StreamEnvelope.gc (form component)   │
  │ ◄───────────────────────────────────────│
  │                                         │
  │  [user fills form — submits partially]  │
  │                                         │
  │  ③ AgentInput { collected: partial }    │
  │ ───────────────────────────────────────►│
  │                                         │  Agent: missing required fields
  │                                         │  Component Generator → GC (highlighted)
  │                                         │  Validator → PASS, Sanitizer → clean
  │  ④ StreamEnvelope.gc (highlighted form) │
  │ ◄───────────────────────────────────────│
  │                                         │
  │  [user completes all required fields]   │
  │                                         │
  │  ⑤ AgentInput { collected: complete }   │
  │ ───────────────────────────────────────►│
  │                                         │  Agent: sufficient data → compute result
  │  ⑥ StreamEnvelope.gc (result card)      │
  │ ◄───────────────────────────────────────│
  │                                         │
  │  [client renders result — done]         │
```

---

## Example 1 — Capture Date of Birth (Audio)

### Scenario

The app needs the user's date of birth and wants it back as an ISO-8601 string (`YYYY-MM-DD`). The client declares this intent — including the preferred input modality (`audio`) and the expected return format — and sends it to the agent. The agent owns all the prompting, retry, and parsing logic. The client only renders what it receives and forwards audio transcripts.

---

### Step 1 — Client declares intent and sends first AgentInput

The intent is set once as the top-level `intent` field on the first `AgentInput`. `user_input.type` is `VOICE` and `available_plugins` includes `audio.capture` so the agent knows it can generate a microphone-driven UI. No collected data exists yet.

```json
{
  "session_id": "s-001",
  "trace_id": "t-001",
  "connection_meta": {
    "platform": "web",
    "locale": "en-US",
    "viewport": { "w": 390, "h": 844 }
  },
  "user_input": {
    "type": "VOICE",
    "content": "start",
    "input_id": "inp-001",
    "timestamp": "2026-02-23T09:00:00Z"
  },
  "history": [],
  "components_state": {},
  "intent": {
    "goal": "capture birthday in ISO-8601",
    "description": "Capture the user's date of birth via audio and return an ISO-8601 date string",
    "input_modality": "audio",
    "return_format": "ISO-8601",
    "fields": [
      {
        "name": "dob",
        "label": "Date of birth",
        "type": "audio",
        "required": true
      }
    ]
  },
  "global_state": { "collected": {} },
  "available_plugins": ["audio.capture"],
  "ui_constraints": { "max_nodes": 100, "max_nesting": 8 },
  "security_policy": {
    "forbidden_tags": ["script", "iframe", "object"],
    "allowed_attributes": [
      "class",
      "id",
      "data-ai-id",
      "data-ai-action",
      "data-ai-input",
      "aria-label",
      "aria-live",
      "aria-atomic"
    ]
  },
  "retry_policy": { "max_retries": 3, "base_backoff_ms": 200 }
}
```

---

### Step 2 — Agent generates and streams the audio capture component

**Input Agent** normalises the request and identifies intent `collect_dob` with modality `audio`.
**Component Generator Agent** produces a mic-driven UI suited to the declared viewport.
**Design Theme Validator** and **Sanitizer** pass the GC before delivery.

```json
{
  "session_id": "s-001",
  "trace_id": "t-001",
  "seq": 1,
  "gc": {
    "id": "dob-capture",
    "version": "gcp.v1",
    "html": "...",
    "metadata": { "title": "Date of birth", "role": "form" },
    "seq": 1
  }
}
```

Rendered HTML:

```html
<div class="stack-v p-lg surface-primary rounded-lg" data-ai-id="dob-capture">
  <h2 class="text-xl text-primary">What is your date of birth?</h2>
  <p class="text-sm text-secondary">
    Say it aloud — for example, <em>"March 15th, 1990"</em>.
  </p>

  <button
    class="btn-primary p-md rounded-md"
    data-ai-id="dob-mic"
    data-ai-action="startAudio"
    aria-label="Tap to speak your date of birth"
  >
    Tap to speak
  </button>

  <p
    class="text-sm text-secondary"
    data-ai-id="dob-status"
    aria-live="polite"
    aria-atomic="true"
  >
    Waiting for your voice…
  </p>
</div>
```

The client mounts this HTML. It does not know what `startAudio` means beyond forwarding it to the Plugin Host — the agent decided the modality.

---

### Step 3 — User taps the mic and speaks an ambiguous phrase

The Plugin Host receives the `startAudio` action and begins recording. The user says **"sometime in ninety"** — not a parseable date.

The runtime emits an `AUDIO` event with the final transcript:

```json
{
  "session_id": "s-001",
  "trace_id": "t-002",
  "seq": 2,
  "event": {
    "id": "evt-001",
    "type": "AUDIO",
    "session_id": "s-001",
    "component_id": "dob-capture",
    "payload": { "transcript": "sometime in ninety", "final": true },
    "timestamp": "2026-02-23T09:00:12Z",
    "trace_id": "t-002",
    "seq": 1
  }
}
```

---

### Step 4 — Agent: cannot parse — returns updated component with error prompt

The agent cannot extract a valid date from `"sometime in ninety"`. It regenerates the component with the status area updated to explain what it heard and to prompt the user to try again more specifically. `global_state.collected` remains empty.

```json
{
  "session_id": "s-001",
  "trace_id": "t-002",
  "seq": 3,
  "gc": {
    "id": "dob-capture",
    "version": "gcp.v1",
    "html": "...",
    "metadata": { "title": "Date of birth", "role": "form" },
    "seq": 2
  }
}
```

Rendered HTML (status updated, mic re-enabled):

```html
<div class="stack-v p-lg surface-primary rounded-lg" data-ai-id="dob-capture">
  <h2 class="text-xl text-primary">What is your date of birth?</h2>
  <p class="text-sm text-secondary">
    Say it aloud — for example, <em>"March 15th, 1990"</em>.
  </p>

  <button
    class="btn-primary p-md rounded-md"
    data-ai-id="dob-mic"
    data-ai-action="startAudio"
    aria-label="Tap to speak your date of birth"
  >
    Try again
  </button>

  <p
    class="text-sm text-error"
    data-ai-id="dob-status"
    aria-live="polite"
    aria-atomic="true"
  >
    I heard <strong>"sometime in ninety"</strong> but couldn't find a date.
    Please say the full date — day, month, and year.
  </p>
</div>
```

The client re-mounts the updated GC. The user sees what the agent heard and a clear instruction to retry.

---

### Step 5 — User speaks a clear date

The user says **"March 15th, 1990"**.

Runtime emits another `AUDIO` event:

```json
{
  "session_id": "s-001",
  "trace_id": "t-003",
  "seq": 4,
  "event": {
    "id": "evt-002",
    "type": "AUDIO",
    "session_id": "s-001",
    "component_id": "dob-capture",
    "payload": { "transcript": "March 15th, 1990", "final": true },
    "timestamp": "2026-02-23T09:00:28Z",
    "trace_id": "t-003",
    "seq": 1
  }
}
```

---

### Step 6 — Agent: sufficient data — streams result

The agent parses `"March 15th, 1990"` → `1990-03-15` (ISO-8601). All required fields are satisfied. It streams a result component showing the extracted date and asking for confirmation.

```json
{
  "session_id": "s-001",
  "trace_id": "t-003",
  "seq": 5,
  "gc": {
    "id": "dob-result",
    "version": "gcp.v1",
    "html": "...",
    "metadata": { "title": "Date of birth confirmed", "role": "status" },
    "seq": 3
  }
}
```

Rendered HTML:

```html
<div class="stack-v p-lg surface-success rounded-lg" data-ai-id="dob-result">
  <h2 class="text-xl text-primary">Got it!</h2>
  <p class="text-md text-secondary">
    Date of birth recorded as <strong>15 March 1990</strong>.
  </p>
  <p class="text-sm text-secondary">
    Stored as: <code class="text-primary">1990-03-15</code>
  </p>
  <button
    class="btn-secondary p-sm rounded-md"
    data-ai-id="dob-done"
    data-ai-action="dismiss"
  >
    Continue
  </button>
</div>
```

The client mounts the result card. The ISO-8601 value `1990-03-15` is also written to `global_state.collected.dob` on the backend and is available to subsequent agent calls in the same session.

---

### What the client did — summary

| Step | Client action                                                                         |
| ---- | ------------------------------------------------------------------------------------- |
| 1    | Declared `"capture birthday in ISO-8601"` intent in `AgentInput.intent`; sent first request |
| 2    | Mounted the audio-capture GC                                                          |
| 3    | Plugin Host recorded audio; runtime forwarded `AUDIO` event                           |
| 4    | Mounted the updated GC (error status, retry prompt)                                   |
| 5    | Plugin Host recorded second audio; runtime forwarded `AUDIO` event                    |
| 6    | Mounted the result card showing `1990-03-15`                                          |

The client never parsed speech, never validated a date, never chose what to render next.

---

## Example 2 — Add Two Numbers

### Scenario

The app wants two numbers from the user. The agent generates the input form, checks that both values are numeric when submitted, and returns the sum as the result.

---

### Step 1 — Client sends intent

```json
{
  "session_id": "s-002",
  "trace_id": "t-010",
  "connection_meta": { "platform": "web", "locale": "en-US" },
  "user_input": { "type": "TEXT", "content": "start", "input_id": "inp-010" },
  "intent": {
    "goal": "ask two numbers and add them",
    "input_modality": "text",
    "fields": [
      {
        "name": "numA",
        "label": "First number",
        "type": "number",
        "required": true
      },
      {
        "name": "numB",
        "label": "Second number",
        "type": "number",
        "required": true
      }
    ]
  },
  "global_state": { "collected": {} }
}
```

---

### Step 2 — Agent streams the input form

```html
<form class="stack-v p-lg surface-primary rounded-lg" data-ai-id="adder-form">
  <h2 class="text-xl text-primary">Add two numbers</h2>

  <label class="text-sm text-secondary" for="num-a">First number</label>
  <input
    type="number"
    id="num-a"
    class="input-surface rounded-md p-sm"
    data-ai-id="adder-num-a"
    data-ai-input="numA"
    placeholder="e.g. 7"
  />

  <label class="text-sm text-secondary" for="num-b">Second number</label>
  <input
    type="number"
    id="num-b"
    class="input-surface rounded-md p-sm"
    data-ai-id="adder-num-b"
    data-ai-input="numB"
    placeholder="e.g. 12"
  />

  <button
    class="btn-primary p-md rounded-md"
    data-ai-id="adder-submit"
    data-ai-action="submitAdd"
  >
    Calculate
  </button>
</form>
```

---

### Step 3 — User submits with one field empty

```json
{
  "payload": {
    "action": "submitAdd",
    "inputs": { "numA": "7", "numB": "" }
  }
}
```

Agent sees `numB` is missing. Returns updated form — first number pre-filled, second field highlighted:

```html
<form class="stack-v p-lg surface-primary rounded-lg" data-ai-id="adder-form">
  <h2 class="text-xl text-primary">Add two numbers</h2>

  <label class="text-sm text-secondary" for="num-a">First number</label>
  <input
    type="number"
    id="num-a"
    class="input-surface rounded-md p-sm"
    data-ai-id="adder-num-a"
    data-ai-input="numA"
    value="7"
  />

  <label class="text-sm text-error" for="num-b">Second number — required</label>
  <input
    type="number"
    id="num-b"
    class="input-surface input-error rounded-md p-sm"
    data-ai-id="adder-num-b"
    data-ai-input="numB"
    placeholder="e.g. 12"
    aria-invalid="true"
    aria-describedby="num-b-err"
  />
  <p class="text-sm text-error" id="num-b-err">
    Please enter the second number.
  </p>

  <button
    class="btn-primary p-md rounded-md"
    data-ai-id="adder-submit"
    data-ai-action="submitAdd"
  >
    Calculate
  </button>
</form>
```

---

### Step 4 — User fills in second number and resubmits

```json
{
  "payload": {
    "action": "submitAdd",
    "inputs": { "numA": "7", "numB": "12" }
  }
}
```

Agent has both numbers, computes 7 + 12 = 19, and streams the result:

```html
<div class="stack-v p-lg surface-primary rounded-lg" data-ai-id="adder-result">
  <p class="text-lg text-secondary">7 + 12 =</p>
  <p class="text-4xl text-primary font-bold" data-ai-id="adder-answer">19</p>
  <button
    class="btn-secondary p-sm rounded-md"
    data-ai-id="adder-reset"
    data-ai-action="resetAdd"
  >
    Try again
  </button>
</div>
```

Client mounts the result card. The interaction is complete.

---

## Appendix — Two-agent pipeline: validation failure and retry

This section documents what happens inside the backend when the **Component Generator Agent** produces a GC that fails the **Design Theme Validator** — before the client ever sees anything.

**Candidate GC (violation: raw hex color in inline style):**

```html
<div style="background: #ff0000;" data-ai-id="bad-form">...</div>
```

**Validator returns `ValidationFeedback`:**

```json
{
  "component_id": "bad-form",
  "attempt": 1,
  "max_attempts": 3,
  "violations": [
    {
      "category": "token",
      "element_selector": "[data-ai-id='bad-form']",
      "message": "Raw hex color '#ff0000' is not permitted; use a design token class such as 'surface-error'.",
      "severity": "error"
    },
    {
      "category": "structure",
      "element_selector": "[data-ai-id='bad-form']",
      "message": "Inline 'style' attribute is forbidden.",
      "severity": "error"
    }
  ],
  "suggestions": [
    "Replace the inline style with class='surface-error'.",
    "Remove all style attributes from the component root."
  ]
}
```

The Agent Router attaches this `ValidationFeedback` to a new `AgentInput` and re-calls the Component Generator Agent. The generator reads `violations` and `suggestions`, produces a corrected GC using design token classes only, and resubmits to the validator.

If the GC passes on retry, it proceeds to the Sanitizer and is then delivered to the client. If the maximum retry count is exhausted, the Agent Router emits `Error(ERR_VALIDATION)` to the client. The client never sees the invalid intermediate candidates.
