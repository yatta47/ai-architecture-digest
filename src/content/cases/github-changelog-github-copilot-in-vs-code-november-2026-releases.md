---
type: announcement
title: VS CodeのCopilot：エージェントのブラウザ操作と並列セッション管理を拡充
title_original: GitHub Copilot in VS Code, November 2026 releases
company: GitHub
industry: cross-industry
cloud: []
patterns:
- ai-agent
- guardrails
- parallel-execution
- human-in-the-loop
components:
- GitHub Copilot
- Visual Studio Code
- Browser Use
- Dev Containers
outcome:
  type: productivity
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-04-github-copilot-in-visual-studio-code-november-2026-releases/
published_at: '2026-12-04'
---

## 概要

VS Codeの2026年11月リリースでは、エージェントがChromeやEdgeを操作するBrowser Use（プレビュー）、リモートHTMLのプレビュー、セッションを整理するInboxモードなどが追加された。サンドボックス権限と対話認証の扱いも改善されている。

## 設計のポイント

- サイトアクセスは承認制にし、サインインや機密性の高い操作は人間が手動で行う。
- コマンドがファイル制限で失敗した場合は、サンドボックス外に出さず権限を追加して再実行する。
- パスワードやパスフレーズの入力は要求元プログラムにだけ渡し、モデルには渡さない。
- 依存関係を試すタスクは、Dev Containerで隔離した環境にエージェントを分ける。

## 使いどころ

- 複数のコーディングエージェントを並列で走らせる開発者。
- Webアプリの画面確認までエージェントに任せたい場面。
