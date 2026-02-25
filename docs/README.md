# generative-UX

A production-ready framework for building **realtime AI-driven user experiences** using dynamic HTML, governed by the **Generative Component Protocol (GCP)**, styled with **design tokens**, and enhanced with modular **plugin-based components**.

This system enables agents to generate interfaces safely, maintain full observability, support device capabilities on demand, and stream user interactions in realtime across mobile, web, and Electron environments.

## ✨ Key Features

## 🚀 Key Features

- 🧠 Agent-generated HTML interfaces
- 🎨 Design-token driven theming (light/dark)
- 📡 Unified interaction feedback loop
- 🎙 Realtime voice and audio input
- 🔌 Plugin-based support for audio, Bluetooth, NFC, camera, and more
- 📱 Mobile-friendly layouts
- 🖥 Electron-safe runtime
- 🔁 Streaming UI updates via gRPC

## 🧱 Architecture Overview

```
User (voice / touch / typing)
        ↓
HTML Runtime (Browser / Electron WebView)          [CLIENT]
        ↓  gRPC StreamEnvelope
Edge Gateway                                       [TRANSPORT — relay only]
        ↓  AgentInput
┌──────────────────────────────────────────────┐   [SERVER]
│                 Agent Router                 │
│                                              │
│  1. Input Agent          (normalize input)   │
│        ↓                                     │
│  2. Component Generator Agent  (LLM+Tools)   │
│        ↓                                     │
│  3. Design Theme Validator Agent (validate)  │
│        ↓ PASS        ↓ FAIL                  │
│   StreamEnvelope  ValidationFeedback         │
│   → Gateway       → Generator (retry)        │
└──────────────────────────────────────────────┘
        ↓  StreamEnvelope.gc
Edge Gateway → HTML Runtime
```

All agent logic runs **server-side**. The Edge Gateway and HTML Runtime are pure transport and rendering layers — they carry no business logic. The Agent Router is the single server-side entry point that sequences sub-agent calls for every user interaction. GC payloads are fully validated and sanitized on the backend before reaching the client.

### Lifecycle

```
1.  User input → Edge Gateway (gRPC) → Agent Router
2.  Agent Router → Input Agent: normalize raw input, build AgentInput
3.  Agent Router → Component Generator Agent: call LLM + Tools → GC candidate
4.  Agent Router → Design Theme Validator Agent: validate GC candidate
5a. PASS → Agent Router emits StreamEnvelope.gc → Gateway → HTML Runtime
5b. FAIL → Agent Router adds ValidationFeedback to AgentInput → repeat from step 3
6.  HTML Runtime mounts component (mount → hydrate → active)
7.  HTML Runtime initializes required plugins
8.  Event Bridge captures user/plugin events → streams to Agent Router
9.  Agent Router processes events → repeat from step 2
10. On component disposal: HTML Runtime releases plugins and local state
```

See protocol & lifecycle details in: [GenerativeComponentProtocol.md](./docs/GenerativeComponentProtocol.md), [PluginBaseComponentArchitecture.md](./docs/PluginBaseComponentArchitecture.md), and [OrchestratorAgent.md](./docs/OrchestratorAgent.md).

## 📁 Folder Structure

```
[BACKEND SERVICE]
/app
  /gateway               # gRPC edge gateway — relay only
  /agent
    /router              # Agent Router — sequences sub-agent pipeline
    /agents
      input.agent.ts                # Input Agent: normalize user input → AgentInput
      component-generator.agent.ts  # Component Generator Agent: LLM + Tools → GC candidate
      design-validator.agent.ts     # Design Theme Validator Agent: validate GC candidate
    /pipeline
      sanitizer.ts       # HTML sanitizer — strips forbidden tags/attrs before GC delivery
      gcp-validator.ts   # GCP contract validator — enforces proto rules server-side
  /provider
    ConfigProvider.ts      # Application config: env, endpoints, feature flags
    DesignTokenProvider.ts # Design system registry: manifest, allowlist, CSS URLs
  /proto                   # Protobuf contracts

[CLIENT — render only]
/html-runtime
  |-- DomRenderer.ts     # Mount and patch GC into the DOM
  |-- EventBridge.ts     # Capture user/plugin events → stream to backend
  |-- ThemeRuntime.ts    # Toggle light/dark theme on #gc-root
  |-- types.ts           # Shared types (DesignSystemManifest, etc.)

/audio
  |-- worklet/           # AudioWorklet capture
  |-- vad/               # Voice activity detection
  |-- StreamClient.ts    # gRPC audio client

/docs
```

