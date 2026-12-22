---
type: case
title: 分断された診断データを患者単位で統合し見落としを抽出する基盤（Microhuman）
title_original: Insights powered by diagnostics
company: Microhuman.ai
industry: healthcare
cloud: []
patterns:
- data-federation
- human-in-the-loop
- document-processing
components:
- Databricks
- Genie
- Unity Catalog
- Pixels
outcome:
  type: quality
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/insights-powered-diagnostics
published_at: '2026-12-21'
---

## 概要

画像・検査・病理・投薬データを仮名化した縦断患者レコードに統合するパイロットをDatabricks上に構築した。冠動脈石灰化がある316件のうち17%はスタチンの記録がなく、CT所見を加えると心臓の要確認対象は70.5%から89.7%に増えた。

## 設計のポイント

- Landing/Bronze/Silver/ID保管庫/Goldの層を分け、患者IDの対応は管理者限定ゾーンに隔離する。
- 外部提供は受領者ごとのトークンで仮名化した版にし、25項目の自動チェックを通過した場合だけ出して追跡可能にする。
- 記録の欠落は結論ではなく臨床確認すべき問いとして扱い、専門医がループに入る。

## 使いどころ

- 診断データを研究や治験スクリーニングに使う製薬・CRO・医療機関。
- PHIを扱うデータ製品のガバナンス設計。
