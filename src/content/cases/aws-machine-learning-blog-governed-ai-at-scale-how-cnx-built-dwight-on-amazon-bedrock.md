---
type: case
title: CNXの統制されたAI基盤とアシスタントDwight
title_original: 'Governed AI at scale: How CNX built Dwight on Amazon Bedrock'
company: CNX Resources
industry: other
cloud:
- aws
patterns:
- multi-agent-orchestration
- rag
- guardrails
- text-to-sql
components:
- Amazon Bedrock AgentCore
- Amazon Bedrock Knowledge Bases
- Snowflake
- AWS PrivateLink
- Microsoft Entra ID
outcome:
  type: productivity
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/governed-ai-at-scale-how-cnx-built-dwight-on-amazon-bedrock/
published_at: '2026-12-07'
---

## 概要

CNXがPariveda社とBedrock上に共通のAI基盤を作り、最初の用途として社内アシスタントDwightを稼働させた事例。文書とデータレイクを引用付きで横断検索でき、ガバナンスを1か所に集約した。

## 設計のポイント

- 審査済みの境界、マルチエージェント層、共通ガバナンスの3層で構成する。
- スーパーバイザーエージェントが文書系とSnowflake系に振り分ける。
- 2つ目の用途でも基盤を再利用できるようにする。

## 使いどころ

- ツールごとにセキュリティ審査をしたくない企業。
- 文書とデータを横断検索したい現場。
