---
type: case
title: コーディングエージェントは無意味なレビュー指摘を断れるかを測る実験
title_original: When coding agents agree
company: Microsoft
industry: cross-industry
cloud: []
patterns:
- ai-agent
- multi-agent-orchestration
- eval
components:
- GitHub Copilot
outcome:
  type: quality
source_id: microsoft-source
source_name: Microsoft Source
source_url: https://commandline.microsoft.com/software-factory-experiment-learning-loop-vs-conversation-loop/
published_at: '2026-12-28'
---

## 概要

Microsoftの研究者らは、もっともらしいが中身のない「偽薬」レビューコメントをマージ済みPRに混ぜ、コーディングエージェントの判断力を測った。通常の指摘の受諾率59.1%に対し偽薬も37.0%が受諾され、エージェントは区別するものの門番としては不十分だった。理由付きの「no」はレビュー役の改善に使える信号になると論じている。

## 設計のポイント

- レビュー役と修正役のループでは、返信や修正の件数ではなく指摘の中身で成果を測る。
- 無害で無意味な偽薬コメントを混ぜ、通常コメントとの受諾率の差でエージェントの判断力を評価する。
- 修正エージェントが根拠を示して断れるようにし、その拒否理由をレビュー役の学習材料にする。

## 使いどころ

- AIレビューと自動修正を組み合わせた開発フローを運用するチーム。
- エージェントの迎合によるトークンや作業の浪費を評価したい開発基盤の担当者。
