# 画面設計

## top
<img src="./layout-design-img/top-page.png" width="400px">

### ボタン一覧と遷移先
* ロゴ
  * top
* 検索ボタン
  * search_result
* 投稿ボタン
  * post_request
* ログインボタン
  * 非ログイン時　→　twitter連携ログインページ
  * ログイン時　→　user_page
* カテゴリ、ランキング、リクエスト一覧等リンク
  * search_result

## post_request
<img src="./layout-design-img/post.png" width="400px">

### ボタン一覧と遷移先
* ロゴ
  * top
* 検索ボタン
  * search_result
* 投稿ボタン
  * review_request
* ログインボタン(ログインしないとレビューリクエストを投稿できない仕様のためログインではなくマイページに要変更)
  * user_page
* free/limited
  * free:誰でもレビューを投稿できる limited:ログインユーザーからのみレビュー受付
  

## review_request
<img src="./layout-design-img/request.png" width="400px">

### ボタン一覧と遷移先・機能
* ロゴ
  * top
* 検索ボタン
  * search_result
* ヘッダー投稿ボタン
  * post_request
* ログインボタン
  * 非ログイン時　→　twitter連携ログインページ
  * ログイン時　→　user_page
* タグ（最大10件）
  * タグを編集（追加、削除）する
    * 各タグクリック→search_result
* 下部投稿ボタン
  * レスポンスレビューの投稿
* 各投稿のユーザーアイコン・アカウント名
  * user_page

### ログイン時のみ可能

* ブックマークボタン
  * レビューリクエストをブックマークに登録
* いいね！ボタン
  * レスポンスレビュー（レビューリクエストにぶら下がっているレビューたち）にいいねを付与

### レビューリクエスト投稿主（以下リクエスト主）のみ可能

* 任意のタグを固定する
  * チェックを入れるとそのタグは他ユーザーが変更できないようにできる
* 推しレビューボタン（各レビューにボタンを配置）
  * そのレビューを推しレビュー（ベストアンサーのようなもの）に設定
* 編集ボタンを押した後の機能
  * リクエストへの追記(回数制限あり）
  * free/limited/frozenの状態変更
    * free:誰でもレビューを投稿できる limited:ログインユーザーからのみ frozen:誰もレビューできない
  

## search_result
<img src="./layout-design-img/search-result.png" width="400px">

### ボタン一覧と遷移先
* ロゴ
  * top
* 検索ボタン
  * search_result
* ヘッダー投稿ボタン
  * post_request
* ログインボタン
  * 非ログイン時　→　twitter連携ログインページ
  * ログイン時　→　user_page
* レビューリクエストカード（各検索結果）
  * review_request
* レビューリクエストカードのユーザーアイコン・ユーザー名
  * user_page

### ログイン時のみ可能

* ブックマークボタン
  * レビューリクエストをブックマークに登録

## user_page
<img src="./layout-design-img/user.png" width="400px">

### ボタン一覧と遷移先
* ロゴ
  * top
* 検索ボタン
  * search_result
* ヘッダー投稿ボタン
  * post_request
* 編集ボタン
  * 名前、アイコンの編集
* 投稿したリクエストタブ
  * 投稿したリクエスト一覧
    * 各review_request
* ブックマークタブ
  * ブックマークしたリクエスト一覧
    * 各review_request

# 画面遷移

<img src="./layout-design-img/page-diagram.png" width="400px">

[画面遷移図](./binary/page-diagram.odp)
