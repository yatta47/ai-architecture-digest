---
type: announcement
title: PRにエージェントや人が分析・デモを添付できる Pull request artifacts
title_original: Pull request artifacts are now in public preview
company: GitHub
industry: cross-industry
cloud: []
patterns:
- ai-agent
- context-engineering
components:
- GitHub Pull Requests
outcome:
  type: productivity
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/
published_at: '2026-12-15'
---

## 概要

PRにArtifactsタブが加わり、MarkdownやHTMLの分析・デモ・図をコミットに紐づけて添付できる。エージェントが読んで回帰調査や修正確認にも使える。

## 設計のポイント

- 成果物を特定コミットに紐づけ、どの版の説明かを明確にする。
- エージェントが読み書きできる証拠置き場をPR上に用意する。

## 使いどころ

- 視覚比較や性能分析をレビュアーに示したい場面に使える。
