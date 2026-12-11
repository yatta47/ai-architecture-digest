---
type: announcement
title: Arize Lens：本番セッションから利用目的を自動分類するマネージドエージェント
title_original: 'Lens: See how people interact with your agent'
company: Arize
industry: cross-industry
cloud: []
patterns:
- llmops
- eval
- ai-agent
components:
- Arize AX
- Lens
- Alyx
- Arize Phoenix
outcome:
  type: productivity
source_id: arize-blog
source_name: Arize Blog
source_url: https://arize.com/blog/lens-see-how-people-interact-with-your-agent/
published_at: '2026-12-10'
---

## 概要

Arize AXの新機能Lensは、本番セッションを読み取りトラフィックから利用カテゴリを自動生成し、以後のセッションにラベルを付ける。カテゴリ別の比率推移や新規需要の検知、評価失敗とのフィルタ組み合わせで、エージェントの弱い用途を特定できる。

## 設計のポイント

- カテゴリを事前定義せず、実トラフィックから生成する。
- 各セッションにlens.category属性を付与し、トレース・評価・ダッシュボードで共通に使う。
- 新しい種類の要求を専用カテゴリとして早期に検知する。

## 使いどころ

- エージェントの利用実態をプロダクト判断に使いたいPM。
- 特定用途の品質問題を切り分けたい開発者。
- ファインチューニング対象の用途を選ぶとき。
