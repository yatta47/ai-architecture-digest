---
type: guidance
title: Q&AからチャットエージェントへAWS Quickで拡張する判断ガイド
title_original: 'When answering isn''t enough: Moving from Q&A to chat agents in AWS Quick'
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- ai-agent
- human-in-the-loop
- guardrails
components:
- AWS Quick
- AWS Lambda
- AWS IAM
- Amazon Cognito
- AWS CloudTrail
outcome:
  type: productivity
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/when-answering-isnt-enough-moving-from-qa-to-chat-agents-in-aws-quick/
published_at: '2026-12-15'
---

## 概要

ナレッジベースQ&Aから、会話の状態保持・複数システム横断・アクション実行ができるチャットエージェントへ移行する際の違いと工数を整理した手引き。既存のコンテンツ・ID・権限・監査はそのまま引き継げる点を示す。

## 設計のポイント

- 認可は呼び出し元のIDで自社バックエンド側に強制し、プロンプトには頼らない。
- アクションは単機能・冪等にし、書き込みや課金の前には明示的な確認ターンを挟む。
- 既存のインデックス・ACL・CloudTrailを流用してQ&Aへの投資を活かす。

## 使いどころ

- Q&A止まりの社内/製品内アシスタントを実行系に拡張したいISV・プラットフォーム担当に効く。
- 返金・パスワードリセットなど問い合わせ対応の自動化に使える。
