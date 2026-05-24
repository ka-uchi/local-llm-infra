# infra

共有インフラ定義をまとめるディレクトリです。

## 構成

- `valkey/`: 状態管理、軽量キャッシュ
- `bullmq/`: キューイングとワーカー制御の設計置き場
- `qdrant/`: ベクトル DB
- `postgresql/`: 永続データストア
- `compose.yaml`: ローカル開発用の共通インフラ起動定義

## 起動

1. `infra/.env.example` を元に `infra/.env` を作る
2. `~/llm/infra` で以下を実行する

```bash
docker compose up -d
```

## 補足

BullMQ は単体のサーバー製品ではなく、Valkey / Redis をバックエンドに使う Node.js ライブラリです。
そのため `compose.yaml` では BullMQ 専用コンテナは立てず、`valkey` を共通基盤として提供します。
ジョブワーカー本体は今後、別リポジトリまたは `infra/bullmq/` 配下のアプリ実装として追加します。
