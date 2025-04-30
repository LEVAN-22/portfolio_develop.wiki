# ガイドライン

ここでは、Dockerを利用する際の運用手順について記載します。<br>
プロジェクトへの参加者は、このガイドラインに従ってDockerを運用してください。<br>
<br>
※エラー対応や追加項目などが発生した場合は、積極的に更新をお願いします。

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
<details>
<summary>コンテナが起動しない</summary>
<br>
対応方法： docker compose logs でエラー確認
</details>

<details>
<summary>ポートにアクセスできない</summary>
<br>
対応方法： docker ps でポート公開確認
</details>

## 5. 定期的なメンテナンス
<details>
<summary>未使用コンテナやキャッシュの削除</summary>
<br>
docker system prune -f
</details>
 
<details>
<summary>イメージのクリーンアップ</summary>
<br>
不要な削除を防ぐため、プロジェクト外のものが影響を受けないよう注意
<br>
docker image prune -f
</details>

# Dockerファイルの操作について

## 1. 各ファイルの役割
<details>
<summary>docker-compose.yml について</summary>
<br>
コンテナの定義だ。
</details>

<details>
<summary>Dockerfile について</summary>
<br>
コンテナの定義だ。
</details>

<details>
<summary>php.ini について</summary>
<br>
コンテナの定義だ。
</details>

## 2. 定義の仕方
<details>
<summary>docker-compose.yml について</summary>
<br>
コンテナの定義だ。
</details>

<details>
<summary>Dockerfile について</summary>
<br>
コンテナの定義だ。
</details>

<details>
<summary>php.ini について</summary>
<br>
コンテナの定義だ。
</details>

## 3. テスト方法
場合によっては、全体に影響を及ぼすほどの重要な環境改善のため、念入りに動作テストを行う必要があります。<br><br>
参考: [PR #321](https://github.com/dreamcareer/KUM_Reserve_API/pull/321)

<br>

2025年 5月1日時点での大機能まとめ：
1. バッチ処理（APIで予約取得、ステータス判定、QRコード生成、メールの送信）
2. 管理者画面での操作（ID検索、メールの再送信）

<br>

<details>
<summary>バッチ処理</summary>
<br>
コンテナの定義だ。
</details>

<details>
<summary>管理者画面</summary>
<br>
コンテナの定義だ。
</details>

# 参考資料

[正式のDockerドキュメント（日本語版）](https://docs.docker.jp/)
