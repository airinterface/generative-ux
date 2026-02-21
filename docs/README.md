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
