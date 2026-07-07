# speckl-banking-ledger

> Account ledger in Speckl — regulated-industry dark-factory demo

This is one of 7 production-shaped systems built in Speckl, each demonstrating a different dark-factory problem. The dark factory is a system where constraints are strict, feedback loops are tight or absent, and a human can't catch the bug. Speckl is the compile-time layer that bakes human judgment into the runtime so the dark factory inherits the taste instead of trying to interpret it.

## What this proves

A banking ledger is a *dark factory* in the purest sense: constraints are regulatory (no double-spend, balanced books, immutable audit trail), the feedback loop is measured in audits, and a bug in the credit/debit ordering is a compliance violation — not a runtime error.

This repo is `AccountLedger.speck` — an account-ledger specification written in Speckl. It compiles to four deterministic artifacts:

| Artifact | Purpose |
|---|---|
| `AccountLedger.ts` | Typed TypeScript state machine — the runtime substrate |
| `AccountLedger.prov.jsonld` | W3C PROV-O provenance graph |
| `AccountLedger.specbom.cdx.json` | CycloneDX 1.6 SBOM |
| `AccountLedger.specbom.spdx.json` | SPDX 3.0.1 snippet — what your auditor reads |

The invariants in the spec — "every debit has a matching credit," "balance never goes negative on a locked account," "the audit log is append-only" — are machine-checked at compile time, not enforced by hand-written TypeScript.

## How to reproduce

```bash
git clone https://github.com/wscoble/speckl
cd speckl && npm install && npm run build

git clone https://github.com/wscoble/speckl-banking-ledger

node compiler/dist/index.js ../speckl-banking-ledger/AccountLedger.speck \
    -o ../speckl-banking-ledger/out/
```

## The dark-factory problem this solves

In a regulated industry, the unit of trust is not "did the code pass the tests" — it is "can you show me, end to end, what the system is supposed to do, and prove that the binary does that." Speckl makes the spec the artifact. SBOMs track what you *use*; Speckl tracks where it *came from*.

## The other 6 repos in the portfolio

- [speckl-kafka-kraft](https://github.com/wscoble/speckl-kafka-kraft) — **flagship**, distributed-systems consensus
- [speckl-clinical-dosing](https://github.com/wscoble/speckl-clinical-dosing) — patient-safety dark factory
- [speckl-access-control](https://github.com/wscoble/speckl-access-control) — auth/authz dark factory
- [speckl-paxos](https://github.com/wscoble/speckl-paxos) — Byzantine-resilience dark factory
- [speckl-raft](https://github.com/wscoble/speckl-raft) — leader-election dark factory
- [the-soil-beneath-the-code](https://github.com/wscoble/the-soil-beneath-the-code) — the book

## ATS keywords

`HIPAA`, `regulated`, `Provenance`, `SBOM`, `CycloneDX`, `SPDX`, `SLSA`, `Compliance automation`, `audit`, `attestation`, `TypeScript`, `Senior Software Engineer`, `Platform Engineering`, `SRE`, `architecture`.

---

**Maintainer:** [@wscoble](https://github.com/wscoble) · [speckl.scoble.me](https://speckl.scoble.me)
