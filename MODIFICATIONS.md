# Modifications from Original ClaudePrism

## Custom Model Support

**Added in this version:** Support for custom model names (e.g., Qwen, Llama, etc.)

### Changes Made

| File | Description |
|------|-------------|
| `apps/desktop/src/stores/claude-chat-store.ts` | Added `customModelName` state and logic to pass custom model names to Claude CLI |
| `apps/desktop/src/components/claude-chat/chat-composer.tsx` | Added "Custom" model option in the model selector dropdown with text input |
| `apps/desktop/src-tauri/tauri.conf.json` | Updated build commands (development only) |

### How to Use

1. Select "Custom" from the model dropdown
2. Enter your model name (e.g., `qwen3.5-plus`)
3. The custom model name will be passed to Claude CLI

---

## Building from Source

### Prerequisites

- [Node.js](https://nodejs.org/) 22+
- [pnpm](https://pnpm.io/) 10+
- [Rust](https://rustup.rs/) (stable)
- Platform-specific native dependencies (for Tectonic):
  - **macOS:** `brew install icu4c harfbuzz pkg-config`
  - **Linux:** `apt install libicu-dev libgraphite2-dev libharfbuzz-dev libfreetype-dev libfontconfig-dev libwebkit2gtk-4.1-dev libappindicator3-dev`
  - **Windows:** Visual Studio Build Tools + vcpkg

### Build

```bash
# Install dependencies
pnpm install

# Run in development mode
pnpm dev:desktop

# Build for production
pnpm build:desktop
```

### Output

Build artifacts are located in:
- macOS: `apps/desktop/src-tauri/target/aarch64-apple-darwin/release/bundle/dmg/`
- Windows: `apps/desktop/src-tauri/target/x86_64-pc-windows-msvc/release/bundle/nsis/`
- Linux: `apps/desktop/src-tauri/target/x86_64-unknown-linux-gnu/release/bundle/deb/`

---

**Base project:** [ClaudePrism](https://github.com/delibae/claude-prism) by [delibae](https://github.com/delibae)