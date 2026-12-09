---
type: opinion
title: SMEが評価者になる「Citizen Evaluator」とエージェント改善ループ
title_original: 'The Citizen Evaluator: the missing half of the Citizen Developer'
company: LangChain
industry: cross-industry
cloud: []
patterns:
- eval
- human-in-the-loop
- llmops
- ai-agent
components:
- LangSmith
- Deep Agents
outcome:
  type: quality
source_id: langchain-blog
source_name: LangChain Blog
source_url: https://www.langchain.com/blog/citizen-evaluator-developer
published_at: '2026-12-09'
---

## 概要

ノーコードで業務エキスパート(SME)にエージェントを作らせるだけでなく、評価まで担わせる「Citizen Evaluator」の役割を提唱する記事。SMEが「良い」の定義を作り、エンジニアがそれを評価器とデータセットに変換する分業を、Chimeの金融コパイロットJadeの事例で示す。

## 設計のポイント

- SMEは「良い/悪い」の定義とアノテーション、エンジニアは評価器・データセット化と役割を分ける
- アノテーションキューでSMEのフィードバックを集め、評価データセットとリグレッションテストに再利用する
- トレースを非エンジニアにも読める形で見せるUIや、音声メモからの評価スコア化など、SME向けの入力手段を用意する
- オブザーバビリティを評価の前提とし、本番の利用シグナルを継続的な改善に回す

## 使いどころ

- コンプライアンスなど専門知識が品質を左右する領域でエージェントを運用する場面
- ノーコードでエージェントを配布した後の品質管理の仕組みを整えたい組織
