# Logbook — February 2026

## Monday 17th

### N2C protocol support (PV)

- Merged [add node-to-client protocol support #92][92]
- Merged [fix: set bootstrap marker after download, not before #95][95]
- Merged [add by-address UTxO query endpoint #96][96] — collectValues + KV lookup, 3 new tests

## Thursday 20th

### Library packaging (PV)

- Merged [add visibility: public to all sub-libraries #98][98]

## Monday 24th

### RocksDB snapshot API (PV)

- Merged [adapt to rocksdb-kv-transactions snapshot API #100][100]

## Thursday 27th

### Fresh DB and composability (PV)

- Merged [auto-initialize fresh DB on first use #102][102]
- Merged [E2E tests for newRocksDBState on fresh DB #103][103]
- Merged [add cardano-node-clients E2E integration tests #106][106]
- Merged [remove ReaderT CSMTContext from CSMT transactions #107][107] — explicit FromKV and Hashing, enables mapColumns
- Closed [#104][i104], [#105][i105]

## Friday 28th

### Devnet and era projection (PV)

- Merged [replace Yaci with cardano-node devnet in E2E tests #109][109]
- Merged [era projection and genesis bootstrap #110][110] — all pre-Conway TxOuts projected to BabbageTxOut ConwayEra
- Merged [Byron genesis bootstrap for from-genesis sync #111][111]

[92]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/92
[95]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/95
[96]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/96
[98]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/98
[100]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/100
[102]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/102
[103]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/103
[106]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/106
[107]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/107
[109]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/109
[110]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/110
[111]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/111
[i104]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/104
[i105]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/105
