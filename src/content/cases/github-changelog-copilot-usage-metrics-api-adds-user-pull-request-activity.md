---
type: announcement
title: Copilot利用メトリクスAPIでユーザー別のPR活動を取得可能に
title_original: Copilot usage metrics API adds user pull request activity
company: GitHub
industry: cross-industry
cloud: []
patterns:
- llmops
components:
- GitHub Copilot
- Copilot cloud agent
- Copilot code review
- Copilot usage metrics API
outcome:
  type: productivity
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-04-copilot-usage-metrics-api-adds-pull-request-activity-to-user-reports/
published_at: '2026-12-04'
---

## 概要

Copilot利用メトリクスAPIのユーザー別1日・28日レポートに、作成・レビュー・マージしたPR数と、Copilotクラウドエージェントやコードレビューが関与した件数が追加された。複数のAPI呼び出しを突き合わせずに、ユーザーやチーム間でAI支援の活用状況を比較できる。

## 設計のポイント

- エージェントが作成したPRは、起動した人間のユーザーに帰属させる。
- レビューは複数人分が重複計上され、帰属できないボットもあるため、ユーザー合計と組織集計は一致しない前提で扱う。

## 使いどころ

- Copilotの導入効果をPR単位で追いたいエンジニアリング管理者。
- チームごとのAIエージェント利用度を比較し、定着支援の対象を決める場面。
