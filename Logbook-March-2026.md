# Logbook — March 2026

## Saturday 1st

### Chain sync improvements (PV)

- Merged [parameterize EpochSlots for Byron codec #116][116]
- Merged [skip DB writes for empty blocks #117][117]
- Merged [handle failed Plutus transactions in UTxO extraction #118][118]
- Merged [add db-query debug tool for RocksDB inspection #119][119]
- Merged [handle failed Plutus transactions (isValid=False) #120][120]

## Sunday 2nd

### MTS migration (PV)

- Merged [swap csmt to mts and introduce CSMTOps adapter #122][122]
- Merged [use cardano-node-clients:devnet sublibrary #124][124]
- Merged [skip DB writes for empty blocks using rollback point counter #125][125]
- Merged [suppress stdout logs when metrics console is active #126][126]
- Closed [#127][i127]

## Monday 3rd

### Dependency bump (PV)

- Merged [bump haskell-mts to b7696e8 #129][129] — pass empty prefix to prefix-scoped API

## Tuesday 4th

### CBOR serialization (PV)

- Merged [switch DB serialization from cereal to CBOR #128][128] — BREAKING CHANGE: DB wipe required
- Merged [wire mts:rollbacks into cardano-utxo-csmt #133][133]
- Closed [#130][i130]

## Wednesday 5th

### Split-mode sync (PV)

- Merged [wire KVOnly to Full split-mode for faster genesis sync #136][136]
- Closed [#137][i137]

## Tuesday 10th

### Org migration (PV)

- Merged [migrate org from paolino to lambdasistemi #144][144] — NixOS runners, cachix-action
- Closed [#143][i143]

## Wednesday 11th

### Timing and CI (PV)

- Merged [measureDuration-based timing, wire BenchOps flags #141][141]
- Merged [switch e2e jobs to NixOS runners #147][147]
- Merged [update remaining cabal.project deps to lambdasistemi #148][148]
- Closed [#145][i145], [#149][i149]

## Thursday 12th

### Count-based finality (PV)

- Merged [count-based finality (block depth, not slot distance) #150][150]
- Opened [#151][i151] — push-based UTxO await via TVar notification
- Closed [#142][i142], [#140][i140]

## Friday 13th

### Mithril extraction and cleanup (PV)

- Merged [skip rollback storage in KVOnly, fix checkpoint persistence #153][153]
- Merged [remove Mithril bootstrap integration #157][157] — deleted 6 library modules, 3 test modules, 2 executables
- Opened [#159][i159] — derive network magic and epoch slots from genesis
- Opened [#152][i152] — use foldTracer from contra-tracer-contrib for metrics
- Closed [#154][i154], [#155][i155], [#45][i45], [#42][i42], [#86][i86], [#48][i48], [#93][i93]

[116]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/116
[117]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/117
[118]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/118
[119]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/119
[120]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/120
[122]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/122
[124]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/124
[125]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/125
[126]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/126
[128]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/128
[129]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/129
[133]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/133
[136]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/136
[141]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/141
[144]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/144
[147]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/147
[148]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/148
[150]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/150
[153]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/153
[157]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/157
[i42]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/42
[i45]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/45
[i48]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/48
[i86]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/86
[i93]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/93
[i127]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/127
[i130]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/130
[i137]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/137
[i140]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/140
[i142]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/142
[i143]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/143
[i145]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/145
[i149]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/149
[i151]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/151
[i152]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/152
[i154]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/154
[i155]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/155
[i159]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/159
