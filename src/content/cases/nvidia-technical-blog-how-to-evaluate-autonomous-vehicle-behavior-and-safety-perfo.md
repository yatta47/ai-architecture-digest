---
type: guidance
title: シミュレーションと推論VLMで自動運転ポリシーの安全性を評価するHalos SAFE
title_original: How to Evaluate Autonomous Vehicle Behavior and Safety Performance with NVIDIA Halos SAFE
company: NVIDIA
industry: manufacturing
cloud: []
patterns:
- eval
- video-intelligence
- human-in-the-loop
components:
- NVIDIA Halos SAFE
- Cosmos 3
- Alpamayo 2 Edge
- AlpaSim
- NVIDIA Omniverse NuRec
outcome:
  type: risk-compliance
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/how-to-evaluate-autonomous-vehicle-behavior-and-safety-performance-with-nvidia-halos-safe/
published_at: '2026-12-10'
---

## 概要

NVIDIA Halos SAFEは、シミュレーションを使って自動運転車の安全性検証を加速するフレームワーク。実映像の危険な挙動を再構成シーンに移植するストレステスト、VLMによる危険挙動の説明とトリアージ、複数データ源を統合する統計的な性能推定の3要素で構成される。

## 設計のポイント

- 同じシーンの危険要素あり・なしを比較して、通常試験では見えない失敗を洗い出す。
- 衝突指標だけでは拾えないニアミスをVLMに説明させ、人がレビューするイベントの優先順位付けに使う。
- 対象ポリシーの少数の試験結果を安価な補助データと制御変量法で組み合わせ、推定の不確実性を下げる。

## 使いどころ

- 自動運転やロボットの安全性検証で試験量がボトルネックになっている開発チーム。
- 大量のシミュレーション結果から人が確認すべき事象を絞り込みたい場面。
