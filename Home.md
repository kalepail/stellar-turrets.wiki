Welcome the the Stellar Turrets reference implementation API docs!

[Join the discussion](https://tss.stellar.org/)

### Known Turrets
| Turret URL | Company | Individual | Contact |
| :- | :- | :- | :- |
| https://tss-wrangler.tyler.workers.dev |  | [Tyler van der Hoeven](https://tyvdh.com/) | hi@tyvdh.com |
| https://tss-wrangler.everlife.workers.dev | [EverLife.AI](https://everlife.ai/) |  |  |
| https://tss-wrangler.script3.workers.dev | [Script3](https://www.script3.io/) |  |  |
| https://tss-wrangler.litemint.workers.dev | [Litemint](https://litemint.io/) |  |  |
| https://tss-wrangler.atemosta.workers.dev | [Atemosta](https://atemosta.com/) |  |  |
| https://tss-wrangler.zig3.workers.dev | [Zig3.uk](https://zig3.uk/) |  |  |
| https://tss-wrangler.ralphilius.workers.dev |  | [Ralphilius](https://github.com/ralphilius) |  |

# Fees
Fees are the incentive mechanic for why folks should run stable, fast, and secure Turrets. There are 3 different fees collected within the Turret protocol and 4 different variables you can play with to arrive at the right fee structure for your Turret.

### Fee 1: Uploading txFunctions
When a txFunction is uploaded the XLM fee which will be required is the length of the concatenated buffer of that txFunction and txFunctionFields divided by the `UPLOAD_DIVISOR` key set in the `wrangler.toml` `vars` object.

For example if the txFunction has a length of `100000` and a txFunctionFields length of `1000` and `UPLOAD_DIVISOR` has been set to `1000` the XLM fee would be:
```
(100000 + 1000) / 1000 = 101 XLM
```

### Fee 2: Adding or Restoring Sponsors
The next fee within the Turret protocol is the txSponsor fee. It is charged to add or restore sponsors. The structure here is much like the txFunction upload fee with the exception that this fee is a flat rate equaling the value of the `XLM_FEE_MAX` from the `wrangler.toml` `vars` object.

### Fee 3: Running txFunctions
The final and primary fee within the Turret protocol is the fee charged for actually running txFunctions. When a `POST /tx-functions/:txFunctionHash` is called one of the required values is a `txFunctionFee` consisting of a payment transaction to the Turret address for a sum of XLM between or equal to the `XLM_FEE_MIN` and `XLM_FEE_MAX` values set within the `vars` object in the `wrangler.toml` file. This is not the actual value charged per txFunction run however. For that we turn to the `RUN_DIVISOR` value also set in that same `vars` object. Much like in the txFunction upload fee scenario this value is used to derive the actual fee which will be credit against the incoming `txFunctionFee`. 

The calculation is based off the number of milliseconds the txFunction is running divided by the `RUN_DIVISOR`. Consider the following example:
```
txFunction runs for 5000 milliseconds (5 seconds) * a run divisor of 100000 = 0.05 XLM
```
That 0.05 fee would be counted against the total `txFunctionFee` for this one run and so on and so forth for every subsequent txFunction run until eventually the debts equal the total `txFunctionFee` payment value at which point the `txFunctionFee` is posted to the blockchain and the Turret gets paid and the txFunction caller will need to begin using a new `txFunctionFee` transaction.

