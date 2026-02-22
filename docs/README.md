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
HTML Runtime (Browser/Electron WebView)
↓ gRPC streams
Edge Gateway
↓
Agent Orchestrator
↓
LLM + Tools

```

**Note:** The Agent Orchestrator is responsible for converting LLM + Tools results into GCP-compliant Generative Components (GC). The renderer only receives validated, orchestrated GC payloads — not raw LLM output — to ensure safety, determinism, and observability.

## 🗺️ Intent → UI Generation Flow

The diagram below shows the end-to-end path from a user's intent (voice, text, or touch) all the way to a rendered, interactive UI component — and the feedback loop back to the agent.

```mermaid
flowchart TD
    A["👤 User Intent\n(voice / text / touch / gesture)"]
    B["🌐 HTML Runtime\n(Browser / Electron WebView)"]
    C["🔀 Edge Gateway\n(HTTP/2 · gRPC)"]
    D["🧠 Agent Orchestrator"]
    E["🤖 LLM + Tools\n(intent parsing · data fetching)"]
    F["📦 Generative Component spec\n(GCP-compliant HTML + metadata)"]
    G["🔒 GCP Validator & Sanitizer\n(allowed tags · no inline JS · token classes)"]
    H["🖥️ DOM Renderer\n(DomRenderer · ThemeRuntime)"]
    I["🎨 Design Token Theming\n(light / dark CSS)"]
    J["✅ Mounted UI Component\n(mount → hydrate → interactive)"]
    K["📡 Event Bridge\n(unified interaction capture)"]

    A -->|"AgentInput\n(session · intent · state)"| B
    B -->|"gRPC stream"| C
    C --> D
    D -->|"query"| E
    E -->|"intent · data · actions"| D
    D -->|"synthesise GC spec"| F
    F --> G
    G -->|"StreamEnvelope.gc\n(validated payload)"| H
    H --> I
    I --> J
    J -->|"user / plugin events\n(StreamEnvelope.event)"| K
    K -->|"gRPC stream"| D

    style A fill:#4A90D9,color:#fff
    style J fill:#27AE60,color:#fff
    style G fill:#E67E22,color:#fff
    style D fill:#8E44AD,color:#fff
```

### Key steps

| # | Step | Description |
|---|------|-------------|
| 1 | **User Intent** | Voice, text, touch, or gesture triggers an `AgentInput` message |
| 2 | **Edge Gateway** | Routes the gRPC stream from the HTML runtime to the Agent Orchestrator |
| 3 | **Agent Orchestrator** | Queries the LLM and tool providers to understand intent and fetch data |
| 4 | **GC Synthesis** | Orchestrator builds a `GenerativeComponent` (GCP-compliant HTML + plugins) |
| 5 | **Validate & Sanitize** | Server-side or runtime validator enforces allowed tags, no inline JS, token-only styles |
| 6 | **DOM Renderer** | Mounts the validated HTML, applies design tokens, and activates required plugins |
| 7 | **Interactive UI** | Component reaches the `mount → hydrate → interactive` lifecycle state |
| 8 | **Event Bridge** | Captures all user/plugin events and streams them back to the Orchestrator |
| 9 | **Feedback loop** | Orchestrator processes events and may emit `ComponentPatch` updates (repeat from step 4) |

### Lifecycle (Orchestration & Component)

```
1. User input → Edge Gateway (gRPC stream) → Agent Orchestrator
2. Orchestrator queries LLM + Tools for intent, data, and actions
3. Orchestrator synthesizes a Generative Component (GC) specification
4. GC spec → GCP validator & sanitizer (server or runtime)
5. Validated GC → HTML Runtime (renderer) via secure stream
6. Renderer mounts components (component lifecycle: mount → hydrate → active)
7. Renderer initializes required plugins when components activate
8. Event Bridge captures user/plugin events and streams them to the Orchestrator
9. Orchestrator processes events, may produce GC updates → repeat from step 3
10. When components are removed, renderer triggers dispose → plugin cleanup
```

See protocol & lifecycle details in: [GenerativeComponentProtocol.md](./docs/GenerativeComponentProtocol.md) and [PluginBaseComponentArchitecture.md](./docs/PluginBaseComponentArchitecture.md).

## 📁 Folder Structure

```

/app
/renderer              # HTML runtime host
/electron              # Electron main process
/gateway               # gRPC edge gateway
/agent                 # Agent orchestration service
/proto                 # Protobuf contracts

/design-system
/tokens                # Design token source
/themes                # Compiled light/dark CSS
/utilities             # Token utility classes

/html-runtime
  |-- sanitizer.ts          # HTML safety layer
  |-- validator.ts          # GCP validator
  |-- DomRenderer.ts        # DOM patch + mount logic
  |-- EventBridge.ts        # Unified interaction capture
  |-- ThemeRuntime.ts       # Runtime theme switcher

/audio
  |-- worklet/               # AudioWorklet capture
  |-- vad/                   # Voice activity detection
  |-- StreamClient.ts       # gRPC audio client

/docs
  |-- GenerativeComponentProtocol.md
  |-- PluginBaseComponentArchitecture.md

```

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
