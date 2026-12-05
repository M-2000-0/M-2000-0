# Patricio Zambrano

I build small, complete pieces of infrastructure — storage, protocols, time, authorization — where the interesting part is the failure mode, and where correctness can be proven rather than demoed.

Every project below is scoped to one hard question, ships with its own test suite and CI, and states in the README what it does **not** do.

## Systems work

### Durability and data

| Project | Stack | The failure it prevents |
|---|---|---|
| [keep](https://github.com/M-2000-0/keep) | Rust | Torn writes and half-committed records after a crash — WAL with CRC framing, recovery, snapshots |
| [sumer](https://github.com/M-2000-0/sumer) | TypeScript | Floating-point money drift — exact BigInt amounts in a double-entry ledger |
| [batten](https://github.com/M-2000-0/batten) | Python | Migrations that lock tables or lose data in production — a linter for zero-downtime SQL |

### Protocols and networks

| Project | Stack | The failure it prevents |
|---|---|---|
| [nomen](https://github.com/M-2000-0/nomen) | Rust | Hand-rolled DNS bugs — wire-format parser, resolver and TTL cache written from the RFC |
| [ferry](https://github.com/M-2000-0/ferry) | TypeScript | Uploads that restart from zero, or corrupt themselves on retry — checksummed, idempotent chunk replay |

### Correctness of shared state

| Project | Stack | The failure it prevents |
|---|---|---|
| [quire](https://github.com/M-2000-0/quire) | TypeScript | Concurrent edits silently overwriting each other — RGA sequence CRDT for plain text |
| [vouch](https://github.com/M-2000-0/vouch) | Python | Authorization drift as apps grow — Zanzibar-style relationship-based access control |
| [heddle](https://github.com/M-2000-0/heddle) | Rust | Unexplainable dependency conflicts — a resolver that reports the derivation chain, not a wall of text |

### Time and failure

| Project | Stack | The failure it prevents |
|---|---|---|
| [solstice](https://github.com/M-2000-0/solstice) | Python | Recurring schedules that skip or double-fire on DST boundaries |
| [jitter](https://github.com/M-2000-0/jitter) | TypeScript | Tests that pass locally and fail under real network faults — seeded, replayable fault injection |

## Other work

- **[ZPX](https://github.com/M-2000-0/ZPX)** — a self-hosting language that collapses backend, frontend, data and config into one syntax. MIT, 248 tests across Python 3.10–3.12.
- **[Osmiridium](https://github.com/M-2000-0/Osmiridium)** — Rust workspace for SPDZ-family secure multi-party computation. Source-available under BUSL-1.1, not an open-source license.

## How this is verified

Each repository carries its own suite (111 tests across the ten) and a CI workflow that runs it on every push. The READMEs are explicit about scope: no claims of production use, benchmarks, or capabilities outside what the code and tests show.

I'm the founder of Voltify, and these projects are what I build in the gaps — chosen so that being wrong is cheap to detect and impossible to hide.
