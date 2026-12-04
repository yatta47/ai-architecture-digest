---
type: guidance
title: CUDA TileカーネルからSIMTライブラリを直接呼び出すTile/SIMT相互運用
title_original: Combine Tile Code and SIMT Library Calls in One Kernel with NVIDIA CUDA Tile
ai_relevant: false
company: NVIDIA
industry: cross-industry
cloud:
- on-prem
patterns: []
components: []
outcome:
  type: speed
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/combine-tile-code-and-simt-library-calls-in-one-kernel-with-nvidia-cuda-tile/
published_at: '2026-12-03'
---

## 概要

CUDA 13.5のプレビュー機能により、タイルカーネルからSIMTライブラリのデバイス関数を呼び出せるようになり、グローバルメモリ経由の中間データ交換を省ける。分散3D FFTや表面再構成の例で使い方を示す。
