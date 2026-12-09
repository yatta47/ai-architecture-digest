---
type: case
title: CentralSquareのAI駆動開発ライフサイクル(AI-DLC)導入
title_original: How CentralSquare builds and tests software with AI-driven development
company: CentralSquare Technologies
industry: public-sector
cloud:
- aws
patterns:
- ai-agent
- context-engineering
components:
- Kiro
- Claude Code
- Amazon Bedrock
- Model Context Protocol
- Amazon Bedrock AgentCore
outcome:
  type: productivity
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/how-centralsquare-builds-and-tests-software-with-ai-driven-development/
published_at: '2026-12-08'
---

## 概要

行政向けソフトを開発するCentralSquareが、AWSとのワークショップを通じてAI-DLCを実業務に適用した事例。KiroやClaude CodeをMCPでチケット・CI/CD・監視システムにつなぎ、コンテキストファイルとスキルで文脈を与えた結果、テスト作成が約3週間から1日になるなどの短縮を報告している。

## 設計のポイント

- MCPでAIツールをチケット、CI/CD、監視システムへ接続し、作業の場所で動くエージェントにする
- CLAUDE.mdなどのコンテキストファイルにアーキテクチャと制約を書き、リポジトリで共有する
- 繰り返し作業をスキル(再利用できる手順書)として蓄積する
- Amazon Bedrock経由でモデルを使い、既存のAWSアカウントとガバナンスの下に置く

## 使いどころ

- レガシーコードのサポート対応・テスト作成・フレームワーク移行を抱える開発チーム
- ガバナンスの厳しい顧客向けにAI開発を導入したいISV
