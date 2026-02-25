# Example Apps — Orchestration Flows

This document shows concrete agent/runtime flows using the Generative Component Protocol for two simple apps: collecting a birthday and adding two numbers. Each example describes expected AgentInput, runtime/plugin interactions, validation rules, and final server-side output.

---

## Example 1 — Collect user birthday

Goal: capture a full date (year-month-day) and send an ISO-8601 date string to the server.

AgentInput assumptions

- intent.goal = `"capture birthday in ISO-8601"`
- user_input.type = VOICE or TEXT
- components_state may contain partial fields: `input_month`, `input_day`, `input_year`
- available_plugins includes `audio.capture` for voice

Flow A — Audio (voice-driven)

1. Runtime sends StreamEnvelope.event with user_input (VOICE) containing transcribed content (e.g., "June").
2. Agent inspects AgentInput.history and components_state:
   - If parsed date includes month only (no day/year), agent emits a follow-up prompt via StreamEnvelope.gc or StreamEnvelope.event asking for missing fields (explicit): "Please tell me the day and year."
   - Agent should request or rely on `audio.capture` plugin if needed (declare in GenerativeComponent.plugins).
3. Runtime issues PluginInitRequest for `audio.capture` if not available; runtime forwards PluginInitResponse to agent.
4. Repeat voice capture until agent receives day and year as numeric values.
   - On non-numeric or ambiguous responses, agent emits a clarifying prompt (voice): "I didn't catch a day/year. Please say the day as a number, then the year."
5. Once full date captured and validated, agent emits a final action: call server API with ISO-8601 date (e.g., `2026-06-15`) and respond to runtime with a confirmation UI or voice message.

Runtime/agent validation rules

- Parse spoken month names and numeric tokens robustly; require numeric day (1–31) and four-digit year.
- Normalize timezone to UTC for server log or include timezone offset; send ISO-8601 (YYYY-MM-DD or YYYY-MM-DDZ).

Final output

- Agent sends server request (tool call) with payload { "birthday": "YYYY-MM-DD" }.
- Agent emits StreamEnvelope.gc confirming success (or a small UI component).
- Server logs/records the date in UTF/ISO format.

Flow B — Web (browser-driven)

1. Agent emits StreamEnvelope.gc containing a calendar input control (or three inputs for month/day/year). Ensure `GenerativeComponent.html` includes data-ai-id for inputs.
2. Renderer shows calendar; user picks a date.
3. Renderer sends StreamEnvelope.event (UI_INPUT) with component_id and payload { value: "YYYY-MM-DD" }.
4. Agent validates the date against UI constraints/security_policy:
   - Ensure selected date is a valid calendar date.
5. On valid date:
   - Agent issues server call with ISO-8601 date.
   - Agent emits a confirmation GenerativeComponent or patch.
6. On invalid date:
   - Agent emits a patch to show inline validation error (do not call server).

---

## Example 2 — Add two numbers

Goal: obtain two numeric values and return their sum to the server.

AgentInput assumptions

- intent.goal = `"ask two numbers and add them"`
- user_input.type = VOICE or TEXT
- components_state keys: `num_1`, `num_2` for web inputs
- available_plugins may include `audio.capture` for voice mode

Flow A — Audio (voice-driven)

1. Agent prompts: "Please say the first number."
2. Runtime streams captured speech as user_input (VOICE).
3. Agent parses the transcription:
   - If token is not a valid number, agent responds via voice: "That's not a number — please say a number." Retry up to N times (N = 2 retries as required).
4. On valid first number, agent prompts: "Please say the second number."
5. Repeat parsing/validation for second number (same retries and messages).
6. After two valid numbers obtained, agent computes sum and:
   - Calls server API with payload { "num1": X, "num2": Y, "sum": S }.
   - Optionally emits a voice confirmation: "The sum is S."

Voice retry policy

- On non-numeric input: explicitly say "That's not a number" and re-prompt.
- Allow two re-prompts per number; abort or escalate after failures per retry_policy.

Flow B — Web (input-driven)

1. Agent emits GenerativeComponent with two numeric input fields (data-ai-id: `num_1`, `num_2`) and a Submit button.
2. UI validation:
   - On each field change or on submit, renderer sends StreamEnvelope.event with value.
   - Agent (or client-side validation if allowed) validates numericness:
     - If invalid, emit ComponentPatch to show inline error: "Please enter a number."
     - Keep the input focused until valid.
3. After both valid numbers submitted:
   - Agent computes sum (or server may compute).
   - Agent sends server request: { "num1": X, "num2": Y, "sum": S }.
   - Agent emits a success GenerativeComponent or patch showing the sum.

---

## Implementation notes (protocol & responsibilities)

- AgentInput → Agent must be protobuf AgentInput (proto/agent.proto). Use snake_case field names.
- StreamEnvelope.seq: agent must increment per-session; agent should also set GenerativeComponent.seq for component update ordering.
- Plugin lifecycle:
  - Agent declares PluginRequirement in GenerativeComponent.plugins when it needs `audio.capture`.
  - Runtime will issue PluginInitRequest and return PluginInitResponse; agent must await success before relying on plugin capabilities.
- Validation: agent is responsible for semantic validation (numeric parsing, date semantics); runtime enforces ui_constraints and security_policy.
- Errors & retries: follow retry_policy in AgentInput. On ERR_PLUGIN/ERR_VALIDATION, agent should reconcile state and retry or degrade UI.
- Server calls: performed as tool calls (tool_providers). Include trace_id in requests for correlation.

---

## Minimal textproto examples

- Use proto/examples/agent_input.textproto style for populating AgentInput (voice or web).
- Use proto text-format StreamEnvelope for GenerativeComponent or ComponentPatch responses.
