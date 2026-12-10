---
type: announcement
title: Copilotコードレビューのコメントを重要度で絞り込む設定
title_original: Severity filters for GitHub Copilot code review
company: GitHub
industry: cross-industry
cloud: []
patterns:
- ci-cd
components:
- GitHub Copilot code review
outcome:
  type: productivity
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-09-filter-comments-by-severity-in-copilot-code-review-ga/
published_at: '2026-12-09'
---

## 概要

GitHub Copilotコードレビューが投稿するコメントを重要度で絞り込めるリポジトリ設定が一般提供された。すべて表示（既定）、中以上、高のみから選べる。

## 設計のポイント

- AIレビューは無効化せず、投稿する重要度のしきい値で指摘のノイズを調整する。

## 使いどころ

- 軽微な提案に埋もれて重要な指摘を見落としがちな開発チーム。
