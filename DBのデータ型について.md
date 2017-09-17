本番(Heroku)環境でのDBは当面の間 [PostgreSQL](https://www.postgresql.jp/document/) を利用。

* bool: 真偽値 (true or false)
* int: 整数
* string: 短い(200文字以下)文字列。 PostgreSQLでは "varchar"
* text: 長い文字列
* reference: 参照。他のテーブルのIDを整数型で記録。SQLの「参照制約」を適用する
* data: それ以外のデータ。画像など

# "data" データ型の仕様

PostrgreSQL では専用の型はなく、 "text" 型をそのまま使うのがセオリーらしい。ちなみに MySQL には [BLOB (Binary Large Object)](https://dev.mysql.com/doc/refman/5.6/ja/blob.html) という専用の型が存在する。

参考: [文字列型の使い分け | Let&#039;s Postgres](https://lets.postgresql.jp/documents/technical/text-processing/1)
