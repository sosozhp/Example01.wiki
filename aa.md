#### 業務内容

Motobazar Index画面に各メーカー台数をクリックして、排気量別でメーカー台数を表示される。

#### 対応画面(既存STG環境)

- [国産バイクメーカー台数](http://61.206.119.204/print/bazar/sharing/search_bike.jsp?maker=H)
- [輸入バイクメーカー台数](http://61.206.119.204/print/bazar/sharing/search_other.jsp?maker=G&maker_g=Harley)

#### API一覧

No   | http method | resource                                                    | State
:--- | :---------- | :---------------------------------------------------------- | :----
:one:| GET       | /bazar/sharing/search/{searchType}/{makerCd}/{makerGroup} | 完了

#### :one: /bazar/sharing/search/{searchType}/{makerCd}/{makerGroup}

- Description

MotoBazar Index画面で国産バイクメーカーの台数を排気量別で取得する。

- Request

Parameter Name | type     | value(eg)  | Not Null | Description
:------------- | :------- | :--------- | :------- | :-------------------
searchType   | string | 1 or 0 | yes    | 検索結果に排気量ありまた排気量なしの検索
makerCd      | string | H or K | yes    | メーカーコード
makerGroup   | string | BMW      | no     | メーカーグループ

You can test the sample API using the following URL:

http://localhost:8080/api/v1/bazar/sharing/search/1/H<br>
http://localhost:8080/api/v1/bazar/sharing/search/0/G/Harley

- Response

正常状態: 200

正常結果(eg):

```processing
[
  {
  "haiki": "1",		// ～50cc
    "items":[
      {
        "groupZen": "ＡＰＥ５０",
        "stockCnt": "29"
      },
      {
        "groupZen": "ＢＥＮＬＹ",
        "stockCnt": "3"
      },
    ]
  }
  {
    "haiki": "2",		//～125cc
    "items":[
      {
        "groupZen": "ＡＰＥ１００", 
        "stockCnt": "23" 
      }, 
      {
        "groupZen": "ＡＴＣ１２５",
        "stockCnt": "1"
      }
    ]
  },
  {
    "haiki": "3",		//～250cc
    "items":[
      {
        "groupZen": "ＡＸ－１", 
        "stockCnt": "5" 
      }, 
      {
        "groupZen": "ＣＢ２２３",
        stockCnt": "6"
      }
    ]
  },...
]
```

また

```processing
[
  {
    "haiki": "0",		// すべて
    "items":[
      {
        "groupZen": "ＢＭＷ　Ｃシリーズ",
        "stockCnt": "2"
      },
      {
        "groupZen": "ＢＭＷ　Ｆシリーズ",
        "stockCnt": "24"
      },
      {
        "groupZen": "ＢＭＷ　Ｋシリーズ",
        "stockCnt": "33"
      },
      {
        "groupZen": "ＢＭＷ　Ｒシリーズ",
        "stockCnt": "49"
      },
      {
        "groupZen": "ＢＭＷ　Ｓシリーズ",
        "stockCnt": "3"
      },
      {
        "groupZen": "ＢＭＷ　クラシック",
        "stockCnt": "2"
      },
      {
        "groupZen": "ＢＭＷ　サイドカー",
        "stockCnt": "2"
      },
      {
        "groupZen": "ＢＭＷ　デュアルパーパス",
        "stockCnt": "23"
      },
      {
        "groupZen": "ＢＭＷ　トライク",
        "stockCnt": "1"
      }
    ]
  }
]
```

異常状態: 404

異常結果:

```
{
        "code": "e.comm.comm.9002",
        "message": "DataAccessException"
}
```

- CRUD

No   | operation | table name         | discription
:--- | :-------- | :----------------- | :-------------
01 | SELECT  | BIKSYA_CNT_BAZAR | bazar車名別在庫件数
