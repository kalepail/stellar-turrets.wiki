# Turret

## Details
### `GET /`
#### Response 
`application/json`
```json
{ 
    "network": "TESTNET",
    "turret": "GB4OYM7TQTJSROWXHOJLKAX2IJ2QN4I6S6GCJH4MGWVTAO5Q5DPNADXX"
}
```

## Toml
### `GET /.well-known/stellar.toml`
#### Response 
`text/plain`
```toml
[TSS]
TURRETS = [
  'GB4OYM7TQTJSROWXHOJLKAX2IJ2QN4I6S6GCJH4MGWVTAO5Q5DPNADXX'
]
```


# txFunctions

## Upload
### `POST /tx-functions`
#### Request
`multipart/form-data`
```text
txFunction: txFunction.js
txFunctionFields: W3sibmFtZSI6ImRlc3RpbmF0aW9uIiwidHlwZSI6InN0cmluZyIsImRlc2NyaXB0aW9uIjoiU3RlbGxhciBwdWJsaWMga2V5IHlvdSdkIGxpa2UgdG8gcGF5IiwicnVsZSI6Ik11c3QgYmUgYSB2YWxpZCBhbmQgZnVuZGVkIFN0ZWxsYXIgcHVibGljIGtleSJ9XQ==
txFunctionFee: AAAAAgAAAABTqjFHz0quLSka8SOrkw7R07aqDNUHAe+Qm5PX0jMiGwAAAGQAHfBZAAAADgAAAAEAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAEAAAAAAAAAAQAAAAB47DPzhNMoutc7krUC+kJ1BvEel4wkn4w1qzA7sOje0AAAAAAAAAAAAJiWgAAAAAAAAAAB0jMiGwAAAEAZjWTnxXY2lxVt0VSos6/Uvpoo3pXo6l+0Xk/P+sE5KDPwhAYkVQyXEBb8prEYprzp3aSlLF4TKcw3m/RM5IMK
```
#### Response 
`application/json`
```json
{
    "hash": "78565516a844fd4dfc5a7fc7da822028b04ee0aeaf981a4a914d4510906a7a32",
    "signer": "GB6VNMGXKHS4UTIXW7U23ZQFWD7UJIWCJNQZR7ISNKBTYNULCFQKKPIK",
    "cost": "0.2740000"
}
```

## Get
### `GET /tx-functions/:txFunctionHash`
#### Response
`application/json`
```json
{
    "function": "(body) => {\n  return fetch('https://tss-contract-5wkzvvzhfmmp.runkit.sh', {\n    method: 'POST',\n    headers: {\n      'Content-Type': 'application/json'\n    },\n    body: JSON.stringify(body)\n  })\n  .then((res) => {\n    if (res.ok)\n      return res.text()\n    throw res\n  })\n}",
    "fields": [
        {
            "name": "destination",
            "type": "string",
            "description": "Stellar public key you'd like to pay",
            "rule": "Must be a valid and funded Stellar public key"
        }
    ],
    "signer": "GB2BZXNG3JLUX4HYWRHREDMPJ4YINBLEHGZB4US2NJ2IPFNK65MCOOLG"
}
```

