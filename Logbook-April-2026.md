# Logbook — April 2026

> **Week of Mar 30** — The service gained restoration mode and crash recovery this week:
> chain-follower checkpoint integration, SyncPhase wiring and metrics, and a full E2E
> deterministic crash-recovery test all landed by Friday. The service can now survive
> node restarts and resume from a persisted checkpoint without re-syncing from genesis.

## Wednesday 1st

### Restoration mode (PV)

Issue: [#205][i205]

- Merged [restoration mode with chain-follower checkpoint #206][206] — closed [#205][i205]
- Merged [SyncPhase from Runner state + slot distance, wire tracing, bump deps #208][208] — closed [#207][i207]

## Thursday 2nd

### Fixes and CI (PV)

Issue: [#210][i210]

- Merged [fix: SyncPhase, merkle root query, and metrics rendering #214][214] — closed [#210][i210]
- Merged [Update GitHub Actions to Node.js 24 #215][215]

## Friday 3rd

### E2E crash recovery (PV)

Issue: [#216][i216]

- Merged [E2E crash recovery with deterministic chain #217][217] — closed [#216][i216]

## Saturday 4th

### Pin sweep (PV)

Bumped haskell-mts to `a37b352` and adapted to the API changes. Verified all inclusion
and exclusion proofs hold under crash recovery. Fixed the cardano-node-clients pin to
point at a main commit.

> **Week of Apr 6** — Follow-on hardening and adaptation to upstream changes. Adopted
> `killDuring` from cardano-node-clients, removed the unused `RollbackPoints` RocksDB
> column, then adapted to the haskell-mts breaking proof-format change: `proofRootHash`
> is gone so the verifier computes its own root, and API responses now return a chain
> anchor instead of a server-blessed root hash.

## Monday 6th

### killDuring + cleanup (PV)

Adopted `killDuring` from cardano-node-clients [#222][222], removed the unused
`RollbackPoints` column [#223][223].

## Tuesday 7th

### Proof-format breaking change (PV)

Adapted to haskell-mts removing `proofRootHash` from the inclusion proof — verifier now
computes its own root from the proof, refusing to trust an advertised one. Replaced
`merkleRoot` in proof responses with a chain point: callers can match the proof against
their own computed root and a chain anchor instead of receiving a server-blessed root.

> **Week of Apr 20** — Dependency tracking: bumped haskell-mts to pick up the
> `csmt-core` extraction and deduplication. The API surface is stable; this is a
> routine consumer-side repin as the library evolves.

## Thursday 23rd

### haskell-mts main bump (PV)

- Opened [chore: bump haskell-mts to main HEAD (csmt-core extraction) #232][232]

## Friday 24th

### haskell-mts main bump (PV)

- Merged [chore: bump haskell-mts to main HEAD (csmt-core extraction) #232][232]

[214]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/214
[215]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/215
[206]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/206
[208]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/208
[217]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/217
[222]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/222
[223]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/223
[232]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/232
[i205]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/205
[i207]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/207
[i210]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/210
[i216]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/216
