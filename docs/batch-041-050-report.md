# Project 100 — Batch 041–050 consolidated report

Report date: **2026-12-02**. Level 5 — Systems Engineering. This report records implemented behavior, measured verification and immutable publication evidence. Personal study and independent practice remain pending.

## Delivery outcome

**Overall mission: PASS — 10/10 application releases implemented, published and verified at their exact final commits with matching successful CI.** The updated portfolio was deployed and verified live; the master index was synchronized and its actual remote README verified. All ten independent learner challenges remain unimplemented.

**Current curriculum: 50 Implemented / 50 Planned / 0 Completed.** The pre-batch baseline was 40 / 60 / 0. Project 000 is the separate professional portfolio and is excluded. The original 100 IDs, titles, levels and ordering are preserved. All new documentationReviewed, personalWalkthrough and independentChange flags remain false.

## Verified final application releases

Each PASS means actual GitHub ownership/public visibility/default main were checked, local HEAD and origin/main matched remote main, the working tree was clean, all published file blobs matched, and CI succeeded for that exact SHA.

| Project | Result | Exact final published SHA | Matching successful CI | Verified file blobs |
| --- | --- | --- | --- | ---: |
| [041 — Unix Shell](https://github.com/davidkairu1999/041-unix-shell) | PASS | [`8c9c6bb4acdd71a786052bdbae215a54d4291ec9`](https://github.com/davidkairu1999/041-unix-shell/commit/8c9c6bb4acdd71a786052bdbae215a54d4291ec9) | [Run 47021194803](https://github.com/davidkairu1999/041-unix-shell/actions/runs/47021194803) | 25 |
| [042 — Custom Memory Allocator](https://github.com/davidkairu1999/042-custom-memory-allocator) | PASS | [`0cabe23f03eb0b93163ea881457ef6839f4a049a`](https://github.com/davidkairu1999/042-custom-memory-allocator/commit/0cabe23f03eb0b93163ea881457ef6839f4a049a) | [Run 47021216520](https://github.com/davidkairu1999/042-custom-memory-allocator/actions/runs/47021216520) | 20 |
| [043 — Multithreaded HTTP Server](https://github.com/davidkairu1999/043-multithreaded-http-server) | PASS | [`7f54e33a188b2105ae2baf4f8e65eac00e2ffbf1`](https://github.com/davidkairu1999/043-multithreaded-http-server/commit/7f54e33a188b2105ae2baf4f8e65eac00e2ffbf1) | [Run 47023262060](https://github.com/davidkairu1999/043-multithreaded-http-server/actions/runs/47023262060) | 31 |
| [044 — In-Memory Key-Value Store](https://github.com/davidkairu1999/044-in-memory-key-value-store) | PASS | [`5cc59432d3727f48cb63f438f00411e22b71ca52`](https://github.com/davidkairu1999/044-in-memory-key-value-store/commit/5cc59432d3727f48cb63f438f00411e22b71ca52) | [Run 47024722997](https://github.com/davidkairu1999/044-in-memory-key-value-store/actions/runs/47024722997) | 21 |
| [045 — File Synchronization Utility](https://github.com/davidkairu1999/045-file-synchronization-utility) | PASS | [`8bad0a7cbba40c2e305a68836996af3b081261e1`](https://github.com/davidkairu1999/045-file-synchronization-utility/commit/8bad0a7cbba40c2e305a68836996af3b081261e1) | [Run 47027952267](https://github.com/davidkairu1999/045-file-synchronization-utility/actions/runs/47027952267) | 27 |
| [046 — CPU Scheduling Simulator](https://github.com/davidkairu1999/046-cpu-scheduling-simulator) | PASS | [`6d021ff4a7156f1e8ddd5e777ffb8f885b2d747c`](https://github.com/davidkairu1999/046-cpu-scheduling-simulator/commit/6d021ff4a7156f1e8ddd5e777ffb8f885b2d747c) | [Run 47029236014](https://github.com/davidkairu1999/046-cpu-scheduling-simulator/actions/runs/47029236014) | 20 |
| [047 — Virtual File System](https://github.com/davidkairu1999/047-virtual-file-system) | PASS | [`2f7b3c8e7a7e25f966078f6d06486529b072a97d`](https://github.com/davidkairu1999/047-virtual-file-system/commit/2f7b3c8e7a7e25f966078f6d06486529b072a97d) | [Run 47030896103](https://github.com/davidkairu1999/047-virtual-file-system/actions/runs/47030896103) | 21 |
| [048 — Concurrent Job Scheduler](https://github.com/davidkairu1999/048-concurrent-job-scheduler) | PASS | [`7dc99e20a8af46b567650ed4a9074e35315b406f`](https://github.com/davidkairu1999/048-concurrent-job-scheduler/commit/7dc99e20a8af46b567650ed4a9074e35315b406f) | [Run 47032801592](https://github.com/davidkairu1999/048-concurrent-job-scheduler/actions/runs/47032801592) | 26 |
| [049 — Network Protocol Inspector](https://github.com/davidkairu1999/049-network-protocol-inspector) | PASS | [`5ca32e49985b5a10fec2888fb8bd9e60f8e4ef59`](https://github.com/davidkairu1999/049-network-protocol-inspector/commit/5ca32e49985b5a10fec2888fb8bd9e60f8e4ef59) | [Run 47034781004](https://github.com/davidkairu1999/049-network-protocol-inspector/actions/runs/47034781004) | 23 |
| [050 — Embedded Storage Engine](https://github.com/davidkairu1999/050-embedded-storage-engine) | PASS | [`778e87ba050fe1ecd7d2843469c276f1acf355a5`](https://github.com/davidkairu1999/050-embedded-storage-engine/commit/778e87ba050fe1ecd7d2843469c276f1acf355a5) | [Run 47036936829](https://github.com/davidkairu1999/050-embedded-storage-engine/actions/runs/47036936829) | 25 |

## Verification scope

C projects use strict C17 warnings, normal/debug builds, deterministic unit tests, real executable tests with bounded deadlines, separate ASan/UBSan configurations, actual LLVM line/branch coverage, synthetic terminal demonstrations and clean-checkout Linux CI. Local macOS clean Git archives separately verify the published source. TSan applies to 043 and 048 where the runtime supports it. Sanitizer success covers executed paths and does not prove all possible defects absent. No fictitious third-party C vulnerability audit is claimed.

Project 045 uses a Python 3.12 isolated environment with fully pinned development dependencies and no external runtime dependencies. Ruff, pytest with subprocess-inclusive statement/branch coverage, pip consistency/audit, source/wheel builds and fresh installed-package/module/console checks are measured separately from C sanitizers. Its local two filesystem-capability skips are distinct from Linux CI, where all 58 tests passed.

Projects 043 and 048 passed full TSan suites locally and in Linux CI. Project 041's clean macOS archive is source-equivalent to its final documentation-only correction; Project 044's archive is source-equivalent to its final whitespace-attribute commit. Project 045's clean macOS archive includes a fresh install, lint/format, tests, consistency/audit, distributions, installed-wheel checks and actual demo at its exact final SHA.

Coverage counts below are locally measured source lines/branch outcomes for C, and statements/branch outcomes for Python. Repeated sanitizer/CI runs are not additional unique test cases.

| Project | Recorded tests | Lines or statements | Branch outcomes |
| --- | --- | --- | --- |
| 041 | 83 parser assertions + 51 executor fault assertions; 37 executable tests | 325/389 (83.55%) | 274/369 (74.25%) |
| 042 | 14 C cases; 8 executable tests | 182/189 (96.30%) | 122/156 (78.21%) |
| 043 | 21 C cases; 17 executable tests | 442/496 (89.11%) | 414/595 (69.58%) |
| 044 | 13 C cases; 16 executable tests | 423/432 (97.92%) | 331/409 (80.93%) |
| 045 | 56 passed + 2 local capability skips; 58 passed in Linux CI | 418/464 (90.09%) | 133/168 (79.17%) |
| 046 | 10 C cases; 17 executable tests | 358/364 (98.35%) | 300/342 (87.72%) |
| 047 | 12 C cases; 16 executable tests | 443/450 (98.44%) | 402/544 (73.90%) |
| 048 | 12 C cases; 17 executable tests | 359/379 (94.72%) | 345/396 (87.12%) |
| 049 | 13 C cases; 17 executable tests | 392/397 (98.74%) | 210/224 (93.75%) |
| 050 | 13 C cases; 17 executable tests | 425/433 (98.15%) | 456/506 (90.12%) |

## Individual implementation evidence

### 041 — Unix Shell

**PASS.** [Public repository](https://github.com/davidkairu1999/041-unix-shell). Exact SHA `8c9c6bb4acdd71a786052bdbae215a54d4291ec9`; [matching successful CI](https://github.com/davidkairu1999/041-unix-shell/actions/runs/47021194803).

**Documentation:** [README](https://github.com/davidkairu1999/041-unix-shell/blob/8c9c6bb4acdd71a786052bdbae215a54d4291ec9/README.md), [architecture](https://github.com/davidkairu1999/041-unix-shell/blob/8c9c6bb4acdd71a786052bdbae215a54d4291ec9/docs/architecture.md), [verification](https://github.com/davidkairu1999/041-unix-shell/blob/8c9c6bb4acdd71a786052bdbae215a54d4291ec9/docs/verification.md), [measured JSON](https://github.com/davidkairu1999/041-unix-shell/blob/8c9c6bb4acdd71a786052bdbae215a54d4291ec9/docs/verification.json), [actual terminal demonstration](https://github.com/davidkairu1999/041-unix-shell/blob/8c9c6bb4acdd71a786052bdbae215a54d4291ec9/docs/demo.txt), [learning guide](https://github.com/davidkairu1999/041-unix-shell/blob/8c9c6bb4acdd71a786052bdbae215a54d4291ec9/docs/learning-guide.md), [individual report](https://github.com/davidkairu1999/041-unix-shell/blob/8c9c6bb4acdd71a786052bdbae215a54d4291ec9/docs/project-report.md).

**Independent learner challenge — unimplemented:** Opt-in append redirection with regular-file checks and focused tests; unimplemented.

#### Scope

The application is a bounded foreground POSIX command interpreter written in C17.
It demonstrates command tokenization, quote and escape handling, builtins,
external execution, pipelines, explicit redirection and child collection. It
uses `fork`, `execvp`, `pipe`, `dup2` and `waitpid`; the implementation does not wrap
another complete shell to provide these features.

#### Architecture and engineering decisions

The input loop, parser and executor are separate modules. A pipeline owns a
fixed-size string buffer; argument and redirection pointers borrow from it.
Limits bound lines, tokens, arguments and pipeline stages. The parser validates
the whole line before execution.

Every successfully created child is tracked for collection. Unused descriptors
must be closed in parent and child processes so downstream commands can observe
EOF. Output redirection exclusively creates new files and refuses existing paths.
The final stage's exit status represents a pipeline, while collection still
covers every child.

This limited grammar deliberately avoids expansion, substitution, background
jobs and job-control complexity. The tradeoff is a smaller, readable mechanism
whose unsupported syntax can be described and tested precisely.

#### Verification and release evidence

The authoritative measured results, compiler versions, sanitizer scope and
coverage are in [verification](https://github.com/davidkairu1999/041-unix-shell/blob/8c9c6bb4acdd71a786052bdbae215a54d4291ec9/docs/verification.md). The actual synthetic terminal
demonstration is [demo.txt](https://github.com/davidkairu1999/041-unix-shell/blob/8c9c6bb4acdd71a786052bdbae215a54d4291ec9/docs/demo.txt). Test counts, coverage percentages and
publication success must be taken from those executed checks, not inferred from
the presence of test files or workflow configuration.

The public source destination is
[davidkairu1999/041-unix-shell](https://github.com/davidkairu1999/041-unix-shell).
The exact published SHA and matching successful GitHub Actions run are recorded
in the consolidated batch release report after remote verification. Local
verification passed 83 parser assertions, 51 executor fault assertions and 37
integration tests in normal, ASan and UBSan configurations. LLVM measured 83.55%
line coverage and 74.25% branch coverage; see the scope limits in verification.

#### Limitations

The shell is educational and runs external commands with the invoking account's
permissions. It is not a sandbox, production shell or complete POSIX shell.
External commands may have side effects and may run indefinitely; the verification
harness applies deadlines to its owned synthetic subprocesses. No public service
deployment is involved. Sanitizer success is bounded evidence, not proof that
every possible defect is absent.

#### Learning and independent work

Personal documentation review, code walkthrough and independently implemented
change remain pending. The reserved challenge is explicitly opted-in append
redirection with regular-file checks and focused tests. It remains unimplemented.
The [learning guide](https://github.com/davidkairu1999/041-unix-shell/blob/8c9c6bb4acdd71a786052bdbae215a54d4291ec9/docs/learning-guide.md) provides reading order, explanations,
prediction/debugging exercises and interview questions.

#### Draft résumé evidence

Evidence-based draft, subject to confirmed publication:

> Built a bounded C17 foreground shell with deterministic quote parsing, builtins,
> POSIX process pipelines, exclusive output creation and child cleanup; verified
> parser boundaries and executable behavior with automated tests, sanitizers and
> measured source coverage.

This is an implementation evidence draft. It does not establish personal mastery,
independent learner completion or production suitability.

### 042 — Custom Memory Allocator

**PASS.** [Public repository](https://github.com/davidkairu1999/042-custom-memory-allocator). Exact SHA `0cabe23f03eb0b93163ea881457ef6839f4a049a`; [matching successful CI](https://github.com/davidkairu1999/042-custom-memory-allocator/actions/runs/47021216520).

**Documentation:** [README](https://github.com/davidkairu1999/042-custom-memory-allocator/blob/0cabe23f03eb0b93163ea881457ef6839f4a049a/README.md), [architecture](https://github.com/davidkairu1999/042-custom-memory-allocator/blob/0cabe23f03eb0b93163ea881457ef6839f4a049a/docs/architecture.md), [verification](https://github.com/davidkairu1999/042-custom-memory-allocator/blob/0cabe23f03eb0b93163ea881457ef6839f4a049a/docs/verification.md), [measured JSON](https://github.com/davidkairu1999/042-custom-memory-allocator/blob/0cabe23f03eb0b93163ea881457ef6839f4a049a/docs/verification.json), [actual terminal demonstration](https://github.com/davidkairu1999/042-custom-memory-allocator/blob/0cabe23f03eb0b93163ea881457ef6839f4a049a/docs/demo.txt), [learning guide](https://github.com/davidkairu1999/042-custom-memory-allocator/blob/0cabe23f03eb0b93163ea881457ef6839f4a049a/docs/learning-guide.md), [individual report](https://github.com/davidkairu1999/042-custom-memory-allocator/blob/0cabe23f03eb0b93163ea881457ef6839f4a049a/docs/project-report.md).

**Independent learner challenge — unimplemented:** arena_realloc preserving existing allocations on failure; unimplemented.

#### Implemented scope

A C17 arena with its own initialization, allocation, free, destruction,
statistics and invariant-checking API. One bounded backing allocation contains
aligned in-band headers and payloads. Physical first-fit scans split useful
remainders; freeing coalesces adjacent holes. The executable demonstrates an
allocation failing because free space is separated, then succeeding after
coalescing.

#### Architecture and decisions

The allocator stores private headers and traverses checked physical offsets.
It validates all metadata before mutation, rejects arithmetic overflow, and
compares free targets only for equality against known allocation starts. No
arbitrary supplied pointer is dereferenced or subtracted. Failed allocations
preserve existing state. Statistics derive from headers rather than cached
counters and obey a documented conservation equation.

The 1 MiB maximum, single-threaded API and O(block-count) validation favor readable
mechanisms and deterministic tests. The program does not intercept the process's
real allocator. Distinguishing requested and reserved bytes exposes internal
fragmentation directly.

#### Verification and release

[Verification](https://github.com/davidkairu1999/042-custom-memory-allocator/blob/0cabe23f03eb0b93163ea881457ef6839f4a049a/docs/verification.md) and [machine-readable results](https://github.com/davidkairu1999/042-custom-memory-allocator/blob/0cabe23f03eb0b93163ea881457ef6839f4a049a/docs/verification.json)
record actual compiler versions, test counts, measured line/branch coverage,
sanitizer results and platform scope. [demo.txt](https://github.com/davidkairu1999/042-custom-memory-allocator/blob/0cabe23f03eb0b93163ea881457ef6839f4a049a/docs/demo.txt) contains captured
execution output. GitHub release SHA and matching successful workflow evidence
are recorded by the publication checkpoint after those facts are verified.

The presence of tests or workflow configuration is not itself evidence that
those checks ran. Local macOS results and remote Linux results must remain
distinguishable.

The completed local run passed strict normal/debug builds, 14 named C cases
(760,448 assertions, including 2,000 model operations), eight executable cases,
separate ASan and UBSan suites, and the actual fragmentation demo. LLVM measured
182/189 source lines (96.30%) and 122/156 branch outcomes (78.21%). These are local
Apple Clang 21 arm64 macOS measurements. No third-party C vulnerability audit or
single-threaded TSan result is claimed.

#### Limitations

The arena is single-threaded, supports fundamental alignment, returns uninitialized
payloads, and does not implement realloc. Clients must obey requested bounds and
lifetimes. A stale pointer can match a reused allocation address. The implementation
does not repair arbitrary metadata corruption, authenticate forged arena objects,
or claim production allocator suitability. ASan's backing-allocation view does
not cover every internal suballocation boundary.

#### Personal learning and independent challenge

Documentation review, personal code walkthrough and independent change remain
pending. The reserved challenge is `arena_realloc` with failure preservation of
the old allocation; it is unimplemented. See the [learning guide](https://github.com/davidkairu1999/042-custom-memory-allocator/blob/0cabe23f03eb0b93163ea881457ef6839f4a049a/docs/learning-guide.md)
for reading order, exercises and interview prompts.

#### Evidence-based draft résumé bullet

Built a bounded C17 arena allocator with aligned first-fit allocation, block
splitting, adjacent-hole coalescing and invariant-based accounting; verified
fragmentation, invalid frees and allocation preservation through deterministic
model tests, actual executable checks and measured sanitizer/coverage runs.

This draft describes the implemented system and recorded verification. It does
not claim personal mastery, independent learning completion or production use.

### 043 — Multithreaded HTTP Server

**PASS.** [Public repository](https://github.com/davidkairu1999/043-multithreaded-http-server). Exact SHA `7f54e33a188b2105ae2baf4f8e65eac00e2ffbf1`; [matching successful CI](https://github.com/davidkairu1999/043-multithreaded-http-server/actions/runs/47023262060).

**Documentation:** [README](https://github.com/davidkairu1999/043-multithreaded-http-server/blob/7f54e33a188b2105ae2baf4f8e65eac00e2ffbf1/README.md), [architecture](https://github.com/davidkairu1999/043-multithreaded-http-server/blob/7f54e33a188b2105ae2baf4f8e65eac00e2ffbf1/docs/architecture.md), [verification](https://github.com/davidkairu1999/043-multithreaded-http-server/blob/7f54e33a188b2105ae2baf4f8e65eac00e2ffbf1/docs/verification.md), [measured JSON](https://github.com/davidkairu1999/043-multithreaded-http-server/blob/7f54e33a188b2105ae2baf4f8e65eac00e2ffbf1/docs/verification.json), [actual terminal demonstration](https://github.com/davidkairu1999/043-multithreaded-http-server/blob/7f54e33a188b2105ae2baf4f8e65eac00e2ffbf1/docs/demo.txt), [learning guide](https://github.com/davidkairu1999/043-multithreaded-http-server/blob/7f54e33a188b2105ae2baf4f8e65eac00e2ffbf1/docs/learning-guide.md), [individual report](https://github.com/davidkairu1999/043-multithreaded-http-server/blob/7f54e33a188b2105ae2baf4f8e65eac00e2ffbf1/docs/project-report.md).

**Independent learner challenge — unimplemented:** Synchronized per-route counts and latency metrics; unimplemented.

#### Implemented functionality

A bounded C17 HTTP server accepts IPv4 loopback connections, serves GET and
HEAD for three fixed synthetic routes, validates request framing, and produces
correct status and byte-length responses. It uses a fixed pthread pool and
bounded FIFO queue, handles partial socket operations, enforces absolute
monotonic deadlines, rejects overload, and drains accepted work during shutdown.

#### Architecture and important invariants

The acceptor owns each new descriptor until queue submission succeeds. The
pool then owns it through dequeue, handler execution and exactly one close.
Queue state is mutex-protected; condition variables are used in predicate loops.
Socket service executes outside the queue lock. Deadlines begin at acceptance,
so queue residence and fragmented reads cannot reset a client's lifetime.

The parser reads bounded byte spans and rejects ambiguous framing. All responses
derive from fixed literals. A self-pipe wakes the accept loop for SIGINT/SIGTERM;
workers inherit blocked termination signals, drain accepted work and are joined.
Maximum workers, queued connections, request size and lifetime are explicit.

#### Verification and release evidence

The local clean build passed strict normal/debug compilation, 21 named C cases,
17 executable tests, 1,000 malformed parser inputs and 20 gated concurrency
stress repetitions. Separate ASan, UBSan and TSan full suites passed. LLVM
measured 442/496 source lines (89.11%) and 414/595 branch outcomes (69.58%).
The actual loopback demo verified GET, HEAD, 404 and graceful exit 0.

These measurements use Apple Clang 21 on arm64 macOS. See
[verification](https://github.com/davidkairu1999/043-multithreaded-http-server/blob/7f54e33a188b2105ae2baf4f8e65eac00e2ffbf1/docs/verification.md), [structured results](https://github.com/davidkairu1999/043-multithreaded-http-server/blob/7f54e33a188b2105ae2baf4f8e65eac00e2ffbf1/docs/verification.json),
[coverage report](https://github.com/davidkairu1999/043-multithreaded-http-server/blob/7f54e33a188b2105ae2baf4f8e65eac00e2ffbf1/docs/coverage.txt), and [actual demo](https://github.com/davidkairu1999/043-multithreaded-http-server/blob/7f54e33a188b2105ae2baf4f8e65eac00e2ffbf1/docs/demo.txt). Exact publication
SHA, public repository ownership and matching successful Linux workflow evidence
are recorded by the release checkpoint after verification. No remote success
is inferred from local tests or workflow configuration.

No third-party C vulnerability audit is claimed. The application and Python
test harness have no external runtime package dependencies.

#### Decisions and limitations

The implementation deliberately supports only a strict HTTP/1.1 subset with
ASCII Host syntax, exact literal routes and zero request bodies. It has no TLS,
keep-alive, filesystem serving, forwarding, uploads, public binding, metrics or
production-security claim. Later unsolicited post-header bytes are discarded on
close. Saturation responses are best-effort and bounded; a slow peer may receive
an incomplete response. FIFO queueing does not guarantee parallel completion
order, and deadline-based draining is not a hard real-time guarantee.

Test coverage leaves some rare OS initialization and synchronization failures
unexercised. Sanitizer success is evidence about executed paths, not proof that
all possible memory or concurrency defects are absent.

#### Learning and independent challenge

Documentation review, personal code walkthrough and independently implemented
change remain pending. The reserved challenge—synchronized per-route counts
and latency metrics—is intentionally unimplemented. The [learning guide](https://github.com/davidkairu1999/043-multithreaded-http-server/blob/7f54e33a188b2105ae2baf4f8e65eac00e2ffbf1/docs/learning-guide.md)
contains source-reading order, predictions, debugging exercises and interview
questions.

#### Evidence-based draft résumé bullet

Built a bounded C17/pthreads loopback HTTP server with defensive byte parsing,
FIFO worker admission, monotonic request deadlines and graceful shutdown;
verified protocol behavior and concurrent resource ownership through gated
unit tests, real socket integration, separate sanitizers and measured coverage.

This draft describes implemented functionality and recorded verification; it
does not claim personal mastery, independent learning completion or production use.

### 044 — In-Memory Key-Value Store

**PASS.** [Public repository](https://github.com/davidkairu1999/044-in-memory-key-value-store). Exact SHA `5cc59432d3727f48cb63f438f00411e22b71ca52`; [matching successful CI](https://github.com/davidkairu1999/044-in-memory-key-value-store/actions/runs/47024722997).

**Documentation:** [README](https://github.com/davidkairu1999/044-in-memory-key-value-store/blob/5cc59432d3727f48cb63f438f00411e22b71ca52/README.md), [architecture](https://github.com/davidkairu1999/044-in-memory-key-value-store/blob/5cc59432d3727f48cb63f438f00411e22b71ca52/docs/architecture.md), [verification](https://github.com/davidkairu1999/044-in-memory-key-value-store/blob/5cc59432d3727f48cb63f438f00411e22b71ca52/docs/verification.md), [measured JSON](https://github.com/davidkairu1999/044-in-memory-key-value-store/blob/5cc59432d3727f48cb63f438f00411e22b71ca52/docs/verification.json), [actual terminal demonstration](https://github.com/davidkairu1999/044-in-memory-key-value-store/blob/5cc59432d3727f48cb63f438f00411e22b71ca52/docs/demo.txt), [learning guide](https://github.com/davidkairu1999/044-in-memory-key-value-store/blob/5cc59432d3727f48cb63f438f00411e22b71ca52/docs/learning-guide.md), [individual report](https://github.com/davidkairu1999/044-in-memory-key-value-store/blob/5cc59432d3727f48cb63f438f00411e22b71ca52/docs/project-report.md).

**Independent learner challenge — unimplemented:** Bounded LRU eviction with defined TTL interaction; unimplemented.

#### Implemented scope

A local C17 hash-table store supporting SET, GET, DEL, EXISTS, TTL and STATS.
Separate collision chains, controlled resizing, copied key/value ownership,
monotonic expiry and bounded heap accounting are implemented directly. A strict
tab-separated CLI preserves empty values and reports missing versus expired keys.
No network service or persistent database is wrapped or deployed.

#### Architecture and decisions

Eight initial buckets grow above 75% load, with explicit bucket, entry, string,
TTL and memory bounds. FNV-1a64 selects buckets while exact key comparisons
resolve collisions. Each entry uses one owned allocation. Replacement entries
and resized buckets are prepared before any existing links change, preserving
state on allocation failure. The memory cap includes temporary preparation.

An injectable monotonic clock supports deterministic expiry tests. First
observation removes an expired entry and reports EXPIRED; later lookup reports
MISSING. Empty values remain successful zero-length results. Physical expired
entries occupy quotas until observed, and statistics expose that distinction.

#### Verification and release evidence

[Measured verification](https://github.com/davidkairu1999/044-in-memory-key-value-store/blob/5cc59432d3727f48cb63f438f00411e22b71ca52/docs/verification.md), [machine-readable results](https://github.com/davidkairu1999/044-in-memory-key-value-store/blob/5cc59432d3727f48cb63f438f00411e22b71ca52/docs/verification.json)
and the [actual demonstration](https://github.com/davidkairu1999/044-in-memory-key-value-store/blob/5cc59432d3727f48cb63f438f00411e22b71ca52/docs/demo.txt) record commands and observations. Local
macOS results and published Linux CI evidence remain distinct. The release
checkpoint records the final published SHA and matching successful workflow only
after GitHub verification.

The completed local macOS run passed strict normal/debug builds, 13 named C
cases containing 259,028 assertions and 2,000 vector-model operations, 16 actual
executable cases, separate ASan/UBSan builds and the deterministic demo. LLVM
measured 423/432 lines (97.92%) and 331/409 branch outcomes (80.93%). There are no
third-party C dependencies to audit; TSan is not applicable to this single-threaded
implementation.

#### Limitations

Single-threaded process-local storage, printable ASCII keys/values, no persistence,
no network protocol, no background expiry sweep and no LRU eviction. GET views
are borrowed and can be invalidated by mutations, including lazy expiry. The
hash is noncryptographic and bounded model/sanitizer tests do not prove every
possible defect absent.

#### Personal learning and independent challenge

Documentation review, code walkthrough and independently implemented change
remain pending. The reserved challenge is bounded LRU eviction with defined TTL
interaction; it remains unimplemented. Reading order, prediction exercises,
debugging exercises and interview questions are in the [learning guide](https://github.com/davidkairu1999/044-in-memory-key-value-store/blob/5cc59432d3727f48cb63f438f00411e22b71ca52/docs/learning-guide.md).

#### Draft résumé evidence

Built a bounded C17 key-value store with separate-chaining collisions, controlled
hash-table growth, transactional allocation-failure handling and injectable
monotonic TTL; verified state preservation and expiry behavior through deterministic
reference-model tests, real executable checks, sanitizers and source coverage.

This describes implementation evidence, not personal mastery or production use.

### 045 — File Synchronization Utility

**PASS.** [Public repository](https://github.com/davidkairu1999/045-file-synchronization-utility). Exact SHA `8bad0a7cbba40c2e305a68836996af3b081261e1`; [matching successful CI](https://github.com/davidkairu1999/045-file-synchronization-utility/actions/runs/47027952267).

**Documentation:** [README](https://github.com/davidkairu1999/045-file-synchronization-utility/blob/8bad0a7cbba40c2e305a68836996af3b081261e1/README.md), [architecture](https://github.com/davidkairu1999/045-file-synchronization-utility/blob/8bad0a7cbba40c2e305a68836996af3b081261e1/docs/architecture.md), [verification](https://github.com/davidkairu1999/045-file-synchronization-utility/blob/8bad0a7cbba40c2e305a68836996af3b081261e1/docs/verification.md), [measured JSON](https://github.com/davidkairu1999/045-file-synchronization-utility/blob/8bad0a7cbba40c2e305a68836996af3b081261e1/docs/verification.json), [actual terminal demonstration](https://github.com/davidkairu1999/045-file-synchronization-utility/blob/8bad0a7cbba40c2e305a68836996af3b081261e1/docs/demo.txt), [learning guide](https://github.com/davidkairu1999/045-file-synchronization-utility/blob/8bad0a7cbba40c2e305a68836996af3b081261e1/docs/learning-guide.md), [individual report](https://github.com/davidkairu1999/045-file-synchronization-utility/blob/8bad0a7cbba40c2e305a68836996af3b081261e1/docs/project-report.md).

**Independent learner challenge — unimplemented:** Three-way baseline manifest for safe updates; unimplemented.

#### Implemented scope

A Python 3.12 standard-library utility creates read-only, bounded one-way
synchronization plans and explicitly applies missing-only copies. It classifies
identical, missing, conflicting and unsupported entries, compares streaming
SHA-256 digests, creates missing directory scaffolding, and preserves existing
files. It never updates or deletes user data.

#### Architecture and invariants

Frozen plans capture root identities, relative components, source/destination
snapshots and content hashes. Descriptor-relative traversal rejects symlinks,
unsafe paths, root overlap and Unicode/casefold collisions. Per-tree and
projected-destination quotas bound traversal and file sizes.

Application revalidates the plan, then copies through an exclusive same-directory
temporary file. Copied content and source stability are checked; the temporary
file is independently reread and hashed, fsynced, and published with an exclusive
hard link. Existing destinations cannot be overwritten by this publication
operation. Cleanup only removes a verified owned staging inode and attempts
both descriptor closes even when one reports failure.

Reports distinguish successful copies from conflicts and failures. Published
files remain intact after cleanup failure; unverifiable temporary ownership is
explicitly reported rather than risking deletion of a replacement entry.

#### Verification

Local Python 3.12.2/macOS verification passed Ruff lint/format checks, 56 tests
with two explicit filesystem-capability skips out of 58 collected, dependency
consistency, source/wheel builds, fresh installed module/console CLI checks and
the actual synthetic demo. Statement coverage was 418/464 (90.09%); branch
coverage was 133/168 (79.17%), including real CLI subprocess execution.

The complete 39-package development lock was audited with zero known
vulnerabilities reported and no ignored findings. Runtime dependencies are
empty. No C sanitizer result is claimed for the Python application.

See [verification](https://github.com/davidkairu1999/045-file-synchronization-utility/blob/8bad0a7cbba40c2e305a68836996af3b081261e1/docs/verification.md), [structured results](https://github.com/davidkairu1999/045-file-synchronization-utility/blob/8bad0a7cbba40c2e305a68836996af3b081261e1/docs/verification.json),
[architecture](https://github.com/davidkairu1999/045-file-synchronization-utility/blob/8bad0a7cbba40c2e305a68836996af3b081261e1/docs/architecture.md), and [actual demo](https://github.com/davidkairu1999/045-file-synchronization-utility/blob/8bad0a7cbba40c2e305a68836996af3b081261e1/docs/demo.txt). Exact publication
SHA and matching successful Linux workflow results are established by the
release checkpoint, not inferred from local success.

#### Limitations

The utility supports tested POSIX platforms and assumes one filesystem operator.
It does not eliminate every concurrent rename/link race or make the entire tree
transaction atomic. Partial failures can leave earlier successful copies,
created directories or explicitly reported retained staging entries. File fsync
alone does not prove directory-entry or physical power-loss durability.

No metadata mirroring, deletions, updates, watch mode, networking, bidirectional
merge, imported plans or baseline manifests are implemented. Limits prioritize
readability and bounded verification over large production workloads.

#### Pending learning and independent challenge

Documentation review, personal walkthrough and independent change remain
pending. The reserved challenge is an explicitly opted-in three-way baseline
manifest for updating only unchanged previously synchronized destinations while
preserving conflicts. It is intentionally unimplemented.

#### Evidence-based draft résumé bullet

Built a bounded Python 3.12 file synchronization utility with immutable plans,
streaming SHA-256 comparisons, descriptor-relative path validation and exclusive
missing-only publication; verified conflict preservation and failure cleanup
through injected faults, real CLI tests, measured branch coverage and isolated
wheel installation.

This draft records implemented behavior and observed verification; it does not
claim personal mastery, independent learning completion or production use.

### 046 — CPU Scheduling Simulator

**PASS.** [Public repository](https://github.com/davidkairu1999/046-cpu-scheduling-simulator). Exact SHA `6d021ff4a7156f1e8ddd5e777ffb8f885b2d747c`; [matching successful CI](https://github.com/davidkairu1999/046-cpu-scheduling-simulator/actions/runs/47029236014).

**Documentation:** [README](https://github.com/davidkairu1999/046-cpu-scheduling-simulator/blob/6d021ff4a7156f1e8ddd5e777ffb8f885b2d747c/README.md), [architecture](https://github.com/davidkairu1999/046-cpu-scheduling-simulator/blob/6d021ff4a7156f1e8ddd5e777ffb8f885b2d747c/docs/architecture.md), [verification](https://github.com/davidkairu1999/046-cpu-scheduling-simulator/blob/6d021ff4a7156f1e8ddd5e777ffb8f885b2d747c/docs/verification.md), [measured JSON](https://github.com/davidkairu1999/046-cpu-scheduling-simulator/blob/6d021ff4a7156f1e8ddd5e777ffb8f885b2d747c/docs/verification.json), [actual terminal demonstration](https://github.com/davidkairu1999/046-cpu-scheduling-simulator/blob/6d021ff4a7156f1e8ddd5e777ffb8f885b2d747c/docs/demo.txt), [learning guide](https://github.com/davidkairu1999/046-cpu-scheduling-simulator/blob/6d021ff4a7156f1e8ddd5e777ffb8f885b2d747c/docs/learning-guide.md), [individual report](https://github.com/davidkairu1999/046-cpu-scheduling-simulator/blob/6d021ff4a7156f1e8ddd5e777ffb8f885b2d747c/docs/project-report.md).

**Independent learner challenge — unimplemented:** Preemptive Shortest Remaining Time First; unimplemented.

#### Implemented functionality

A C17 event-driven simulator for FCFS, nonpreemptive SJF and configurable-quantum
RR. It validates bounded synthetic manifests, emits chronological RUN/IDLE Gantt
intervals from time zero, and reports completion, turnaround, waiting, response,
averages and CPU utilization. No real workload process or operating-system
scheduling policy is changed.

#### Architecture and engineering decisions

Fixed-size input/scratch arrays bound workloads; one bounded owned allocation
holds output intervals. Stable arrival/input ties and arrivals-before-requeue
ordering make results reproducible. Time advances directly to execution or idle
endpoints, with checked arithmetic and event limits. Results publish only after
the whole simulation succeeds; failures free temporary output and preserve the
caller's result.

Per-job metrics retain input order and derive from exact integer boundaries.
Idle time is explicit and included in utilization. Rounded floating output is
kept separate from exact event and metric values. Zero context-switch overhead,
one burst per job and no I/O keep the educational model focused.

#### Verification and publication

[Measured verification](https://github.com/davidkairu1999/046-cpu-scheduling-simulator/blob/6d021ff4a7156f1e8ddd5e777ffb8f885b2d747c/docs/verification.md), [machine-readable results](https://github.com/davidkairu1999/046-cpu-scheduling-simulator/blob/6d021ff4a7156f1e8ddd5e777ffb8f885b2d747c/docs/verification.json)
and [actual demo output](https://github.com/davidkairu1999/046-cpu-scheduling-simulator/blob/6d021ff4a7156f1e8ddd5e777ffb8f885b2d747c/docs/demo.txt) record executed checks. Local macOS evidence is
distinct from the matching published Linux CI run. The release checkpoint records
the final SHA and successful workflow after GitHub verification.

Completed local verification passed strict normal/debug builds, 10 C cases
(364,234 assertions, including 600 seeded comparisons with a unit-tick reference),
17 executable integration cases, separate ASan/UBSan suites and the actual demo.
LLVM measured 358/364 source lines (98.35%) and 300/342 branch outcomes (87.72%).
These are Apple Clang 21 arm64 macOS measurements. TSan and a third-party C
dependency audit are not applicable.

#### Limitations and learning

No priorities, I/O, multiple CPUs, real process execution, operating-system
changes or context-switch overhead are implemented. Preemptive SRTF remains the
reserved independent challenge. Documentation review, personal walkthrough and
independent change remain pending; see the [learning guide](https://github.com/davidkairu1999/046-cpu-scheduling-simulator/blob/6d021ff4a7156f1e8ddd5e777ffb8f885b2d747c/docs/learning-guide.md).

#### Draft résumé evidence

Built a deterministic C17 CPU scheduling simulator with event-driven FCFS, SJF
and Round Robin, stable boundary ordering, checked time/event limits and exact
per-job metrics; verified hand-calculated schedules and independent randomized
reference/conservation cases through executable tests, sanitizers and measured
source coverage.

This describes implementation evidence and does not claim personal mastery or
production operating-system scheduler experience.

### 047 — Virtual File System

**PASS.** [Public repository](https://github.com/davidkairu1999/047-virtual-file-system). Exact SHA `2f7b3c8e7a7e25f966078f6d06486529b072a97d`; [matching successful CI](https://github.com/davidkairu1999/047-virtual-file-system/actions/runs/47030896103).

**Documentation:** [README](https://github.com/davidkairu1999/047-virtual-file-system/blob/2f7b3c8e7a7e25f966078f6d06486529b072a97d/README.md), [architecture](https://github.com/davidkairu1999/047-virtual-file-system/blob/2f7b3c8e7a7e25f966078f6d06486529b072a97d/docs/architecture.md), [verification](https://github.com/davidkairu1999/047-virtual-file-system/blob/2f7b3c8e7a7e25f966078f6d06486529b072a97d/docs/verification.md), [measured JSON](https://github.com/davidkairu1999/047-virtual-file-system/blob/2f7b3c8e7a7e25f966078f6d06486529b072a97d/docs/verification.json), [actual terminal demonstration](https://github.com/davidkairu1999/047-virtual-file-system/blob/2f7b3c8e7a7e25f966078f6d06486529b072a97d/docs/demo.txt), [learning guide](https://github.com/davidkairu1999/047-virtual-file-system/blob/2f7b3c8e7a7e25f966078f6d06486529b072a97d/docs/learning-guide.md), [individual report](https://github.com/davidkairu1999/047-virtual-file-system/blob/2f7b3c8e7a7e25f966078f6d06486529b072a97d/docs/project-report.md).

**Independent learner challenge — unimplemented:** Validated versioned image export/import with transactional import; unimplemented.

#### Implemented scope

A bounded C17 in-memory filesystem simulator implements directory hierarchy,
regular virtual files, stable inode-like IDs, absolute/relative paths, cwd and
the requested pwd/cd/ls/mkdir/touch/write/cat/rm/rmdir/stat commands. All path
operations affect only the process's virtual tree; there is no host filesystem
mapping, mount or external command execution.

#### Architecture and invariants

Private heap-owned nodes use parent/child/sibling links and fixed-size names.
Files own their content buffers; directories own child links. Root and cwd
remain reachable, IDs do not repeat within an instance, sibling names are
unique, and aggregate node/content counters match bounded traversal.

Path resolution follows directory structure rather than blindly simplifying
strings. Dot-dot clamps at virtual root, traversal through files fails, and
trailing separators require directories. Directory deletion protects root, cwd
and cwd ancestors, then requires emptiness.

Creation initializes a detached node before linking it. Replacement allocates
and copies before swapping buffers, preserving existing content and counters on
failure and supporting valid borrowed-content aliases. Quotas and checked IDs
bound memory and arithmetic. A no-allocation invariant checker validates internal
consistency after CLI operations and throughout tests.

#### Verification evidence

Local Apple Clang 21/macOS verification passed strict normal/debug builds,
12 named C cases with 343,406 assertions, 2,000 seeded reference-model operations,
and 16 real executable tests. Separate ASan and UBSan full suites passed.
Clang static analysis returned zero diagnostics. LLVM measured 443/450 source
lines (98.44%) and 402/544 branch outcomes (73.90%). The actual demo finished
with valid invariants, one root node and zero stored content bytes.

See [verification](https://github.com/davidkairu1999/047-virtual-file-system/blob/2f7b3c8e7a7e25f966078f6d06486529b072a97d/docs/verification.md), [structured results](https://github.com/davidkairu1999/047-virtual-file-system/blob/2f7b3c8e7a7e25f966078f6d06486529b072a97d/docs/verification.json),
[coverage](https://github.com/davidkairu1999/047-virtual-file-system/blob/2f7b3c8e7a7e25f966078f6d06486529b072a97d/docs/coverage.txt), [architecture](https://github.com/davidkairu1999/047-virtual-file-system/blob/2f7b3c8e7a7e25f966078f6d06486529b072a97d/docs/architecture.md), and
[actual demo](https://github.com/davidkairu1999/047-virtual-file-system/blob/2f7b3c8e7a7e25f966078f6d06486529b072a97d/docs/demo.txt). Exact publication SHA, public ownership and matching
successful Linux workflow evidence are recorded by the release checkpoint;
they are not inferred from local tests.

#### Limitations and decisions

The simulator is single-threaded, ephemeral and intentionally bounded. It has no
real permission enforcement, timestamps, persistence, symlinks, rename, image
import/export, network service or production filesystem claim. ASCII path names
and explicit CLI quoting keep parsing deterministic. The live-content quota
excludes bounded replacement-buffer peaks and node overhead.

Callers must respect borrowed-buffer lifetimes and leave visible implementation
fields unchanged. The invariant checker does not authenticate arbitrary forged
pointers. Sanitizers/static analysis provide evidence about examined paths,
not proof of complete memory safety. No TSan or C vulnerability audit is claimed.

#### Pending learning and independent challenge

Documentation review, personal walkthrough and independently implemented change
remain pending. The reserved challenge is validated, versioned image export and
transactional import with exclusive destination creation. It is intentionally
unimplemented; the [learning guide](https://github.com/davidkairu1999/047-virtual-file-system/blob/2f7b3c8e7a7e25f966078f6d06486529b072a97d/docs/learning-guide.md) supplies reading order,
prediction/debugging exercises and interview questions.

#### Evidence-based draft résumé bullet

Built a bounded C17 virtual filesystem with stable IDs, directory-aware path
resolution, protected cwd ancestry and transactional content replacement;
verified ownership, quotas and failure preservation through deterministic model
tests, real CLI isolation checks, sanitizers and measured source coverage.

This draft describes implemented behavior and observed verification, without
claiming personal mastery, independent learning completion or production use.

### 048 — Concurrent Job Scheduler

**PASS.** [Public repository](https://github.com/davidkairu1999/048-concurrent-job-scheduler). Exact SHA `7dc99e20a8af46b567650ed4a9074e35315b406f`; [matching successful CI](https://github.com/davidkairu1999/048-concurrent-job-scheduler/actions/runs/47032801592).

**Documentation:** [README](https://github.com/davidkairu1999/048-concurrent-job-scheduler/blob/7dc99e20a8af46b567650ed4a9074e35315b406f/README.md), [architecture](https://github.com/davidkairu1999/048-concurrent-job-scheduler/blob/7dc99e20a8af46b567650ed4a9074e35315b406f/docs/architecture.md), [verification](https://github.com/davidkairu1999/048-concurrent-job-scheduler/blob/7dc99e20a8af46b567650ed4a9074e35315b406f/docs/verification.md), [measured JSON](https://github.com/davidkairu1999/048-concurrent-job-scheduler/blob/7dc99e20a8af46b567650ed4a9074e35315b406f/docs/verification.json), [actual terminal demonstration](https://github.com/davidkairu1999/048-concurrent-job-scheduler/blob/7dc99e20a8af46b567650ed4a9074e35315b406f/docs/demo.txt), [learning guide](https://github.com/davidkairu1999/048-concurrent-job-scheduler/blob/7dc99e20a8af46b567650ed4a9074e35315b406f/docs/learning-guide.md), [individual report](https://github.com/davidkairu1999/048-concurrent-job-scheduler/blob/7dc99e20a8af46b567650ed4a9074e35315b406f/docs/project-report.md).

**Independent learner challenge — unimplemented:** Synchronized queued-job cancellation; unimplemented.

#### Outcome and scope

A bounded educational pthread scheduler has been implemented and locally verified. Repository: https://github.com/davidkairu1999/048-concurrent-job-scheduler. Publication SHA, matching Linux CI, clean committed macOS archive and shared portfolio/index integration are recorded by the batch release process; this local report does not infer their success. The appropriate released status is **Implemented**, never **Completed** until personal learning requirements are genuinely satisfied.

The application reads an explicitly selected synthetic manifest, validates unique IDs, priorities and closed operation choices, preloads a bounded queue, and executes with 1–8 worker threads. It supports `SUM`, `XOR`, and deliberate `FAIL`, tracks queued/running/succeeded/failed states, drains gracefully, and reports copied results in input order. Higher priority is selected first; ties preserve accepted submission order. Dispatch ordinals assigned under the mutex expose that order independently of nondeterministic parallel completion.

#### Engineering decisions and invariants

The pool owns one fixed-layout allocation, copied specifications and every created worker. One mutex protects queue state and result transitions. Workers wait in predicate loops and execute operations outside the queue lock. An initial gate makes a CLI preload deterministic. Finish closes admission atomically with respect to submissions, releases the gate if needed, drains all accepted work and joins workers before release. Queue capacity and the lifetime accepted-job limit are separate bounds. No rejected submission consumes a slot.

Partial thread creation joins already created workers. A join failure retains the handle and marks successfully joined threads, allowing safe owner retry rather than freeing memory still accessible to a worker. Single-owner lifecycle control and externally protected handle lifetime are explicit API requirements; destroy requires quiescent callers. No arbitrary callback, shell command or network operation enters the production API.

#### Measured evidence

- Strict normal and debug builds passed on Apple Clang 21.0.0, Darwin arm64.
- 12 named C cases passed 19,586 assertions, including 30 gated stress repetitions of 64 jobs with varying worker counts.
- 17 real executable integration methods passed using Python 3.10.11.
- Separate ASan, UBSan and TSan configurations passed the full local C and executable suites. Local TSan passed its runtime probe and full suite.
- Actual LLVM production coverage: 359/379 lines (94.72%), 345/396 branches (87.12%), 23/23 functions (100.00%).
- Clang static analysis of all three production C files exited 0 without diagnostics.
- Actual demo completed four accepted jobs with three successes and one intentional failure, preserving input-order rows and expected dispatch ordinals.

The deliberate failed job is data, not a failed scheduler lifecycle: CLI exit 0 means all accepted jobs reached terminal results and cleanup/reporting succeeded. Consumers must inspect each state and the failed count. There is no third-party C runtime dependency audit claim, no performance benchmark and no proof of all possible thread interleavings.

#### Documentation and reproducibility

[README](https://github.com/davidkairu1999/048-concurrent-job-scheduler/blob/7dc99e20a8af46b567650ed4a9074e35315b406f/README.md) contains prerequisites, commands and limits. [Architecture](https://github.com/davidkairu1999/048-concurrent-job-scheduler/blob/7dc99e20a8af46b567650ed4a9074e35315b406f/docs/architecture.md) explains data flow, synchronization, ownership and error handling. [Verification](https://github.com/davidkairu1999/048-concurrent-job-scheduler/blob/7dc99e20a8af46b567650ed4a9074e35315b406f/docs/verification.md) and [JSON evidence](https://github.com/davidkairu1999/048-concurrent-job-scheduler/blob/7dc99e20a8af46b567650ed4a9074e35315b406f/docs/verification.json) contain measured checks; [demo](https://github.com/davidkairu1999/048-concurrent-job-scheduler/blob/7dc99e20a8af46b567650ed4a9074e35315b406f/docs/demo.txt) is captured output from the actual binary. [Learning guide](https://github.com/davidkairu1999/048-concurrent-job-scheduler/blob/7dc99e20a8af46b567650ed4a9074e35315b406f/docs/learning-guide.md) provides source-reading order, explanations, predictions, debugging exercises and interview questions. Build targets isolate sanitizers; Linux CI and local clean-archive verification are part of release evidence.

#### Limitations and pending learning

This is a bounded local educational pool, with at most 256 accepted jobs per handle and 1,000,000 iterations per computational operation. Work is nonpreemptive; completion order is nondeterministic. There are no job retries, persistence, arbitrary callbacks, deadlines, affinity, worker resizing or real-time guarantees. Named input validation rejects leaf symlinks and nonregular files but does not claim adversarial ancestor-path protection. A selected stdin stream can wait for input.

**Reserved challenge:** synchronized cancellation of queued jobs without cancelling running jobs. This remains unimplemented. Documentation review, personal code walkthrough and an independently written change are all pending/false.

#### Evidence-based draft résumé bullet

Implemented a bounded C17 pthread job scheduler with stable priority/FIFO dispatch, explicit lifecycle ownership and graceful queue draining; verified worker limits, exactly-once in-process execution and failure cleanup through 12 C cases, 17 executable tests, 30 gated stress runs and separate ASan/UBSan/TSan checks, with measured 94.72% line and 87.12% branch coverage.

This is an implementation-evidence draft, not a claim of independent authorship, personal mastery, production deployment or learner completion.

### 049 — Network Protocol Inspector

**PASS.** [Public repository](https://github.com/davidkairu1999/049-network-protocol-inspector). Exact SHA `5ca32e49985b5a10fec2888fb8bd9e60f8e4ef59`; [matching successful CI](https://github.com/davidkairu1999/049-network-protocol-inspector/actions/runs/47034781004).

**Documentation:** [README](https://github.com/davidkairu1999/049-network-protocol-inspector/blob/5ca32e49985b5a10fec2888fb8bd9e60f8e4ef59/README.md), [architecture](https://github.com/davidkairu1999/049-network-protocol-inspector/blob/5ca32e49985b5a10fec2888fb8bd9e60f8e4ef59/docs/architecture.md), [verification](https://github.com/davidkairu1999/049-network-protocol-inspector/blob/5ca32e49985b5a10fec2888fb8bd9e60f8e4ef59/docs/verification.md), [measured JSON](https://github.com/davidkairu1999/049-network-protocol-inspector/blob/5ca32e49985b5a10fec2888fb8bd9e60f8e4ef59/docs/verification.json), [actual terminal demonstration](https://github.com/davidkairu1999/049-network-protocol-inspector/blob/5ca32e49985b5a10fec2888fb8bd9e60f8e4ef59/docs/demo.txt), [learning guide](https://github.com/davidkairu1999/049-network-protocol-inspector/blob/5ca32e49985b5a10fec2888fb8bd9e60f8e4ef59/docs/learning-guide.md), [individual report](https://github.com/davidkairu1999/049-network-protocol-inspector/blob/5ca32e49985b5a10fec2888fb8bd9e60f8e4ef59/docs/project-report.md).

**Independent learner challenge — unimplemented:** Bounded IPv6 fixed-header decoding; unimplemented.

#### Outcome and scope

Local implementation and QA: **PASS**. Repository:
[049-network-protocol-inspector](https://github.com/davidkairu1999/049-network-protocol-inspector).
The publication step verifies the final SHA, public ownership, clean archive,
and matching Linux workflow separately. Use **Implemented** after those release
checks pass; **Completed** and personal mastery are not claimed here.

The application is a defensive offline C17 parser for generated synthetic classic
PCAP fixtures. It supports both byte orders and both timestamp resolutions,
Ethernet II, IPv4, and TCP/UDP header metadata. It prints bounded metadata and
exclusive aggregate protocol/classification counts. It performs no networking,
live capture, replay, injection, scanning, payload dumping, or credential extraction.

#### Engineering decisions and invariants

A 24-byte global header and repeated 16-byte record headers are read through
explicit byte operations. The allocation-free parser first validates the complete
container, then decodes packets and invokes callbacks. Invalid containers cannot
produce partial metadata, and failed calls preserve the caller's report.

Original packet lengths constrain declarations; captured lengths alone authorize
memory access. Malformed and truncated packets are reported independently from
unsupported protocols and fragments. Every record contributes to exactly one of
six class counters. A conservative policy stops transport decoding whenever the
IPv4 total exceeds captured bytes. The runtime owns one bounded read-only buffer;
all descriptor/memory cleanup paths have targeted fault coverage.

Limits are 16 MiB/file, 4,096 records, and 65,535 captured bytes/record. These bounds
also make 64-bit aggregate byte totals safe. Caller-owned immutable input and a
stable owned fixture namespace remain explicit requirements.

#### Verified evidence

- 13 deterministic C cases with 58,501 assertions; 17 real CLI test methods.
- 3,000 seeded container mutations, 3,000 raw-byte packet decodes, every-prefix
  tests, exact quota cases, and 24 seeded CLI mutations.
- Separate AddressSanitizer and UndefinedBehaviorSanitizer builds passed the
  entire suite. Clang static analysis exited 0 with no diagnostics.
- Actual LLVM coverage: 392/397 source lines (98.74%) and 210/224 branches
  (93.75%); all 13 measured production functions executed.
- Actual demo includes one TCP, UDP, fragment, unsupported, truncated, and
  malformed record. Inspector exit 1 deliberately reports the two negatives;
  the demo driver exits 0 after validating that outcome.

See [verification](https://github.com/davidkairu1999/049-network-protocol-inspector/blob/5ca32e49985b5a10fec2888fb8bd9e60f8e4ef59/docs/verification.md), [machine-readable results](https://github.com/davidkairu1999/049-network-protocol-inspector/blob/5ca32e49985b5a10fec2888fb8bd9e60f8e4ef59/docs/verification.json),
[architecture](https://github.com/davidkairu1999/049-network-protocol-inspector/blob/5ca32e49985b5a10fec2888fb8bd9e60f8e4ef59/docs/architecture.md), and [actual terminal demonstration](https://github.com/davidkairu1999/049-network-protocol-inspector/blob/5ca32e49985b5a10fec2888fb8bd9e60f8e4ef59/docs/demo.txt).
There is no benchmark, standard-library vulnerability audit, or proof of complete
memory safety claimed. TSan does not apply to this single-threaded application.

#### Limitations and learning handoff

Only classic PCAP 2.4 with exact Ethernet link word 1 is accepted. PCAPNG, VLAN,
IPv6, reassembly, checksum validation, option-content validation, fragment geometry,
and TCP state validation are absent. A complete container or TCP/UDP classification
is weaker than complete network protocol validity. The PCAP reference is an
Internet-Draft, not an RFC. The file reader rejects final-component symlinks but
requires stable caller-owned ancestor paths and does not prove synthetic provenance.

Documentation review: pending. Personal walkthrough: pending. Independent change:
pending. The reserved unimplemented challenge is bounded IPv6 fixed-header
decoding with explicit unsupported-extension-header behavior.

#### Evidence-based résumé draft

Implemented a bounded C17 offline PCAP inspector with two-pass framing validation,
explicit endian decoding, IPv4/TCP/UDP metadata classification, and resource-failure
tests; verified 30 named unit/CLI tests plus 3,000 deterministic parser mutations,
separate ASan/UBSan runs, and measured 98.74% source-line coverage.

This draft describes verified implementation work, not independently demonstrated
personal expertise; review and adapt it after the learning walkthrough.

### 050 — Embedded Storage Engine

**PASS.** [Public repository](https://github.com/davidkairu1999/050-embedded-storage-engine). Exact SHA `778e87ba050fe1ecd7d2843469c276f1acf355a5`; [matching successful CI](https://github.com/davidkairu1999/050-embedded-storage-engine/actions/runs/47036936829).

**Documentation:** [README](https://github.com/davidkairu1999/050-embedded-storage-engine/blob/778e87ba050fe1ecd7d2843469c276f1acf355a5/README.md), [architecture](https://github.com/davidkairu1999/050-embedded-storage-engine/blob/778e87ba050fe1ecd7d2843469c276f1acf355a5/docs/architecture.md), [verification](https://github.com/davidkairu1999/050-embedded-storage-engine/blob/778e87ba050fe1ecd7d2843469c276f1acf355a5/docs/verification.md), [measured JSON](https://github.com/davidkairu1999/050-embedded-storage-engine/blob/778e87ba050fe1ecd7d2843469c276f1acf355a5/docs/verification.json), [actual terminal demonstration](https://github.com/davidkairu1999/050-embedded-storage-engine/blob/778e87ba050fe1ecd7d2843469c276f1acf355a5/docs/demo.txt), [learning guide](https://github.com/davidkairu1999/050-embedded-storage-engine/blob/778e87ba050fe1ecd7d2843469c276f1acf355a5/docs/learning-guide.md), [individual report](https://github.com/davidkairu1999/050-embedded-storage-engine/blob/778e87ba050fe1ecd7d2843469c276f1acf355a5/docs/project-report.md).

**Independent learner challenge — unimplemented:** Offline compaction to an exclusively created new database; unimplemented.

#### Outcome and scope

Local implementation and QA: **PASS**. Repository:
[050-embedded-storage-engine](https://github.com/davidkairu1999/050-embedded-storage-engine).
The release step verifies the final published SHA, matching Linux workflow,
public repository ownership, and clean archive separately. Use **Implemented**
after those checks succeed; **Completed** and personal mastery are not claimed.

This educational C17 engine implements exclusive initialization, PUT, GET, DELETE,
LIST, STATS, and restart replay for an explicitly selected owned database file.
Mutations append framed records; replacements leave old values in the log, and
deletions append tombstones. There is no networking, SQL layer, concurrent-writer
support, repair, or compaction.

#### Architecture and engineering decisions

A 32-byte versioned header precedes records with a 24-byte prefix, bounded key and
value, and a trailing noncryptographic CRC32. All integers use explicit
little-endian helpers. Replay validates the complete history, including obsolete
records, before exposing a usable handle. A fixed-capacity index stores live keys,
latest frame offsets, lengths, and sequence numbers.

Before mutation, full replay and a checksum-excluded history fingerprint check
that the handle still describes the current log. The engine prepares the entire
new state before appending, handles short I/O and bounded EINTR retries, and
acknowledges only after successful file fsync. Append or synchronization errors
report uncertainty and poison the handle until close/reopen/revalidation. A valid
unacknowledged record may become visible on reopening; a partial tail is rejected
without truncation or repair.

Initialization uses exclusive creation and requires both file and parent-directory
synchronization. Descriptor-relative no-follow traversal, regular-file/owner/
single-link checks, and a lifetime nonblocking exclusive advisory lock define the
supported cooperating single-operator model. The program preserves file evidence
on failure and distinguishes output failure from a previously committed mutation.

Bounds are key 64 bytes, value 1,024 bytes, 256 live keys, 4,096 historical records,
4 MiB/file, and 1,024-byte paths. These bounds keep parsing, index lookup, memory
ownership, and replay reviewable within a one-day educational project.

#### Verified evidence

- 13 C cases, 26,144 local assertions, and 17 executable test methods passed.
  The assertion count can vary with host path-component failure sweeps.
- A 300-operation deterministic reference model and a separate 60-step executable
  restart model verified values, metadata, tombstones, and replay.
- Independent binary encoders checked bytes and CRCs; corruption, incomplete
  tails, semantic errors with valid checksums, exact quotas, and valid external
  rewrites were exercised without silent repair.
- Fault tests covered short reads/writes, EINTR, allocation/open/read/lock/close
  errors, partial writes, and failed file/parent fsync, including poisoned handles
  and complete unacknowledged records.
- Full separate ASan and UBSan suites passed. Clang static analysis of all four
  production C files exited 0 with zero diagnostics.
- LLVM measured 425/433 production lines (98.15%), 456/506 branch outcomes
  (90.12%), and all 37 production functions executed.
- The actual demo used a new process for every command, replaced one value,
  deleted an empty value, and finished with one live key and four historical
  records in a 180-byte append-only file.

See [verification](https://github.com/davidkairu1999/050-embedded-storage-engine/blob/778e87ba050fe1ecd7d2843469c276f1acf355a5/docs/verification.md), [measured JSON](https://github.com/davidkairu1999/050-embedded-storage-engine/blob/778e87ba050fe1ecd7d2843469c276f1acf355a5/docs/verification.json),
[architecture and binary format](https://github.com/davidkairu1999/050-embedded-storage-engine/blob/778e87ba050fe1ecd7d2843469c276f1acf355a5/docs/architecture.md), [actual demo](https://github.com/davidkairu1999/050-embedded-storage-engine/blob/778e87ba050fe1ecd7d2843469c276f1acf355a5/docs/demo.txt), and
[learning guide](https://github.com/davidkairu1999/050-embedded-storage-engine/blob/778e87ba050fe1ecd7d2843469c276f1acf355a5/docs/learning-guide.md). Raw local logs remain in ignored
`build/release-evidence/`. TSan is inapplicable to this single-threaded engine;
no standard-library vulnerability audit or performance benchmark is claimed.

#### Durability and limitations

Actual file and parent-directory fsync calls passed on the tested macOS local
filesystem. The synchronization contract relies on the operating system's return
value. Injected errors and process restarts are simulated failure tests, not
proof of physical power-loss durability or disk-controller behavior.

CRC32 detects accidental corruption but does not authenticate history. An entire
valid suffix can be removed without leaving a malformed prefix. Advisory locks
require cooperation, and directory renames or valid hostile rewrites are outside
the model. LIST/STATS use cached state; GET validates its indexed frame and size,
while complete replay occurs on open and before mutations. The file grows until
its history/file quota is reached, because compaction is intentionally absent.

#### Learning handoff and reserved challenge

Documentation review: pending. Personal walkthrough: pending. Independent change:
pending. Implement offline compaction into a newly and exclusively created database
file, verify equivalent logical contents, and preserve the original on all
failures. This independent challenge remains unimplemented.

#### Evidence-based résumé draft

Implemented a bounded C17 append-only key-value engine with versioned binary
records, CRC32 validation, tombstones, restart replay, and an fsync-based
acknowledgment boundary; verified 30 named unit/CLI tests, deterministic reference
models, injected persistence failures, separate ASan/UBSan checks, and measured
98.15% production-line coverage.

This is a draft from verified implementation evidence, not a claim of personal
mastery, production database operation, or independently completed learning.

## Shared publication and live verification — PASS

| Evidence | Verified result |
| --- | --- |
| Portfolio commit | [`0030fa241963c337d65516067cf22234182fa35e`](https://github.com/davidkairu1999/davidkairu1999.github.io/commit/0030fa241963c337d65516067cf22234182fa35e) |
| Matching validation and Pages deployment | [Successful run 47037689286](https://github.com/davidkairu1999/davidkairu1999.github.io/actions/runs/47037689286); both validate and deploy jobs succeeded |
| Actual website | [Live Project 100 portfolio](https://davidkairu1999.github.io/#project100) |
| Portfolio publication | Public owner/default main verified; all 91 remote file blobs match the local commit; clean synchronized working tree |
| Local quality | Clean locked install, lint, typecheck, production build, 77 unit/component tests and all 56 browser tests passed |
| Linux portfolio CI | 77 unit/component tests and all 56 browser tests passed for the deployed commit |
| Actual HTTPS browser suite | 56/56 passed, 26.7 seconds; complete existing suite plus all ten new records and three responsive Level 5 checks |
| Actual demonstration assets | Ten HTTP 200 PNGs; exact expected URLs, image content types and byte-for-byte SHA-256 parity with committed source assets |
| Public repository links | Ten HTTP 200 HTML responses; exact authorized repository URLs, zero redirects |
| Master-index data commit | [`8a3ee767d426f9120c64790136a844cb7cf62e13`](https://github.com/davidkairu1999/project100-index/commit/8a3ee767d426f9120c64790136a844cb7cf62e13) |
| Immutable synchronized index | [Verified README](https://github.com/davidkairu1999/project100-index/blob/8a3ee767d426f9120c64790136a844cb7cf62e13/README.md), actual remote bytes identical to local evidence |
| Derived curriculum counts | **50 Implemented / 50 Planned / 0 Completed**, excluding Project 000 |

Portfolio verification used Node 24.22.3, npm 11.19.1 and Chromium. The clean locked install added 241 packages and audited 248 with zero known vulnerabilities; the separate npm audit also reported zero known vulnerabilities. Local browser tests passed 56/56 in 18.9 seconds; matching Linux CI passed 56/56 in 20.9 seconds. These elapsed times describe observed runs, not performance guarantees.

Live checks exercised source links, expected image source and alternative text, actual image loading, no fabricated public service demo links, pending learning, keyboard expansion, search/filter behavior and accessibility. At 375, 768 and 1440 pixels, configured axe checks reported no violations, and no document overflow or page errors occurred. Manual screenshot review of the actual production build found no clipping issue. Dense terminal images are reduced on narrow screens and need enlargement for comfortable reading; the existing image renderer has no full-size link. Every source repository supplies the actual text transcript. No complete accessibility or physical-device certification is claimed.

The ten terminal PNGs render actual synthetic demonstration output. Their source commit is visible in each footer; workspace paths are explicitly abbreviated where applicable. The capture helper now reads transcripts directly from immutable Git objects. All ten current transcripts were also compared byte-for-byte with their published commits. The [machine-readable checkpoint](batch-041-050-releases.json) retains live asset hashes, exact release references, measured verification and shared evidence. All 116 immutable application documentation links in this report were checked against their published file blobs.

Production output measured 410.23 kB JavaScript (117.19 kB gzip), 32.53 kB CSS (7.78 kB gzip) and 1.92 kB HTML (0.77 kB gzip). These are build measurements. Lighthouse was not rerun. Local systems services were not deployed publicly.

The index README was read back from GitHub and matched local bytes exactly, with SHA-256 `901fd23475dbfc72253eb0b32421eafa2809603954cd4351cd086363dc1901c1`. At the synchronized data commit, both tracked blobs matched the published tree. The report and machine checkpoint are subsequent documentation additions; the immutable data revision above anchors the verified README. No index CI result is invented for this content synchronization.

## Preservation and learning handoff — PASS

The original 100 project IDs, exact titles, levels and order remain unchanged. Curriculum SHA-256 is `85b89abe64a1bc13a3a03cca4ce8d981567cd54ede3a49ba3dd2e35e3245e030`. Protected index rows 001–040 and 051–100 are unchanged. Only verified rows 041–050 and their derived totals changed. All new personal-learning flags remain false; prior flags and evidence are preserved. No project was marked Completed by this batch.

Final baseline checks confirmed all 40 earlier application repositories retained their original HEADs and clean working trees. All 45 prior portfolio public files, including 41 demonstration assets, remain byte-identical. Prior implementation records, rendering/profile source, types and curriculum logic are unchanged. The additions are the ten verified evidence records, ten terminal captures, capture helper, focused tests and truthful documentation/count updates.

Baseline anchors were portfolio commit `b681b14926b68bc6b8bddbbb0b69e6599b8f19f7` and index commit `86a2a88c5d6698c06ed76987bc8a6e292c711b2b`. The protected-repository baseline is retained in [Project 041's verified evidence](https://github.com/davidkairu1999/041-unix-shell/blob/8c9c6bb4acdd71a786052bdbae215a54d4291ec9/docs/batch-preservation-baseline.json). Final read-only rechecks confirmed all ten new repositories were public under davidkairu1999, used main, remained clean and synchronized, and still had successful CI for their exact final SHAs.

No profile-repository, global Git identity/authentication, unrelated-project or ancestor-metadata changes were made. No force-push or history rewrite was used. Project 051 was not started. **Unresolved implementation/publication blockers: none.**

Documentation review, personal code walkthroughs and independently implemented changes remain pending for the user. The ten reserved challenges above are intentionally absent. Résumé bullets are evidence-based drafts for personal review; they do not establish personal mastery, production use or completed independent learning.
