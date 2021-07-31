## アカウント登録API​
### entrypoint 
/register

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

### entrypoint 
/login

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

### entrypoint 
/payment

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

## OCR API​

### entrypoint 
/extract

### Request

|  param  | type |
| ---- | ---- |
|  image  | String |

### Response
|  param  | type | detail |
| ---- | ---- | ---- |
|  text  | Text | 読み取ったテキストブロックごとに配列かな |
|  annotation | String | 1ブロックごとの読み取り結果 |

#### preview

```
{ 
  text: [
    { annotation: "123" },
    { annotation: "456789" }
  ]
}
```


## 切手コード認証API​

### entrypoint 
/stamp/authorize

### Request

|  param  | type |
| ---- | ---- |
|  userId  | String |
| stampCode | String |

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


## 切手コード照合API​

### entrypoint
/stamp/verify

### Request

|  param  | type |
| ---- | ---- |
|  image  | String |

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
