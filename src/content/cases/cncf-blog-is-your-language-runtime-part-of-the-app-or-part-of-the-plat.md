---
type: guidance
title: 言語ランタイムをKubernetesで配布する3パターン
title_original: Is your language runtime part of the app or part of the platform?
ai_relevant: false
industry: cross-industry
cloud: []
patterns: []
components: []
outcome:
  type: risk-compliance
source_id: cncf-blog
source_name: CNCF Blog
source_url: https://www.cncf.io/blog/2026/12/08/is-your-language-runtime-part-of-the-app-or-part-of-the-platform/
published_at: '2026-12-08'
---

## 概要

言語ランタイムをアプリイメージに含める方式、image volumeで分離する方式、containerd shimでノード常駐させる方式の3つを比較した。CVE対応の速さと統制の取りやすさで選ぶ指針を示す。
