---
type: case
title: バレエ公演の舞台映像からAIが音声解説を生成するアクセシビリティ支援
title_original: 'AI on pointe: How Dutch National Opera & Ballet is aiming to help more people experience the magic of Swan
  Lake'
company: Dutch National Opera & Ballet
industry: media
cloud:
- azure
patterns:
- video-intelligence
- human-in-the-loop
components:
- Azure OpenAI
- Microsoft Foundry
- Azure Speech
outcome:
  type: quality
source_id: microsoft-source
source_name: Microsoft Source
source_url: https://news.microsoft.com/source/emea/features/ai-on-pointe-how-dutch-national-opera-ballet-is-aiming-to-help-more-people-experience-the-magic-of-swan-lake/
published_at: '2026-12-10'
---

## 概要

オランダ国立オペラ・バレエはAxiansおよびMicrosoftと協力し、視覚障害のある観客向けにバレエの動き・舞台装置・衣装をAIで音声解説する仕組みを検証している。参照映像からサンプリングしたフレームをAzure OpenAIのモデルで解析して解説文を作り、Azure Speechで音声化する。

## 設計のポイント

- 参照映像のフレーム時刻に解説文を対応付け、読み上げ音声が許された時間枠に収まるかを確認する。
- フレームのサンプリング間隔は動きの多い場面で密に、少ない場面で疎にする。
- 声・読み上げ速度・語り口は当事者へのインタビューとテストで調整する。

## 使いどころ

- 言葉の無い舞台芸術に音声解説を提供したい劇場・文化施設。
- 映像から尺の制約に合うナレーションを生成したいメディア制作者。
