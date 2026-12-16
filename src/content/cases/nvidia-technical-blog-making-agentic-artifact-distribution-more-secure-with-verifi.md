---
type: guidance
title: エージェントスキルを署名付きOCIパッケージで検証・配布する
title_original: Making Agentic Artifact Distribution More Secure with Verifiable, OCI-Packaged Skills
company: NVIDIA
industry: cross-industry
cloud: []
patterns:
- ai-agent
- defense-in-depth
- policy-as-code
components:
- NGC Catalog
- NVIDIA Plugin Catalog
- SkillEvaluator
- Agent Package Specification
- cuOpt
outcome:
  type: risk-compliance
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/making-agentic-artifact-distribution-more-secure-with-verifiable-oci-packaged-skills/
published_at: '2026-12-15'
---

## 概要

NVIDIAは評価済みスキルとプラグインに署名を付け、一部はNGC CatalogからOCIパッケージとして配布する。パッケージとスキル双方の署名を検証してコーディングエージェントに導入する手順と、公開仕様Agent Package Specificationを紹介する。

## 設計のポイント

- スキルをバージョン付きOCIアーティファクトにし、承認した版と導入版を一致させる。
- 署名検証（発行者と完全性）と評価結果（挙動の品質）を別の根拠として確認する。
- SBOMやVEX、評価レポートをリリースに紐付ける。
- 閉域では内部レジストリへ署名・検証資材ごと複製し、信頼鍵や依存物もローカルに用意する。

## 使いどころ

- コーディングエージェントのスキル導入を審査する企業のプラットフォーム担当。
- 規制業界や閉域環境でエージェント資産を配布したいチーム。
