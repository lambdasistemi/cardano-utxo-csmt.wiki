## Tuesday 17th

### N2C protocol support (PV)

- Merged [feat: add node-to-client protocol support #92][92] — N2C ChainSync alongside existing N2N, new `ChainSyncN2C` and `ConnectionN2C` modules, extended codecs and types, E2E test with Yaci DevKit
- Merged [fix: set bootstrap marker after download, not before #95][95] — download failures no longer leave a stale marker that triggers unnecessary DB wipes on restart
- Closed [#94][i94]

### Rollback status (PV)

Issue: [#73][i73]

- Merged [feat: emit non-ready status during rollback operations #89][89] — `RollingBack` phase in `BootstrapPhase`, `/ready` returns `false` during rollbacks, chain tip slot passed through protocol to Update FSM
- Closed [#73][i73]

### By-address queries (PV)

- Merged [feat: add by-address UTxO query endpoint #96][96] — `GET /utxos-by-address/:address`, CSMT tree keys prefixed with address bytes for prefix-based lookups, `isoK :: Iso' k Key` replacing separate forward/inverse functions, 3 HTTP tests + property tests

### Open work (PV)

- Opened [#93][i93] — make Mithril options unavailable for Devnet at the type level
- Opened [#97][i97] — add CI build gate job

[89]: https://github.com/paolino/cardano-utxo-csmt/pull/89
[92]: https://github.com/paolino/cardano-utxo-csmt/pull/92
[95]: https://github.com/paolino/cardano-utxo-csmt/pull/95
[96]: https://github.com/paolino/cardano-utxo-csmt/pull/96
[i73]: https://github.com/paolino/cardano-utxo-csmt/issues/73
[i93]: https://github.com/paolino/cardano-utxo-csmt/issues/93
[i94]: https://github.com/paolino/cardano-utxo-csmt/issues/94
[i97]: https://github.com/paolino/cardano-utxo-csmt/issues/97

## Friday 20th

### Sub-library visibility (PV)

Issue: [#99][i99]

- Merged [fix: add visibility: public to all sub-libraries #98][98] — added thin main library for haskell.nix compatibility
- Opened [#99][i99] — flaky test: by-address query uses address in generator range

## Tuesday 24th

### Snapshot API adaptation (PV)

- Merged [fix: adapt to rocksdb-kv-transactions snapshot API #100][100] — updated to new snapshot-backed transaction interface

## Friday 27th

### Fresh DB initialization (PV)

Issue: [#101][i101]

- Merged [fix: auto-initialize fresh DB on first use #102][102] — `newRocksDBState` and `createUpdateState` now seed Origin rollback point on fresh DB
- Merged [test: E2E tests for newRocksDBState on fresh DB #103][103]
- Closed [#101][i101]

### Open work (PV)

- Opened [#104][i104] — use cardano-node-clients for E2E tests
- Opened [#105][i105] — refactor: remove ReaderT CSMTContext from transactions
- Opened [feat: add cardano-node-clients E2E integration tests #106][106]

[98]: https://github.com/paolino/cardano-utxo-csmt/pull/98
[100]: https://github.com/paolino/cardano-utxo-csmt/pull/100
[102]: https://github.com/paolino/cardano-utxo-csmt/pull/102
[103]: https://github.com/paolino/cardano-utxo-csmt/pull/103
[106]: https://github.com/paolino/cardano-utxo-csmt/pull/106
[i99]: https://github.com/paolino/cardano-utxo-csmt/issues/99
[i101]: https://github.com/paolino/cardano-utxo-csmt/issues/101
[i104]: https://github.com/paolino/cardano-utxo-csmt/issues/104
[i105]: https://github.com/paolino/cardano-utxo-csmt/issues/105
