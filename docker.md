# dockerについて

dockerについて順を追って、ざっくりと説明していきます。  
足りなかったら所は補足説明しますのでご連絡ください。（それも追記しておくので）

Docker周りの話をちゃんと聞きたくなったら下記分かりやすかったので参考文献として載せておきますね。  
[参考文献](https://www.slideshare.net/zembutsu/docker-compose-guidebook)

## なぜdockerを使うことにメリットがあったのか

今回のプロジェクトで言えば、可搬性がよいから採用しました。  
一度作ってしまえば、コンテナ系のVPS(例えば、Kagoya VPSのOpen VZ)以外で動作可能、構築も簡単。  

他にどんな方法があったのか？と問われると

- ローカル開発環境ではVMまたはローカルにインストール、VPS上のLinuxにそのまま手でちくちく構築
- Ansible等のオーケストラレーションツールを使用してローカル・検証・本番サーバーの構築

dockerを使うと、規模にもよりますが、検証・本番となっても同様の環境での運用が可能。（とはいえ、本番はデータのバックアップとかもあるから一概に同じとはならないのだろうけど）

## dockerとは

すべての依存関係をパッケージ化して、コンテナとして動かす。  

パッケージ化：LinuxファイルシステムをDockerイメージとして固めること
コンテナ：上記のDockerイメージを固めること

つまりコンテナを展開したらCo-review環境が出来上がる。

## docker-composeとは

[#dockerとは](#dockerとは)で話しているdockerを、複数のコンテナから成るサービスを構築・実行する手順を自動的にし、管理を容易にする機能です。  
dockerを作成する際には1コンテナあたり1サービスが基本なので、これらを手動ですべて操作しようとすると手間がかかるのでdocker-composeを使用します。

## docker-composeをco-reviewで使用するために

最初にdocker環境をインストール。  
Mac,Win：[docker for desktop](https://www.docker.com/products/docker-desktop)  
Linux:[docker](https://docs.docker.com/engine/install/#server) / [docker-compose](https://docs.docker.com/compose/install/)

下記に起動までの手順を記載しています。

[README.md](https://github.com/kotarou1192/Co-review/blob/feature/add-docker-compose/README.md#on-docker-compose)

ただ、開発のシチュエーションでは下記以外の操作も行うはずなので、その方法を記述します。

### appだけ再起動したい(コード書き換えた時とか)

```shell
$ docker-compose restart app
```

### 一度初期化したい

```shell
$ docker-compose down
$ docker volume ls
DRIVER              VOLUME NAME
local               co-review_bundle_data
local               co-review_mariadb_data
local               co-review_pgadmin_data
local               co-review_postgresql_data
local               co-review_tmp_data
$ docker volume rm co-review_bundle_data co-review_mariadb_data co-review_pgadmin_data co-review_postgresql_data co-review_tmp_data
$ docker-compose up -d web # これで諸々起動する
```

### Railsのコマンドを使用したい

例としてコントローラを生成するジェネレータを例にとります。

```shell
$ docker-compose run --entrypoint="" --rm app bundle exec rails generate controller Users new
```

### RuboCopを動かしたい

これに関しては、現段階は使わないけど。

```shell
$ docker-compose run --entrypoint="" --rm app bundle exec rubocop
```

### 各コンテナが出力しているLogが見たい

```shell
$ docker-compose logs -f 
```
