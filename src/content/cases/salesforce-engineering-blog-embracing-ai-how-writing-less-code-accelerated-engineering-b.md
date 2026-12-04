---
type: case
title: SalesforceがAIによる生成と模擬通話テストで音声エージェント導入を数か月から数週間に短縮
title_original: 'Embracing AI: How Writing Less Code Accelerated Engineering by 10x'
company: Salesforce
industry: cross-industry
cloud: []
patterns:
- voice-agent
- eval
- ai-agent
- human-in-the-loop
components:
- Agentforce Voice
- Agentforce Testing Center
outcome:
  type: speed
source_id: salesforce-engineering-blog
source_name: Salesforce Engineering Blog
source_url: https://engineering.salesforce.com/embracing-ai-how-writing-less-code-accelerated-engineering-by-10x/
published_at: '2026-12-03'
---

## 概要

Agentforce Voiceの開発で、設定生成、模擬通話テスト、不具合調査にAIを活用した事例。導入サイクルは5〜6か月から数週間になり、稼働顧客は10社未満から130社超に増えた。

## 設計のポイント

- 音声エージェントは文字起こしだけでなく、間、発話品質、割り込み処理を模擬通話で評価する。
- テストシナリオはAIで大量生成し、結果の解釈と出荷判断は人が担う。
- 修正ノウハウは再利用可能なAIスキルに蓄積し、調整と再テストを回す。

## 使いどころ

- 音声エージェントの受け入れテストで手戻りが多いチーム。
- 顧客ごとの設定調整がエンジニアのボトルネックになっている製品組織。
