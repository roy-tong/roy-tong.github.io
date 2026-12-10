---
layout: post
title: "Five Token-Accounting Bugs Across 110 Open-Source AI Cost Trackers"
subtitle: "Most billing discrepancies aren't malice — they are five runtime log shapes unit tests rarely mock."
date: 2026-12-04 10:00:00 +0800
permalink: /en/notes/five-token-accounting-bugs-110-trackers/
content_id: five-token-accounting-bugs-110-trackers
knowledge_topic: agent-systems
lang: en
tags: [AI Agent, measurement, metering]
reading_time: 8
description: "An audit of ~110 open-source AI cost trackers across Claude Code, Codex, LLM gateways, and OpenTelemetry: 5 accounting failure modes, merged upstream PRs, MIT fixtures, and a 5-second local self-check."
excerpt: "We read the accounting parsers of ~110 open-source AI cost trackers and tested them against minimal synthetic runtime fixtures. Most passed clean; the failures clustered into five specific log shapes that skew totals by 2x to 5x."
---

You open an AI cost dashboard to check what your coding agent spent this month. It prints a neat table down to the fourth decimal place: `$42.1834`.

Then you open the raw JSONL log behind it and realize one assistant turn was billed three times.

Over a code-audit sprint, I read the accounting parsers of **~110 open-source repositories** across the Claude Code, Codex, LLM gateway, and OpenTelemetry ecosystems. Rather than guessing from UI screenshots, I built minimal synthetic fixtures matching real runtime logs and ran each repository's own parser against them.

That produced **65+ reproducible issues and PRs**, with **14+ upstream fixes merged** across projects including **Langfuse**, **claude-hud**, **OpenLIT**, **Codeburn**, **tokendash**, **tokenscope**, **tokscale**, **candor**, and **swarm**.

One fair note upfront: **most audited repositories passed clean**, including `promptfoo`, Portkey's pricing data, and TokenTracker. I also filed one false positive (`pydantic-ai#7975`), which the maintainer rightly closed as not-actionable — an unguarded consumer's expectation is not an upstream bug. The real failures were not random sloppiness. They clustered into **five specific runtime log shapes** that unit tests almost never mock.

## Summary: The 5 Failure Modes

| # | Bug class | Observed error | Tools hit | Merged / confirmed examples |
| --- | --- | --- | --- | --- |
| 1 | Multi-block JSONL rows summed per line | **2x to 5x overcount** | 10 | `tokendash#37` (merged), `ccem#12`, `samewrite#1` |
| 2 | Re-emitted `token_count` events on compaction | **+0.5% to +15%** | 5 | `codeburn#1264` (merged), `tokenscope#6` (merged), `token-vision#1` |
| 3 | Anthropic vs. OpenAI cache & OTel semantics | **-37.5% to +50.7%** | 9 | `langfuse#17117` (fixed), `claude-hud#758` (merged), `openlit#1543` (merged), `tokenfuse#267` |
| 4 | Stale vendored price tables (upstream & forks) | **1.2x to 5x** | 7 | `litellm#40360`, `candor#8` (merged), `llmcost#25` |
| 5 | Session resume/fork overwriting or replaying history | **Up to 86% lost** | 4 | `swarm#146` (merged), `tokscale#1323` (merged), `ai-usage-inspector#1` |

---

## 1. One assistant turn is not one JSONL line (2x to 5x overcount)

Claude Code writes **one JSONL row per content block** (thinking, text, tool call) and stamps the same `message.id` and `message.usage` on every sibling row:

```json
{"message":{"id":"msg_01ABC","usage":{"input_tokens":1000,"output_tokens":400,"cache_creation_input_tokens":2000}},"content":[{"type":"thinking"}]}
{"message":{"id":"msg_01ABC","usage":{"input_tokens":1000,"output_tokens":400,"cache_creation_input_tokens":2000}},"content":[{"type":"tool_use"}]}
{"message":{"id":"msg_01ABC","usage":{"input_tokens":1000,"output_tokens":400,"cache_creation_input_tokens":2000}},"content":[{"type":"text"}]}
```

Sum every line naively and that single turn bills **3x**. Across real multi-tool sessions we measured **2x to 5x inflation** (`tokendash#37`, merged; `samewrite#1`).

The subtle trap is a careless fix: naive `first-wins` deduplication flips the bug into an undercount (`ccem#12`) because streaming turns update cumulative output tokens on later rows. A correct parser keeps the **final cumulative snapshot per `(message.id, requestId)`** without dropping tool-use events.

### Check your own Claude Code logs in 5 seconds (no install)

```bash
python3 -c '
import glob, json, os
from collections import Counter
c = Counter()
for p in glob.glob(os.path.expanduser("~/.claude/projects/**/*.jsonl"), recursive=True):
    for line in open(p, errors="ignore"):
        try: m = json.loads(line).get("message", {})
        except Exception: continue
        if m.get("id") and m.get("usage"): c[m["id"]] += 1
multi = sum(1 for v in c.values() if v > 1)
extra = sum(v - 1 for v in c.values() if v > 1)
print(f"Unique turns: {len(c)} | Multi-block turns: {multi} | Extra duplicate usage rows: {extra}")
'
```

If `Extra duplicate usage rows` is large, any line-summing tracker on your machine is overstating your bill.

