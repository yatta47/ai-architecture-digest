---
type: announcement
title: LangSmith全画面で使えるデバッグ用エージェントPollyが一般提供
title_original: Polly is generally available everywhere you work in LangSmith
company: LangChain
industry: cross-industry
cloud: []
patterns:
- ai-agent
- llmops
- root-cause-analysis
components:
- LangSmith
- Polly
outcome:
  type: productivity
source_id: langchain-blog
source_name: LangChain Blog
source_url: https://www.langchain.com/blog/polly-langsmith-ga
published_at: '2026-12-14'
---

## 概要

300ステップ規模のトレースを読み失敗を特定するPollyが一般提供に。全ページに常駐し、会話を保持し、プロンプト更新やデータセット作成などの操作も行う。

## 設計のポイント

- 画面をまたいで会話文脈を保持する。
- 回答だけでなくプロンプト修正などの行動もさせる。

## 使いどころ

- 長いトレースやプロンプトの原因調査に効く。
