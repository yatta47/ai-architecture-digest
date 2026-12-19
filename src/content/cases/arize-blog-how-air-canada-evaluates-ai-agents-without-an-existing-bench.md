---
type: case
title: Air Canadaの契約レビューエージェントを正解既知テストで自動評価
title_original: How Air Canada evaluates AI agents without an existing benchmark
company: Air Canada
industry: logistics
cloud: []
patterns:
- eval
- ai-agent
- rag
- document-processing
components:
- Arize AX
- Arize Phoenix
outcome:
  type: speed
source_id: arize-blog
source_name: Arize Blog
source_url: https://arize.com/blog/air-canada-ai-agent-evaluation/
published_at: '2026-12-18'
---

## 概要

Air Canadaは公開ベンチマークのないサプライヤー契約レビューエージェントに対し、正解が分かるテストを作ってコードで判定する評価手法を採った。専門家レビューへの依存を減らし、評価のフィードバック周期を約4週間から約5分に短縮した。

## 設計のポイント

- 先に正解(既知の文書や違反)を決め、そこからテストを生成してコードで合否判定する。
- ルール違反を意図的に埋め込んだ条項や、必須条項を削除した契約書をテストデータにする。
- 誤検知を測るため、改変していない契約書も混ぜる。
- 検索精度のような代理指標は回答品質の全てではないと理解したうえで、改善比較に使う。

## 使いどころ

- 専門家の時間が限られ、エージェントの改善を測れないチーム。
- 公開ベンチマークがない業務特化のRAGや文書レビューの評価。
