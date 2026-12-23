# PowerPlatform-PowerAutomate-DataverseWebAPI-ODataQuerySamples

Power Automate クラウドフローで OData クエリを使用して Dataverse テーブルのレコードを取得する

---

## 見本の一覧

フロー `ODataQuerySamples` には、同じ問い合わせを 2 通りの方法で書いた見本が入っています。

- `…_行を一覧にする`: `HTTP with Microsoft Entra ID (事前承認)` コネクタで Web API を呼び出す
- `…_行を一覧にする_bak`: Dataverse コネクタの `行を一覧にする` を使う

FetchXML での書き方は、[FetchXMLSamples](https://github.com/yzkn/PowerPlatform-PowerAutomate-DataverseWebAPI-FetchXMLSamples) にあります。表の「FetchXML の例」は、同じ種類の例へのリンクです。

| スコープ | 目的 | 使うオプション | FetchXML の例 |
| :--- | :--- | :--- | :--- |
| [行数の制限](#行数の制限) | 先頭の数行だけを取得する | `$top` | [select01.xml](https://github.com/yzkn/PowerPlatform-PowerAutomate-DataverseWebAPI-FetchXMLSamples/blob/main/src/query/select01.xml) |
| [列の制限](#列の制限) | 必要な列だけを取得する | `$select` | [select01.xml](https://github.com/yzkn/PowerPlatform-PowerAutomate-DataverseWebAPI-FetchXMLSamples/blob/main/src/query/select01.xml) |
| [テーブルの結合（多対一）](#テーブルの結合多対一) | 参照先の行の列も取得する | `$expand` | [many2one01.xml](https://github.com/yzkn/PowerPlatform-PowerAutomate-DataverseWebAPI-FetchXMLSamples/blob/main/src/query/many2one01.xml) |
| [行の並べ替え](#行の並べ替え) | 複数の列で並べ替える | `$orderby` | [select01.xml](https://github.com/yzkn/PowerPlatform-PowerAutomate-DataverseWebAPI-FetchXMLSamples/blob/main/src/query/select01.xml) |
| [行のフィルター](#行のフィルター) | 数値の条件で絞り込む | `$filter` | [select01.xml](https://github.com/yzkn/PowerPlatform-PowerAutomate-DataverseWebAPI-FetchXMLSamples/blob/main/src/query/select01.xml) |
| [行のフィルター（文字列値）](#行のフィルター文字列値) | 文字列の条件で絞り込む | `$filter` | [条件演算子の一覧](https://github.com/yzkn/PowerPlatform-PowerAutomate-DataverseWebAPI-FetchXMLSamples#条件演算子) |
| [Dataverse クエリ関数](#dataverse-クエリ関数) | 日付や階層などの専用の関数を使う | `$filter` | [Dataverse クエリ関数の一覧](https://github.com/yzkn/PowerPlatform-PowerAutomate-DataverseWebAPI-FetchXMLSamples#dataverse-クエリ関数) |
| [行のフィルター（関連テーブル）](#行のフィルター関連テーブル) | 参照先の列の値で絞り込む | `$filter` | [関連テーブルの値に基づくフィルター](https://github.com/yzkn/PowerPlatform-PowerAutomate-DataverseWebAPI-FetchXMLSamples#関連テーブルの値に基づくフィルター) |
| [データの集計](#データの集計) | グループごとの件数を求める | `$apply` | [aggregate01.xml](https://github.com/yzkn/PowerPlatform-PowerAutomate-DataverseWebAPI-FetchXMLSamples/blob/main/src/query/aggregate01.xml) |

## 導入と実行

1. `Solutions/ODataQuerySamples_1_1_0_0.zip` をインポートします。接続は Microsoft Dataverse、HTTP with Microsoft Entra ID (事前承認)、Office 365 Outlook の 3 つを使います。
2. 環境変数を設定します。

   | 環境変数 | 内容 | 既定値 |
   | :--- | :--- | :--- |
   | 環境の URL (`ya_ODataQuerySamplesEnvironmentUrl`) | Web API を呼び出す環境の URL。末尾の `/` は付けない | `https://yourorg.crm7.dynamics.com` |
   | 失敗の通知先 (`ya_ODataQuerySamplesNotifyTo`) | フローの失敗を知らせるメールの宛先。`@` を含まない値なら送らない | `-` |

3. テーブル `Member` (`ya_member`) に、架空のデータの行を追加します。
4. フローを実行し、実行履歴で各スコープの入力と出力を確かめます。

別のテーブルで試すときは、スコープ `定数` の `SchemaName` を書き換えます。エンティティセット名はテーブルの定義から取得するので、書き換えは不要です。列の名前は、各見本の中で書き換えます。

テーブルが見つからないときは、見本を実行せずに、理由を示して終わります。このときは失敗の通知を送りません。それ以外の失敗では、実行の履歴へのリンクを付けたメールを通知先に送ります。

## 見本

結果の例は、次の架空の 6 行で実行したものです。

| `ya_column01` | `ya_column06` | `ya_column12` | `ya_column14` | `ya_e` |
| :--- | :--- | :--- | :--- | :--- |
| 架空 太郎 | 男 (0) | 長野県 | 4563 | `taro@example.invalid` |
| 架空 花子 | 女 (1) | 長野県 | 120 | `runa6490@HJZDAY.HF` |
| O'Bryan | 男 (0) | 東京都 | 9999 | `obryan@example.invalid` |
| Inc. Example | (なし) | 大阪府 | 50 | `inc@example.invalid` |
| [A-Z]%_[^0-9][a-z] | 女 (1) | 北海道 | 7 | `sym@example.invalid` |
| 記号 | 女 (1) | 沖縄県 | 8 | `24&%+,/:;=?@%` |

クエリは、URL の `/api/data/v9.2/ya_members` の後ろに付ける部分です。Dataverse コネクタでは、同じ値を `列を選択する`、`行のフィルター`、`並べ替え順`、`クエリの展開`、`行数` に分けて入力します。

### 行数の制限

```
?$top=5
```

結果: 6 行のうち 5 行。

### 列の制限

```
?$select=ya_column01,ya_column02,ya_column03,ya_column06,ya_column12,ya_column14,ya_e
```

結果: 6 行。指定した列と主キーだけが返ります。ヘッダーに `Prefer: odata.include-annotations="OData.Community.Display.V1.FormattedValue"` を付けると、選択肢の列には表示名も付きます。

```json
{
  "ya_column06@OData.Community.Display.V1.FormattedValue": "男",
  "ya_column06": 0,
  "ya_column01": "架空 太郎"
}
```

### テーブルの結合（多対一）

```
?$select=ya_column01,ya_e,createdby&$expand=createdby($select=fullname,internalemailaddress)
```

結果: 6 行。各行に、作成者の氏名とメールアドレスが `createdby` の中に付きます。`$expand` には、参照列の論理名を書きます。

### 行の並べ替え

```
?$orderby=createdon desc,ya_column14 asc
```

結果: 6 行。作成日の新しい順に並び、同じ日時の行は `ya_column14` の小さい順に並びます。

### 行のフィルター

```
?$filter=( ya_column14 eq 4563 and ya_column14 ne null ) or (ya_column14 gt 9998 and ya_column14 ge 9999 and ya_column14 lt 0 and (not (ya_column14 le -1)))
```

結果: 1 行 (架空 太郎)。`or` の後ろは比較演算子の書き方を並べたもので、条件が互いに矛盾するため、どの行にも一致しません。

### 行のフィルター（文字列値）

```
?$filter=(ya_e eq 'runa6490@HJZDAY.HF' and endswith(ya_column12 ,'県')) or (ya_column01 eq 'O''Bryan') or contains(ya_e,'24%26%25%2B%2C%2F%3A%3B%3D%3F%40%25') or startswith(ya_column01 ,'Inc.') or (ya_column01 eq '[A-Z]%_[^0-9][a-z]')
```

結果: 5 行 (架空 太郎を除くすべて)。

- 値の中の `'` は、`''` と 2 つ重ねます。
- 値の中の `&` や `+` などの記号は、Web API の URL では符号化します (`&` は `%26`)。
- Dataverse コネクタの `行のフィルター` では符号化しません。符号化した値を書くと一致しなくなります。

| 方法 | 書く値 |
| :--- | :--- |
| Web API | `contains(ya_e,'24%26%25%2B%2C%2F%3A%3B%3D%3F%40%25')` |
| Dataverse コネクタ | `contains(ya_e,'24&%+,/:;=?@%')` |

### Dataverse クエリ関数

使える関数の名前を並べた一覧です。問い合わせは行いません。次は `Between` の書き方の例です。

```
GET [Organization URI]/api/data/v9.2/accounts?$select=name,numberofemployees&$filter=Microsoft.Dynamics.CRM.Between(PropertyName='numberofemployees',PropertyValues=["5","2000"])
```

### 行のフィルター（関連テーブル）

```
?$top=1&$filter=createdby/fullname eq 'Aw Admin' or createdby/fullname eq 'System Administrator'
```

結果: 1 行 (架空 太郎)。`参照列/参照先の列` の形で書きます。氏名は、試す環境にいるユーザーに書き換えてください。

### データの集計

```
?$filter=ya_column06 ne null&$apply=groupby((ya_column06),aggregate($count as count))
```

結果: 2 行。この見本は Web API だけです。

```json
[
  { "ya_column06@OData.Community.Display.V1.FormattedValue": "女", "ya_column06": 1, "count": 3 },
  { "ya_column06@OData.Community.Display.V1.FormattedValue": "男", "ya_column06": 0, "count": 2 }
]
```

## Solutions

- 1_0_0_0: 最初のバージョン。見本が、常に成り立つ条件の「いいえ」の側に入っているため、実行しても見本は動きません。
- 1_1_0_0: 見本が動くように条件を外したバージョン。環境変数、テーブルの定義からの名前の取得、失敗の通知を追加し、文字列の見本の値を直しました。
- src: 1_1_0_0 を `pac solution unpack` の形で展開したもの。
