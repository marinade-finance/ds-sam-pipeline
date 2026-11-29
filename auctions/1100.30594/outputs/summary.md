## Auction summary

### Stake amounts
- Total network stake = `424,163,010.454` SOL
- Total Marinade stake = `4,803,151.947` SOL
  - SAM stake = `4,803,151.947` SOL
  - Unallocated SAM stake (no auction target) = `0` SOL

### Results stats
- Auction winning rev share = `0.1784614622506426` PMPE
- Eligible validators count = `92`
- Staked validators count = `34`

### VAT
- VAT-ineligible validators = `4`
- VAT is the only gate, with Marinade stake = `0`
- No chain VAT verdict, not cut = `0`

<details><summary>VAT-ineligible validators</summary>

- `6XPxXV2VZMNqSquPUF3bjnGt5u8R884A9UVYS6jv8g5f` uptime (also: vatIneligible, noBond): `low_balance`, Marinade stake `35,463.5727` SOL, bond `0` SOL
- `3Z1N2Fkfha4ThNiRwN8RnU6U8dkFJ92DH2TFyLWJf8cj` uptime (also: vatIneligible, noBond): `low_balance`, Marinade stake `0` SOL, bond `0` SOL
- `76nwV8zz8tLz97SBRXH6uwHvgHXtqJDLQfF66jZhQ857` vatIneligible (also: noBond): `low_balance`, Marinade stake `0` SOL, bond none
- `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` vatIneligible: `low_balance`, Marinade stake `0` SOL, bond `1.0041` SOL

</details>

<details><summary>ⓘ How it works</summary>

A validator is cut only when the chain refused it at the last epoch boundary (`vat_admitted` false) and it still fails VAT in the running epoch. Without a chain verdict it is not cut. ⚠ marks a validator with a bond and Marinade stake whose only failing gate is VAT; the bid floor is not checked for it.

</details>

### Blacklist
- Evaluated windows ending at epochs `1099`, `1098`
- Added = `0`
- Held = `33`: dry run (`blacklistRules.maxNewListings` is 0), would-be listings, not for approval. `4` from the window ending at epoch `1098`, reported by the previous auction unless its data was late. `32` new accounts, `1` already blacklisted.

