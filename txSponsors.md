### Add `POST /tx-sponsors`
#### Request `application/json`
```json
{
    "txFunctions": [
        "fffcf41be32ff2582475fc19341bdfbbfcc5852364ef510422bef0eb02850f17",
        "dfd66d5e44ba78d76725aa32111f00870cd7e1718226a540fc38914b7b82a8a4",
        "ae0b2ff7cb05e1420bb3f13af3fc52ad0dd84a1be4ef4e42dcc1a960b7c24ad4",
        "2cb2cd09c5a6b85b524b94dbeb0adeaad2094b3456c36a16c454f3a8744c0892",
        "0b859a9b24cf6986563ed0e96493d3eb90eee58466c28827e2d037848c194fb5"
    ],
    "txFunctionFee": "AAAAAgAAAADnIJuzYT8MC0Kpo9WiygcXRILWCMsY3Q8Fkwg2gaEnOAAAAGQAAxdrAAAABgAAAAEAAAAAAAAAAAAAAAAAAAAAAAAAA//89BvjL/JYJHX8GTQb37v8xYUjZO9RBCK+8OsChQ8XAAAAAQAAAAAAAAABAAAAAHjsM/OE0yi61zuStQL6QnUG8R6XjCSfjDWrMDuw6N7QAAAAAAAAAAAF9eEAAAAAAAAAAAGBoSc4AAAAQG/CS68ipwelSvcQMquQVKhr5dnRSAIjYzy4/AAIKIHMIHOdNvdUgwyNe7IOEXSgtwo2CQiciS6uoq01R2T2HwE="
}
```
#### Response `application/json`
```json
{
    "status": "OK",
    "memoHash": "57566a1d0174cb2f65b5fc47961a178865a2ab12f7101c925c3ef31c99cadd4b",
    "sponsor": "GDTSBG5TME7QYC2CVGR5LIWKA4LUJAWWBDFRRXIPAWJQQNUBUETTQKNQ"
}
```
---
### Get `GET /tx-sponsors/:txSponsorAddress`
#### Response `application/json`
```json
{
    "status": "OK",
    "memoHash": "57566a1d0174cb2f65b5fc47961a178865a2ab12f7101c925c3ef31c99cadd4b",
    "txFunctions": [
        "0b859a9b24cf6986563ed0e96493d3eb90eee58466c28827e2d037848c194fb5",
        "2cb2cd09c5a6b85b524b94dbeb0adeaad2094b3456c36a16c454f3a8744c0892",
        "ae0b2ff7cb05e1420bb3f13af3fc52ad0dd84a1be4ef4e42dcc1a960b7c24ad4",
        "dfd66d5e44ba78d76725aa32111f00870cd7e1718226a540fc38914b7b82a8a4",
        "fffcf41be32ff2582475fc19341bdfbbfcc5852364ef510422bef0eb02850f17"
    ]
}
```