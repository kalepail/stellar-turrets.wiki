### Details `GET /`
#### Response `application/json`
```json
{
    "turret": "GB4OYM7TQTJSROWXHOJLKAX2IJ2QN4I6S6GCJH4MGWVTAO5Q5DPNADXX",
    "network": "TESTNET",
    "horizon": "https://horizon-testnet.stellar.org",
    "runner": "https://ylorcf18ii.execute-api.us-east-1.amazonaws.com",
    "version": "v0.0.0-ff9e9750369cc8aed29af9f08ae34634594cbe41",
    "fee": {
        "min": "1",
        "max": "10",
        "days": "180"
    },
    "divisor": {
        "upload": "1000",
        "run": "100000"
    }
}
```
---
### Toml `GET /.well-known/stellar.toml`
#### Response `text/plain`
```toml
[TSS]
TURRETS = [
  'GB4OYM7TQTJSROWXHOJLKAX2IJ2QN4I6S6GCJH4MGWVTAO5Q5DPNADXX',
  'GAMGW7ZESFF2KVGL7EMBBIAXTFAOF3MNI2JBWSPLTGMAKOSVLHDNZMA2',
  'GAATC6A7OOY7P36FTDFEHKHG7OS72A3NTSGM4RA6HJ5GKHUOEVRWGM76',
  'GARBNUK4IZDGKDJTIEWAL6FTY3UDRSRV275X4H5JS2PGCKTZZ3NDYU5U',
  'GDZACR7XAJWU3JLJ5TVDOLCVB5DCIY2K7PHDR7ODGCEQTNVENOPHLCF7',
  'GA7FCNDCYS2N4XQER6P2KHK4FDVVM2PJCM3PODAZXC35QNJR5WINT6GO',
  'GATCMFLSJYFQ3XVNMHXKWHVUYKGQ4FDRD6U7VXSDEIUDI7MVTK2SON5Q',
]
```