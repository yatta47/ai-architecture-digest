---
type: case
title: コーディングエージェント向けに再設計したLangSmith CLI
title_original: Building a CLI for coding agents
company: LangChain
industry: cross-industry
cloud: []
patterns:
- ai-agent
- context-engineering
- eval
components:
- LangSmith
- LangSmith CLI
- LangSmith MCP server
- Claude Code
- Cursor
- Codex
outcome:
  type: cost
source_id: langchain-blog
source_name: LangChain Blog
source_url: https://www.langchain.com/blog/building-a-cli-for-coding-agents
published_at: '2026-12-18'
---

## 概要

LangSmith CLIの利用の大半がコーディングエージェントになったことを受け、エラー、再試行、出力形式、高水準コマンドをエージェント向けに作り直した事例。ベンチマークのデバッグ課題では、専用コマンドが生のAPIコマンドより30〜78%少ないトークンで済んだ。

## 設計のポイント

- エラーは失敗の種類を終了コードで区別し、次に実行すべきコマンドまで示す。
- 作成系は冪等オプション、削除系は非対話環境では拒否にして、エージェントの再実行や誤削除に備える。
- 頻出の調査は複数APIをまとめた1コマンドにし、呼び出し回数とトークン消費を抑える。

## 使いどころ

- 社内CLIやAPIをコーディングエージェントに使わせたい開発基盤チーム。
- 本番障害の調査から修正確認までをエージェントに任せるLLMアプリ運用。
