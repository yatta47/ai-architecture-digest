---
type: guidance
title: 推論型VLAモデルをロボットや不整地走行へ適応させるレシピ
title_original: Enable Reasoning-Based Robotic Navigation with NVIDIA Alpamayo
company: NVIDIA
industry: manufacturing
cloud: []
patterns:
- fine-tuning
- inference-optimization
- eval
components:
- NVIDIA Alpamayo 2 Edge
- Cosmos 3 Edge
- NVIDIA Jetson Thor
- NVIDIA Isaac Sim
outcome:
  type: quality
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/enable-reasoning-based-robotic-navigation-with-nvidia-alpamayo/
published_at: '2026-12-03'
---

## 概要

NVIDIAが、乗用車向けのAlpamayoを人型ロボットやオフロード車両などへ広げる20億パラメータのVLAモデルと事後学習レシピを紹介。カメラ映像と自然言語指示からウェイポイントを予測し、SFTやMoEで機体・環境ごとに適応させる。

## 設計のポイント

- モデルはウェイポイント予測に絞り、実際の動作は別の全身制御器やモーションコントローラに任せて機体差を吸収する。
- カメラ構成・動特性・タスクの違いは、対象機体の実演データによるSFTで吸収し、閉ループシミュレーションで前後比較する。
- ドメイン特化エキスパートをベースモデルと学習型ルータで束ねるMoEにし、不整地の精度向上と舗装路の精度を両立させる。

## 使いどころ

- 自動運転向けモデルを人型ロボットやAMR、産業車両へ転用したいロボティクス開発者。
- 鉱山などの不整地向けに少量のシナリオで走行モデルを適応させたい場面。
