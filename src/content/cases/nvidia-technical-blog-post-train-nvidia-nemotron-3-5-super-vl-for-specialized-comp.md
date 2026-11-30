---
type: guidance
title: ブラウザ操作エージェントを検証可能な報酬の強化学習で業務フロー向けに調整する手順
title_original: Post-Train NVIDIA Nemotron 3.5 Super VL for Specialized Computer-Use Agents
company: NVIDIA
industry: cross-industry
cloud: []
patterns:
- reinforcement-learning
- fine-tuning
- ai-agent
- eval
components:
- NVIDIA Nemotron 3.5 Super VL
- NeMo Gym
- NeMo RL
outcome:
  type: quality
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/post-train-nvidia-nemotron-3-5-super-vl-for-specialized-computer-use-agents/
published_at: '2026-11-30'
---

## 概要

マルチモーダルモデル Nemotron 3.5 Super VL を、NeMo Gym の実行・検証環境と NeMo RL の GRPO 学習でサポート依頼登録のブラウザ操作に特化させるチュートリアル。学習に使わなかった20件の評価タスクで成功率が50%から85%に向上し、新たに7件成功して後退は0件だった。

## 設計のポイント

- モデル・環境（タスク、状態、ツール、検証器）・学習器の役割を分離し、試行をそのまま実行して採点できる形にする。
- 学習前に既知の成功と失敗の操作列を流し、アプリのリセット、検証器のスコア、画像リサイズ後の座標対応を確認する。
- 近似重複が分割をまたがないよう関連レコードやタスク派生をまとめて train/validation/test に分け、test は最終比較専用にする。
- 成功率だけでなくロールアウトを前後比較し、どの操作（例: 優先度の設定）が変わったかを確認する。

## 使いどころ

- 画面操作型エージェントを自社の定型業務に適応させたいチーム。
- 成否をアプリ状態で機械判定できる業務で、学習の効果を測定しながら改善したい場面。
