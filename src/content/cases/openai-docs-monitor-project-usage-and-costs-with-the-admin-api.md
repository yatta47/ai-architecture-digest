---
type: guidance
title: Admin APIでプロジェクトのトークン利用量とコストを日次監視する
title_original: Monitor project usage and costs with the Admin API
company: OpenAI
industry: cross-industry
cloud: []
patterns:
- llmops
- cost-optimization
components:
- OpenAI Admin API
- Python
outcome:
  type: cost
source_id: openai-docs
source_name: OpenAI Docs
source_url: https://developers.openai.com/cookbook/examples/completions_usage_api/readme/
published_at: '2025-01-14'
---

## 概要

OpenAIの利用量APIとコストAPIで直近2日分を読み、費用の増減がトークン量と費目のどちらによるかを確認するPythonの例。利用量(活動)と請求(料金・クレジット)は別の指標として扱う。

## 設計のポイント

- 利用量とコストは範囲が異なるため、別々の計測として保持する。
- 当日の部分データを避け、確定したUTC日単位で比較する。
- 金額はDecimalで扱い、全ページを読み切ったことを確認してから集計する。

## 使いどころ

- LLMのAPI費用をダッシュボード化したい開発・FinOps担当。
