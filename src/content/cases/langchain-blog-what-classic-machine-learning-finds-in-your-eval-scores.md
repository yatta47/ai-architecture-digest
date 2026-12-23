---
type: guidance
title: 評価スコアから代理MLモデルを学習しエージェントと評価器の癖を分析する
title_original: What classic machine learning finds in your eval scores
company: LangChain
industry: cross-industry
cloud: []
patterns:
- eval
- llmops
- ai-agent
components:
- LangSmith
- Chat LangChain
outcome:
  type: quality
source_id: langchain-blog
source_name: LangChain Blog
source_url: https://www.langchain.com/blog/machine-learning-eval-scores
published_at: '2026-12-23'
---

## 概要

LangChainが、蓄積した評価スコアを教師データに、トレースの特徴量から評価器の判定を予測する勾配ブースティングなどの代理モデルを学習する手法を紹介した。特徴量の寄与を読むことで、試す価値のある改善点や評価器の不備が見つかる。

## 設計のポイント

- ツール呼び出し数やエラー数などLLMを使わずに得られる特徴量でトレースを数値化する。
- 評価器ごとに代理モデルを作り、重要度、応答曲線、SHAPで判定の要因を読む。
- 得られるのは相関なので、変更は出荷前にゴールデンデータセットで検証する。

## 使いどころ

- 本番トレースの一部だけを採点しているエージェント運用チーム。
- LLM評価器がエラー終了を合格にするなどの盲点を洗い出したい場合。
