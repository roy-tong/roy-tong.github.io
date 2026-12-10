---
layout: post
title: "一条消息记三遍钱：拆完 110 个 AI 计费工具后，我看到的账单翻车实录"
subtitle: "账单差异很少是阴谋，多数是工程误差一层层叠出来的。"
date: 2026-12-04 10:00:00 +0800
permalink: /notes/one-message-three-charges/
content_id: five-token-accounting-bugs-110-trackers
knowledge_topic: agent-systems
lang: zh-CN
tags: [AI Agent, measurement, metering]
reading_time: 8
description: "拆完约 110 个开源 AI 计量与计费工具的解析器后，反复出现的 5 类账单翻车机制、真实 PR 修复记录，以及买方逐行复算的三条基本功。"
excerpt: "2026 年 9 月，tokendash 合并了 PR #37：一条带文本和两次工具调用的助手消息在日志里占三行，下游按行累加直接算成三倍。翻完 110 个开源计费工具后，翻车集中在这五种日志形状。"
---

2026 年 9 月 9 日，开源计费工具 `tokendash` 合并了 PR #37。

修完之后，它过去算出来的 token 账要缩水一大截：一条带文本和两次工具调用的助手消息，在日志里是三行 JSONL——同一个 `message.id`、同一份 `usage`——下游按行累加，用量加了三遍。

我们实测过这个形状：真实高估 **2× 到 5×**。你以为这个月用了 100 万 token，账单口径里是 200 万到 500 万。

这是我做 AI 账单核验以来见得最多的一种翻车。这篇把已经修好、或者已经钉在案的真实案例摆出来，数字全部带公开仓库来源和日期，你对照自己手里的账单看。

## 为什么去翻 110 个仓库

