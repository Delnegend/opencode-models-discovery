# OpenCode models discovery

An OpenCode 2 plugin that discovers models from configured OpenAI-compatible providers at startup. Missing model metadata uses placeholders, not provider facts: text input and output, tools disabled, an 8,192-token context and at most 1,024 output tokens.

Add the plugin to `opencode.json`:

```json
{
  "plugins": ["github:Delnegend/opencode-models-discovery#main::path:packages/opencode-plugin"]
}
```

Run tests with `bun test packages/opencode-plugin`.

License: MIT.
