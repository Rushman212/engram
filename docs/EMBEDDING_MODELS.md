# Which embedding model should I use?

Engram's `retain()`/`recall()` pipeline embeds every fact and every query, so the
embedding model you pick drives three things directly: **recall quality** (does
`recall()` actually surface the right facts), **cost** (you pay per token embedded,
on every `retain` call, forever), and **latency** (embedding happens synchronously
in the retain/recall path).

This compares the models most relevant to Engram: the two natively supported via
`ENGRAM_PROVIDER=openai`, the local option via `ENGRAM_PROVIDER=ollama`, and one
popular option you'd wire up via the [custom provider interface](../README.md#custom-providers).

## The models

| Model | Provider | Dimensions | Engram config | Runs where |
|---|---|---|---|---|
| `text-embedding-3-small` | OpenAI | 1536 | Default — no config needed | OpenAI API |
| `text-embedding-3-large` | OpenAI | 3072 | `ENGRAM_EMBEDDING_MODEL=text-embedding-3-large` | OpenAI API |
| `nomic-embed-text` | Ollama | 768 | `ENGRAM_PROVIDER=ollama` (default model) | Fully local |
| `embed-english-v3.0` | Cohere | 1024 | Requires a [custom `EmbeddingProvider`](../README.md#custom-providers) — not built in | Cohere API |

## Quality vs. cost vs. speed

| Model | Quality (MTEB retrieval) | Cost | Latency | Notes |
|---|---|---|---|---|
| `text-embedding-3-small` | Good — strong default, this is what Engram ships with | Cheapest OpenAI option (~$0.02 / 1M tokens at time of writing) | Low — small vectors, fast API round-trip | Right call for most Engram installs: cheap enough that `retain()` cost is a non-issue even at high fact volume |
| `text-embedding-3-large` | Better — meaningfully higher retrieval accuracy on MTEB, most noticeable once a bank has thousands of facts and `recall()` has to discriminate between many near-duplicates | ~6-7x `small` (~$0.13 / 1M tokens) | Slightly higher — bigger vectors, marginally slower to embed and to search | Worth it once bad `recall()` results (irrelevant facts surfacing) become the actual bottleneck, not before |
| `nomic-embed-text` | Solid for a local model — trails the OpenAI models on MTEB but closes most of the gap for short, fact-shaped text like Engram's atomic facts | Free — only the cost of running Ollama on your own hardware | Depends entirely on local hardware; no network round-trip, but CPU-only inference is slower than either OpenAI call | The only option with zero per-token cost and zero data leaving your machine — the right default if `retain()` volume is high or the memory content is sensitive |
| `embed-english-v3.0` | Comparable to `text-embedding-3-large` on retrieval benchmarks, tuned specifically for search/retrieval (Cohere's v3 line splits `search_document` vs `search_query` embedding types) | Comparable to `text-embedding-3-small`-ish territory (~$0.10 / 1M tokens at time of writing) | Similar to the OpenAI models — API round-trip, 1024-dim vectors | Only relevant if you're already implementing a custom `EmbeddingProvider` and want an alternative to OpenAI; the asymmetric query/document embedding is a genuine advantage for `recall()`-heavy workloads |

**Pricing changes.** These are approximate, current as of when this doc was written — check [OpenAI's pricing page](https://openai.com/api/pricing/) and [Cohere's pricing page](https://cohere.com/pricing) before making a cost-sensitive decision.

## Recommendation matrix

| Your situation | Use |
|---|---|
| Just getting started, default `npx engram-init` setup | `text-embedding-3-small` — it's the default for a reason, don't overthink this |
| `recall()` is returning noticeably irrelevant facts and the bank has grown large | `text-embedding-3-large` — the quality jump matters most exactly when there's more to discriminate between |
| No OpenAI/Anthropic key, or memory content shouldn't leave your machine | `nomic-embed-text` via `ENGRAM_PROVIDER=ollama` — the only fully local, zero-cost option |
| High-volume `retain()` (thousands of facts/day) and cost matters more than the last few points of recall accuracy | `text-embedding-3-small` or `nomic-embed-text` — avoid `large`/Cohere until you've confirmed cost is actually the constraint, not quality |
| Already building a custom provider and retrieval quality is the top priority | `embed-english-v3.0` — the query/document asymmetric embeddings are purpose-built for this |

## Trade-off in one sentence

Accuracy costs money and (for local models) hardware; the honest default is
`text-embedding-3-small` until `recall()` quality is a measured problem, at which
point `text-embedding-3-large` is the highest-leverage upgrade — switching models
later just means re-embedding existing facts, so there's no lock-in cost to
starting cheap.