我自己在做 [Verovo](https://github.com/roy-tong/Verovo)（开源 AI 费用与交付核验引擎），起因很朴素：团队买 AI 工具的钱越花越多，账没人对得上。用量面板和发票对不上，重试和重发算不清，缓存价格各家一套口径。

2026 年 9 月 6 日到 9 日我做了一轮代码审计，翻了约 110 个计量计费相关仓库。到 9 月 19 日沉淀 65+ 条有据可查的 issue / PR；到 10 月 11 日，45+ 条被验证为真实记账 bug，23 项修复已合并或被上游接受。每一条都绑定公开证据链接和日期。

五类翻车的分布（35 个确认命中的工具）：

| 类别 | 确认工具数 | 占比 |
| --- | ---: | ---: |
| 1 · 一条助手消息 ≠ 一行账 | 10 | 29% |
| 3 · 缓存计价语义 | 9 | 26% |
| 4 · 价表漂移 | 7 | 20% |
| 2 · 重发事件重复累计 | 5 | 14% |
| 5 · resume / fork 历史丢失 | 4 | 11% |

## 1. 一条消息记三遍钱（2× 到 5× 虚高）

Claude Code 会按内容块（`thinking`、`tool_use`、`text`）各写一行 JSONL，但每一行都盖上同一个 `message.id` 和同一份完整 `usage`。下游只要按行求和，单回合直接翻三倍。

`tokendash` 的修复 PR #37 在 2026-09-09 合并。同月我还登记了两个同类：`ccem`（issue #12，用粗暴的 first-wins 去重反而漏算了流式输出尾巴）、`samewrite`（issue #1，一个公开研究项目的头条数字踩在这个坑上）。

修这类问题最容易犯的第二个错，是拍脑袋写 `first-wins`：流式返回里后续块会更新累计 `output_tokens`，留第一行反而会少计。正确做法是按 `(message.id, requestId)` 保留最终累计快照，同时不丢工具调用事件。

## 2. 缓存计价，双向翻车（-37.5% 到 +50.7%）

缓存既会把成本少报，也会多收。

Anthropic 的 `input_tokens` **不含**缓存 token，且 5 分钟缓存写是 1.25×、1 小时缓存写是 2.0×、读是 0.1×；OpenAI 则是另一套约定（`input_tokens` 含缓存）。把一家的公式直接套到另一家，就是事故现场：

- **claude-hud**：1 小时缓存写按 1.25× 计价，该项少报 37.5%（PR #758 已合并）。
- **one-api-pro**：流式路径 `+=` 累计 input，无缓存场景虚增 +50.7%，计费侧又再减一次缓存（issue #13 已关闭修复）。
- **langfuse**：OTel 的 `cache_write` 别名不在提取器的 cache-creation 清单里（issue #17117 已在 main 修复）。配套的协议层歧义也在 2026-09-14 钉住：载荷上 `input=235 + cache_read=40` 无法仅靠 payload 判断 inclusive 还是 exclusive，提取器不能硬猜。

边界里再放一个未修复的：2026-09-22，外部审计者 `damian-112` 对 AgentOps（`v0.4.21`，commit `f8e907b`）做了量化审计，四条 Anthropic 路径上缓存量在源头丢失，重缓存回合少计 98.9%，中度回合 95.1%（对应 issue #1445）。在核验口径里，源头未记录不算“差额”，只能记为“缺证”——**差异和缺证分开记，是核验的基本功**。

## 3. 重发事件与价表漂移

**重发累计**：Codex 在上下文压缩、设置变更、限流刷新后会重发总额相同的 `token_count` 事件，下游朴素累加就是双计。真实会话文件里虚增 0.5% 到 15%；`token-vision` 在一次真实 rollout 上测出 +14.97%（issue #1）；`codeburn` 在三轮 review 后合入了三层 `token_count` 去重（PR #1264）。

**价表漂移**：工具内嵌的静态价格 JSON 与官方费率差 1.2× 到 5×。连上游事实源 LiteLLM 的价表副本都漂过——Bedrock 的 Claude-3-Haiku 缓存费率是用比例反推的，而不是 Anthropic 公布的非整数值（issue #40360），连带下游多个直接抄表工具一起算错。

## 4. resume / fork 历史丢失，以及干净的对照组

`resume / fork` 历史丢失相对少见（4 个工具），代表是 `ai-usage-inspector`：实测一对真实会话，resume 覆盖了原 `session_id`，86% 的 token 直接蒸发；`swarm` 的 fork replay 则是反过来把父前缀算了两遍（PR #146 已合入）。

有一说一，翻车的是少数。多数被审计仓库是干净的——`promptfoo`、Portkey 价表、`TokenTracker` 都是 Conformance Pass。我自己也误判过一次：`pydantic-ai` issue #7975 被维护者正确关成 not-actionable，没有守卫消费者的事件发送形状是约定不是 bug。这条现在写进了我的审计规则。

目前已合入修复的仓库还包括：`candor`（PR #8）、`openlit`（PR #1543，不再把明确测得的 0 与未知混同）、`tokscale`（#1306/#1323）、`claude-usage-widget`（#1）、`token-monitor`（#627）、`openusage`（#360）、`tokenfuse`（#267）、`trulens`（PR #2766，修复混合币种聚合）。

## 5 秒自查你本机的 Claude Code 日志

不用装任何工具，直接跑一段只读 Python，看你本地有多少重复计费行：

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

如果 `Extra duplicate usage rows` 很大，本机上任何按行累加的统计工具都会把你的用量拉高。

## 结论

翻完这一轮，我只带走一个判断：**账单差异很少是阴谋，多数是工程误差一层层叠出来的。**

买方能做的只有三件事：逐行复算；把“差额”和“缺证”分开记；让结论本身可复算。我说你多记了 14.97%，你就应该能拿着同一份材料和规则，把我算的这条路再走一遍。

公开 MIT 复现夹具与离线校验入口：
- Claude 多块与 1h/5m 缓存夹具：[claude-cache-billing.jsonl](https://roy-tong.github.io/ovo/verify/fixtures/claude-cache-billing.jsonl)
- OTel 缺失与显式零夹具：[otel-usage-reconciliation.json](https://roy-tong.github.io/ovo/verify/fixtures/otel-usage-reconciliation.json)
- 浏览器零安装校验器：[OVO Lab WASM Verifier](https://roy-tong.github.io/ovo/verify/)

## 证据边界

- 所有复现均使用固定合成 fixture 对照各仓库自身解析器跑出，验证的是记账逻辑缺陷与上游修复，不等于真实企业账单追回金额；被审计项目不背书 Verovo。
- AgentOps 数字归属外部审计者（2026-09-22），未修复项按缺证而非差额处理；本机自查脚本只统计原始日志里的多块行数，不直接断言某第三方工具是否去重。
