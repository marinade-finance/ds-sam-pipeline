## Auction summary

### Stake amounts
- Total network stake = `423,118,050.425` SOL
- Total Marinade stake = `4,808,237.566` SOL
  - SAM stake = `4,808,237.566` SOL
  - Unallocated SAM stake (no auction target) = `0` SOL

### Results stats
- Auction winning rev share = `0.17826706989876168` PMPE
- Eligible validators count = `91`
- Staked validators count = `32`

### VAT
- VAT-ineligible validators = `8`
- VAT is the only gate, with Marinade stake = `0`
- No chain VAT verdict, not cut = `0`

<details><summary>VAT-ineligible validators</summary>

- `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` uptime (also: vatIneligible, noBond): `low_balance`, Marinade stake `0` SOL, bond `0` SOL
- `94qeNkhspb7DjuqNPcGUgVcnnsNuibGYuqNTvm9FnX9m` vatIneligible (also: noBond): `low_balance`, Marinade stake `0` SOL, bond none
- `FpTQXdt7NjYsJWXaE9UgG2yPUshoFiW3nzXbXKz1CjKh` uptime (also: vatIneligible, noBond): `low_balance`, Marinade stake `0` SOL, bond none
- `GFWtwTkSkgc9RcAUkUxs7LyZ124DsBtcSnWGWwbrA113` uptime (also: vatIneligible, noBond): `low_balance`, Marinade stake `0` SOL, bond none
- `GiJj4MFyM4sCQ1aYQRQA9tqwtZFoaBdSxgNitWjHc2o9` vatIneligible (also: noBond): `low_balance`, Marinade stake `0` SOL, bond none
- `MJnfCZPZFDjKVMDSiNAug4gdeURDM1CpJQtFyL23NL9` uptime (also: vatIneligible, noBond): `low_balance`, Marinade stake `0` SOL, bond none
- `MicobSZgB9CZNvmnFSYbEtMjy7CUui5o6P3XoGTwZC5` uptime (also: vatIneligible, noBond): `low_balance`, Marinade stake `0` SOL, bond `0` SOL
- `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` uptime (also: vatIneligible): `low_balance`, Marinade stake `0` SOL, bond `1.0041` SOL

</details>

<details><summary>ⓘ How it works</summary>

A validator is cut only when the chain refused it at the last epoch boundary (`vat_admitted` false) and it still fails VAT in the running epoch. Without a chain verdict it is not cut. ⚠ marks a validator with a bond and Marinade stake whose only failing gate is VAT; the bid floor is not checked for it.

</details>

### Blacklist
- Evaluated windows ending at epochs `1101`, `1100`
- Added = `0`
- Held = `21`: dry run (`blacklistRules.maxNewListings` is 0), would-be listings, not for approval. `1` from the window ending at epoch `1100`, reported by the previous auction unless its data was late. `19` new accounts, `2` already blacklisted.

