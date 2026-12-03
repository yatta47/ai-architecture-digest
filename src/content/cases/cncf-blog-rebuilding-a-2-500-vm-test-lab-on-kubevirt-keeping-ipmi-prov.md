---
type: case
title: 2,500台のテスト用VMをIPMI運用を変えずにvSphereからKubeVirtへ移行
title_original: Rebuilding a 2,500-VM test lab on KubeVirt, keeping IPMI provisioning
ai_relevant: false
industry: other
cloud:
- on-prem
patterns: []
components: []
outcome:
  type: reliability
source_id: cncf-blog
source_name: CNCF Blog
source_url: https://www.cncf.io/blog/2026/12/03/rebuilding-2500-vm-test-lab-on-kubevirt/
published_at: '2026-12-03'
---

## 概要

匿名の大規模エンジニアリング組織が、約300ホスト・約2,500台のテストVMをvSphereからKubernetes上のKubeVirtへ移行した事例。ForkliftでVMを移し、KubeVirtBMCで仮想BMCを再現することで、Metal3によるIPMIでの管理手順を維持したまま段階的に切り替えた。