<details><summary>Held hits</summary>

  - `2WUCao1mdk4e7KbXUga6hQr2D9piZ1SFYK4KQt8Mdvzv` SLOW_SLOTS_1099: epoch 1098 280ms vs network 200ms; epoch 1099 280ms vs network 200ms
  - `2hK2uke7ssm7QuBzbrgxBs2aStmFmdKyC12yV2iwvvPm` SLOW_SLOTS_1099: epoch 1098 254ms vs network 200ms; epoch 1099 254ms vs network 200ms
  - `2iWXwF2Q5W6o7yntV2mkbxncB4rYHnX61y3NU8a8EFMJ` SLOW_SLOTS_1099: epoch 1098 290ms vs network 200ms; epoch 1099 290ms vs network 200ms
  - `3JD3jMmnR6g88qff2WZ3cMHJRjJMUk9yVZtmYTYeFrXf` SLOW_SLOTS_1099: epoch 1098 254ms vs network 200ms; epoch 1099 254ms vs network 200ms
  - `3hhEWRNAVzqRjmF9hW5nYkrmDMxKKzGziE11Sg7yk3iX` SLOW_SLOTS_1099: epoch 1098 240ms vs network 200ms; epoch 1099 240ms vs network 200ms
  - `4AUED4uj6nSTuANzaAUnGBPJQRmhpDYDwoWJNkoUUBBW` SLOW_SLOTS_1099: epoch 1098 290ms vs network 200ms; epoch 1099 289ms vs network 200ms
  - `4jEHuQZTNTRYAhxRYEjV3HJ1b4wqdQjnBRdPzFWzkCft` SLOW_SLOTS_1099: epoch 1098 240ms vs network 200ms; epoch 1099 240ms vs network 200ms
  - `4tuMshQNpAFpy1YtEHnSsE5EPN1mAT8FevWvn2UPJHNM` SLOW_SLOTS_1099: epoch 1098 240ms vs network 200ms; epoch 1099 240ms vs network 200ms
  - `5DnWqsJceNamPNNUpMnVr1XQ8anSxcj9TXRD5Rn52prJ` SLOW_SLOTS_1099: epoch 1098 280ms vs network 200ms; epoch 1099 280ms vs network 200ms
  - `5iZ5PQPy5Z9XDnkfoWPi6nvUgtxWnRFwZ36WaftPuaVM` SLOW_SLOTS_1099: epoch 1098 236ms vs network 200ms; epoch 1099 236ms vs network 200ms
  - `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` SLOW_SLOTS_1099: epoch 1098 240ms vs network 200ms; epoch 1099 240ms vs network 200ms
  - `6XtfZoG7P9Hjmecg4Da8pqd9A4TzU4QynbwY94Z1ZLcy` SLOW_SLOTS_1099: epoch 1098 253ms vs network 200ms; epoch 1099 253ms vs network 200ms
  - `ANCVpxEySGWWLqqkVKw2xWYDE9UP4fmZWMCBr5t96jch` SLOW_SLOTS_1099: epoch 1098 240ms vs network 200ms; epoch 1099 240ms vs network 200ms
  - `AXVwnsmMiaXvwKN9TfRF6eo2JgwrdKf9N9QGyYxYp3Qb` SLOW_SLOTS_1099: epoch 1098 250ms vs network 200ms; epoch 1099 250ms vs network 200ms
  - `CvSb7wdQAFpHuSpTYTJnX5SYH4hCfQ9VuGnqrKaKwycB` SLOW_SLOTS_1099: epoch 1098 287ms vs network 200ms; epoch 1099 288ms vs network 200ms
  - `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` SLOW_SLOTS_1099: epoch 1098 275ms vs network 200ms; epoch 1099 275ms vs network 200ms
  - `DierScgiTrz5AM7mddeJLHYNvafym3XhjjdM51AnKevU` SLOW_SLOTS_1099: epoch 1098 238ms vs network 200ms; epoch 1099 238ms vs network 200ms
  - `FiijvR2ibXEHaFqB127CxrL3vSj19K2Kx1jf2RbK4BWS` SLOW_SLOTS_1099: epoch 1098 260ms vs network 200ms; epoch 1099 260ms vs network 200ms
  - `G83jy4NB16A4mchfRjZvfH8SPH2TxwjSZYxh5fzg2Qys` SLOW_SLOTS_1099: epoch 1098 230ms vs network 200ms; epoch 1099 230ms vs network 200ms
  - `GMeW3doRSeroW6e7gEMLb2Ne8MfmeLzKSBs4XcWtkdBP` SLOW_SLOTS_1099: epoch 1098 253ms vs network 200ms; epoch 1099 253ms vs network 200ms
  - `Gmmjsfpr1cj66zqwaYzEiSPsA1Y438MKXVNPnGZ2zB9Q` SLOW_SLOTS_1099: epoch 1098 254ms vs network 200ms; epoch 1099 254ms vs network 200ms
  - `HCvnhbT3Sn5RsueDisWzzn5FkW8tAqoQK1dr7cvAVzin` SLOW_SLOTS_1099: epoch 1098 275ms vs network 200ms; epoch 1099 275ms vs network 200ms
  - `HMV14UAuULSwqmZhsKHzaVkYAd94iWpEeURgbUegfQLc` SLOW_SLOTS_1099: epoch 1098 240ms vs network 200ms; epoch 1099 239.5ms vs network 200ms
  - `J6KaKtLRj7eQGuVVL2CAz1AS9kDxsrmej9QbYkEtsiAD` SLOW_SLOTS_1099: epoch 1098 240ms vs network 200ms; epoch 1099 240ms vs network 200ms
  - `QodirbUG8AZQBWpHhPJPfjj1xg4AaQUZCVVtwT8YfPi` SLOW_SLOTS_1099: epoch 1098 259.5ms vs network 200ms; epoch 1099 288ms vs network 200ms (already listed: MALICIOUS_SM_826)
  - `TREEvcfDjQPEghHbisphwrvstkxCQNRH3E3jyosGagK` SLOW_SLOTS_1099: epoch 1098 240ms vs network 200ms; epoch 1099 240ms vs network 200ms
  - `fdvtuDvWJZ89Z7TmeLjCwxgoLcmoEWNxruV48DvJtfm` SLOW_SLOTS_1099: epoch 1098 240ms vs network 200ms; epoch 1099 240ms vs network 200ms
  - `mintrNtxN3PhAB45Pt41XqyKghTTpqcoBkQTZqh96iR` SLOW_SLOTS_1099: epoch 1098 245ms vs network 200ms; epoch 1099 245ms vs network 200ms
  - `mnvkHm47ZmRKoSWuQZAfXLRiDPiKCq8PWkMWrp1Wwqe` SLOW_SLOTS_1099: epoch 1098 240ms vs network 200ms; epoch 1099 240ms vs network 200ms
  - `2Bgb4T6Zdy9iy2S3xxDRpwdgQHpitoDnZt5aBnCwv3Ez` SLOW_SLOTS_1098: epoch 1097 245ms vs network 200ms; epoch 1098 244ms vs network 200ms
  - `7qTwituXJJ5dtUwBZXjMNgtAyXJbx3X8V4B9gXFRjK9d` SLOW_SLOTS_1098: epoch 1097 245ms vs network 200ms; epoch 1098 245ms vs network 200ms
  - `FKsC411dik9ktS6xPADxs4Fk2SCENvAiuccQHLAPndvk` SLOW_SLOTS_1098: epoch 1097 245ms vs network 200ms; epoch 1098 245ms vs network 200ms
  - `xBLpiTwufjcuFCjbk4aCmFy7HUY5D9xy8L1EX2rBwmC` SLOW_SLOTS_1098: epoch 1097 245ms vs network 200ms; epoch 1098 244ms vs network 200ms

</details>

- Removed = `1`
  - `AEtdq4CwtuktCEUWLLpRTNPBZs6tr7BBqxkHJ1DjAttR`
- Penalties = `0` validators, estimated `0` SOL

<details><summary>ⓘ How it works</summary>

Each hit is one rule matching one validator. More new accounts than `blacklistRules.maxNewListings` (now `0`) holds every hit and adds none; `0` is a dry run. An account already listed under the same rule gives no hit.

</details>
