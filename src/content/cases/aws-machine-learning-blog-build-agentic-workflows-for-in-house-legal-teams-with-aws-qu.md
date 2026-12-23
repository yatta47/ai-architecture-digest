---
type: guidance
title: AWS QuickとHarveyをMCPでつなぐ法務部門向けエージェントワークフロー
title_original: Build agentic workflows for in-house legal teams with AWS Quick and Harvey
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- ai-agent
- document-processing
- rag
- human-in-the-loop
components:
- AWS Quick
- Harvey
- Harvey Vault
- MCP
outcome:
  type: productivity
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/build-agentic-workflows-for-in-house-legal-teams-with-aws-quick-and-harvey/
published_at: '2026-12-22'
---

## 概要

AWS QuickをオーケストレーターとしてHarveyの法務AIをMCPで呼び出し、契約確認や調査メモ作成を一つの画面で進める方法を紹介する。回答には出典が付き、弁護士が確認してから社外に出す。

## 設計のポイント

- オーケストレーションと専門分析を分離し、原本の文書は専門サービス側に残す。
- コネクタはサインインした利用者の権限で動作するが、生成物の共有設定は別なので公開前に確認する。
- 手順、確認観点、出力形式をSkillとして保存し、チームで再利用する。

## 使いどころ

- 契約条項の横断確認や法務質問対応が多い企業内法務。
- 専門AIサービスを社内のエージェント基盤に組み込みたい場合。
