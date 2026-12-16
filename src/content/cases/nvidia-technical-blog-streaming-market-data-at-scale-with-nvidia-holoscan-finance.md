---
type: guidance
title: GPUで市場データを受信からリスク計算まで流すHoloscan Financeのチュートリアル
title_original: Streaming Market Data at Scale with NVIDIA Holoscan Finance
ai_relevant: false
company: NVIDIA
industry: financial-services
cloud:
- on-prem
patterns: []
components: []
outcome:
  type: speed
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/streaming-market-data-at-scale-with-nvidia-holoscan-finance/
published_at: '2026-12-15'
---

## 概要

NVIDIA Holoscan Financeを使い、合成した株価気配データから変動率・共分散・相関をGPU上でローリング計算するパイプラインを解説する。CPU参照との数値照合と、分析の滞留が取り込みを止めない実行グラフ設計を含む。
