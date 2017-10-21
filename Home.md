# モデル設計

[[DBのデータ型について]] はこちらを参照。

Railsのテーブル作成機能を利用するので、全てのテーブルに下記のカラムが追加で定義される。

| name       | type     | note         |
| ----       | ----     | ----         |
| id         | int      |              |
| created_at | datetime | 作成された日時 |
| updated_at | datetime | 更新された日時 |

## アカウント

| name | type | note |
| ---- | ---- | ---- |
| メールアドレス | string ||
| パスワード | string | ハッシュ化された文字列(digest) |
| ロール | int | ホストorゲストor管理者 |

## ホスト

| name | type | note |
| ---- | ---- | ---- |
| アカウント | reference ||
| 名前 | string ||
| 住所 | reference ||
| 決済トークン | string | 決済APIについて調査(あとで) |

## 部屋

| name | type | note |
| ---- | ---- | ---- |
| 名前 | string |     |
| ホスト | reference ||
| 説明 | text | 省略可 |
| 住所 | reference ||
| ピアノ有無 | bool ||

とりあえず部屋のアピールポイントとして「ピアノ有無」を入れたが、他にも考えられる

## 演奏者

| name | type | note |
| ---- | ---- | ---- |
| アカウント | reference ||
| 住所 | reference ||
| 決済トークン | string ||

## 都道府県

| name | type | note |
| ---- | ---- | ---- |
| 名前 | string ||

## 住所

| name | type | note |
| ---- | ---- | ---- |
| 郵便番号 | string ||
| 都道府県 | reference ||
| 市区町村 | string | 自由入力 |
| 詳細住所 | string ||

## プラン

| name | type | note |
| ---- | ---- | ---- |
| 名前 | string |    |
| 部屋 | reference ||
| 時間 | int | 単位は hour |
| 価格 | int ||
| 説明 | text | 省略可 |

「4時間2000円」「8時間3000円(割引)」などを想定

## 予約

| name | type | note |
| ---- | ---- | ---- |
| プラン | reference | 情報を持つだけ |
| 部屋 | reference | 主にこれを参照 |
| ゲスト | reference ||
| 開始時刻 | datetime ||
| 終了時刻 | datetime ||
| ステータス | integer | 後述 |

- ステータス
  - 最初
  - 調整中: ホストが確認したら自動的に変更 / 確定後に演奏者側がここに戻す
  - 確定: UIを用意
  - 取り消し: 演奏者側がここに戻す
- 時間帯が被ることはできない
- 空き時間が一発で分かるようにUI工夫したい

## メッセージ

| name | type | note |
| ---- | ---- | ---- |
| body | text |      |
| send_from | reference | アカウントを参照 |
| send_to | reference | アカウントを参照 |
| room | reference | |

会場使用の予約は演奏者とホストがコミュニケーションをとって調整する。メッセージ一覧は練習会場のページに一覧表示される。予約のステータスを変える時はメッセージ必須