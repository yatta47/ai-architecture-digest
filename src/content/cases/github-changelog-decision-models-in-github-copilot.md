---
type: announcement
title: Copilot SDK/CLIで使える分類・ルーティング専用の決定モデル
title_original: Decision models in GitHub Copilot
company: GitHub
industry: cross-industry
cloud: []
patterns:
- multi-model-routing
- decision-execution
- cost-optimization
components:
- GitHub Copilot SDK
- GitHub Copilot CLI
- gpt-6-luna-decisions
- microsoft-decision-1-1
outcome:
  type: cost
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/
published_at: '2026-12-12'
---

## 概要

GitHub Copilotが、yes/no・多肢選択・スコアリングの質問に確率付きで1パスで答える決定モデルをパブリックプレビューで提供開始した。Copilot SDKのdecisions.ask RPCやcopilot -pの--decisionオプションからヘッドレスに呼べ、フルのチャットターンを使わずに分類やルーティングができる。

## 設計のポイント

- 分類・ルーティングのような判断は、フルのLLMチャットではなく専用の決定モデルに切り出して高速・低コストにする。
- 1リクエストで最大32問を共有コンテキスト上に投げ、各回答の確率を得ることで、後段の分岐を閾値で制御できる。
- 対話用モデルピッカーには出さず、SDK/CLIからのプログラム利用に限定してエージェント内部部品として位置付ける。

## 使いどころ

- Issueのエスカレーション要否など、エージェントやワークフロー内の軽量な判定を安価に回したいとき。
- ツールやワークフローの選択、出力のスコアリングを、スクリプトからパイプで呼び出して自動化したいとき。
