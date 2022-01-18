<div align="center">
  <img src="https://raw.githubusercontent.com/doccano/doccano/master/docs/images/logo/doccano.png">
</div>

# doccano

doccanoは、オープンソースのアノテーションツールです。テキスト分類、系列ラベリング、系列変換といったタスク向けのアノテーション機能を提供しています。doccanoを使うことで、センチメント分析、固有表現認識、テキスト要約などのためのラベル付きデータを作成できます。プロジェクトを作成し、データをアップロードして、アノテーションを開始するだけです。数時間でデータセットを構築することができます。

## デモ

以下のサイトからデモを試すことができます。

- [doccano/demo](http://doccano.herokuapp.com).

![Demo image](https://raw.githubusercontent.com/doccano/doccano/master/docs/images/demo/demo.gif)

## 機能

- 複数人でのアノテーション
- 多言語サポート
- モバイルサポート
- ダークテーマ
- REST APIのサポート

## 使い方

doccanoのインストール方法には、大きく分けて3つのオプションがあります。

- pip(Python 3.8+)
- Docker
- Docker Compose
  - production
  - development

DockerやDocker Composeを使う場合、以下の依存関係をインストールしておく必要があります。

- [Git](https://git-scm.com)
- [Docker](https://www.docker.com)
- [Docker Compose](https://docs.docker.com/compose)

### pipによるインストール

インストールするためには、以下のコマンドを実行するだけです。

```bash
pip install doccano
```

インストール後は、次のコマンドを実行してdoccanoを立ち上げます。

```bash
# データベースの初期化
doccano init

# スーパーユーザの作成
doccano createuser --username admin --password pass

# Webサーバーの起動
doccano webserver --port 8000
```

また、別のターミナルで次のコマンドを実行します。

```bash
# データのインポート/エクスポート用にタスクキューを起動
doccano task
```

起動したら、ブラウザで<http://127.0.0.1:8000/>にアクセスしましょう。

デフォルトではsqlite3をデータベースとして使っています。PostgreSQLを使いたい場合、次のようにして依存関係を追加します。

```bash
pip install 'doccano[postgresql]'
```

PostgreSQLのユーザ名やパスワードを設定するために、次のような変数を記載した`.env`ファイルを作成します。

```bash
POSTGRES_USER=doccano
POSTGRES_PASSWORD=doccano
POSTGRES_DB=doccano
```

作成したら、Dockerの`--env-file`フラグにファイルのパスを渡します。

```bash
docker run --rm -d \
    -p 5432:5432 \
    -v postgres-data:/var/lib/postgresql/data \
    --env-file .env \
    postgres:13.3-alpine
```

`DATABASE_URL`環境変数を設定します。

```bash
# Please replace each variable.
DATABASE_URL=postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@localhost:5432/${POSTGRES_DB}?sslmode=disable
```

以上で準備は終わりです。前と同じようにコマンドを実行しましょう。

```bash
doccano init
doccano createuser --username admin --password pass
doccano webserver --port 8000

# 別のターミナルで実行
# DATABASE_URLの設定を忘れない
doccano task
```

### Docker

まずは、次のコマンドを実行してDockerコンテナを作成します。

```bash
docker pull doccano/doccano
docker container create --name doccano \
  -e "ADMIN_USERNAME=admin" \
  -e "ADMIN_EMAIL=admin@example.com" \
  -e "ADMIN_PASSWORD=password" \
  -p 8000:8000 doccano/doccano
```

次に、コンテナを起動します。

```bash
docker container start doccano
```

起動したら、ブラウザで<http://127.0.0.1:8000/>へアクセスしましょう。

### Docker Compose

まずは、リポジトリをクローンする必要があります。

```bash
git clone https://github.com/doccano/doccano.git
cd doccano
```

_Windows開発者向けの注意事項:_ 改行コードを正しく処理できるようにgitを設定してください。そうしないと、今後のステップでサービスを実行する際に`status code 127`というエラーが発生する可能性があります。以下の`git config`オプションを指定して実行すると、gitディレクトリが正しく改行文字を処理するようになります。

```bash
git clone https://github.com/doccano/doccano.git --config core.autocrlf=input
```

次に、`.env`ファイルを以下のフォーマットで作成します（詳細は[./config/.env.example](https://github.com/doccano/doccano/blob/master/config/.env.example)を参照）

```plain
# platform settings
ADMIN_USERNAME=admin
ADMIN_PASSWORD=password
ADMIN_EMAIL=admin@example.com

# rabbit mq settings
RABBITMQ_DEFAULT_USER=doccano
RABBITMQ_DEFAULT_PASS=doccano

# database settings
POSTGRES_USER=doccano
POSTGRES_PASSWORD=doccano
POSTGRES_DB=doccano
```

#### Production

Docker Composeで次のコマンドを実行したら、<http://127.0.0.1/>へアクセスします。

```bash
docker-compose -f docker-compose.prod.yml --env-file ./config/.env.example up
```

#### Development

次のコマンドを実行したら、<http://127.0.0.1:3000/>へアクセスします。管理者用サイトを使いたい場合、<http://127.0.0.1:8000/admin/>へアクセスします。

```bash
docker-compose -f docker-compose.dev.yml --env-file ./config/.env.example up
```

doccanoのバックエンドに対するテストコードは次のコマンドで実行できます。

```bash
docker exec doccano_backend_1 python backend/manage.py test api
```

### 1クリックでのデプロイ

以下の環境では、1クリックでのデプロイをサポートしています。

| サービス | ボタン |
|---------|---|
| AWS   | [![AWS CloudFormation Launch Stack SVG Button](https://cdn.rawgit.com/buildkite/cloudformation-launch-stack-button-svg/master/launch-stack.svg)](https://console.aws.amazon.com/cloudformation/home?#/stacks/new?stackName=doccano&templateURL=https://doccano.s3.amazonaws.com/public/cloudformation/template.aws.yaml)  |
| Heroku  | [![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://dashboard.heroku.com/new?template=https%3A%2F%2Fgithub.com%2Fdoccano%2Fdoccano)  |

## FAQ

- [ユーザの作成方法](https://doccano.github.io/doccano/faq/#how-to-create-a-user)
- [ユーザをプロジェクトへ追加する方法](https://doccano.github.io/doccano/faq/#how-to-add-a-user-to-your-project)
- [パスワードの変更方法](https://doccano.github.io/doccano/faq/#how-to-change-the-password)

詳細は[ドキュメント](https://doccano.github.io/doccano/)を御覧ください。

## コントリビューション

他のソフトウェアと同様、doccanoは継続的に開発中です。機能に対する要望がある場合は、その要望を記述したissueを提出してください。また、特定の機能に向けた作業を見たい場合は、それに向けて作業することで、自由に貢献することができます。標準的な手順は、リポジトリをフォークし、機能を追加し、バグを修正し、そしてあなたの変更をメインリポジトリにマージし、次のリリースに含めるようプルリクエストを提出することです。

以下のTipsが参考になることでしょう。

- [Doccanoプロジェクトに貢献する方法](https://github.com/doccano/doccano/wiki/How-to-Contribute-to-Doccano-Project)

## 引用

```tex
@misc{doccano,
  title={{doccano}: Text Annotation Tool for Human},
  url={https://github.com/doccano/doccano},
  note={Software available from https://github.com/doccano/doccano},
  author={
    Hiroki Nakayama and
    Takahiro Kubo and
    Junya Kamura and
    Yasufumi Taniguchi and
    Xu Liang},
  year={2018},
}
```
