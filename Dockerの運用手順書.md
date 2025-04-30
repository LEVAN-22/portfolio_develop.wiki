# ガイドライン

ここでは、Dockerを利用する際の運用手順について記載します。<br>
プロジェクトへの参加者は、このガイドラインに従ってDockerを運用してください。<br>
<br>
📌 トラブルや項目の追加などが発生した場合は、積極的に更新をお願いします！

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
docker-compose.yml は、複数のDockerコンテナをまとめて定義・管理するための構成ファイルです。<br>
このファイルを使用することで、アプリケーション全体のサービス（Webサーバー、DB、キャッシュなど）を1つのファイルにまとめて記述し、一括で起動・停止・構成変更が可能になります。<br><br>

主な役割としては以下の通りです：

- **サービス定義**：どのDockerイメージを使うか、どのポートを公開するか、どのボリュームをマウントするかなどを定義します。
- **依存関係の管理**：複数のサービスがある場合に、どの順番で起動するかや、ネットワークでどう接続するかを管理します。
- **環境の一貫性**：開発、ステージング、本番など複数の環境で同じ構成を簡単に再現できます。
</details>

<details>
<summary>Dockerfile について</summary>
<br>
Dockerfile は、Dockerイメージを作成するための設計図となるファイルです。<br>
このファイルには、ベースとなるOSやミドルウェアの選定、アプリケーションのインストール手順、環境設定などが記述されます。<br><br>

通常、1つのサービス（Webアプリ、DB、など）に対して1つの Dockerfile を用意することで、役割ごとの管理がしやすくなります。<br>
これにより、サービスごとの依存関係やビルド設定を明確に分離でき、保守性や可読性が向上します。
</details>

<details>
<summary>php.ini について</summary>
<br>
php.ini は、PHPの動作に関する設定を定義する構成ファイルです。<br>
このファイルを使って、PHPのメモリ制限、アップロードサイズ、タイムゾーン、拡張モジュールの有効化など、さまざまな振る舞いを制御します。<br><br>

この php.ini の設定は、主に大容量ファイルのアップロード対応とCLI環境でのPHP実行パフォーマンス向上を目的としています。<br>
また、変数の解決順序を明示することで、意図しない動作を防ぐ目的もあります。
</details>

## 2. 編集するファイル群

Docker環境を構築・変更・追加する際に、主に編集対象となるファイルは以下の2つです。  
サービスの追加や設定変更などは、これらのファイルを組み合わせて行います。

---

### ① docker-compose.yml

- サービスを追加する場合は、このファイルの `services:` セクションに新たなブロックを追加します。
- ポート番号、ボリューム、環境変数、依存関係（`depends_on`）などの設定を行います。
- 🔁 編集後は、`docker compose up -d` で再反映します。

**編集が必要なケース例：**
- 新しいサービス（mailpitやredisなど）を追加する
- 使用するイメージを変更する（例：PHP7 → PHP8）
- DBを変更する（例：mysql → mariadb）

---

### ② Dockerfile

- 1つのサービスの実行環境（ベースイメージ、ライブラリ、アプリコード）を定義します。
- `docker-compose.yml` の `build:` に紐づけて使用されます。
- アプリケーションの依存パッケージを変更したり、設定ファイルを追加する場合に編集します。
- 🔁 編集後は、`docker compose build --no-cache <サービス名>`で再ビルドします。

**編集が必要なケース例：**
- 使用するPHPバージョンやNode.jsバージョンの変更
- 新たなLinuxパッケージやPHP拡張のインストール
- ユーザー権限や起動コマンドの変更

---

## 3. テスト方法
Docker環境の変更・追加にあたり、全体に影響を及ぼす可能性があるため、念入りに動作テストを行う必要があります。<br>
<br>

主に下記2つの機能を使った動作確認をお願いします。

`2025年 5月1日`時点での大機能まとめ：
1. **バッチ処理**（APIで予約取得、ステータス判定、QRコード生成、メールの送信）

2. **管理者画面での操作**（臨時のQRコード生成、ID検索、メールの再送信）
<br>

動作確認の例: [PR #321](https://github.com/dreamcareer/KUM_Reserve_API/pull/321)<br><br>

# 参考資料

正式のDockerドキュメント（[日本語版](https://docs.docker.jp/)）<br>
<br>
Dockerfileの書き方（[こちら](https://docs.docker.jp/develop/develop-images/dockerfile_best-practices.html)）
