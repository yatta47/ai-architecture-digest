---
type: announcement
title: Copilot利用指標でコードレビューとクラウドエージェントの集計を分離
title_original: Improvements to GitHub Copilot usage reporting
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
  type: quality
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-11-two-fixes-to-copilot-usage-reporting-ga/
published_at: '2026-12-12'
---

## 概要

Copilotの利用レポートで、コードレビューがクラウドエージェント利用として二重計上されていた不具合を修正した。レビュー1件を1セッションとして数え、有効なセッションIDのないリクエストはsession_countから除外する。課金やトークン合計は変わらない。

## 設計のポイント

- 同一基盤上で動く機能でも、利用指標はクライアント種別ごとに分けて集計する。
- セッションIDの有無を集計条件にして、1回の操作が内部で複数セッションになる場合の重複を防ぐ。
- 指標の定義変更はversionフィールド（v1/v2）で区別し、過去日は再計算しない。

## 使いどころ

- AI導入の進捗を利用指標で追う管理者が、機能別の採用状況を正しく比較したい場面。
- エージェント機能の利用メトリクスを設計する担当者が、集計の粒度を決める参考にする。
