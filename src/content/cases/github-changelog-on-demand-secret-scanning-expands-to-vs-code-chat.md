---
type: announcement
title: VS Code Chatのセキュリティレビューで専用モデルによるシークレット検出
title_original: On-demand secret scanning expands to VS Code Chat
company: GitHub
industry: cross-industry
cloud: []
patterns:
- guardrails
- ai-agent
components:
- GitHub Copilot
- VS Code
- GitHub Secret Protection
- Copilot CLI
outcome:
  type: risk-compliance
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-15-on-demand-secret-scanning-expands-to-vs-code-chat/
published_at: '2026-12-16'
---

## 概要

オンデマンドのシークレットスキャンがVS Code ChatのCopilotセッションに拡大し、専用モデルがパスワードなど定型のない認証情報も検出する。当面はオプトインで、2027年1月29日から既定で有効になる。

## 設計のポイント

- 定型パターンで拾えない認証情報は専用の検出モデルで補う。
- 履歴全体ではなくレビュー対象の差分だけを走査し、消費コストを抑える。

## 使いどころ

- コミット前にエージェントとの会話内で漏えいを確認したい開発者。
