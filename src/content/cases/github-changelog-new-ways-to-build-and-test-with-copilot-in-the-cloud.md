---
type: announcement
title: Copilotクラウドサンドボックスにファイル・ターミナル・ポート転送を追加
title_original: New ways to build and test with Copilot in the cloud
company: GitHub
industry: cross-industry
cloud: []
patterns:
- ai-agent
components:
- GitHub Copilot
- Tailscale
outcome:
  type: productivity
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-15-new-ways-to-build-and-test-with-copilot-in-the-cloud/
published_at: '2026-12-15'
---

## 概要

Copilotのクラウドサンドボックスでファイルの閲覧・アップロード・ダウンロード、ターミナル、ポート転送、Tailscale接続が一般提供になった。環境を確認しエージェントの成果を手元で検証できる。

## 設計のポイント

- エージェントの実行環境をユーザーが直接検査・操作できるようにする。
- Tailscaleで社内リソースへ安全に接続させる。

## 使いどころ

- エージェントの成果をローカル再現なしで検証したい場面に使える。
