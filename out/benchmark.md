# Benchmark results

25 questions · generator = MODEL_STRONG (`gpt-4o-mini`) · judge = same model, judge cost excluded

prices (USD per 1M tokens in / out, as recorded per row): strong 2 / 10 · fast 0.1 / 0.5

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 24% | 0% | 1.84 | 1.0 | 52 / 72 | 0.0008 | 0 |
| flat | 90% | 93% | 1.46 | 1.0 | 1005 / 64 | 0.0026 | 0 |
| agentic | 88% | 92% | 3.22 | 2.2 | 1817 / 106 | 0.0023 | 0 |
| wiki | 78% | 93% | 1.36 | 1.0 | 1759 / 46 | 0.0040 | 0 |
| graph | 84% | 71% | 1.62 | 1.0 | 2503 / 55 | 0.0056 | 0 |
| hybrid | 88% | 96% | 1.55 | 1.0 | 2722 / 64 | 0.0061 | 0 |

## Accuracy by question type

| type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| aggregation (n=2) | 0% | 75% | 50% | 75% | 75% | 50% |
| conflict (n=1) | 50% | 50% | 50% | 50% | 50% | 50% |
| cross_component (n=3) | 17% | 83% | 100% | 100% | 67% | 100% |
| multi_hop (n=4) | 38% | 100% | 100% | 62% | 75% | 100% |
| single_hop (n=13) | 19% | 92% | 88% | 77% | 92% | 88% |
| unanswerable (n=2) | 50% | 100% | 100% | 100% | 100% | 100% |

## One-off indexing cost

| index | LLM calls | tokens in / out | LLM time (s) | cost (USD) |
|---|---|---|---|---|
| wiki | 22 | 68680 / 24932 | 303.7 | 0.3867 |
| graph | 106 | 114057 / 57630 | 738.3 | 0.8044 |

## Per-question scores

| id | type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|---|
| q01 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q02 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 0.5 |
| q03 | single_hop | 0.0 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 |
| q04 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q05 | single_hop | 0.5 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q06 | multi_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q07 | aggregation | 0.0 | 1.0 | 1.0 | 0.5 | 0.5 | 0.5 |
| q08 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q09 | cross_component | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q10 | cross_component | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q11 | conflict | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 |
| q12 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q13 | single_hop | 0.5 | 1.0 | 0.5 | 0.5 | 1.0 | 1.0 |
| q14 | cross_component | 0.0 | 0.5 | 1.0 | 1.0 | 0.0 | 1.0 |
| q15 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q16 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q17 | multi_hop | 0.5 | 1.0 | 1.0 | 0.5 | 0.5 | 1.0 |
| q18 | multi_hop | 0.5 | 1.0 | 1.0 | 0.5 | 0.5 | 1.0 |
| q19 | single_hop | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 |
| q20 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q21 | aggregation | 0.0 | 0.5 | 0.0 | 1.0 | 1.0 | 0.5 |
| q22 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q23 | multi_hop | 0.5 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q24 | unanswerable | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q25 | unanswerable | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |

Prices come from PRICE_* in .env at run time (placeholders unless you set them); indexing cost is priced when the index is built. Latency = max(wall time, recorded LLM time): cache hits replay the original call latency.
