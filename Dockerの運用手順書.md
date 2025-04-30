# ガイドライン

ここでは、Dockerを利用する際の運用手順について記載します。<br>
プロジェクトへの参加者は、このガイドラインに従ってDockerを運用してください。

## 1. 環境前提

- OS：Windows (WSL2) / Linux
- [バックエンド環境構築](https://docs.google.com/presentation/d/14ivMPME3GkslqVF-Bg3fvmO90_QerVaRONz6hrqz8Vo/edit?slide=id.p#slide=id.p) を踏んでいること
- Docker Desktopがインストールされていること
- `.env` ファイルがプロジェクトルートに存在すること

## 2. Dockerに関するディレクトリ構成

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
よく使用するコマンドのみを以下に記載しています。<br>
より詳細な`オプション指定`や`別のコマンド`を使用したい場合は、[コマンドライン](https://docs.docker.jp/engine/reference/index.html)より参照してください。

### イメージの再ビルド
依存関係やソースの変更がある場合に使用します。
```bash
docker compose build --no-cache <サービス名>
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

### コンテナへの接続
コンテナが**起動している場合のみ**実行できます。
```bash
docker compose exec <サービス名> bash
```

### 一覧表示
```bash
docker compose ps -a
```

### ログの確認
サービスごとにログを絞るには`docker compose logs -f <サービス名>`
```bash
docker compose logs -f
```

### コンテナの再起動
設定を変更した場合や、軽微な不具合の解消などに使用します。
```bash
docker compose restart
```

## 4. トラブルシューティング

問題 | 対応方法
-- | --
コンテナが起動しない | docker compose logs でエラー確認
ポートにアクセスできない | docker ps でポート公開確認

## 5. 定期的なメンテナンス
<details>
<summary>未使用コンテナやキャッシュの削除</summary>
```bash
docker system prune -f
```
</details>
 
<details>
<summary>イメージのクリーンアップ</summary>
不要な削除を防ぐため、プロジェクト外のものが影響を受けないよう注意
```bash
docker image prune -f
```
</details>

# Dockerファイルの操作について

## 1. 各ファイルの役割
<details>
<summary>docker-compose.yml について</summary>
コンテナの定義だ。
</details>

<details>
<summary>Dockerfile について</summary>
コンテナの定義だ。
</details>

<details>
<summary>php.ini について</summary>
コンテナの定義だ。
</details>

## 2. 定義の仕方
<details>
<summary>docker-compose.yml について</summary>
コンテナの定義だ。
</details>

<details>
<summary>Dockerfile について</summary>
コンテナの定義だ。
</details>

<details>
<summary>php.ini について</summary>
コンテナの定義だ。
</details>

## 3. テスト方法
参考PR: #321
<details>
<summary>docker-compose.yml について</summary>
コンテナの定義だ。
</details>

<details>
<summary>Dockerfile について</summary>
コンテナの定義だ。
</details>

<details>
<summary>php.ini について</summary>
コンテナの定義だ。
</details>

# 参考資料

[正式のDockerドキュメント（日本語版）](https://docs.docker.jp/)