---

## 2. Re-emitted counter events (+0.5% to +15% per session)

Codex re-emits `token_count` events carrying identical cumulative totals after context compaction, settings changes, and rate-limit refreshes. Accumulate every event blindly and you charge for the same work twice.

- [`token-vision#1`](https://github.com/extrei/token-vision/issues/1): **+14.97%** inflation on a single real rollout.
- [`codeburn#1264`](https://github.com/getagentseal/codeburn/pull/1264) (merged after three review rounds): landed a three-layer `token_count` dedup guard verified against a 136k-event corpus.
- [`tokenscope#6`](https://github.com/stealthsrc/tokenscope/pull/6) and [`coding-agent-usage-tracker#1`](https://github.com/avihut/coding-agent-usage-tracker/pull/1) (both merged).

---

## 3. Cache-pricing semantics and OTel aliases (-37.5% to +50.7%)

Anthropic and OpenAI disagree on what `input_tokens` means:
- Anthropic's `input_tokens` **excludes** cached tokens; OpenAI's **includes** them.
- Anthropic prices **5-minute cache writes at 1.25x**, **1-hour cache writes at 2.0x**, and **cache reads at 0.1x**.

On 5M tokens of 1-hour cache writes (Sonnet base `$3/1M`), pricing at the 5-minute multiplier reports **`$18.75` instead of `$30.00`** (`-37.5%`). Mix OpenAI and Anthropic subtraction rules and you either clamp regular input to `$0` or bill cached tokens twice:

- [`langfuse#17117`](https://github.com/langfuse/langfuse/issues/17117) (fixed on `main`): OTel `cache_write` alias was missing from the extractor's cache-creation list.
- [`claude-hud#758`](https://github.com/jarrodwatts/claude-hud/pull/758) (merged): 1-hour cache writes priced at 1.25x instead of 2.0x.
- [`tokenfuse#267`](https://github.com/TAIPANBOX/tokenfuse/issues/267) (fixed): OpenAI cached tokens priced on both sides of input.
- [`openlit#1543`](https://github.com/openlit/openlit/pull/1543) (merged): explicit zero reasoning tokens conflated with missing/unknown provider usage.
- [`one-api-pro#13`](https://github.com/modelbus/one-api-pro/issues/13): streaming `+=` double-counted input (+50.7% with zero cache) while the formula subtracted cache again.

---

## 4. Vendored price tables drift, including upstream sources (1.2x to 5x)

Static pricing JSON files go stale the week a provider adds a cache tier or regional rate. Downstream tools copy upstream tables verbatim and inherit every mistake:

- [`BerriAI/litellm#40360`](https://github.com/BerriAI/litellm/issues/40360): Bedrock CRIS Claude-3-Haiku cache rates were ratio-generated instead of using published rates, propagating into downstream repos such as [`llmcost#25`](https://github.com/prassoai/llmcost/issues/25).
- [`candor#8`](https://github.com/auswm85/candor/pull/8) (merged): restored OpenAI `gpt-4o` cached input from `0.3125` to `1.25` per 1M with a pinned regression guard.

---

## 5. Resume and fork wipe session history (up to 86% vanished)

When Codex resumes a session, it writes a new rollout file that reuses the original `session_meta.id`. Any database that upserts by `session_id` quietly overwrites every token recorded before the resume; forks replay the parent prefix and double-count it.

- [`ai-usage-inspector#1`](https://github.com/Kud0o/ai-usage-inspector/issues/1): **86% of a real session's tokens disappeared** on resume.
- [`swarm#145`](https://github.com/ra3orblade/swarm/issues/145) fixed in [`#146`](https://github.com/ra3orblade/swarm/pull/146); [`tokscale#1306`](https://github.com/junhoyeo/tokscale/issues/1306) fixed in `#1323`.

---

## Why unit tests miss all five

Unit tests model a tidy world: one message per line, strictly increasing counters, usage always present, static pricing, no resumed sessions. Coding agents break all five on day one.

Any real accounting regression test needs to assert **both** sides: duplicates are not double-counted, and legitimate streaming updates plus tool events still survive.

## Open fixtures and zero-install verifier

All five bug classes are available as plain MIT JSON/JSONL fixtures (zero signup, zero upload):

- Claude multi-block & 1h/5m cache JSONL: [claude-cache-billing.jsonl](https://roy-tong.github.io/ovo/verify/fixtures/claude-cache-billing.jsonl)
- OTel missing-vs-zero & modality subset JSON: [otel-usage-reconciliation.json](https://roy-tong.github.io/ovo/verify/fixtures/otel-usage-reconciliation.json)
- Zero-install browser verifier (WASM): [OVO Lab Verify](https://roy-tong.github.io/ovo/verify/en.html)
- Full 110+ repo casebook and public filings: [Token-Accounting Bug Report](https://github.com/roy-tong/Verovo/blob/main/campaigns/audit-report-2026-09.md)

## Evidence Boundary

- Findings come from source-code inspection and pinned synthetic fixtures run against each repository's own parser; they verify accounting defects and merged upstream fixes, not realized enterprise bill recoveries.
- Local one-liner counts measure duplicate block rows in your JSONL files and do not prove whether a specific third-party tracker deduplicates them until that parser is tested.
