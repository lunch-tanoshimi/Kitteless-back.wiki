## アカウント登録API​
### Request

|  param  | type |
| ---- | ---- |
|  name  | String |
|  password  | String |

### Response
|  param  | type | detail |
| ---- | ---- | ---- |
|  result  | String | 成功の場合 "success", それ以外はどうでもいいや |

#### preview

```
{ 
  result: "success"
}
```


## ログインAPI​

### Request

|  param  | type |
| ---- | ---- |
|  name  | String |
|  password  | String |

### Response
|  param  | type | detail |
| ---- | ---- | ---- |
|  userId  | String | ログイン失敗したときは空で入ってくればいい |

#### preview

```
{ 
  userId: "123456789"
}
```

## 決済API​

### Request

|  param  | type |
| ---- | ---- |
|  userId  | String |
|  amount  | Int |

### Response
|  param  | type | detail |
| ---- | ---- | ---- |
|  paymentResult  | String | 成功の場合 "success", それ以外はどうでもいいや |
| stampCode | String | |

#### preview

```
{ 
  paymentResult: "success",
  stampCode: "123456789"
}
```

　リクエスト：ユーザID、金額（決済云々は二の次）​

　レスポンス：決済結果、切手コード​

　処理：​

　　決済を行う(外部API叩く or 叩いたフリ)​

　　切手コードを自動発番し、もろもろ決済テーブルにINSERT​

　　​

- OCR API​

　リクエスト：画像​

　レスポンス：OCRでの読み取り結果​

　処理：​

　　LINEOCRに画像をリクエストして切手コード部分を取得​

​​

- 切手コード認証API​

　リクエスト：ユーザID、切手コード​

　レスポンス：認証結果​

　処理：​

　　切手コードで決済テーブルをSELECT​

​

## API(from 郵便局システム)​

- 切手コード照合API​

　リクエスト：画像​

　レスポンス：照合結果​

　処理：​

　　LINEOCRに画像をリクエストして切手コード部分を取得​

　　取得した切手コードで決済テーブルをSELECT