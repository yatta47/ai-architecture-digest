---
type: guidance
title: 長時間動くシミュレーションエージェントを隔離・追跡・耐久化する参照構成
title_original: Controlling and Tracing Durable Simulation Agents with OpenShell and NVIDIA NeMo Relay
company: NVIDIA
industry: cross-industry
cloud: []
patterns:
- ai-agent
- guardrails
- human-in-the-loop
- defense-in-depth
components:
- OpenShell
- NVIDIA NeMo Relay
- Temporal
- NVIDIA Isaac Sim
- NVIDIA Nemotron
- NVIDIA NIM
- OpenUSD
outcome:
  type: reliability
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/controlling-and-tracing-durable-simulation-agents-with-nvidia-openshell-and-nvidia-nemo-relay/
published_at: '2026-12-17'
---

## 概要

倉庫レイアウトを生成するエージェントを例に、モデルが書いたコードをサンドボックスに閉じ込め、全呼び出しを記録し、中断後も再開できる構成を解説している。生成結果はエージェント自身ではなくシミュレーターが検証する。

## 設計のポイント

- モデル生成コードを実行するサンドボックスはネットワーク規則を持たせず、認証情報は外側で注入する。
- エージェントループを耐久ワークフローにし、人の承認も履歴に残してサンドボックス再作成後に引き継ぐ。
- 生成物の合否は物理シミュレーションなど独立した検証器に判定させる。
- 各種ログと成果物を共通の実行IDで結び、変更からモデル呼び出しまで追えるようにする。

## 使いどころ

- 数時間から数日動くエージェントを設計する開発者に向く。
- ロボットセルや製造ラインなど監査可能性が必要なフィジカルAIに使える。
