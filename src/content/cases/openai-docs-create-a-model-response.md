---
type: guidance
title: OpenAI Responses APIのモデル応答生成リファレンス
title_original: Create a model response
company: OpenAI
industry: cross-industry
cloud: []
patterns:
- ai-agent
- rag
components:
- OpenAI Responses API
- File Search
- Web Search
outcome:
  type: productivity
source_id: openai-docs
source_name: OpenAI Docs
source_url: https://developers.openai.com/api/reference/resources/responses/methods/create
published_at: '2025-07-21'
---

## 概要

OpenAIのPOST /responsesエンドポイントのAPIリファレンス。テキスト・画像・ファイルを入力にテキストやJSONを生成でき、独自関数の呼び出しや、Web検索・ファイル検索などの組み込みツールも利用できる。

## 設計のポイント

- 自前データの参照は、ベクトルストアを指定する組み込みのfile_searchツールで実現できる。
- ファイル検索の回答に付くfile_citation注釈で、根拠となるファイルを示す。
- usageの入力・キャッシュ・推論トークン内訳を記録してコストを把握する。

## 使いどころ

- Responses APIでツール利用やファイル入力を実装する開発者。
- 検索基盤を自作せずに文書参照型の応答を作りたい場面。
