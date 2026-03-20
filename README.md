<div align="center">

# Tano

### Build cross-platform mobile apps with web technologies

**Tano** is like [Tauri](https://tauri.app/) — but for **mobile**. Build native iOS and Android apps using HTML, CSS, and JavaScript, powered by a real Node.js runtime (via EdgeJS) and native system APIs.

[![iOS](https://img.shields.io/badge/iOS-15%2B-blue?logo=apple)](/)
[![Android](https://img.shields.io/badge/Android-API%2024%2B-green?logo=android)](/)
[![Node.js](https://img.shields.io/badge/Node.js-v24-339933?logo=nodedotjs)](/)
[![License](https://img.shields.io/badge/license-MIT-blue)](/LICENSE)

</div>

---

## Why Tano?

| | **Tauri** | **Tano** | React Native | Flutter |
|---|----------|----------|-------------|---------|
| **Platform** | Desktop | **Mobile (iOS/Android)** | Mobile | Mobile |
| **UI** | WebView | **WebView** | Native views | Custom renderer |
| **Backend** | Rust | **Node.js (EdgeJS)** | JavaScript | Dart |
| **Native APIs** | Rust FFI | **Swift/Kotlin bridge** | Bridge modules | Platform channels |
| **App size** | ~3MB | **~30MB** | ~30MB | ~15MB |
| **Web skills** | Yes | **Yes** | Partial | No |

**Tano** follows the same philosophy as Tauri:
- **WebView for UI** — use any web framework (React, Vue, Svelte, vanilla)
- **Native backend** — full system access through a bridge, not a sandbox
- **Small footprint** — no bundled browser engine (uses system WebView)
- **Secure by default** — explicit permissions for native APIs

The difference: Tano targets **mobile platforms** and uses **Node.js** (via [EdgeJS](https://github.com/aspect-build/aspect-edgejs)) instead of Rust, giving you the entire npm ecosystem on iOS and Android.

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    iOS / Android App                     │
│                                                         │
│  ┌─────────────┐     UDS / IPC      ┌────────────────┐ │
│  │ Swift/Kotlin │ ◄── JSON-RPC ───► │ EdgeJS (Node.js)│ │
│  │ Native Shell │     (JobTalk)      │ v24 on JSC/V8  │ │
│  │              │                    │                │ │
│  │ • WKWebView  │                    │ • HTTP Server  │ │
│  │ • Native APIs│                    │ • Extensions   │ │
│  │ • SQLite     │                    │ • npm packages │ │
│  │ • Camera     │                    │ • LLM / AI     │ │
│  └──────┬───────┘                    └───────┬────────┘ │
│         │ WKScriptMessageHandler      HTTP localhost    │
│         ▼                                    ▼          │
│  ┌──────────────────────────────────────────────────┐   │
│  │              WKWebView (Your Web App)             │   │
│  │   React / Vue / Svelte / HTML+CSS+JS              │   │
│  └──────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

## Features

- **Full Node.js runtime** on mobile — fs, path, crypto, http, events, streams
- **npm packages** — use any npm package that doesn't require native compilation
- **Native API bridge** — clipboard, haptics, biometrics, notifications, camera, SQLite
- **LLM integration** — built-in AI providers (OpenAI, Groq, Anthropic) with SSE streaming
- **Extension system** — modular plugin architecture with hot-reload
- **Settings UI** — auto-generated settings pages from extension preferences
- **Terminal** — built-in shell with ls, cd, cat, grep, curl, node, python
- **SQLite** — native SQLite via Swift/Kotlin bridge (no native addon needed)
- **Preferences** — persistent key-value storage with multi-backend support

## Quick Start

### iOS

```bash
# Clone
git clone https://github.com/Enconvo/tano.git
cd tano

# Build for iOS Simulator
cd examples/ios-demo
xcodebuild build -target EdgeJSDemo -sdk iphonesimulator \
  CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO ARCHS=arm64

# Install on simulator
xcrun simctl install booted build/Debug-iphonesimulator/EdgeJSDemo.app
xcrun simctl launch booted com.edgejs.demo

# Test
curl http://127.0.0.1:18899/api/info
```

### Android

```bash
cd examples/android-demo
./gradlew installDebug
```

## Project Structure

```
tano/
├── src/                    # EdgeJS C embedding API
│   ├── edge_embed.h        # Public C API
│   └── edge_embed.cc       # Implementation
├── node/                   # Node.js fork (v24.13.2)
├── napi/                   # N-API implementations
│   ├── jsc/                # JavaScriptCore (iOS)
│   └── v8/                 # V8 (Android)
├── examples/
│   ├── ios-demo/           # iOS demo app
│   │   ├── EdgeJSDemo/     # Swift source
│   │   │   ├── Socket/     # UDS + JobTalk protocol
│   │   │   └── *.swift     # App views + bridge
│   │   ├── js/             # JavaScript source
│   │   │   ├── server/     # HTTP + UDS server
│   │   │   ├── lib/        # Core libraries
│   │   │   └── extensions/ # Extension plugins
│   │   └── web/            # WebView HTML/CSS/JS
│   └── android-demo/       # Android demo app
├── scripts/
│   └── build-ios.sh        # iOS build script
└── cmake/
    └── ios-toolchain.cmake # iOS CMake toolchain
```

## Native API Bridge

Your web app can call native APIs through the bridge:

```javascript
// From WebView JavaScript
window.EnconvoBridge.callNative('copy', { text: 'Hello!' });
window.EnconvoBridge.callNative('hapticFeedback', { style: 'medium' });
window.EnconvoBridge.callNative('showToast', { title: 'Done', message: '...' });
window.EnconvoBridge.callNative('biometricAuth', { reason: 'Authenticate' });
```

Available native APIs:
| API | iOS | Android |
|-----|-----|---------|
| Clipboard (copy/paste) | ✅ | 🔜 |
| Haptic feedback | ✅ | 🔜 |
| Biometric auth (Face ID / fingerprint) | ✅ | 🔜 |
| Push notifications | ✅ | 🔜 |
| Share sheet | ✅ | 🔜 |
| SQLite database | ✅ | 🔜 |
| Key-value storage | ✅ | 🔜 |
| File system | ✅ | 🔜 |
| Audio playback | ✅ | 🔜 |
| Open URL | ✅ | 🔜 |
| Toast / HUD | ✅ | 🔜 |

## Extension System

Build modular plugins with the Tano extension API:

```javascript
// extensions/my-extension/greet.js
module.exports = async function main(req) {
    return {
        content: `Hello, ${req.options.name || 'World'}!`,
        type: 'text',
    };
};
```

```json
// extensions/my-extension/package.json
{
    "name": "my-extension",
    "version": "1.0.0",
    "commands": [
        { "name": "greet", "title": "Greet" }
    ]
}
```

## Built-in Terminal

Tano includes a terminal with shell commands implemented in pure JavaScript:

```
~ $ ls -la /tmp
~ $ cat package.json
~ $ curl https://api.github.com/zen
~ $ node -e "console.log(process.version)"
~ $ python -c "print(2+2)"        # via Pyodide (WASM)
~ $ sqlite /tmp/test.db "SELECT 1" # via native bridge
```

## Comparison with Tauri

| Feature | Tauri (Desktop) | Tano (Mobile) |
|---------|----------------|---------------|
| UI rendering | System WebView | WKWebView / Android WebView |
| Backend runtime | Rust | Node.js (EdgeJS on JSC/V8) |
| IPC protocol | JSON-RPC over IPC | JSON-RPC over UDS (JobTalk) |
| Plugin system | Tauri plugins | Extensions (npm-compatible) |
| Build tool | Cargo + Vite | Xcode / Gradle + npm |
| Permissions | tauri.conf.json | Info.plist / AndroidManifest |

## License

MIT

## Credits

- [EdgeJS](https://github.com/aspect-build/aspect-edgejs) — Node.js runtime for mobile
- [Tauri](https://tauri.app/) — inspiration for the WebView + native backend architecture
- [Enconvo](https://enconvo.com/) — AI productivity platform
