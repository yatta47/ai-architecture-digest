---
type: announcement
title: コドン単位のRNA基盤モデルCodonFM 5Bで発現最適化と変異影響予測
title_original: Boost protein expression and predict variant effects with CodonFM 5B
company: NVIDIA
industry: healthcare
cloud: []
patterns:
- fine-tuning
- eval
components:
- CodonFM-5B
- CodonFM-5B-CDWT
- NVIDIA BioNeMo
- NVIDIA Parabricks
- Hugging Face
outcome:
  type: quality
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/boost-protein-expression-and-predict-variant-effects-with-codonfm-5b/
published_at: '2026-12-01'
---

## 概要

NVIDIAがコドンを単位にトークン化する50億パラメータのRNA基盤モデルを追加公開した。治療用RNAのコドン最適化と、同義変異の病原性の優先順位付けを支援する。

## 設計のポイント

- アミノ酸でなくコドン単位でトークン化し、同義配列の違いという情報を保持する。
- 実験で試せる配列数は限られるため、モデルのスコアで候補を絞ってから実験室で検証する。

## 使いどころ

- 治療用RNAやワクチンの配列設計を行う研究者。
- 同義変異のうち機能評価すべきものを絞り込みたいゲノミクス研究。
