# llm infra repo

このリポジトリは `~/llm` 配下のインフラ定義用です。

## 方針

- `persona-bot/` は独立した別リポジトリとして管理する
- `openclaw/` もこの root Git では追跡しない
- この root リポジトリでは、複数の LLM 関連アプリから共有するインフラ定義だけを管理する

## 管理対象

- `infra/valkey/`: モデル状態管理や軽量キャッシュ用
- `infra/bullmq/`: ジョブキュー、非同期ワーカー制御用
- `infra/qdrant/`: ベクトル検索、長期記憶用
- `infra/postgresql/`: メタデータ、設定、永続状態用

## 管理対象外

- `persona-bot/`
- `openclaw/`

## 補足

`persona-bot` はこの root repo ではなく、個別ディレクトリ内で独立して Git 管理する前提です。
インフラ側の compose、設定、共通運用ドキュメントはこのリポジトリに集約します。