## Run
### `POST /tx-functions/:txFunctionHash`
#### Request
`application/json`
```json
{
    "source": "GBJ2UMKHZ5FK4LJJDLYSHK4TB3I5HNVKBTKQOAPPSCNZHV6SGMRBWLUO",
    "destination": "GAV277VQFXN4AWABKHNMERLQ3ZC4W3COSGO4FYL23PTYFUZT27ABMQSF",
    "txFunctionFee": "AAAAAgAAAADnIJuzYT8MC0Kpo9WiygcXRILWCMsY3Q8Fkwg2gaEnOAAAAGQAHjWWAAAAEAAAAAEAAAAAAAAAAAAAAAAAAAAAAAAAA3hWVRaoRP1N/Fp/x9qCICiwTuCur5gaSpFNRRCQanoyAAAAAQAAAAAAAAABAAAAAHjsM/OE0yi61zuStQL6QnUG8R6XjCSfjDWrMDuw6N7QAAAAAAAAAAAF9eEAAAAAAAAAAAGBoSc4AAAAQHxB8KhEqDwDDI3bbLmxLQqbqNQS4lAdpEQBEhzWaJ0TCUj0J5XqVfjMyrwnOfyPCwjU2HaZsTeHhgwRE8EYjAs="
}
```
#### Response 
`application/json`
```json
{
    "xdr": "AAAAAgAAAABTqjFHz0quLSka8SOrkw7R07aqDNUHAe+Qm5PX0jMiGwAAAGQAHfBZAAAADwAAAAEAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAEAAAAAAAAAAQAAAAArr/6wLdvAWAFR2sJFcN5Fy2xOkZ3C4Xrb54LTM9fAFgAAAAAAAAAAAJiWgAAAAAAAAAAA",
    "signer": "GB2BZXNG3JLUX4HYWRHREDMPJ4YINBLEHGZB4US2NJ2IPFNK65MCOOLG",
    "signature": "LsDA4lJN8V+4RuhPjV2xzDxnYXHtCD/y1IuXo5A5Q1aKJxz5O1v9GpmLWIZdZJrzAu/AWYvZQ1X+vmqXbcCZDw=="
}
```


# ctrlAccounts

## Heal
### `PUT /ctrl-accounts/:ctrlAccount`
#### Request 
`application/json`
```json
{
    "functionHash": "78565516a844fd4dfc5a7fc7da822028b04ee0aeaf981a4a914d4510906a7a32",
    "sourceAccount": "GBJ2UMKHZ5FK4LJJDLYSHK4TB3I5HNVKBTKQOAPPSCNZHV6SGMRBWLUO",
    "removeTurret": "GDLXUEYABS4ZR7XA4YYY7VKVD6DHFP7TFF2N2OXGBL6JL73HCXUFVDKX",
    "addTurret": "GB4OYM7TQTJSROWXHOJLKAX2IJ2QN4I6S6GCJH4MGWVTAO5Q5DPNADXX"
}
```
#### Response 
`application/json`
```json
{
    "xdr": "AAAAAgAAAABTqjFHz0quLSka8SOrkw7R07aqDNUHAe+Qm5PX0jMiGwAAAGQAHfBZAAAADwAAAAEAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAEAAAAAAAAAAQAAAAArr/6wLdvAWAFR2sJFcN5Fy2xOkZ3C4Xrb54LTM9fAFgAAAAAAAAAAAJiWgAAAAAAAAAAA",
    "signer": "GB2BZXNG3JLUX4HYWRHREDMPJ4YINBLEHGZB4US2NJ2IPFNK65MCOOLG",
    "signature": "LsDA4lJN8V+4RuhPjV2xzDxnYXHtCD/y1IuXo5A5Q1aKJxz5O1v9GpmLWIZdZJrzAu/AWYvZQ1X+vmqXbcCZDw=="
}
```


# txSponsors

## Add
### `POST /tx-sponsors`
#### Request 
`application/json`
```json
{
    "txFunctionFee": "AAAAAgAAAADnIJuzYT8MC0Kpo9WiygcXRILWCMsY3Q8Fkwg2gaEnOAAAAGQAHjWWAAAADwAAAAEAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAEAAAAAAAAAAQAAAAB47DPzhNMoutc7krUC+kJ1BvEel4wkn4w1qzA7sOje0AAAAAAAAAAABfXhAAAAAAAAAAABgaEnOAAAAECCXUrhJqCmnNDJpv7A9L79x5Awd7BQv4kc7vOX4iY9enNO2LKgdKZzEpcgb7jLoLManaUCmC56x5Pk+pWndvAK"
}
```
#### Response 
`text/plain`
```text
OK
```