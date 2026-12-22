# LLMSerde

LLMSerde parses untrusted LLM output into typed objects with an audit report.

[Try a reply in your browser](https://llmserde.org/#try) · [Install](https://llmserde.org/install.html) · [Read the contract](https://llmserde.org/contract.html)

Give the parser the original text from your SDK. It returns a value or a
rejection and a record of what changed. In the demo, remove the trailing
comma. The tags stay the same, but the syntax check changes. Then try
**Duplicate key** to see a reply rejected before your application decoder runs.

## Start with your application

| I want to… | Start here |
| --- | --- |
| Deserialize into a Rust struct | [Typed API](https://github.com/llmserde/llmserde-typed) or the [core parser](https://github.com/llmserde/llmserde) for lower-level control |
| Check a reply in Python or Node.js | [Bindings](https://github.com/llmserde/llmserde-bindings) and [Pydantic and Zod examples](https://github.com/llmserde/llmserde-bindings/tree/main/recipes) |
| Inspect a reply or process a JSONL file | [Command-line tools](https://github.com/llmserde/llmserde-cli) and [Debian or Ubuntu (amd64)](https://llmserde.org/apt/) |
| Switch providers in a Rust app | [Schema tools](https://github.com/llmserde/llmserde-jsonschema), [provider codecs](https://github.com/llmserde/llmserde-providers) and [HTTP client](https://github.com/llmserde/llmserde-client) |

## Found a surprising result?

Start with a small synthetic reply. Include the version and options, the
decision you expected and the result you got. Keep prompts, credentials and
saved test files with private data out of public issues.

[Report a parser discrepancy](https://github.com/llmserde/llmserde/issues/new/choose) · [Compare your implementation](https://llmserde.org/implement.html) · [Provider fixtures](https://github.com/llmserde/llmserde-conformance) · [Website](https://github.com/llmserde/llmserde.github.io) · [Contact and security](https://llmserde.org/contact.html)
