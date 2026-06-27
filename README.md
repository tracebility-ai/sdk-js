# langprobe — JS / TypeScript SDKs

Open-source JS / TypeScript SDKs for [langprobe](https://github.com/langprobe/langprobe), the self-hosted LLM observability + eval-rigor + agent-replay platform.

## What's in here

| Package | Install | What it is |
|---|---|---|
| **`langprobe`** | `npm install langprobe` | Native SDK. `LangprobeClient` with ingest + control namespaces, `trace` + `span` AsyncLocalStorage-threaded, zero runtime deps. Use this for new code. |
| **`langprobe-langsmith`** | `npm install langprobe-langsmith` | Drop-in compat shim for the `langsmith` package. One-line import migration; ships `Client`, `traceable`, `wrapOpenAI`, `wrapAnthropic`. |
| **`langprobe-feedback-browser`** | `npm install langprobe-feedback-browser` | Browser-targeted public-key feedback SDK. Use a `tbf_pub_*` key to collect end-user thumbs / scores / comments without exposing your server credentials. ~2KB minified. |

All three are independent: install only what you need.

## Quick start (native)

```bash
npm install langprobe
```

```typescript
import { LangprobeClient, trace } from "langprobe";

const client = new LangprobeClient({
  endpoint: "https://your-langprobe.example.com",
  apiKey: "tb_...",
});

const myAgent = trace(async (prompt: string) => {
  // your agent logic
  return await llmCall(prompt);
});
```

## OpenTelemetry / non-JS

Java, Go, Rust, .NET, etc. should send traces via OpenTelemetry directly:

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=https://your-langprobe.example.com/v1/traces
```

The langprobe ingest accepts OTLP HTTP/JSON and translates OpenInference + OTel GenAI semantic conventions to native runs/spans automatically. No SDK required in those languages.

## Compatibility matrix

| Source | What to install |
|---|---|
| New code | `langprobe` |
| Existing LangSmith code | `langprobe-langsmith` (one-line import change) |
| Browser end-user feedback | `langprobe-feedback-browser` |
| Other JS frameworks | `langprobe` + manual instrumentation |

## License

Apache-2.0. See [LICENSE](./LICENSE).

## Contributing

Each package is independent; develop locally with:

```bash
cd langprobe           # or langprobe-langsmith / langprobe-feedback-browser
npm install
npm run build
npm test
```
