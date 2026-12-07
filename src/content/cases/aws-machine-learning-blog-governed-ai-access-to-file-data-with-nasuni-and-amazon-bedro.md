---
type: case
title: NasuniのAI ActivateでファイルデータへMCP経由の権限準拠アクセス
title_original: Governed AI access to file data with Nasuni and Amazon Bedrock AgentCore
company: Nasuni
industry: cross-industry
cloud:
- aws
patterns:
- ai-agent
- defense-in-depth
components:
- Amazon Bedrock AgentCore
- Model Context Protocol
- Amazon S3
- Nasuni UniFS
outcome:
  type: speed
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/governed-ai-access-to-file-data-with-nasuni-and-amazon-bedrock-agentcore/
published_at: '2026-12-07'
---

## 概要

NasuniがAgentCore上のMCPサーバーで、ファイルのコピーを作らず既存の権限を保ったままAIアプリに読み取りアクセスを与えるAI Activateを構築した。

## 設計のポイント

- データを複製せず、ファイル権限をそのまま適用する。
- MCPサーバーをAgentCore runtimeで動かし、追加基盤を不要にする。
- AIアプリには読み取り専用で提供する。

## 使いどころ

- 製造・エネルギー・ライフサイエンスで技術データをAIに使わせたい場面。
