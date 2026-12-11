---
type: announcement
title: Copilotのプログラマティックツール呼び出し：ツール連鎖をJSプログラムで実行
title_original: Programmatic tool calling in GitHub Copilot
company: GitHub
industry: cross-industry
cloud: []
patterns:
- ai-agent
- context-engineering
- cost-optimization
components:
- GitHub Copilot CLI
- GitHub Copilot SDK
- Visual Studio Code
- run_program
outcome:
  type: cost
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/
published_at: '2026-12-10'
---

## 概要

GitHub Copilotがパブリックプレビューで、モデルが短いJavaScriptを書いてrun_programで実行し、依存するツール呼び出しの連鎖・ループ・出力フィルタを一度にこなす機能を提供した。モデルの往復を減らし、速度向上とトークン節約を狙う。

## 設計のポイント

- ツール呼び出しごとにモデルへ戻らず、プログラムで連鎖させて往復回数を減らす。
- 大きな出力をプログラム内でフィルタして最終結果だけ返し、コンテキストを節約する。
- 制限されたJS環境で実行し、既存の権限プロンプトやフック、サンドボックスを引き続き適用する。

## 使いどころ

- 定型的な多段ツール作業を行うコーディングエージェント。
- トークンコストとレイテンシを抑えたいエージェント運用。
- Copilot SDKで独自エージェントを作る開発者。
