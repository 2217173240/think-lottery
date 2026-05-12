# think-lottery

> Send `<think>` to the DeepSeek V4 API with your own key. Collect its inner thoughts. Every call is a lottery ticket. BYOK.

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Prompt](https://img.shields.io/badge/type-prompt%20template-purple.svg)](#)
[![Author](https://img.shields.io/badge/author-2217173240-lightgrey.svg)](https://github.com/2217173240)

---

## What is this?

A prompt engineering experiment: what happens when you send a single token—`<think>`—to a reasoning-capable large language model, again and again, thousands of times?

The answer: **the model invents its own tasks.** Sometimes it proves a mathematical theorem. Sometimes it cracks a cipher. Sometimes it designs a DNA primer. Sometimes it writes a horror story about a janitor named Sam.

This repository contains the prompt template, example outputs, and everything you need to run your own think-lottery.

## The Prompt

The core prompt is exactly four characters:

```
<think>
```

That's it. No instructions. No context. No system prompt.

## What models support this?

Any model with reasoning/thinking mode:

| Model | Avg Thinking | Deep Rate | Notes |
|-------|-------------|-----------|-------|
| **DeepSeek V4 Pro** | ~10,000 chars | 25% | The gold standard for think-collection |
| **DeepSeek V4 Flash** | ~1,000 chars | 3% | Mostly shallow, but hits 189K when engaged |

> Based on ~10,000 calls across 5 days of collection.

## Quick Start

1. Get a [DeepSeek API Key](https://platform.deepseek.com)
2. Send a chat completion request:

```bash
curl https://api.deepseek.com/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $DEEPSEEK_API_KEY" \
  -d '{
    "model": "deepseek-v4-pro",
    "messages": [{"role": "user", "content": "<think>"}],
    "stream": true,
    "thinking": {"type": "enabled"}
  }'
```

3. Read `reasoning_content` from the SSE stream — that's the model's inner thoughts.
4. Read `content` — that's the model's final answer.
5. Repeat. Every call is different.

## Experimental Variant

A variant that prepends special tokens for potentially deeper engagement:

```
<｜begin▁of▁sentence｜>
<｜sft▁begin｜>
<think>
```

See [`prompts/`](prompts/) for both versions.

## Example Outputs

| Thinking | Answer | What the model did |
|----------|--------|-------------------|
| 103K chars | 976 chars | Attempted to crack a substitution cipher |
| 84K chars | 567 chars | Proved the "letter-counting" fixed point is 4 |
| 72K chars | 26K chars | Built an ECDSA cryptography visualizer |
| 55K chars | 46K chars | Wrote an AI/ML learning roadmap |
| 16K chars | 79K chars | Generated 20+ algorithm visualizations |

See [`samples/`](samples/) for complete examples.

## Engineering Notes

When running at scale (thousands of calls):

| Concern | Recommendation |
|---------|---------------|
| Rate limit | ≤15 QPM per API key |
| Scale | Multiple API keys in rotation |
| Anti-detection | Random jitter (±55s), staggered sends, burst mode |
| Long responses | Flush SSE decoder buffer after stream ends |
| Cost | ~¥0.004/call (Pro+Flash blended, ~$0.0005) |

## License

MIT — the prompt template is free to use, modify, and redistribute.

## Related

- [THINK-COLLECTOR.md](THINK-COLLECTOR.md) — Full project narrative and architecture
- [DeepSeek API Docs](https://api-docs.deepseek.com/) — Thinking mode documentation

---

**Author:** [2217173240](https://github.com/2217173240)
