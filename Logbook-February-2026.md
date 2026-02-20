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

[98]: https://github.com/paolino/cardano-utxo-csmt/pull/98
[i99]: https://github.com/paolino/cardano-utxo-csmt/issues/99
