---
type: guidance
title: AWS QuickとListen LabsをMCPでつなぐ顧客インタビュー調査の自動化
title_original: Build agentic customer research workflows with AWS Quick and Listen Labs
company: AWS / Listen Labs
industry: cross-industry
cloud:
- aws
patterns:
- ai-agent
- human-in-the-loop
- context-engineering
components:
- AWS Quick
- AWS Quick Skills
- Listen Labs
- Model Context Protocol
outcome:
  type: speed
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/build-agentic-customer-research-workflows-with-aws-quick-and-listen-labs/
published_at: '2026-12-16'
---

## 概要

調査の目的入力から調査設計、実施、引用付きの所見までを1つの会話で進めるワークスペースの構築手順。AIがインタビューを行うListen LabsのMCPサーバーをAWS Quickから呼び出す。

## 設計のポイント

- 調査の実行はMCPサーバー側、計画と調整はエージェント側に分担する。
- 募集開始など外部に影響する操作の前に人の承認で止める。
- 承認点や引用必須などの手順をSkillとして保存し、チームで同じ基準を使う。

## 使いどころ

- コピーやコンセプトを公開前に顧客の声で確かめたいプロダクトチームに向く。
- 調査結果を業務指標と並べて意思決定したいリサーチ担当に使える。
