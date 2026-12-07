---
type: guidance
title: CopilotエージェントをAWS Quickへ移行する手順
title_original: Migrate your Microsoft Copilot agents to AWS Quick
industry: cross-industry
cloud:
- aws
patterns:
- ai-agent
- eval
components:
- AWS Quick
- Agent To Quick Skill
- Microsoft Copilot
outcome:
  type: productivity
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/migrate-your-microsoft-copilot-agents-to-aws-quick/
published_at: '2026-12-07'
---

## 概要

Microsoft Copilotのエージェントを、Agent To Quick Skillを使ってAWS Quickのスキルまたはエージェントへ移す手順の解説。指示文は移せるが、接続や権限は個別に再設定が要る。

## 設計のポイント

- 調整済みの指示文を流用し、ナレッジや権限は別途設定する。
- スキルかエージェントかを先に判断する。
- 元エージェントの代表タスクで移行結果を評価する。

## 使いどころ

- Copilotに投資したエージェントを他基盤へ移す場面。
