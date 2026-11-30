<div align="center">

# OpenCode models discovery

**OpenCode 2 plugin that discovers models from OpenAI-compatible providers.**

[![CI](https://badgers.space/github/checks/Delnegend/opencode-models-discovery/main?corner_radius=0&label=build)](https://github.com/Delnegend/opencode-models-discovery/actions)
[![License](https://badgers.space/badge/license/MIT/007ec6?corner_radius=0)](LICENSE-MIT)

</div>

---

## Quick Start

Add the plugin to `opencode.json`:

```json
{
  "plugins": ["github:Delnegend/opencode-models-discovery#main::path:packages/opencode-plugin"]
}
```

Run tests with `bun test packages/opencode-plugin`.

## Highlights

- Discovers configured OpenAI-compatible providers at startup.
- Missing metadata uses placeholders, not provider facts: text input and output, tools disabled, an 8,192-token context and at most 1,024 output tokens.

## Documentation

- **[Architecture](docs/architecture.md)**
- **[Development](docs/development.md)**
- **[Deployment](docs/deployment.md)**

## License

[MIT](LICENSE-MIT)