> **Design system**: Not part of this repository. Each consuming application builds and provides its own design system as a `DesignSystemManifest` registered with `DesignTokenProvider` at startup. See [docs/DesignTokens.md](./docs/DesignTokens.md) for the required structure, build pipeline, and token format.

## 🧩 Generative Component Protocol (GCP)

GCP defines the contract that all agent-generated UI must follow. It ensures:

- Safe HTML structure
- Deterministic interaction routing
- Token-driven styling
- Lifecycle observability
- Mobile compatibility

📄 See detailed specification: [GenerativeComponentProtocol](./docs/GenerativeComponentProtocol.md)

## 🧩 Plugin-Based Component Architecture

Some components require device or system capabilities such as **audio input, Bluetooth, NFC, or camera access**.  
These are implemented via a **plugin-based architecture**:

- Each plugin follows a standard lifecycle (mount → hydrate → active → dispose)
- Plugins are initialized only when a component requires them
- All plugin events feed through the **Event Bridge** to the agent
- Agent dynamically activates plugin-enabled components while maintaining security and modularity

📄 See detailed specification: [PluginBaseComponentArchitecture](./docs/PluginBaseComponentArchitecture.md)

## 🚀 Rendering Flow

1. Agent generates GCP-compliant HTML
2. HTML passes through **validator** and **sanitizer**
3. DOM renderer mounts validated components under the root container
4. Design tokens apply light/dark theme styling
5. Event Bridge captures all user and plugin events, streaming them via gRPC back to the agent
6. Agent updates UI or triggers plugin actions dynamically

## 📦 Manifest & Rendering Layout

- A `manifest.json` file (see `manifest.json`) provides app metadata and icons used by the renderer and host (PWA / shell). Place icon files under `/app/renderer/assets/` to match the manifest paths.
- By default each Generative Component (GC) is rendered centered in the viewport. The renderer mounts GC under a root container that enforces centering, e.g. the renderer root uses:

```css
.gc-root {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100vh; /* full viewport height */
  width: 100vw; /* full viewport width */
}
```

This ensures components are visually centered and simplifies plugin-driven overlays and input focus handling.

## 🔌 Protocols & Data Models

- **gRPC streaming** — UI patches and events
- **gRPC bidirectional stream** — audio
- **HTTP/2** — gateway edge

### Core Session & Event Schema

## 📱 Mobile & Electron Requirements

- Touch targets ≥ 44px

```
app/
  |-- renderer/         - HTML runtime host
  |-- electron/         - Electron main process
  |-- gateway/          - gRPC edge gateway
  |-- agent/            - Agent orchestration service
  |-- proto/            - Protobuf contracts
  |-- provider/     - contains accessor to data including config
    |--- ConfigProvider - pass all the dynamic / static configurations.
  |-- tokens/           - Design token source
  |-- themes/           - Compiled light/dark CSS
  |-- utilities/        - Token utility classes


  |-- sanitizer.ts      - HTML safety layer
  |-- validator.ts      - GCP validator
  |-- dom-renderer.ts   - DOM patch + mount logic
  |-- event-bridge.ts   - Unified interaction capture
  |-- theme-runtime.ts  - Runtime theme switcher

```

|-- worklet/ - AudioWorklet capture
|-- vad/ - Voice activity detection
|-- stream-client.ts - gRPC audio client

|-- GenerativeComponentProtocol.md
|-- PluginBaseComponentArchitecture.md

```
## 🧭 Roadmap

- Accessibility metadata layer
- Focus management
- Offline event queue
- Multimodal inputs
- Collaborative sessions
- Edge agent execution
```