<details><summary>Held hits</summary>

  - `2Bgb4T6Zdy9iy2S3xxDRpwdgQHpitoDnZt5aBnCwv3Ez` SLOW_SLOTS_1101: epoch 1100 243ms vs network 200ms; epoch 1101 245ms vs network 200ms
  - `2WUCao1mdk4e7KbXUga6hQr2D9piZ1SFYK4KQt8Mdvzv` SLOW_SLOTS_1101: epoch 1100 280ms vs network 200ms; epoch 1101 280ms vs network 200ms
  - `2hK2uke7ssm7QuBzbrgxBs2aStmFmdKyC12yV2iwvvPm` SLOW_SLOTS_1101: epoch 1100 254ms vs network 200ms; epoch 1101 254ms vs network 200ms
  - `2iWXwF2Q5W6o7yntV2mkbxncB4rYHnX61y3NU8a8EFMJ` SLOW_SLOTS_1101: epoch 1100 290ms vs network 200ms; epoch 1101 290ms vs network 200ms
  - `3JD3jMmnR6g88qff2WZ3cMHJRjJMUk9yVZtmYTYeFrXf` SLOW_SLOTS_1101: epoch 1100 254ms vs network 200ms; epoch 1101 254ms vs network 200ms
  - `4AUED4uj6nSTuANzaAUnGBPJQRmhpDYDwoWJNkoUUBBW` SLOW_SLOTS_1101: epoch 1100 289ms vs network 200ms; epoch 1101 289ms vs network 200ms
  - `5DnWqsJceNamPNNUpMnVr1XQ8anSxcj9TXRD5Rn52prJ` SLOW_SLOTS_1101: epoch 1100 280ms vs network 200ms; epoch 1101 280ms vs network 200ms
  - `6XtfZoG7P9Hjmecg4Da8pqd9A4TzU4QynbwY94Z1ZLcy` SLOW_SLOTS_1101: epoch 1100 253ms vs network 200ms; epoch 1101 253ms vs network 200ms
  - `7qTwituXJJ5dtUwBZXjMNgtAyXJbx3X8V4B9gXFRjK9d` SLOW_SLOTS_1101: epoch 1100 242ms vs network 200ms; epoch 1101 245ms vs network 200ms
  - `AXVwnsmMiaXvwKN9TfRF6eo2JgwrdKf9N9QGyYxYp3Qb` SLOW_SLOTS_1101: epoch 1100 249ms vs network 200ms; epoch 1101 250ms vs network 200ms
  - `CvSb7wdQAFpHuSpTYTJnX5SYH4hCfQ9VuGnqrKaKwycB` SLOW_SLOTS_1101: epoch 1100 288ms vs network 200ms; epoch 1101 288ms vs network 200ms
  - `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` SLOW_SLOTS_1101: epoch 1100 275ms vs network 200ms; epoch 1101 275ms vs network 200ms
  - `FKsC411dik9ktS6xPADxs4Fk2SCENvAiuccQHLAPndvk` SLOW_SLOTS_1101: epoch 1100 244ms vs network 200ms; epoch 1101 245ms vs network 200ms
  - `FiijvR2ibXEHaFqB127CxrL3vSj19K2Kx1jf2RbK4BWS` SLOW_SLOTS_1101: epoch 1100 260ms vs network 200ms; epoch 1101 260ms vs network 200ms
  - `GMeW3doRSeroW6e7gEMLb2Ne8MfmeLzKSBs4XcWtkdBP` SLOW_SLOTS_1101: epoch 1100 253ms vs network 200ms; epoch 1101 253ms vs network 200ms
  - `Gmmjsfpr1cj66zqwaYzEiSPsA1Y438MKXVNPnGZ2zB9Q` SLOW_SLOTS_1101: epoch 1100 254ms vs network 200ms; epoch 1101 254ms vs network 200ms
  - `HCvnhbT3Sn5RsueDisWzzn5FkW8tAqoQK1dr7cvAVzin` SLOW_SLOTS_1101: epoch 1100 275ms vs network 200ms; epoch 1101 275ms vs network 200ms
  - `QodirbUG8AZQBWpHhPJPfjj1xg4AaQUZCVVtwT8YfPi` SLOW_SLOTS_1101: epoch 1100 295ms vs network 200ms; epoch 1101 295ms vs network 200ms (already listed: MALICIOUS_SM_826)
  - `mintrNtxN3PhAB45Pt41XqyKghTTpqcoBkQTZqh96iR` SLOW_SLOTS_1101: epoch 1100 245ms vs network 200ms; epoch 1101 245ms vs network 200ms
  - `xBLpiTwufjcuFCjbk4aCmFy7HUY5D9xy8L1EX2rBwmC` SLOW_SLOTS_1101: epoch 1100 244ms vs network 200ms; epoch 1101 245ms vs network 200ms
  - `5AC692spnjbegP7ttCXJEzUe8S81sLYsqJd8Ae6Zv1xU` SLOW_SLOTS_1100: epoch 1099 248ms vs network 200ms; epoch 1100 249.5ms vs network 200ms (already listed: MALICIOUS_SM_840)

</details>

- Removed = `0`
- Penalties = `0` validators, estimated `0` SOL

<details><summary>ⓘ How it works</summary>

Each hit is one rule matching one validator. More new accounts than `blacklistRules.maxNewListings` (now `0`) holds every hit and adds none; `0` is a dry run. An account already listed under the same rule gives no hit.

</details>
