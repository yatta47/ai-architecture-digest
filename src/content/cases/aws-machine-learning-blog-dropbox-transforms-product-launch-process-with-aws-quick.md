---
type: case
title: Dropboxの製品リリース準備コンテンツを自動生成するパイプライン
title_original: Dropbox transforms product launch process with AWS Quick
company: Dropbox
industry: cross-industry
cloud:
- aws
patterns:
- rag
- multi-agent-orchestration
- document-processing
- human-in-the-loop
components:
- AWS Quick Flows
- AWS Quick Knowledge Bases
- AWS Quick Automate
- Amazon S3
- Slack
outcome:
  type: productivity
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/dropbox-transforms-product-launch-process-with-aws-quick/
published_at: '2026-12-30'
---

## 概要

Dropboxは、20以上のシステムに散在する情報からリリースノート・FAQ・サポートガイドを作る基盤LRCOPをAWS Quick上に構築した。S3を中継層にしてKnowledge Baseへ取り込み、Quick Flowsの複数エージェントが順に文書を生成し、人のレビューと承認を経て公開する。数日かかった手作業が数分の自動生成になった。

## 設計のポイント

- 各ソースの内容をS3にソース系統とチケットID別のプレフィックスとメタデータ付きで集約し、取り込み口を一本化する。
- S3イベント通知でKnowledge Baseの取り込みを起動し、ほぼリアルタイムで索引を更新する。
- メタデータフィルタで検索範囲を対象リリースに絞る。
- リリースノート、FAQ、サポートガイドの順に生成し、前段の出力を後段の文脈に渡して整合性を保つ。

## 使いどころ

- 多数のツールに散らばる情報からリリース資料を毎回手作業でまとめている製品チーム。
- 専任の開発支援なしで、PMやサポート担当が自分たちで自動化を運用したい組織。
