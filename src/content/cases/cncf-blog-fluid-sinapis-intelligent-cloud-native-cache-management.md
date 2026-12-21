---
type: case
title: LLMエージェントでKubernetes上の分散キャッシュ（Fluid）を自律運用するFluid-Sinapis
title_original: 'Fluid-Sinapis: Intelligent Cloud-Native Cache Management'
company: Fluid Project (CNCF)
industry: cross-industry
cloud:
- on-prem
patterns:
- ai-agent
- decision-execution
- human-in-the-loop
- cost-optimization
components:
- Fluid
- Kubernetes
- Prometheus
- Alluxio
- JuiceFS
- DeepSeek
- GLM
- SinapisAI
outcome:
  type: cost
source_id: cncf-blog
source_name: CNCF Blog
source_url: https://www.cncf.io/blog/2026/12/21/fluid-sinapis-intelligent-cloud-native-cache-management/
published_at: '2026-12-21'
---

## 概要

Fluidのキャッシュ管理を、人手やルールベースのスケーリングから、LLMエージェントによる「自律的な認識→判断→実行」へ移行するシステム。Fluid・Kubernetes・業務システムのメトリクスをPrometheusに集約し、モデルが実行計画を作り、別途レビューしたうえでFluid Skillsを実行する。

## 設計のポイント

- コレクタをプラグイン化し、書き込みはコレクタ、読み取りはエージェントに分けてPrometheusで疎結合にしている。
- 1ラウンドを「メトリクス取得→推論で計画生成→独立レビュー→実行→結果記録」の固定手順にし、途中で失敗したら後続の操作を止める。
- 拡張・ウォーミング・削除・縮小の4つのポリシーをSkillとして持ち、モデルが状況に応じて必要なものだけを読み込む。
- 利用モデルを段階ごとに差し替えられ、DeepSeekやGLMなど外部LLMを使える。

## 使いどころ

- トラフィックのピークと谷に合わせてキャッシュ容量を増減したい、大規模モデル配信や学習の基盤チーム。
- キャッシュ破綻やリソースの遊休を、運用者の経験に頼らず減らしたいチーム。
- 自律的な運用エージェントに計画レビューと停止条件を組み込む設計を探している人。
