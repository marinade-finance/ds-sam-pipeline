## Auction summary

### Stake amounts
- Total network stake = `416,760,751.337` SOL
- Total Marinade stake = `4,618,429.65` SOL
  - SAM stake = `4,618,429.65` SOL
  - Unallocated SAM stake (no auction target) = `0` SOL

### Results stats
- Auction winning rev share = `0.1818352072747537` PMPE
- Eligible validators count = `83`
- Staked validators count = `23`

### VAT
- VAT-ineligible validators = `2`
- VAT is the only gate, with Marinade stake = `0`
- No chain VAT verdict, not cut = `0`

<details><summary>VAT-ineligible validators</summary>

- `BsPzxpDPGdGkiniEkv3Toid5LebECiLr4usrm1HFiyqk` uptime (also: vatIneligible, noBond): `low_balance`, Marinade stake `0` SOL, bond none
- `Ht7wK9baFqZe1SPAkQZWbBzrJWuwQvMWjjSozko1Z48t` clientVersion (also: uptime, vatIneligible, noBond): `low_balance`, Marinade stake `0` SOL, bond none

</details>

<details><summary>ⓘ How it works</summary>

A validator is cut only when the chain refused it at the last epoch boundary (`vat_admitted` false) and it still fails VAT in the running epoch. Without a chain verdict it is not cut. ⚠ marks a validator with a bond and Marinade stake whose only failing gate is VAT; the bid floor is not checked for it.

</details>

### Blacklist
- Evaluated windows ending at epochs `1123`, `1122`
- Added = `0` hits on `0` new accounts (`blacklistRules.maxNewListings` `0`)
- Held = `25` hits on `24` new and `1` already blacklisted accounts: dry run (`blacklistRules.maxNewListings` is 0), no held hit is listed. Listing all of them needs `blacklistRules.maxNewListings` ≥ `24`.

