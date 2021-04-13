### Upload `POST /tx-functions`
#### Request `multipart/form-data`
```text
txFunction: txFunction.js
txFunctionFields: W3sibmFtZSI6ImRlc3RpbmF0aW9uIiwidHlwZSI6InN0cmluZyIsImRlc2NyaXB0aW9uIjoiU3RlbGxhciBwdWJsaWMga2V5IHlvdSdkIGxpa2UgdG8gcGF5IiwicnVsZSI6Ik11c3QgYmUgYSB2YWxpZCBhbmQgZnVuZGVkIFN0ZWxsYXIgcHVibGljIGtleSJ9XQ==
txFunctionFee: AAAAAgAAAABTqjFHz0quLSka8SOrkw7R07aqDNUHAe+Qm5PX0jMiGwAAAGQAHfBZAAAADgAAAAEAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAEAAAAAAAAAAQAAAAB47DPzhNMoutc7krUC+kJ1BvEel4wkn4w1qzA7sOje0AAAAAAAAAAAAJiWgAAAAAAAAAAB0jMiGwAAAEAZjWTnxXY2lxVt0VSos6/Uvpoo3pXo6l+0Xk/P+sE5KDPwhAYkVQyXEBb8prEYprzp3aSlLF4TKcw3m/RM5IMK
```
#### Response `application/json`
```json5
{   // 402 payment required
    "message": "Failed to process txFunctionFee",
    "turret": "GB4OYM7TQTJSROWXHOJLKAX2IJ2QN4I6S6GCJH4MGWVTAO5Q5DPNADXX",
    "cost": "0.2740000"
}
```
```json5
{   // 200 txFunction uploaded
    "hash": "78565516a844fd4dfc5a7fc7da822028b04ee0aeaf981a4a914d4510906a7a32",
    "signer": "GB6VNMGXKHS4UTIXW7U23ZQFWD7UJIWCJNQZR7ISNKBTYNULCFQKKPIK"
}
```
---
### Get `GET /tx-functions/:txFunctionHash`
#### Response `application/json`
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
---
### Run `POST /tx-functions/:txFunctionHash`
#### Request `application/json`
```json5
{
    "source": "GBJ2UMKHZ5FK4LJJDLYSHK4TB3I5HNVKBTKQOAPPSCNZHV6SGMRBWLUO",
    "destination": "GAV277VQFXN4AWABKHNMERLQ3ZC4W3COSGO4FYL23PTYFUZT27ABMQSF",
    // Either standard fee payment
    "txFunctionFee": "AAAAAgAAAADnIJuzYT8MC0Kpo9WiygcXRILWCMsY3Q8Fkwg2gaEnOAAAAGQAAxdrAAAABgAAAAEAAAAAAAAAAAAAAAAAAAAAAAAAA1dWah0BdMsvZbX8R5YaF4hloqsS9xAcklw+8xyZyt1LAAAAAQAAAAAAAAABAAAAAHjsM/OE0yi61zuStQL6QnUG8R6XjCSfjDWrMDuw6N7QAAAAAAAAAAAF9eEAAAAAAAAAAAGBoSc4AAAAQP1g4N+7arNtGr2uHcTm/hudceNoHzgCXmaXBx96+5W9xMC8YrStc+91gD1X4iOFnSw9A3TREpbX5t0pdCtdoQM=",
    // Or fee bump fee payment
    "txFunctionFeeBump": "AAAABQAAAADnIJuzYT8MC0Kpo9WiygcXRILWCMsY3Q8Fkwg2gaEnOAAAAAAAAAfQAAAAAgAAAAB1IGyoTgi/9Sc3xrLDOnUj8ZNa9BBJxf1JGjMi4UMYdwAAAGQABp2aAAAAAwAAAAEAAAAAAAAAAAAAAAAAAAAAAAAAA1dWah0BdMsvZbX8R5YaF4hloqsS9xAcklw+8xyZyt1LAAAAAQAAAAAAAAABAAAAAHjsM/OE0yi61zuStQL6QnUG8R6XjCSfjDWrMDuw6N7QAAAAAAAAAAAF9eEAAAAAAAAAAAKBoSc4AAAAQLWgk/rC/49tNdbyKuoPzCfygYwpRDsCW6XjFRIVXO6R+ckNeR55p98/GBLkRfqLI9X4bSjdWLnT2l+nFCxZgQvhQxh3AAAAQAWcFy8c4B/MhkWam5I9XgNVoPk04DfFhb6u/JlSmHx/qZnAfbL2cwmBq7kkefInZTewHfdpTz+CGsYgxapNSwMAAAAAAAAAAYGhJzgAAABAFTE7GXTJtVe6n47Xvc5SWV2FxwmQjFq4uBT2ykNxN2xwHYHW5f9bgdJOg5D5IFYBFd46EiKGy0HrSMcez5CvCw=="
}
```
#### Response `application/json`
```json
{
    "xdr": "AAAAAgAAAABTqjFHz0quLSka8SOrkw7R07aqDNUHAe+Qm5PX0jMiGwAAAGQAHfBZAAAADwAAAAEAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAEAAAAAAAAAAQAAAAArr/6wLdvAWAFR2sJFcN5Fy2xOkZ3C4Xrb54LTM9fAFgAAAAAAAAAAAJiWgAAAAAAAAAAA",
    "signer": "GB2BZXNG3JLUX4HYWRHREDMPJ4YINBLEHGZB4US2NJ2IPFNK65MCOOLG",
    "signature": "LsDA4lJN8V+4RuhPjV2xzDxnYXHtCD/y1IuXo5A5Q1aKJxz5O1v9GpmLWIZdZJrzAu/AWYvZQ1X+vmqXbcCZDw==",
    "cost": "0.0119300"
}
```