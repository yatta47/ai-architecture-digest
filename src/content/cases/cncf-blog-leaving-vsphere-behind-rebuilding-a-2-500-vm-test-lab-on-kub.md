---
type: case
title: 約2,500台のテストVMをvSphereからKubeVirtへ移行し、仮想BMCで既存のIPMI運用を維持
title_original: 'Leaving vSphere behind: Rebuilding a 2,500 VM test lab on KubeVirt with KubeVirtBMC'
ai_relevant: false
industry: cross-industry
cloud:
- on-prem
patterns: []
components: []
outcome:
  type: cost
source_id: cncf-blog
source_name: CNCF Blog
source_url: https://www.cncf.io/blog/2026/11/30/leaving-vsphere-behind-rebuilding-a-2500-vm-test-lab-on-kubevirt-with-kubevirtbmc/
published_at: '2026-11-30'
---

## 概要

vSphereのライセンスがサブスクリプション化されたことを受け、ある組織（匿名）が約300ホスト・約2,500台のテストVMをKubeVirt上へバッチ単位でインプレース移行した事例。ForkliftでVMとディスクを移し、KubeVirtBMCがVMごとの仮想BMCを提供することで、Metal3によるIPMIプロビジョニングは接続先と認証情報の変更だけで継続できる。
