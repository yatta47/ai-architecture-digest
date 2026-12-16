---
type: case
title: Kentucky Derbyのピークに備えたChurchill Downsの賭け支援エージェント最適化
title_original: How Churchill Downs prepared Paddock PRO for Derby scale on Amazon Bedrock
company: Churchill Downs
industry: media
cloud:
- aws
patterns:
- ai-agent
- inference-optimization
- context-engineering
- parallel-execution
components:
- Amazon Bedrock
- Amazon Bedrock AgentCore
- Amazon Bedrock Knowledge Bases
- Amazon ECS
- AWS Lambda
- Amazon Athena
- Amazon S3
outcome:
  type: speed
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/how-churchill-downs-prepared-paddock-pro-for-derby-scale-on-amazon-bedrock/
published_at: '2026-12-15'
---

## 概要

Churchill Downsは、毎分10〜15プロンプト想定だったPaddock PROを、数十万人が利用するDerby当日に向けてAmazon Bedrock上で最適化した。本番クォータでの負荷試験、トークン削減、2層キャッシュなどを約1か月で実施し、次版のAgentCore構成も設計した。

## 設計のポイント

- 本番と同じBedrockクォータで負荷試験し、先に上限となる入力トークン/分を基準に計画する。
- 冗長なJSONはTOON形式に変換し、大きな応答は小型モデルで蒸留してから主プロンプトに渡す。
- 変化の遅いデータの短TTLキャッシュと、システム指示・ツール定義のプロンプトキャッシュを併用する。
- ツール説明を明確にし、独立したツール呼び出しは並列化する。

## 使いどころ

- イベント時にアクセスが急増するエージェントを運用するチーム。
- ツール呼び出し中心のエージェントの遅延とコストを下げたい開発者。
