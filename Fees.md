Fees are the incentive mechanic for why folks should run stable, fast, and secure Turrets. There are 2 different fees collected within the Turret protocol and 5 different variables you can play with to arrive at the right fee structure for your Turret.

### Fee 1: Uploading txFunctions
When a txFunction is uploaded the XLM fee which will be required is the length of the concatenated buffer of that txFunction and txFunctionFields divided by the `UPLOAD_DIVISOR` key set in the `wrangler.toml` `vars` object.

For example if the txFunction has a length of `10000` and a txFunctionFields length of `100` and `UPLOAD_DIVISOR` has been set to `1000` the XLM fee would be:
```
(10000 + 100) / 1000 = 10.1 XLM
```

### Fee 2: Running txFunctions
The second and primary fee within the Turret protocol is the fee charged for actually running txFunctions. When a `POST /tx-functions/:txFunctionHash` is called one of the required values is a `txFunctionFee` `Authorization: Bearer` header consisting of an encoded claimable balance transaction to the Turret address for a sum of XLM between or equal to the `XLM_FEE_MIN` and `XLM_FEE_MAX` values set within the `vars` object in the `wrangler.toml` file. This is not the actual value charged per txFunction run however. For that we turn to the `RUN_DIVISOR` value also set in that same `vars` object. Much like in the txFunction upload fee scenario this value is used to derive the actual fee which will be credit against the incoming `txFunctionFee`. 

The calculation is based off the number of milliseconds the txFunction is running divided by the `RUN_DIVISOR`. Consider the following example:
```
txFunction runs for 5000 milliseconds (5 seconds) * a RUN_DIVISOR of 100000 = 0.05 XLM
```
That 0.05 fee would be counted against the total `txFunctionFee` for this one run and so on and so forth for every subsequent txFunction run until eventually the debts equal the total `txFunctionFee` payment value at which point the `txFunctionFee` is posted to the blockchain and the Turret gets paid and the txFunction caller will need to begin using a new `txFunctionFee` transaction.

Finally in the case where the `txFunctionFee` token is not or cannot be fully consumed the claimable balance can be reclaimed by the user after `TX_FUNCTION_FEE_DAYS_TTL` days. Use that value to set how long user's have to burn through their token before the Turret will claim the balance. It's a safety measure for user's in the case a Turret goes offline but it's also a safety measure for Turrets to ensure they are getting paid.