---
type: announcement
title: GitHub CopilotアプリでWord・Excel・PowerPointを作成・編集
title_original: Work with Word, Excel and PowerPoint files in the GitHub Copilot app
company: GitHub
industry: cross-industry
cloud: []
patterns:
- ai-agent
components:
- GitHub Copilot
- Microsoft 365
- OneDrive
- SharePoint
outcome:
  type: productivity
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-09-create-and-edit-word-excel-and-powerpoint-files-in-the-github-copilot-app/
published_at: '2026-12-10'
---

## 概要

GitHub CopilotアプリでOfficeファイルを扱える機能がパブリックプレビューになった。ファイルは会話の横のキャンバスで開き、自分で編集するかCopilotに変更を依頼でき、アクセス権はMicrosoft 365の権限に従う。

## 設計のポイント

- ファイルアクセスは独自の権限を設けず、既存のMicrosoft 365の権限で強制する。
- プレビュー中は組織向けプランで既定無効とし、ポリシーで有効化する。

## 使いどころ

- 開発と並行して企画書や発表資料を作る開発チーム。
- プロジェクトデータの分析をコーディング環境内で済ませたい場面。