<details><summary>Held hits</summary>

  - `3Z1N2Fkfha4ThNiRwN8RnU6U8dkFJ92DH2TFyLWJf8cj` MALICIOUS_SM_1123: single 12.5% (4/32 blocks, cluster median 0.50%, p=3.09e-5)
  - `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` SLOW_SLOTS_1123: epoch 1122 250ms vs network 200ms; epoch 1123 250ms vs network 200ms
  - `2Bgb4T6Zdy9iy2S3xxDRpwdgQHpitoDnZt5aBnCwv3Ez` SLOW_SLOTS_1123: epoch 1122 250ms vs network 200ms; epoch 1123 250ms vs network 200ms
  - `2WUCao1mdk4e7KbXUga6hQr2D9piZ1SFYK4KQt8Mdvzv` SLOW_SLOTS_1123: epoch 1122 280ms vs network 200ms; epoch 1123 280ms vs network 200ms
  - `2hK2uke7ssm7QuBzbrgxBs2aStmFmdKyC12yV2iwvvPm` SLOW_SLOTS_1123: epoch 1122 254ms vs network 200ms; epoch 1123 254ms vs network 200ms
  - `2iWXwF2Q5W6o7yntV2mkbxncB4rYHnX61y3NU8a8EFMJ` SLOW_SLOTS_1123: epoch 1122 290ms vs network 200ms; epoch 1123 290ms vs network 200ms
  - `3JD3jMmnR6g88qff2WZ3cMHJRjJMUk9yVZtmYTYeFrXf` SLOW_SLOTS_1123: epoch 1122 254ms vs network 200ms; epoch 1123 254ms vs network 200ms
  - `4AUED4uj6nSTuANzaAUnGBPJQRmhpDYDwoWJNkoUUBBW` SLOW_SLOTS_1123: epoch 1122 280ms vs network 200ms; epoch 1123 279ms vs network 200ms
  - `4jEHuQZTNTRYAhxRYEjV3HJ1b4wqdQjnBRdPzFWzkCft` SLOW_SLOTS_1123: epoch 1122 259ms vs network 200ms; epoch 1123 250ms vs network 200ms
  - `4tuMshQNpAFpy1YtEHnSsE5EPN1mAT8FevWvn2UPJHNM` SLOW_SLOTS_1123: epoch 1122 259ms vs network 200ms; epoch 1123 250ms vs network 200ms
  - `5DnWqsJceNamPNNUpMnVr1XQ8anSxcj9TXRD5Rn52prJ` SLOW_SLOTS_1123: epoch 1122 279.5ms vs network 200ms; epoch 1123 279ms vs network 200ms
  - `6XtfZoG7P9Hjmecg4Da8pqd9A4TzU4QynbwY94Z1ZLcy` SLOW_SLOTS_1123: epoch 1122 253ms vs network 200ms; epoch 1123 253.5ms vs network 200ms
  - `AXVwnsmMiaXvwKN9TfRF6eo2JgwrdKf9N9QGyYxYp3Qb` SLOW_SLOTS_1123: epoch 1122 250ms vs network 200ms; epoch 1123 250ms vs network 200ms
  - `Ak5BJzQe2R8qFuyYmaAFPjXuD7XPux3ZNTv52D7rfiqR` SLOW_SLOTS_1123: epoch 1122 250ms vs network 200ms; epoch 1123 250ms vs network 200ms
  - `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` SLOW_SLOTS_1123: epoch 1122 250ms vs network 200ms; epoch 1123 250ms vs network 200ms
  - `CvSb7wdQAFpHuSpTYTJnX5SYH4hCfQ9VuGnqrKaKwycB` SLOW_SLOTS_1123: epoch 1122 254ms vs network 200ms; epoch 1123 254ms vs network 200ms
  - `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` SLOW_SLOTS_1123: epoch 1122 275ms vs network 200ms; epoch 1123 275ms vs network 200ms
  - `DierScgiTrz5AM7mddeJLHYNvafym3XhjjdM51AnKevU` SLOW_SLOTS_1123: epoch 1122 250ms vs network 200ms; epoch 1123 250ms vs network 200ms
  - `FKsC411dik9ktS6xPADxs4Fk2SCENvAiuccQHLAPndvk` SLOW_SLOTS_1123: epoch 1122 250ms vs network 200ms; epoch 1123 250ms vs network 200ms
  - `FWDV5duuz84fTkTpfEjgLFKVVfKbDtqKL2Lx5qNyUyvm` SLOW_SLOTS_1123: epoch 1122 249.5ms vs network 200ms; epoch 1123 250ms vs network 200ms
  - `FiijvR2ibXEHaFqB127CxrL3vSj19K2Kx1jf2RbK4BWS` SLOW_SLOTS_1123: epoch 1122 270ms vs network 200ms; epoch 1123 270ms vs network 200ms
  - `GMeW3doRSeroW6e7gEMLb2Ne8MfmeLzKSBs4XcWtkdBP` SLOW_SLOTS_1123: epoch 1122 253ms vs network 200ms; epoch 1123 253ms vs network 200ms
  - `Gmmjsfpr1cj66zqwaYzEiSPsA1Y438MKXVNPnGZ2zB9Q` SLOW_SLOTS_1123: epoch 1122 254ms vs network 200ms; epoch 1123 254ms vs network 200ms
  - `HCvnhbT3Sn5RsueDisWzzn5FkW8tAqoQK1dr7cvAVzin` SLOW_SLOTS_1123: epoch 1122 270ms vs network 200ms; epoch 1123 270ms vs network 200ms
  - `QodirbUG8AZQBWpHhPJPfjj1xg4AaQUZCVVtwT8YfPi` SLOW_SLOTS_1123: epoch 1122 295ms vs network 200ms; epoch 1123 295ms vs network 200ms (already listed: MALICIOUS_SM_826)

</details>

- Removed = `0`
- Penalties = `0` validators, estimated `0` SOL

<details><summary>ⓘ How it works</summary>

Each hit is one rule matching one validator. More new accounts than `blacklistRules.maxNewListings` (now `0`) holds every hit and adds none; `0` is a dry run. An account already listed under the same rule gives no hit. A hit only from the older window was already judged by the previous auction, provided it ran with the same `blacklistRules` and its summary reports no missing epochs.

</details>
