---
type: guidance
title: コーディングエージェントでMIP求解アルゴリズムを自動探索するcuOptスキル
title_original: Discover Reusable MIP Algorithms with Coding Agents and NVIDIA cuOpt
company: NVIDIA
industry: cross-industry
cloud: []
patterns:
- ai-agent
- parallel-execution
- eval
components:
- NVIDIA cuOpt
- Claude Code
- Codex
- NVIDIA H100
- FrontierOR
outcome:
  type: quality
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/discover-reusable-mip-algorithms-with-coding-agents-and-nvidia-cuopt/
published_at: '2026-12-11'
---

## 概要

cuopt-mip-algorithm-discoveryスキルを使い、コーディングエージェントが混合整数計画の定式化、パラメータ調整、独自ヒューリスティクスを実験ループで探索する手順の解説。生産計画の例では3時間の探索で、ホールドアウト4インスタンスの平均最適性ギャップをデフォルト設定比で100倍超縮小し0.67%にした。

## 設計のポイント

- 開発用インスタンスと、探索ループの外に置いたホールドアウトインスタンスを分け、得られたアルゴリズムが汎化するかを検証する。
- 仮説、スクリプト作成、評価、分析を1実験として繰り返し、ギャップや双対境界をダッシュボードで追跡する。
- 研究予算（時間）、ハードウェア、インスタンスごとの制限時間を入力として固定し、実際の本番条件に合わせたプログラムを得る。
- 複数GPUで評価を並列に走らせて実験数を増やす。

## 使いどころ

- 定期的に同種の最適化問題を解く生産計画やスケジューリングの業務。
- ソルバ設定のチューニングを人手で行っていて、自動化したいチーム。
