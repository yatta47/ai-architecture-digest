---
type: guidance
title: 欧州ソブリンクラウドにも通るパーティション対応IaCの4原則
title_original: Building partition-aware infrastructure as code for the AWS European Sovereign Cloud
ai_relevant: false
company: AWS
industry: cross-industry
cloud:
- aws
patterns: []
components: []
outcome:
  type: reliability
source_id: aws-architecture-blog
source_name: AWS Architecture Blog
source_url: https://aws.amazon.com/blogs/architecture/building-partition-aware-infrastructure-as-code-for-the-aws-european-sovereign-cloud/
published_at: '2026-12-23'
---

## 概要

AWS European Sovereign Cloudは商用リージョンとは別のパーティションであり、aws前提のIaCは失敗する。CDK/Terraformの単一コードベースとパイプラインで両方へ展開するための原則と、事前スキャンツールesc-preflightを紹介する。
