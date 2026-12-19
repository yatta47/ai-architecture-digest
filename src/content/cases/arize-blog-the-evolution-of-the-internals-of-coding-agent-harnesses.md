---
type: opinion
title: モデル進化に伴うコーディングエージェントのハーネス設計の変化
title_original: The evolution of the internals of coding agent harnesses
company: Arize
industry: cross-industry
cloud: []
patterns:
- ai-agent
- context-engineering
components:
- OpenCode
- Codex
- Mistral Vibe
- MCP
outcome:
  type: cost
source_id: arize-blog
source_name: Arize Blog
source_url: https://arize.com/blog/the-evolution-of-the-internals-of-coding-agent-harnesses/
published_at: '2026-12-18'
---

## 概要

OpenCode、Codex、Mistral Vibeのハーネスを比較し、モデルの高性能化に伴う設計の変化を分析した記事。ツールは少数の汎用的なものに集約されて説明文が平均5割超短くなり、プロンプトは作業の教示から振る舞いの矯正へ重心が移った。

## 設計のポイント

- 専用ツールを増やさず、シェルのような汎用ツールに集約してコンテキストを節約する。
- 複数のツール操作はサンドボックス内のコード実行(コードモード)にまとめ、往復回数を減らす。
- モデルが自然にできることの指示は削り、ハーネス固有の制約と行動の矯正をプロンプトに残す。

## 使いどころ

- 独自のコーディングエージェントやハーネスを設計する開発者。
- 既存エージェントのツール定義とシステムプロンプトを見直してトークンコストを下げたいチーム。
