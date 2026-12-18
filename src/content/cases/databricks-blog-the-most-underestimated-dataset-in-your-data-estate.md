---
type: opinion
title: エージェントのトレースを長期保持し改善ループの資産にする
title_original: The most underestimated dataset in your data estate
company: Databricks
industry: cross-industry
cloud: []
patterns:
- llmops
- eval
components:
- OpenTelemetry
- Datadog
- LangSmith
outcome:
  type: quality
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/most-underestimated-dataset-your-data-estate
published_at: '2026-12-17'
---

## 概要

多くの監視ツールは約2週間でトレースを削除するが、失敗事例を評価データに変える学習ループには長期保持が必要だと論じている。取り込み時の秘匿化、項目別の保持期間、責任者の指定を勧めている。

## 設計のポイント

- トレースはOpenTelemetryで収集し、結合キーを付けて他データと突き合わせられるようにする。
- 取り込み時に秘匿化し、メタデータは広く、本文は短期またはサンプルで保持するなど階層化する。
- 誤りと判定されたトレースを正解と組にして回帰評価に加える。

## 使いどころ

- 本番エージェントの評価データを実利用から作りたいLLMOpsチーム。
- トレース内の顧客データの保持と削除を設計するデータガバナンス担当。
