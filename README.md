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

## Architecture

The server plugin discovers models for configured OpenAI-compatible providers and registers their reported capabilities with OpenCode. Missing metadata uses conservative placeholders.

## Development

Install Bun and just, then run `just check` to test discovery with mocked providers.

## Deployment

Configure the GitHub package as shown in Quick Start. Discovery uses OpenCode's configured providers and credentials.

## License

[MIT](LICENSE-MIT)
