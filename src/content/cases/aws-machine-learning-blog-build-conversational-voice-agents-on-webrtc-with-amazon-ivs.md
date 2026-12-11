---
type: guidance
title: WebRTCとNova 2.5 Sonicで低遅延の音声エージェントを作る
title_original: Build conversational voice agents on WebRTC with Amazon IVS
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- voice-agent
- realtime-transcription
components:
- Amazon IVS
- Amazon Nova 2.5 Sonic
- WebRTC
- Go
outcome:
  type: quality
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/build-conversational-voice-agents-on-webrtc-with-amazon-ivs/
published_at: '2026-12-10'
---

## 概要

Amazon IVSのWebRTC基盤とAmazon Nova 2.5 Sonicを使い、サーバー側のGoサービスがユーザーの音声を受けてモデルに流し、応答音声を返す音声エージェントの構築手順。WebSocket(TCP)の遅延滞留に対しWebRTC(UDP)が自然な会話を保てる点を説明する。

## 設計のポイント

- ユーザー側の区間はWebRTC、サーバー間は順序保証のあるWebSocketと使い分ける。
- Broadcast SDK for LinuxでサーバーのエージェントをユーザーのWebRTCセッションに参加させる。
- メディア転送をIVSに任せ、アプリは会話ロジックに集中する。

## 使いどころ

- パケットロスのあるモバイル回線での音声エージェント。
- コンタクトセンターや予約変更など即応性が重要な対話。
- 音声AIのトランスポート選定時の判断材料。
