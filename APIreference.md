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

## 郵送料一覧取得

### entrypoint
/charge

### Request
Empty

### Response
|  param  | type | detail |
| ---- | ---- | ---- |
| chargeList | List\<Charge\> |  |

### Charge
|  param  | type | detail |
| ---- | ---- | ---- |
| amount | Int | 郵送料金 |
| standard | String | 規格 |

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

## 切手コード解析API​

### entrypoint 
/extract

### Request

|  param  | type |
| ---- | ---- |
|  image  | String |

### Response
|  param  | type | detail |
| ---- | ---- | ---- |
|  text  | String | 読み取ったテキストを9桁の切手コードにして返却 |
|  result | String | 9桁の切手コードとして読み取れない場合 "failure" |

#### preview

```
{ 
  text: "123456789", 
  result: "success"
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


## 決済履歴API​

### entrypoint
/history

### Request
### Response
|  param  | type |
| ---- | ---- |
|  userId  | String |

### Response
|  param  | type |
| ---- | ---- |
| historyList | List\<History\> |

### History
|  param  | type | detail |
| ---- | ---- | ---- |
| dateTime | LocalDateTime | 決済日時 |
| amount | Int | 決済金額 |