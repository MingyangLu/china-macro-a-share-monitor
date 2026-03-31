---
name: china-macro-a-share-monitor
description: Use this skill when the user wants current, web-verified macro news that could materially affect the Chinese stock market, including A-shares, Hong Kong stocks with China exposure, and major China-sensitive sectors. Use it for requests about 宏观消息、A股晨报、影响中国股市的政策与外部冲击、利多利空汇总、盘前要闻、情绪评分、风险偏好判断, and fixed-format market reports with quantified bullish / bearish / neutral scoring.
---

# China Macro A-Share Monitor

## Overview

Use this skill to turn fast-moving macro news into a fixed-format China equity impact report. The skill is for current-event monitoring, so it should verify live information on the web before drawing conclusions.

## When To Use It

Use this skill when the request involves one or more of the following:

- Current macro news that may affect A-shares or China-related Hong Kong stocks
- China policy signals, regulation, fiscal stimulus, monetary easing, or real-estate support
- US Federal Reserve, US yields, USD, tariffs, export controls, or geopolitical developments that can spill into Chinese equities
- Commodity, FX, or global growth shocks that change China risk appetite
- Requests such as “今日影响A股的宏观消息”, “盘前要闻”, “利多利空汇总”, “中国股市情绪打分”, “固定格式晨报”

## Core Workflow

### 1. Define the market lens first

Before searching, identify:

- Time window: default to the last 24 hours; expand to 72 hours if the news cycle is thin
- Market scope: A-shares by default; include Hong Kong China-sensitive names if relevant
- Impact horizon: intraday, 1 to 3 trading days, or medium-term policy effect

### 2. Gather information in priority order

Always browse for current information. Prefer primary or highly authoritative sources first, then use major financial media to confirm market relevance.

Priority order:

1. China official policy and data releases
2. Major overseas central bank, government, and tariff / sanctions announcements
3. High-authority wire coverage tying the event to markets
4. Cross-asset confirmation such as RMB, US yields, crude, gold, or index futures

Read [references/source-map.md](references/source-map.md) for source priorities.

### 3. Filter for market materiality

Only keep developments that are important enough to change one or more of these transmission channels:

- Growth expectations
- Policy easing or tightening
- Liquidity and rates
- Risk appetite and foreign flows
- Commodity input costs
- Export demand and supply-chain restrictions
- Sector regulation or strategic support

Ignore low-signal headlines that do not plausibly affect earnings, valuation, liquidity, or sentiment.

### 4. Convert news into market transmission channels

For each retained event, map it into one or more channels:

- `增长`: changes to China or global demand expectations
- `流动性`: interest rates, reserve ratio, credit, fiscal impulse, funding conditions
- `风险偏好`: geopolitics, volatility, external shocks, safe-haven flows
- `盈利`: commodity costs, export orders, pricing power, regulation
- `估值`: discount-rate changes, policy credibility, global rates

### 5. Produce an explicit market view

State:

- Overall market bias: `利多 / 中性 / 利空`
- Net score: `-5` to `+5`
- Confidence: `高 / 中 / 低`
- Most affected styles or sectors

## Output Format

Default to a fixed morning-note format unless the user asks for another style.

Use this structure and keep the headings stable:

```markdown
# 中国股市宏观影响晨报

## 一句话结论
- 结论：[今日对中国股市整体偏利多 / 中性 / 偏利空]
- 总分：[X/5 或 -X/5]
- 核心驱动：[不超过三点]

## 今晨最重要的宏观消息
| 级别 | 事件 | 时间 | 传导链路 | 对A股影响 | 置信度 |
| --- | --- | --- | --- | --- | --- |
| 核心 | [事件1] | [北京时间] | [增长/流动性/风险偏好/盈利/估值] | [利多/中性/利空] | [高/中/低] |
| 重要 | [事件2] | [北京时间] | [...] | [...] | [...] |
| 重要 | [事件3] | [北京时间] | [...] | [...] | [...] |

## 利多因素
- [消息 + 为什么利多 + 作用市场或板块]

## 利空因素
- [消息 + 为什么利空 + 作用市场或板块]

## 中性或待观察因素
- [消息 + 为什么暂时只看中性]

## 量化打分
| 维度 | 判断 | 分值 | 说明 |
| --- | --- | --- | --- |
| 国内政策 | [利多/中性/利空] | [-2 到 +2] | [...] |
| 海外流动性 | [利多/中性/利空] | [-2 到 +2] | [...] |
| 地缘与风险偏好 | [利多/中性/利空] | [-2 到 +2] | [...] |
| 大宗商品与汇率 | [利多/中性/利空] | [-1 到 +1] | [...] |
| 产业与监管 | [利多/中性/利空] | [-2 到 +2] | [...] |
| 市场已计价程度 | [已反映/未充分反映] | [-1 到 +1] | [...] |

- 原始合计：[X]
- 截断后总分：[限定在 -5 到 +5]
- 标签：[强利多 / 偏利多 / 中性 / 偏利空 / 强利空]

## 板块影响
- 受益板块：[列 2 到 4 个]
- 承压板块：[列 2 到 4 个]
- 风格判断：[大盘 / 小盘 / 红利 / 成长 / 周期 / 消费]

## 交易时段影响判断
- 盘前情绪：[偏暖 / 中性 / 偏弱]
- 日内持续性：[低 / 中 / 高]
- 更像：[情绪冲击 / 流动性驱动 / 基本面驱动 / 混合]

## 风险提示
- [尚未完全核实的信息]
- [市场可能已经提前交易]
- [事件后续仍可能反转]

## 信息来源
- [来源1]
- [来源2]
- [来源3]
```

