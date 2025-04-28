# Docker運用手順

ここでは、Dockerを利用する際の運用手順について記載します。<br>
プロジェクトへの参加者は、このガイドラインに従ってDockerを運用してください。

## 1. 環境前提

- OS：Windows (WSL2) / Linux
- Docker Desktop（またはDocker Engine）がインストールされていること
- Docker：バージョン 24.x 以上
- Docker Compose：v2.x 系（`docker compose` コマンド利用）
- docker / docker-compose コマンドが使用可能であること
- `.env` ファイルがプロジェクトルートに存在すること

## 2. Docker関連のディレクトリ構成

```
KUM_Project/
    ├─ docker/
    │   ├── laravel/
    │   │       ├── Dockerfile
    │   │       └── php.ini
    │   ├── node/
    │   │     └── Dockerfile
    │   └── stubs/  
    │         └── // 6ファイルの参考テンプレが格納
    ├── .env
    ├── .gitignore
    ├── docker-compose.yml
    ├── package-lock.json
    ├── package.json
    └── vite.config.js
```

## 3. 基本操作

### イメージの再ビルド
依存関係やソースの変更がある場合に使用します。
```bash
docker compose build --no-cache
```

### コンテナの起動
バックグラウンドで**すべてのサービス**が起動します。
```bash
docker compose up -d
```

### コンテナの停止
```bash
docker compose down
```

### コンテナの再起動
設定を変更した場合や、軽微な不具合の解消などに使用します。
```bash
docker compose restart
```

### コンテナへの接続
```bash
docker compose exec <サービス名> bash
```

### 一覧表示
```bash
docker compose ps -a
```

### ログの確認
サービスごとにログを絞るには`docker compose logs -f サービス名`
```bash
docker compose logs -f
```

## 4. トラブルシューティング

問題 | 対応方法
-- | --
コンテナが起動しない | docker compose logs でエラー確認
ポートにアクセスできない | docker ps でポート公開確認

## 5. 定期的なメンテナンス

### 未使用コンテナやキャッシュの削除
```bash
docker system prune -f
```

### イメージのクリーンアップ
不要な削除を防ぐため、プロジェクト外のものが影響を受けないよう注意
```bash
docker image prune -f
```

# 参考

Docker公式ドキュメント