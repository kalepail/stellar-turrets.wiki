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