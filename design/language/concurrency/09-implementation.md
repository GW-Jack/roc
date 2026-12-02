# What Building It Showed

| | |
|---|---|
| Status | The whole proposal is implemented in a fork of the compiler, [GW-Jack/croc](https://github.com/GW-Jack/croc), built between 2026-11-21 and 2026-11-30. Nothing is upstream |
| Record | The fork's `design.md`, section "Suspendable Effects", describes what was built. This page says what building it taught us |

The pages before this one describe the proposal as it was written before any
compiler code existed. Building it confirmed the semantics: the language and
runtime model came through unchanged. It changed how the compiler implements
them in several places, and it put real numbers on the costs, some of which
are higher than the proposal estimated. Where this page and an earlier page
disagree about the implementation or its costs, this page is current.

## What Was Built

- `suspending` and `concurrency` through parsing, checking and the caches.
- The continuation pass, on `.lss` and `.boxy`, including erased calls.
- The task runtime: a counted wake word, cancellation, crash exits, per-task
  record caches, child tasks, and `ParallelTasks` with a tree lock.
- The interpreter, the dev backend, LLVM and wasm.
- Plans, concurrent `for!` loops, `spawn`, the `Concurrent` library and
  `None` builds.
- Atomic counts for `ParallelTasks`, decided by host and sibling visibility.
- `Shared` with `Wait`, `finally!`, `on_failure!`, poisoning, stall detection
  and the release of cycles.
- The library types `Queue`, `Reply`, `Semaphore`, `Pool`, `Latch`,
  `Barrier`, `Watch`, `RwLock` and `Memo`.
- Glue for the task ABI in C, Zig and Rust.
- Reference hosts: a native threaded platform, a browser host and a WASI 0.3
  host.

How it was checked:

- **No cost to programs that don't use it.** The LIR of 504 test programs
  (252 apps under both `.lss` and `.boxy`) stayed byte-identical to upstream
  at nearly every step. At the end, the only difference is from an unrelated
  `List.map` fix.
- **Against the prototype.** 160 random programs with concurrent loops ran
  through the prototype and the compiler, each with a host that answers at
  once and one that pauses at every call, and then cancelled after every
  resume. Results agreed in all 320 uncancelled runs. Hosted calls came in the
  same order in 300 of them, and in all 320 once the prototype followed two
  scheduling rules of the compiler's (below). The 3,624 cancelled runs agreed.
  Crashes, `supervise!` and `Shared` are not in this comparison.
- **The rest.** A typed fuzzer that generates plan loops, the library and
  `Shared`; `None` builds compared with `Tasks` builds (C9); ThreadSanitizer
  on the runtime; a conformance harness of hosts that break each obligation;
  and leak checks with a cancel at every pause, on every backend.

## Where the Implementation Departs From the Proposal

**The pass runs before ARC, not after.** The proposal placed the pass after
ARC, reading a suspension ledger that ARC would publish
([semantics](06-semantics.md#position-in-the-pipeline)). An independent
review of that design found it unsound in about ten ways. For example:

- partly moved records and maybe-uninitialized locals break dropping a whole
  record;
- the tail-recursion rewrite holds frame addresses;
- reference counts would be inserted outside ARC.

The pass now runs before ARC, between reachability and erased-owner
resolution. It emits a `suspend_save` whose saved values ARC treats like any
other use, and a `suspend_return`. There is no ledger. One reason for the
placement: a probe showed that a naive save before ARC makes ARC infer
`owned` for a parameter that a cold branch stores, which pessimizes every
caller, so the save must count as a borrowed use.

**Some optimizations are off in procedures that may pause.** A frame address
can't survive a pause, so these procedures get no tail-recursion modulo cons,
no return-slot destination variants, no deferred erased calls, and no
maybe-uninitialized value across a pause. Code that can't pause keeps all of
them.

**Records come from a per-task cache, not a buffer.** The proposal planned a
reusable per-task buffer. A last-in, first-out buffer doesn't fit: records
are released in the order they were allocated, so in a loop that pauses, a
stack strands freed records under live ones and grows every iteration. Each
task instead keeps free lists per 16-byte size class, up to 512 bytes.

**Cancellation is a request.** A cancelled parked task is aborted and readied,
and its next resume cancels its entries. The proposal cancels a parked task's
descendants at once ([semantics](06-semantics.md)). Results are the same, but
entries already queued may run until that resume. This is an open question
below.

**A loop whose body waits must use the task form.** A loop whose entries
can't pause, but whose body waits on `Shared`, deadlocked under the
sequential form, which runs an entry only after the body. Such a loop is now
compiled in the task form whenever its procedure may wait.

**Cycles are released without holder sets.** The runtime doesn't walk a
state on each store. It keeps, per task, a bit saying whether the task
stored a handle into a cell of an outer task. A cell is released when the
lowest task that hasn't escaped this way ends. The guarantees are the same:
a released cell is unreachable, every cycle is freed, and stall detection
fires on the same condition, since a handle can't cross the host boundary.
The timing is later. A cycle can live until that ancestor ends, where the
proposal frees it once every holder ends. That makes open decision (e)
worse, but it removes the O(n) store walk.

**Effectful functions can't cross a `Tasks` host boundary.** An effectful
function value in a hosted signature of a `Tasks` platform is now a checker
error. The host has no way to run one as a task.

**A `.boxy` program on a `Tasks` platform lowers whole.** Its erased calls
need marks from the whole program. That turns off the fast dev link, unit
images, wasm units and hot reload for such programs, and a `--watch` edit
that moves a program between the two forms is rejected. The proposal gave up
hot reload only across a change to a paused procedure.

**Library types live under `Concurrent`.** `Shared.Queue` and the rest
collided with `Shared`'s own functions, and a top-level builtin type reserves
its module name, so they are `Concurrent.Queue` and so on. `Breaker` and
`Bucket` are left out: they need a clock and a sleep, which `Builtin` doesn't
have.

**The task calls are defined by the program.** `roc_task_resume`,
`roc_task_wake` and `roc_task_cancel` are defined in the compiled program and
call the host's `roc_task_ready` and `roc_task_abort`. LIR has no operand
that names a host symbol, and LLVM internalizes merged builtin definitions,
so this is the only way each backend gets one copy of the runtime's state.

## What It Costs, Measured

Every number here comes from a ReleaseFast compiler on LLVM, on arm64 macOS,
with the reference platform as host. These are medians.

**Pausing.** `bench_pause.roc` pauses at a hosted call the scheduler answers
at once, so a pause includes parking, waking and the scheduler's round trip.
Nanoseconds per pause and resume:

| Depth | No record cache, `malloc` | No record cache, host's allocation cache | Record cache |
|---|---|---|---|
| 1 | 56 | 29 | 20 |
| 4 | 167 | 64 | 42 |
| 16 | 616 | 200 | 124 |

- **About 7 ns per paused frame.** That is three times the hand-lowered C
  benchmark's figure, which was about 2.3 ns per frame (5 ns at depth 1, 40 ns
  at depth 16).
- **Allocation was most of a pause** until each task cached its records.
- **The stackful comparison isn't settled.** The C benchmark's stackful
  switch (21–44 ns) was measured without a scheduler, so these numbers can't
  say at what depth a stackful runtime would win. The claim in
  [decision 1](03-decisions/01-stackful-green-threads.md) that unwinding is
  cheaper up to about 16 paused procedures rests only on the C benchmark.
  Settling it needs a stackful runtime benchmarked on the same host.

**Spawning.** `bench_spawn.roc`, with `malloc`. The cost of an entry that pauses
once, by loop size:

| Loop of | 1 | 4 | 16 | 64 |
|---|---|---|---|---|
| ns per entry | 446 | 254 | 222 | 205 |

A spawned entry costs 247 ns, and the same call made in order costs 14 ns.

**Shared state.** `bench_shared.roc`:

| Operation | ns |
|---|---|
| `get!` | 1.2 |
| `modify!` or `update!` of a `U64` | 1.9 |
| `modify!` that appends to a list | 4.8 |
| A pause | 18.5 |
| A pause, then a `modify!` | 20 |
| Two tasks waiting on each other, per update | 56 |

**Atomic counts.**
- **Before.** The first implementation counted every value live across a
  pause atomically.
- **After.** Records now carry host visibility by links from each saved value
  to the code that reads it back. A value live across a pause then costs the
  same as one that isn't, to within noise. The median round went from 1,527 to
  1,466 ns, a small gain because the round is mostly allocation.
- **Spawn seeds.** Forward-only spawn seeds and mode specialization weren't
  built: `Tasks` builds need no spawn seeds at all, and nothing measured
  called for them.

**What later features cost loops.**
- **Task size.** Child tasks, `ParallelTasks` and `Shared` grew the task from
  752 to 1,008 bytes. A task then lands in macOS `malloc`'s small zone rather
  than its tiny one.
- **Wide loops.** Entries in loops of 4 to 64 cost 1% to 6% more; whole-run
  cycles rose 0.6%. Writing the task in place recovered about half of an
  earlier gap.
- **A smaller task was slower.** A 960-byte task was slower still, so this is
  accepted as a trade-off.
- **Unexplained.** Separately, a pause at depth 16 got 11% slower across
  three later milestones (123, 132, 136 ns), while depths 1 and 4 didn't
  change. The cause is unknown.

**Not yet measured:**
- the status check after each call in compiled code (the C benchmark's 2.5%
  to 5%, and 40% to 58% on wasm, still stand);
- code size;
- compile time;
- any wasm or `ParallelTasks` timing.

## Costs the Proposal Didn't List

- **Format churn.** The checked-module cache version went from 205 to 232 and
  the LIR image format from 84 to 103. Nearly every upstream merge
  conflicted on them, and on the layout goldens.
- **`Builtin.roc` outgrew its embedding limit of 1 MiB,** and the limit was
  raised.
- **One runtime per process.** The interpreter's shim and the builtins object
  each carried a copy of the runtime's state until the task calls became
  program-defined.
- **Crash isolation needs native jump routines.** On wasm and on 32-bit
  targets, a crash in a task still ends the process.
- **Debug checks must compile out.** The conformance monitors once ran in
  release builds and cost 7% to 9% at depth 16.
- **Test surface.** 207 CLI cases for concurrency alone, each run on several
  backends, and module tests that now link LLVM.

## Bugs It Found

The fuzzers and differential tests found bugs in the new code that the
design didn't anticipate:

- an inlined loop owner that repeated a loop id;
- a continuation that declared one join twice;
- a promotion walk that revisited shared tails. Generated programs hit it in
  23 of 100 before the fix and 0 of 300 after;
- values that hosts can see, counted non-atomically under `--opt=speed`;
- the loop deadlock above.

It also exposed about a dozen bugs that were already in the compiler:
- an order dependence in ARC's borrow chains;
- a function specialization (SpecConstr) that duplicated a `let` of a `match`,
  repeating its effects;
- a record update that lost its carried fields;
- `.boxy` match merges;
- a host-visibility gap through addresses;
- misaligned 16-byte allocations from the compiler's default host functions,
  which apps run without a platform host use;
- a 32-bit build break;
- a `var` reassigned inside an `if` condition, which is lost.

These are being followed up upstream one at a time.

## Still Open

- **Cancel timing.** Should cancelling a parked task stop its descendants at
  once, as [semantics](06-semantics.md) says, or at its next resume, as the
  implementation does? Both give the same results. A second difference: a
  loop left with only background entries is readied by the first of them to
  report, not the last.
- **No CPU parallelism without pauses.** Under `ParallelTasks`, a loop whose
  entries never pause runs on one thread, so CPU-bound loops get no
  parallelism. That may be right, given [known gap 7](08-open-questions.md#known-gaps),
  but the proposal doesn't say so.
- **Cycles in long-lived tasks** release later than the proposal says (above),
  so open decision (e) matters more.
- **Performance:** the unexplained slowdown at depth 16 and the cost of wide
  loops.
- **`Breaker` and `Bucket`** need a clock in `Builtin`, or a home outside it.
- **Untested lock rule.** One mutation of the `ParallelTasks` cell locks
  (writing `waits_on_cell` without the tree lock) isn't caught: its race
  window is too small for the threaded tests. Its safety is argued only.
