<p align="center">
  <img src="./apps/desktop/src-tauri/icons/icon.png" width="120" height="120" alt="ClaudePrism" />
</p>

<h1 align="center">ClaudePrism (Fork)</h1>

<p align="center">
  A private, offline-first scientific writing workspace powered by Claude.
</p>

---

## About

This is a fork of [ClaudePrism](https://github.com/delibae/claude-prism) with additional modifications.

### Modifications in This Fork

- **Custom Model Support** — Use any LLM model (e.g., Qwen, Llama) by selecting "Custom" in the model dropdown and entering the model name

See [MODIFICATIONS.md](./MODIFICATIONS.md) for details.

---

## Installation & Build

Download pre-built releases from the [Releases](https://github.com/delibae/claude-prism/releases) page, or build from source:

```bash
# Prerequisites: Node.js 22+, pnpm 10+, Rust (stable)
# Platform-specific native dependencies required (see CONTRIBUTING.md)

pnpm install
pnpm dev:desktop    # Run in development
pnpm build:desktop # Build for production
```

See [CONTRIBUTING.md](./CONTRIBUTING.md) for full build instructions.

---

## Credits

Based on [ClaudePrism](https://github.com/delibae/claude-prism) by [delibae](https://github.com/delibae).

## License

[MIT](./LICENSE)