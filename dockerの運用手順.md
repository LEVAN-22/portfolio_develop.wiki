# Docker運用手順

ここでは、Dockerを利用する際の運用手順について記載します。

## 環境前提

- OS：Windows (WSL2) / Linux
- Docker：バージョン 24.x 以上
- Docker Compose：v2.x 系（`docker compose` コマンド利用）
- `.env` ファイルがプロジェクトルートに存在すること

## 基本操作

### コンテナの起動
```bash
docker compose up -d
```

### コンテナの停止
```bash
docker compose down
```

### コンテナの再起動
```bash
docker compose restart
```