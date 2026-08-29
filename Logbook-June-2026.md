# Logbook — June 2026

> **Week of Jun 8** — Documentation overhaul: architecture, getting-started, schema and
> run docs were aligned with current code, and AGENTS.md was added. A good moment to
> document the service clearly before it takes on new responsibilities as a trust oracle.

## Friday 12th

### Docs overhaul (PV)

- Merged [docs: align documentation with current code #235][235] — architecture, getting-started, schema and run docs; added AGENTS.md

> **Week of Jun 22** — The UTxO-CSMT takes on a new role: a PoC lands making it a
> second trust oracle for moog, using address-prefixed CSMT keys. The same week, root
> and proof responses were fixed to key by full chain point (slot + blockHash) rather
> than a bare block hash, closing an ambiguity in how callers anchor proofs to the
> chain — both land within two days, closing out the month's active development.

## Tuesday 23rd

### UTxO-CSMT as second trust oracle (PV)

Issue: [#236][i236]

- Opened [PoC: address-prefixed UTxO-CSMT as a second trust oracle for moog #237][237]

## Wednesday 24th

### UTxO-CSMT as second trust oracle (PV)

- Merged [PoC: address-prefixed UTxO-CSMT as a second trust oracle for moog #237][237] — closed [#236][i236]

### Key roots and proofs by chain point (PV)

Issue: [#238][i238]

- Merged [fix(api): key roots/proofs by full chain point (slot, blockHash) #239][239] — closed [#238][i238]

[235]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/235
[237]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/237
[239]: https://github.com/lambdasistemi/cardano-utxo-csmt/pull/239
[i236]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/236
[i238]: https://github.com/lambdasistemi/cardano-utxo-csmt/issues/238
