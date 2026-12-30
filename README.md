# Patricio Zambrano

I build small systems where the failure mode is the point: storage, protocols, time, authorization. Each repository below isolates one way software breaks and ships the test that proves it doesn't.

Founder of [Voltify](https://voltifyagency.com). This is the engineering half of my work — complete implementations written from the specification rather than assembled from libraries, so the interesting decisions stay visible in a few hundred lines.

## Start here

**[cairn](https://github.com/M-2000-0/cairn)** — a crash-safe key-value store in ~300 lines of dependency-free Rust. [![CI](https://github.com/M-2000-0/cairn/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/M-2000-0/cairn/actions/workflows/ci.yml)  
The test truncates the write-ahead log at every byte offset and asserts that reopening returns exactly the acknowledged records.

## The monograph (10 failure-mode systems)

Small, spec-first, dependency-light implementations with machine-checkable claims. Each repo states what it guarantees, what it assumes, and what it does not try to solve.

### Storage and data
- **[cairn](https://github.com/M-2000-0/cairn)** · Rust, 8 tests — checksummed WAL, recovery to the longest valid prefix, snapshot compaction. Prevents torn and half-committed records after a crash.
- **[scrip](https://github.com/M-2000-0/scrip)** · TypeScript, 24 tests — signed `BigInt` minor units and a double-entry ledger that refuses to post anything that doesn't sum to zero. Prevents the float drift that turns cents into audits.
- **[batten](https://github.com/M-2000-0/batten)** · Python, 30 tests — a linter for zero-downtime PostgreSQL migrations: six rules, each with the expand/contract sequence that replaces the unsafe statement. Prevents the migration that locks a table on a Friday.

### Protocols and networks
- **[nomen](https://github.com/M-2000-0/nomen)** · Rust, 23 tests — DNS query encoding and response parsing written against the wire format: backwards-only compression pointers, a jump cap, bounds checks on every read. Prevents hostile packets from hanging a parser.
- **[lighter](https://github.com/M-2000-0/lighter)** · TypeScript, 9 tests — chunked uploads where the server's committed offset is the only truth and every chunk carries a checksum. Prevents resumes that duplicate bytes or restart from zero.

### Correctness of shared state
- **[quire](https://github.com/M-2000-0/quire)** · TypeScript, 12 tests — an RGA sequence CRDT for plain text. Convergence is structural (merge is a union of an id-keyed map), not something a fuzz test hopes for.
- **[vouch](https://github.com/M-2000-0/vouch)** · Python, 25 tests — Zanzibar-style relationship authorization with rewrite rules as data, per-check memoization, and `expand()` that prints the proof path for a grant or a deny.
- **[heddle](https://github.com/M-2000-0/heddle)** · Rust, 15 tests — a dependency resolver that explains failure as a derivation chain: which package, which requirement, which incompatible ranges. Prevents the unreadable conflict wall.

### Time and failure
- **[solstice](https://github.com/M-2000-0/solstice)** · Python, 15 tests — recurring schedules anchored on wall time, with DST gaps and overlaps detected by round-tripping both folds rather than comparing offsets. Prevents the meeting that fires twice in November.
- **[jitter](https://github.com/M-2000-0/jitter)** · TypeScript, 11 tests — a proxy that injects latency, truncated bodies, resets, and duplicate deliveries from a seeded scenario. Prevents retry logic that has only ever seen a healthy server.

## How this is verified

Tests across the ten repositories run by GitHub Actions on every push; each README states its test count and links the run history. The counts are intentionally compact because each test targets a concrete failure mode rather than padding coverage with trivial assertions — a single test in `cairn` sweeps every byte offset of a WAL.

Verification style is matched to the failure mode: byte-offset truncation/reopen sweeps (`cairn`), seeded deterministic fuzz/replay (`quire`, `nomen`, `jitter`), golden corpora (`batten`), and deterministic concurrency/ordering/boundary cases (`scrip`, `lighter`, `vouch`, `heddle`, `solstice`).

Two rules I keep: no dependency unless the dependency is the point, and no claim I cannot point to a test for. That includes the awkward parts:
- `nomen`'s suite compiles locally but cannot execute on my machine — Windows Smart App Control refuses to run unsigned test binaries — so it runs only in CI, and the README says so.
- `heddle` uses plain backtracking rather than clause learning, and the README says that too.

Proof artifacts (CI runs, test sources, and per-repo specs) are linked from each repo README and from the [portfolio page](https://m-2000-0.github.io/).

## Larger experiments

Separate from the monograph (different scope and maintenance expectations):
- **[ZPX](https://github.com/M-2000-0/ZPX)** — a self-hosting language that collapses backend, frontend, data, and config into one syntax. MIT, 212+ test markers (alpha; see repo CI/tests for exact scope). Tradeoff: broader surface area means more drift risk between docs, runtime, and tooling than the monograph repos.
- **[ZPX-STUDIO](https://github.com/M-2000-0/ZPX-STUDIO)**, **[ZPX-physics](https://github.com/M-2000-0/ZPX-physics)**, **[Palladium](https://github.com/M-2000-0/Palladium)** — ZPX-adjacent/tooling experiments and prototypes. Unproven/early: expect rough edges, incomplete packaging, and claims that should be read as exploratory until backed by CI/tests.

---

Building an automation or sales system, or want to talk engineering?  
[voltifyagency.com](https://voltifyagency.com) · [LinkedIn](https://linkedin.com/in/patricio-zambrano-4a622a2b0) · [Book a call](https://cal.com/patricioz/30min)
