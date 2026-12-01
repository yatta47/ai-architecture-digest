---
type: guidance
title: 生成せず選択肢の確率を返す決定モデルでLLM評価コストを下げる
title_original: How decision models cut the cost of LLM evaluation
company: Arize
industry: cross-industry
cloud: []
patterns:
- eval
- llmops
- cost-optimization
- multi-model-routing
components:
- TypeSafe Jev
- Claude Opus 5
- Arize AX
- Arize Phoenix
outcome:
  type: cost
source_id: arize-blog
source_name: Arize Blog
source_url: https://arize.com/blog/decision-models-cut-llm-evaluation-costs/
published_at: '2026-12-01'
---

## 概要

定義した選択肢の確率を返す決定モデルを評価ジャッジに使う方法の解説。Arizeのベンチマークでは1,000件の判定がJevで0.05ドル、Claude Opus 5で14.30ドルで、応答は約23倍速かった。

## 設計のポイント

- 合否・ラベル・スコアで足りる評価は決定モデルに任せ、理由が必要な評価だけLLMジャッジに残す。
- 全スパンを安価なジャッジで判定し、失敗と低確信のものだけを高価なモデルや人へエスカレーションする。
- 複数の評価基準を1リクエストにまとめて入力コストを抑える。

## 使いどころ

- コストが理由で本番トレースを抜き取り評価に留めているチーム。
- エージェントのオンライン評価を全件に広げたいLLMOps担当。