## Quant Scoring Rules

Always provide a quantified score when the user asks for market impact, even if the evidence is mixed.

### Score Range

- `+4` to `+5`: 强利多
- `+2` to `+3`: 偏利多
- `-1` to `+1`: 中性
- `-2` to `-3`: 偏利空
- `-4` to `-5`: 强利空

### Factor Weights

Start at `0`, then add or subtract:

- 国内政策支持:
  `+2` for major easing, clear fiscal support, strong property or capital-market stabilization
  `+1` for incremental supportive guidance or targeted support
  `0` for no meaningful change
  `-1` for tightening or disappointment
  `-2` for clear tightening or policy miss that hits confidence

- 海外流动性与美元环境:
  `+2` if Fed easing expectations materially improve or US yields / USD fall sharply in a China-friendly way
  `+1` for mild easing of external financial conditions
  `0` for mixed
  `-1` for higher yields / stronger USD / tighter liquidity
  `-2` for sharp tightening shock

- 地缘政治与风险偏好:
  `+2` for verified de-escalation or risk-off reversal that clearly helps EM / China assets
  `+1` for milder improvement in sentiment
  `0` for no clear signal
  `-1` for moderate geopolitical stress
  `-2` for sanctions, tariffs, military escalation, or severe risk-off shocks

- 大宗商品与汇率:
  `+1` if oil and key inputs fall or RMB strengthens in a way that supports margins and sentiment
  `0` for mixed
  `-1` if oil spikes, industrial input costs rise, or RMB weakens sharply

- 产业与监管:
  `+2` for explicit sector support, subsidy expansion, platform-economy easing, or approval acceleration
  `+1` for incremental positive signals
  `0` for neutral
  `-1` for targeted pressure or regulatory uncertainty
  `-2` for major new restrictions, export controls, or sector crackdowns

- 市场已计价程度:
  `+1` if the development looks underpriced
  `0` if unclear
  `-1` if the market has likely priced it in already

Clamp the final score to the `-5` to `+5` range.

### Label Mapping

- `+4` to `+5`: 强利多
- `+2` to `+3`: 偏利多
- `-1` to `+1`: 中性
- `-2` to `-3`: 偏利空
- `-4` to `-5`: 强利空

### Scoring Discipline

- Do not give a strong score unless there is a clear transmission path to Chinese equities
- Separate broad-index impact from sector-only impact; a sector-positive item may still be neutral for the index
- Reduce conviction when the story is based on rumors, unofficial leaks, or recycled headlines
- If multiple signals conflict, keep the score near neutral and explain the disagreement

## Analysis Heuristics

Use these rules of thumb:

- China policy easing usually matters more for broad A-share direction than isolated overseas commentary
- US yields, Fed repricing, and USD direction matter through valuation and foreign-flow channels
- Oil spikes are often a headwind for broad China sentiment, transport, chemicals, and downstream margins
- RMB stabilization is usually supportive for sentiment, foreign flows, and high-quality growth names
- Geopolitical headlines matter most when they change tariffs, sanctions, export controls, shipping risk, or cross-border capital access
- Distinguish “headline noise” from “priceable macro change”

## Reporting Discipline

- Use absolute dates and Beijing time when available
- Clearly distinguish verified facts from inference
- Put the highest-impact three items first
- Keep the final report concise and decision-oriented
- End with sources every time
