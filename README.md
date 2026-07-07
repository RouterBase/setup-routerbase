# Setup RouterBase

[RouterBase](https://routerbase.com) is an OpenAI-compatible API gateway for GPT, Claude, Gemini, and other AI models.

This GitHub Action configures RouterBase environment variables for downstream workflow steps.

## Usage

```yaml
name: RouterBase example

on:
  workflow_dispatch:

jobs:
  example:
    runs-on: ubuntu-latest
    steps:
      - uses: RouterBase/setup-routerbase@v0.1.0
        with:
          api-key: ${{ secrets.ROUTERBASE_API_KEY }}

      - name: Call RouterBase with the OpenAI-compatible API
        run: |
          curl "$OPENAI_BASE_URL/models" \
            -H "Authorization: Bearer $OPENAI_API_KEY"
```

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `api-key` | empty | RouterBase API key. Pass this from GitHub Actions secrets. |
| `base-url` | `https://routerbase.com/v1` | OpenAI-compatible RouterBase base URL. |
| `model` | `google/gemini-2.5-flash` | Default model identifier exported as `ROUTERBASE_MODEL`. |
| `export-openai-api-key` | `true` | Also export `OPENAI_API_KEY` from the RouterBase API key. |

## Exported Environment Variables

- `ROUTERBASE_BASE_URL`
- `OPENAI_BASE_URL`
- `ROUTERBASE_MODEL`
- `ROUTERBASE_API_KEY`, when `api-key` is provided
- `OPENAI_API_KEY`, when `api-key` is provided and `export-openai-api-key` is `true`

## Links

- [RouterBase](https://routerbase.com)
- [RouterBase docs](https://docs.routerbase.com/)
- [Chat completions API](https://docs.routerbase.com/api-reference/chat-completions)

## License

MIT
