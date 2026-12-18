---
type: guidance
title: 判定特化モデルNemotron 3.5 Decisionの業務向けファインチューニング
title_original: Fine-Tune NVIDIA Nemotron 3.5 Decision with PyTorch
company: NVIDIA
industry: cross-industry
cloud: []
patterns:
- fine-tuning
- decision-execution
- eval
components:
- NVIDIA Nemotron 3.5 Decision
- NVIDIA Nemotron 3 Super
- PyTorch
- NVIDIA GB200 NVL72
outcome:
  type: quality
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/fine-tune-nvidia-nemotron-3-5-decision-with-pytorch/
published_at: '2026-12-17'
---

## 概要

80億パラメータの判定モデルを、LoRAまたはフルファインチューニングで独自の分類体系に適応させる手順を示している。金融見出しの例では、1エポックでテスト精度が54.9%から91%超に向上した。

## 設計のポイント

- 大型モデルで参照ラベルを作り、小型の判定モデルへ蒸留する。
- 学習前にベースラインを測り、設定選びは検証セット、最終比較はテストセットに限る。
- 精度に加えて確率の較正誤差も評価する。

## 使いどころ

- 独自の分類体系でのイベントタグ付けを低コスト化したい金融データチーム。
- 大型LLMで行っている分類を小型モデルへ置き換えたい場面。
