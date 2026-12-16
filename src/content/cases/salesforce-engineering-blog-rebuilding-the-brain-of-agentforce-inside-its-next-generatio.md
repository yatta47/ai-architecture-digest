---
type: case
title: 3つの推論エンジンをグラフ型の共通ランタイムに統合したAgentforce推論基盤の再構築
title_original: 'Rebuilding the Brain of Agentforce: Inside Its Next-Generation AI Reasoning Engine'
company: Salesforce
industry: cross-industry
cloud: []
patterns:
- ai-agent
- unified-runtime
- guardrails
- eval
components:
- Agentforce
- Atlas Reasoning Engine
- Agent Script
- OpenTelemetry
- Model Context Protocol (MCP)
- HyperClassifier
outcome:
  type: reliability
source_id: salesforce-engineering-blog
source_name: Salesforce Engineering Blog
source_url: https://engineering.salesforce.com/rebuilding-the-brain-of-agentforce-inside-its-next-generation-ai-reasoning-engine/
published_at: '2026-12-14'
---

## 概要

Salesforceは、テキスト用・音声用などに分かれていた3つのAI推論エンジンを、プラグイン方式のグラフエンジンに統合した。本番エージェントの後方互換性を多層の検証と段階移行で守りつつ、認証などの重要な処理はLLMの判断から切り離して決定的に実行する。

## 設計のポイント

- チャネルごとのエンジンを廃し、ノードやツールをプラグインで追加できる共通グラフ実行基盤にすることで、フォークせずに拡張し改善を全エージェントへ行き渡らせる。
- 認証や必須アクションはLLMに判断させず、ランタイムがシステム状態を見て決定的に強制し、意図分類などの限定タスクは専用モデルに任せる。
- 移行時はBDDテスト、プロンプトの整合、API・イベント互換、推論評価、継続テストの5層で新旧エンジンを突き合わせ、アーキテクチャ変更と挙動変更を分離する。
- 進行中のセッションは旧エンジンに残し、変換・検証・デプロイを支援するツールで段階的に移行する。

## 使いどころ

- テキストと音声など複数チャネルで別々に育ったエージェント実行系を一本化したいプラットフォームチームに効く。
- 本番稼働中のエージェント基盤を顧客に作り直させず刷新する際の、互換性検証の設計に使える。
- 認証や業務ルールを確実に守らせる必要があるエンタープライズ向けエージェントに向く。
