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

## Sunday 16th

### Prometheus metrics (PV)

- Merged [add valueSpeedoMeter fold #161][161]
- Merged [expose metrics in Prometheus format #163][163]
- Merged [replace dead Mithril phases with SyncPhase #164][164]
- Merged [CBOR deserialization level benchmarks #139][139]

## Monday 17th

### Ops GADT and journal tracing (PV)

- Merged [refactor: use foldTracer for metrics pipeline #165][165]
- Merged [use column-parametric Ops GADT from MTS #167][167]
- Merged [add mkCSMTKVOnlyOps wrapper for Columns #169][169]

## Tuesday 18th

### Bucketed distribution (PV)

- Merged [hash address prefix for uniform CSMT bucket distribution #171][171] — closed [#170][i170]
- Merged [bump MTS with three-tag journal + replay tracing #172][172]
- Merged [bump MTS with crash recovery + DbState tracing #175][175]

## Wednesday 19th

### Chain-follower extraction (PV)

- Merged [pass unguarded replay runner for parallel journal replay #177][177] — closed [#173][i173]
- Merged [replace local Foldl.Extra and Prometheus helpers with contra-tracer-contrib #179][179] — closed [#178][i178]
- Merged [DB crash recovery integration tests #180][180] — closed [#174][i174]
- Merged [persistent rollback counter, remove count threading #181][181] — closed [#176][i176]
- Merged [use chain-follower for abstract types #183][183] — closed [#182][i182]

## Wednesday 26th

### Runner API migration (PV)

- Merged [migrate to chain-follower Backend/Runner API #184][184]
- Merged [remove old Update module and dead tests #186][186]
- Merged [port property tests for pruning and rollback to Runner API #190][190] — closed [#187][i187]
- Merged [port crash recovery tests to Runner API #191][191] — closed [#188][i188]
- Merged [export kvCommonToCSMTOps and fullOpsToCSMTOps from Transaction #193][193] — closed [#192][i192]

## Thursday 27th

### Test coverage and CI (PV)

- Merged [port HTTP endpoint tests to Runner API #194][194] — closed [#189][i189]
- Merged [remove fibonacci sampling modules #196][196] — closed [#195][i195]
- Merged [add property tests for leaf modules #197][197]
- Merged [separate database tests from unit tests #198][198] — closed [#185][i185]
- Merged [add cabal check to CI #199][199]
- Merged [add build gate job #200][200]
- Merged [initialize speckit with project constitution #201][201]
- Merged [replace WithOrigin with WithSentinel in rollback column keys #202][202]

## Sunday 30th

### Push-based UTxO await (PV)

Issue: [#151][i151]

- Merged [add push-based UTxO await via TVar notification #203][203]

[139]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/139
[161]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/161
[163]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/163
[164]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/164
[165]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/165
[167]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/167
[169]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/169
[171]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/171
[172]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/172
[175]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/175
[177]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/177
[179]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/179
[180]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/180
[181]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/181
[183]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/183
[184]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/184
[186]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/186
[190]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/190
[191]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/191
[193]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/193
[194]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/194
[196]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/196
[197]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/197
[198]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/198
[199]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/199
[200]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/200
[201]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/201
[202]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/202
[203]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/203
[i170]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/170
[i173]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/173
[i174]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/174
[i176]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/176
[i178]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/178
[i182]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/182
[i185]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/185
[i187]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/187
[i188]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/188
[i189]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/189
[i192]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/192
[i195]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/195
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
