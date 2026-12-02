# atto-stm.atto

Software transactional memory with conflict detection, retry and consistent snapshots.

## Proof of concept

Run competing transactions and compare committed results to legal serial orders.

## Status

This repository currently documents the proposed scope.

<!-- atto-poc-roadmap-v1 -->
## Implementation roadmap

**First executable demonstration:** Run conflicting increments and compare with serial execution.

### Architecture
- versioned cells
- transaction context
- commit coordinator

Keep state in explicit owners; use typed operations and bounded queues, with deterministic fixtures before real I/O.

### Milestones
1. Define state, operations, errors and a reference oracle; create an Atto package and runnable entry point if absent.
2. Implement the listed components and compare the demo with the oracle.
3. Add applicable actor isolation, cancellation, resource limits, and negative cases for invalid input, overload and duplicates.
4. Add applicable persistence and transport; test interruption, recovery, and deterministic replay.
5. Check the invariant below via property tests and bounded model checking/SMT where practical; document assumptions and counterexamples.
6. Qualify real guest execution and benchmark the fixed workload (throughput, p50/p95/p99 latency, peak memory, allocations).

### Acceptance criteria
- Atomic commit, no lost updates, abort leaves state unchanged.
- Explicitly distinguish planned, implemented, and executed behavior; do not claim production readiness.
- Qualify applicable Java, Rust, LLVM, Forge, Cranelift, .NET, WASM and JS targets separately; AOT and zero-guest-GC where supported. Record pinned source/compiler SHA, command, runner and outcome; zero-step CI is NOT_EXECUTED and host-only tests do not certify guests.
- Keep negative tests, formal assumptions and reproducible workload fixtures. Report compiler/runtime/library gaps to canonical repositories.

Suggested layout: `src/` domain and adapters; `tests/` reference fixtures; `formal/` models; `bench/` workloads; `docs/` evidence. See [Atto specification](https://github.com/atto-lang/atto-spec) and [POC conformance](https://github.com/atto-poc/atto-poc-conformance).
<!-- /atto-poc-roadmap-v1 -->

<!-- atto-poc-implementation-v2 -->
## Detailed implementation design (proposed)

### Components and ownership
Transaction coordinator, versioned cells, read/write sets, commit validator. Expose typed requests/results and keep mutation inside explicit state owners.

### Algorithm and implementation order
Start with single-process optimistic transactions; read versions, stage writes, validate all versions under a bounded commit lock, publish atomically, retry with bounded backoff. Do not expose provisional values.

### Reproducible acceptance scenario
Two concurrent transfers over three accounts; enumerate interleavings and compare outcomes to serial reference, including conflict, abort and overflow.

### Formal verification obligations
Check serializability for bounded histories, conservation and no partial publication. Document scope, assumptions, model bounds and counterexamples; a model is not compiled-guest evidence.

### Performance experiment
Commit latency and conflict rate under 1/2/4/8 workers. Pin workload, toolchain, source and environment; record actual latency distributions, allocations and peak memory.

### Delivery gates
1. Pure deterministic Atto reference fixture and negative tests.
2. Real guest integration; bounded resources and relevant concurrency tests.
3. Property tests and formal checks, then applicable backend parity and measured AOT/zero-guest-GC qualification. Mark unsupported and NOT_EXECUTED explicitly; never substitute host-only evidence.
<!-- /atto-poc-implementation-v2 -->

## Executable foundation (qualification pending)

Serialized optimistic transfer coordinator with expected-version admission, two bounded account balances, all-or-nothing commit and competing stale transactions. No concurrent commit lock, durable log or general STM.

Pinned Java guest and independent SMT qualification. Not native AOT evidence.
