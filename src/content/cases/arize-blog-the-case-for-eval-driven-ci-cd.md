---
type: opinion
title: CI/CDにLLM審査を組み込むeval駆動設計の比較
title_original: The case for eval-driven CI/CD
company: Arize
industry: cross-industry
cloud: []
patterns:
- eval
- ci-cd
- llmops
components:
- Arize AX
- Arize Phoenix
outcome:
  type: quality
source_id: arize-blog
source_name: Arize Blog
source_url: https://arize.com/blog/eval-driven-ci-cd/
published_at: '2026-12-08'
---

## 概要

決定論テストのみ、レビュアー型、LLM-as-a-judge、ハイブリッドの4つのCI設計を比較した。検出できる欠陥の種類が異なるため、組み合わせてトレースから継続的に最適化する方法を提案している。

## 設計のポイント

- 決定論テストでは拾えない動作を、LLM審査で補う。
- コードベースの機能特性を表すevalセットでCI設計自体をベンチマークする。
- CI実行のトレースを蓄積し、設計の改善に使う。

## 使いどころ

- エージェント生成コードのPRが増えたチームのレビュー負荷を下げたい場面。
- CIにLLM審査を入れる際のコストと遅延を見極めたいとき。
