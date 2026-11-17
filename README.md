# LLM Chess Lite

A local chess playground with an editable prompt graph and visible conversations between a human and an OpenAI model.

**Inactive hobby project.**

The default graph accepts one exact legal UCI move per request and stops on a bad reply. It never substitutes or silently repairs a move. Change the model and prompt graph in Configuration.

## Run

Requires Node.js 22.12+.

```sh
npm ci
cp .env.example .env
# Add OPENAI_API_KEY to .env; it stays on the server and is Git-ignored.
npm run dev
```

Client: http://127.0.0.1:5173 · API: http://127.0.0.1:8787

```sh
npm test
npm run build
npm audit
```

API use costs money. Automatic SDK retries are disabled, but an uncertain request may still be billed. This playground has no dollar budget ledger.

[Prompt-graph notes](docs/prompt-graph.md) cover configuration, saved graphs, and fallback nodes. For budgeted experiments, PGN export, and saved results, see [LLM Chess](https://github.com/mortal414/llmchess).
