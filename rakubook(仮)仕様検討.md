# ユースケース
1. 本を検索する
2. 本を登録する
3. 冊数と合計金額が出てくる
(4. Twitterに投稿できる)

# 必要な画面
1. 検索画面
2. 登録内容画面
3. 結果表示画面

# テーブル構造

- ユーザ情報
User モデル

|命名|概要|データ型||
|:--|:---|:-----|:--|
| name | 名前 | String | |
| email | メールアドレス | String | ユニーク制約 |
| password | パスワード | String ||

- 読書履歴登録情報
ReadingHistory モデル

|命名|概要|データ型||
|:--|:---|:-----|:--|
| name | 名前 | String | (※) |
| price | 価格 | Integer | (※) |
| user_id | 登録ユーザ | reference | (※) |

(※) name, price, user_idでユニーク制約