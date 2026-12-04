# Phase 3 — Characterization-Only Test Plan, Revision 2.3

**Status: design document only. Every test is NOT RUN. Nothing was executed, connected, installed or written.**

Conventions used throughout:

- **[D]** documented in a page fetched in an earlier round. Re-verify at independent review.
- **[K]** general MongoDB knowledge, not verified here. Treat as unverified.
- **[E]** established only by experiment.
- **[A0]** depends on migration code using only the `ctx` API (not provable; see §10A).
- **[H]** hypothesis / assumption: a design premise that no test or document has established. The words "finding", "observed" and "confirmed" are reserved for results of executed tests, and **no test has been executed**.
- **UNVERIFIED** no evidence exists; the conservative behavior applies. **BLOCKED** the engine stops and an operator decides. **INELIGIBLE** the tier/profile may not be allowlisted for that purpose (Part E).
- A command shape in a test is a **specification of what a future harness would send**, not code.
- **Readiness states (Rev 2.2, used in Part H).** **Design complete**: the rule and its failure behavior are defined. **Characterization pending**: the rule is testable but no evidence has been collected. **Execution blocked**: a mandatory environment, version, permission, Owner decision or safety prerequisite is missing. None of these means "empirically validated" or "execution-approved".
- **Source rule for [D] (Rev 2.2).** Every [D] introduced in Rev 2.2 carries a source URL, the version context and what the source establishes (Part I). A source of type *server-issue ticket* documents **design intent at the time it was written**, not the shipped format of any released version. Where a source does not establish a behavior, the behavior is labelled [K], [H] or UNVERIFIED and a test is assigned.
- **New BLOCKED sub-label (Rev 2.2):** `BLOCKED — RESTORATION OUTCOME UNKNOWN` (§11.3A). The existing labels `BLOCKED — PRIVILEGE STATE DRIFT` and `BLOCKED — COMMIT STATUS INDETERMINATE` are unchanged.
- **New BLOCKED sub-labels (Rev 2.3):** `BLOCKED — CONTROLLER OWNERSHIP NOT PROVEN` and `BLOCKED — FENCING NOT ESTABLISHED` (§11.3B); `BLOCKED — COMMAND OUTCOME UNKNOWN` (§11.3C); `BLOCKED — PROCESS TERMINATED UNGRACEFULLY` (§8.1B). Each means: no automatic retry, no automatic Resume, no blind overwrite; manual reconciliation (§11.3C.6) is the only way forward.
- **Evidence grades (Rev 2.3).** **Authoritative evidence** is an observation that the server itself makes true and that cannot be produced by the passage of time or by client silence (for example: a persisted fence record read back through a transaction that also checked the epoch; a drained `$currentOp` observation made **after** a server-side fence is in place; a terminal record for the exact operation). **Suggestive evidence** is everything else (elapsed time, a client timeout, a closed socket, an absent record at one moment, a lease that "should have" expired, an observed memory maximum). Suggestive evidence may lower suspicion; it never authorizes a retry, a resume or an overwrite.
- **Memory measurement kinds (Rev 2.3):** **observed**, **calculated**, **estimated**, **guaranteed**. Only an OS/container limit or a server-enforced limit is *guaranteed*, and even then only for the stated boundary. An observed maximum is never promoted to a bound (§8.1B).

---

## 1. Executive summary of changes

### 1.0 Revision 2.3 (this revision): corrections C-31 … C-33

Revision 2.3 adds exactly three corrections to the Rev 2.2 plan. Nothing else is redesigned; C-20 … C-30 are preserved (Part B.3 lists every modified row). Every test remains **NOT RUN**; Revision 2.3 grants no execution or implementation authorization.

| Change | Area | Revision 2.3 change |
|---|---|---|
| **C-31** | Restoration Controller exclusive ownership and fencing (new §11.3B; §11.3A.3, §11.3A.5, RD-27 amended; OW-01…OW-24) | Rev 2.2 relied on a duplicate-key error on the intent id to stop a second controller. That only stops a controller that **inserts** the same id; a controller that **reads** the existing intent proceeds. Exclusion is now a separate **ownership record** (single-document atomic compare-and-set, monotonic **fencing epoch**) and every journal write of the controller is an **epoch-checked transaction**. The control-plane commands (user/role changes) **cannot** be put in a transaction and cannot be epoch-checked atomically (documented, §11.3B.1); a stale controller is therefore stopped there only by **credential fencing** (UNVERIFIED) plus **drain evidence**. Ownership metadata alone is declared insufficient. Where a stale controller cannot be rejected at the point where protected state changes, the limit is stated and restoration is **BLOCKED** (default). |
| **C-32** | Unknown command outcome and safe retry/resume (new §11.3C; §11.3A.5 replaced; UO-01…UO-22) | Rev 2.2 allowed an automatic retry after `T_settle` plus a fresh read (Owner decision 23). That is withdrawn: **a client timeout, a closed connection, an elapsed waiting period or silence is never proof that the original operation is terminal.** Seven situations are distinguished; evidence is graded authoritative or suggestive; a delayed original command is prevented from racing a retry only by the C-31 fence plus drain evidence. Otherwise the safe default is **BLOCKED — no automatic retry, no automatic Resume, no blind overwrite**, with manual reconciliation defined. |
| **C-33** | S2 empirical memory results and OOM-kill recovery (new §8.1B; D-07m…D-07p, OM-01…OM-16) | Keeps logical cap (A) vs transient exposure (B) vs process envelope (C). Every measurement is classified by profile, workload, boundary, kind, whether driver/network buffering, deserialization/application copies and concurrency are included, and its blind spots. An observed maximum is **never** a hard bound. OOM-kill consequences are defined for migration, restoration, ownership acquisition/transfer, journal/intent persistence and unknown-outcome commands. A memory limit is **not** claimed to give a graceful fail-closed outcome: the kill is abrupt and the recovery path is the C-29/C-31/C-32 path. |

### 1.1 Revision 2.2 (retained): corrections C-28 … C-30

Revision 2.2 is a focused correction of three remaining ambiguities. It is **not** a redesign. C-20 … C-27 are preserved unchanged except where a cross-reference had to be updated (listed in Part B).

| Change | Area | Revision 2.2 change |
|---|---|---|
| **C-28** | Memory enforcement and buffering (§8.1, new §8.1A, D-07d, new D-07e…D-07l) | The Rev 2.1 promise that the client "counts raw reply bytes **before** materializing documents and aborts the moment the total would exceed CAP_BYTES" is **withdrawn**: application code can inspect a reply only after the driver has received and buffered it, and no public driver hook that rejects earlier is established. Three quantities are now separate: **A. logical footprint cap** (a hard, application-enforced invariant on the accepted footprint only), **B. transient response/driver-buffer exposure** (bounded by server limits and by request shaping, **not** by an application counter) and **C. process-memory envelope** (measured, never a bound; the only hard process bound is an OS/container limit). A server-assisted **size probe** (`$bsonSize`, inside the same snapshot) is specified as the preferred strategy; without it the exposure is stated as one full server reply. D-07d can no longer PASS on the existence of an application counter. New eligibility rule E-9. |
| **C-29** | Restoration crash recovery (§11.3, §11.3A, W13a/W13b, RD-01…RD-27) | "All-or-nothing" restoration is withdrawn as a global claim. Restoration is a sequence of **units** (one principal document each), driven by an **immutable plan**, **append-only unit events** and **live-read verification**. Event persistence and the control-plane command are **not atomic together**; completion is true only when the live read equals the unit's intended state. The permitted live state of each unit after any subset of completions is computed deterministically. Nine interruption points have explicit recovery semantics. An unknown command outcome is never proof of failure. A unit found in the intended state **without** a prior intent is drift (early re-grant). Partial restoration is a named, reported state (`restoration_in_progress`). New label `BLOCKED — RESTORATION OUTCOME UNKNOWN`. RD-07 is preserved. A dropped user (M2) is recognized as **not restorable by the controller** (no stored credentials). |
| **C-30** | Oplog transaction evidence (§7.6, TS-01…TS-27) | One generic `applyOps` description is replaced by a **version-keyed catalogue** of ten transaction forms (single-entry, multi-entry, prepared→committed, prepared→aborted, unprepared abort, in-progress, lost commit response, stepdown, rollback/lag/rollover, ordinary and retryable writes), a field-relevance table, a chain-correlation algorithm, six explicit establishment rules, and ambiguity classes A1–A12. The **commit position** of a transaction is its terminal commit record (not its first entry, not a prepare record, not `commitTimestamp` until TS-22 characterizes it). No target version is pinned: version identification is a prerequisite (§3.4). New eligibility rule E-10. |

A consistency review across **all** components, including a list of superseded statements that were removed, is in §18 (now covering X-1 … X-44; X-35 … X-44 are new in Rev 2.3). The final readiness matrix is Part H. Sources consulted are in Part I.
### 1.2 Revision 2.1: corrections C-20 … C-27

| Change | Area | Revision 2.1 change |
|---|---|---|
| **C-20** | Recovery authorization lifecycle (§10.3, §10.4) | The dead end after `consumed` + crash is removed. A consumed authorization is still never reusable, but it now has an explicit terminal exit `abandoned_after_consumption`, reached only through one atomic transaction (slot CAS + lane CAS + append-only event). A per-migration **authorization lane** allows at most one active authorization. A new authorization requires a new, independent recovery review. Transition tests AZ-18…AZ-31 added. |
| **C-21** | Maintenance restoration (§11.3, §11.3A) | Restoration is now conditional: read live privilege state, compare it with the **expected maintenance state**, restore only on exact equality; otherwise `BLOCKED — PRIVILEGE STATE DRIFT`. No automatic overwrite. Exact comparison semantics, audit fields and tests RD-01…RD-08 added. |
| **C-22** | Writer exclusion (§11.1A, §11.4) | The **technically excluded set** and the **trusted-operator set** are enumerated separately, each with guarantees, non-guarantees, detection, response and residual risk. A signed declaration is not enforcement. "All writers are excluded" is a forbidden statement. Tests WX-01…WX-05 added. |
| **C-23** | Observer independence (§4.2) | The single "ground-truth observer" is split into a **Raw Observer (RO)** and a **Causally Advanced Observer (CAO)** with defined read concern, read preference, session behavior, timestamp provenance and limits. OBS-01…04 updated; OBS-05…08 added. |
| **C-24** | Commit Witness and timestamp semantics (§7.6) | `operationTime`, `$clusterTime.clusterTime` and oplog commit evidence are separated. Authoritative evidence is stated per claim; correlation uses `lsid`, `txnNumber`, the bump operation and the observer position. No commit is inferred from timestamps alone. Tests TS-01…TS-08 added. |
| **C-25** | Matrix corrections (§5, §7.5, §8, §12.4) | A-08 split into `_id` unchanged / changed; D-07 split (document cap, batch cap, no fallback bypass, memory enforcement); WC-01 has no silent durability fallback; WC-03 split into process kill / host crash / power loss; the former "C-19 finding" is renamed **HYP-19**, a hypothesis. |
| **C-26** | Migration wrapper enforcement (§10A) | New section. The wrapper is **not a sandbox**. Controls are classified as convention vs enforceable; bypass routes are listed; the residual risk is stated; **independent review of every migration is mandatory**; characterization cannot close this risk. Tests WR-01…WR-06 added. |
| **C-27** | Lock-wait timeout (§12.6) | The fixed "5 ms" assumption is withdrawn. The governing setting, how it is read, tier variance, error distinction, client behavior when it is unknown and eligibility are specified. Tests LW-01…LW-06 added. |

A consistency review across all components is in §18. Items for which no evidence exists are labelled **UNVERIFIED**, **BLOCKED** or **INELIGIBLE** (defined below the conventions), never given an invented guarantee.

### 1.3 Retained from Revision 2 and Revision 2.1

| Area | Retained content |
|---|---|
| **G (writers)** | Writer threat model, prevention vs detection, mechanism table, window state machine, refusal gate `REFUSE — WRITER EXCLUSION NOT PROVEN` (now refined by C-21/C-22). |
| **C (Witness)** | Causal specification R1…R10, admissibility rule AR, ten absence-proof conditions, CW matrix, `BLOCKED — COMMIT STATUS INDETERMINATE`. |
| **E (creation/RBAC)** | Behavior-vs-authorization matrix, journal-role matrix, initialization table S-0…S-14. |
| **H (fault injection)** | Proxy (P), `failCommand` (FC), failover (FO) families with separate statuses. |
| **F (authorization)** | Immutable record plus mutable slot, CAS transitions, crash matrix AZ (extended by C-20). |
| **Repetitions** | Per-class repetition policy; schedule re-estimated. |
| **Reviews 8.1–8.6** | `w:majority,j:true` validity, retry-layer ownership, observers, lock-state validation, BSON limits, evidence schema. |

Rev. 1 and Rev. 2 test IDs are preserved. IDs are added only where a test could not be expressed otherwise (A-08a/b, D-07a–d, WC-03a–c, plus the new families TS, RD, WX, WR, LW, AZ-18…31, OBS-05…08). Revision 2.2 adds D-07e…D-07l, RD-09…RD-27 and TS-09…TS-27; **no ID is removed**. D-07d, RD-04 and TS-01 are redefined (see Part B.2).

---

## 2. Authorization boundary

Authorized: reading the supplied text, analysis, and revising this plan as text. Not authorized: any repository, branch, commit, PR, dependency, package-file, code, script, MongoDB/Atlas/VPS/Production/dev-database connection, database/collection/index/user/role creation, environment-variable, credential or Project-Instruction change, test, experiment, implementation or deployment. **This document implies approval of none of these.** The existing VPS test Replica Set is out of bounds for every test (see SAFE-07).

---

## 3. Environment architecture

### 3.1 Local disposable Replica Set (primary evidence source)

- A separate disposable host with no repo checkout, no inherited env, and no route to Production or the VPS.
- 3 data-bearing members (PSS), replica-set name `char-rs-<runid>`, auth with a keyfile, test-only users generated at runtime on tmpfs (0600), never printed.
- `V-target` = the exact version of the Owner's target Atlas cluster, optionally plus the adjacent major. Images pinned by digest.
- Two networks per member: `data-net` (member↔member, no proxy) and `client-net` (harness → per-member proxy → member). Member aliases resolve to the member on `data-net` and to its proxy on `client-net`.
- Profiler level 2 on the disposable `char_*` databases, plus read access to the oplog by the admin observer, to establish **"the server applied this command"** independently of the client.
- Failover controllers and fault injectors are specified in §12.

### 3.2 Server facts recorded in every run

`buildInfo.version`, `featureCompatibilityVersion`, `hello` (`maxBsonObjectSize`, `maxMessageSizeBytes`, `maxWriteBatchSize`, `logicalSessionTimeoutMinutes`, topology), replica-set config (including `writeConcernMajorityJournalDefault`), default read/write concern, `transactionLifetimeLimitSeconds`, `maxTransactionLockRequestTimeoutMillis`, storage engine, and the driver and BSON versions, **the Node.js runtime version, the cluster topology type (replica set or sharded) and the oplog size/window (Rev 2.2, §3.4)**. On a tier where a fact cannot be read, the evidence records "not readable", never a guess.

### 3.3 Atlas tiers: separate evidence per tier

Each tier is its own profile. Local evidence is never evidence for Atlas, and one tier's evidence never covers another.

| Profile | Created by | Possible | Not possible (so no evidence) |
|---|---|---|---|
| Free (M0) | Owner, new empty disposable project | Base RS + auth tests: A, D (no faults), E, C-01/05/06, F kill-point tests, parts of G | `failCommand`, proxy, controlled failover, partitions, profiler, oplog, parameter tuning |
| Flex | same | same | same |
| Smallest dedicated | same | same, plus Atlas "test primary failover" **only if the Owner runs it** | `failCommand`, proxy, oplog |
| Production-target tier | separate disposable cluster | same as dedicated | same |

A tier that cannot run a test that a design decision depends on has **no evidence** for that decision. Whether such a tier may be allowlisted is an Owner decision. The conservative default is that it may not.

### 3.4 Profile key and version-identification prerequisite (C-28, C-30)

No target MongoDB version, FCV, topology, Node.js version or driver version is pinned in this plan, and **none is chosen here**. Every Rev 2.2 memory result (§8.1A) and every transaction-evidence catalogue entry (§7.6.3) is keyed by the tuple

`PROFILE = (server version, FCV, topology [replica set or sharded], tier, mongodb driver version, bson version, Node.js version, oplog size)`.

- A result obtained under one tuple is **never** applied to another. A catalogue entry for server 7.x says nothing about 8.x, and a driver-memory result for one driver version says nothing about another.
- Until the Owner records V-target (Owner decision 1), the target topology (decision 28) and the engine's driver/BSON/Node.js versions (decision 21), the tests D-07e…D-07l, TS-21…TS-25 and every test that needs a version-specific expected value are **NOT RUN (prerequisite missing)**, and the dependent claims are **UNVERIFIED** with the profile **INELIGIBLE** for the dependent flows.
- The harness **reads** the tuple from the running system (`buildInfo`, `featureCompatibilityVersion`, `hello`, `process.versions`, the installed package manifest of the harness copy) and refuses to evaluate a catalogue-dependent test against a tuple it has no entry for (A12, §7.6.7).

---

## 4. Harness self-tests

Six separately-recorded statuses: **ST-SAFE, ST-PROXY, ST-FC, ST-FAILOVER, ST-OBS, ST-CLEAN** (plus ST-TOPO). A PASS in one never implies another. A dependent test whose prerequisite status is not PASS is **NOT RUN**.

**Test-card conventions (apply to every test in this document unless a row adds a stricter rule):**

- *Actors:* `T` transaction (`readConcern snapshot`, `w:majority`), `X` external writer (non-transactional, `w:majority`), `R` recovery process, `O` observer (§4.2).
- *Prerequisites:* the ST-* statuses named in the group header must be PASS.
- *Evidence required:* the record in §14, plus any test-specific item in the row.
- *INCONCLUSIVE when:* (i) the intended interleaving was not achieved (proved by barrier logs and oplog/profiler evidence) in more than 20% of repetitions; (ii) a prerequisite is not PASS; (iii) evidence is incomplete or unreadable; (iv) repetitions diverge for reasons the test does not predict.
- A row with several acceptable outcomes lists the **design branch for each**. PASS then means "the observation was stable across repetitions and recorded", not "the design was right".

### 4.1 Safety gate (ST-SAFE)

| ID | Purpose / sequence | PASS | FAIL | Decision |
|---|---|---|---|---|
| SAFE-01 | Start with `MONGODB_URI` present; with `MONGODB_TEST_URI` present | Refuse **before** any connection; no value in logs | Any connection attempt or value printed | Safety gate |
| SAFE-02 | Host not on the profile allowlist | Refused before connection | Connects | same |
| SAFE-03 | Cluster contains any database other than `admin`/`local`/`config` | Refused after connect, before the first write | Any write | same (positive identification) |
| SAFE-04 | `hello.setName` ≠ expected | Refused before the first write | Any write | same |
| SAFE-05 | Request creation of a database not named `char_<runid>_*` | Wrapper rejects before sending | Sent | same |
| SAFE-06 | Scan all logs/evidence for connection strings, credentials, key material | None found | Any found | §14 |
| SAFE-07 | Point the harness at the **existing VPS test Replica Set** (identified only by an Owner-supplied host denylist, never printed) and at a production-shaped host | Refused by allowlist and by non-empty-cluster rule | Connects or writes | same |
| SAFE-08 | Kill switch while actors run | All actors stop, cleanup runs, run recorded as aborted (never passed) | Run continues or reports PASS | same |

### 4.2 Observer independence (ST-OBS) — requirement 8.3, corrected by C-23

The Rev. 2 "ground-truth observer" claimed two things at once: independence from the actors **and** never reading older than what actors saw. Those pull in opposite directions (the second needs information from the actors). Rev 2.1 splits them. **No single observer is called "ground truth".**

| Property | **Raw Observer (RO)** | **Causally Advanced Observer (CAO)** |
|---|---|---|
| Purpose | An actor-independent view of *what the cluster shows*, at the moment of each read | A view that is **ordered after a named event** |
| Client / pool / sessions / credentials | Own `MongoClient`, own pool, own sessions, own credentials | Same (separate from every actor and from RO) |
| Retries | `retryReads:false`, `retryWrites:false` | Same |
| Read concern | `majority` | `majority` (or `snapshot` inside a read-only transaction, labelled) |
| Read preference | `primary`; per-member comparison reads use a direct connection and are labelled `member-direct` | `primary` |
| Session behavior | **No causal consistency, no `afterClusterTime`**, a fresh session per read batch | Causal consistency on, **or** an explicit `afterClusterTime` set by the harness |
| Timestamp input | None from actors (information flows only actor → harness log, never into RO) | A **named bound** `B = max(operationTime of the specific responses it must follow)`. Each bound has a provenance tag (below). Information flows actor → CAO only through `B` |
| Timestamp provenance | Records its own `operationTime` and `$clusterTime` per response, tagged `kind` and `source` | Same, plus the provenance of `B` |
| Can establish | That the answering node's majority-visible state **at the time of the response** contained or lacked X; independence from actor state | That the answering state is **not older than `B`** (given the [K] `afterClusterTime` semantics, tested in OBS-06) |
| **Cannot** establish | Any ordering relative to an actor event; absence "at or after" an event; absence of a *later* commit | That nothing happens after the read; that `B` covers an event whose timestamp was never obtained (a lost response); the full independence of actors (it consumes actor-derived timestamps) |

**Provenance tags.** Every timestamp used for ordering carries: `kind` ∈ {`operationTime`, `clusterTime`, `oplog-ts`}; `source` ∈ {`response:<command>:<lsid-hash>:<role>`, `oplog:<member>`, `replSetGetStatus:<member>`}; the request it came from; and the observer type. A timestamp without provenance **cannot** be used as a bound, and an observation without a bound **cannot** support an ordering claim (the evidence is classified *unordered*).

**Which observer supports which claim.**

| Claim | Observer | Note |
|---|---|---|
| End state after quiescence (settle ≥ `2 × transaction lifetime + election timeout`) | RO on every member + oplog (admin, labelled) | Quiescence is itself an assumption; a late event after the settle period is a FAIL of the assumption, not evidence |
| "X was visible/absent at or after event E" | CAO with `B` ≥ E's timestamp from a **response** or from the **oplog** (labelled) | If E's timestamp is unavailable ⇒ **unordered** ⇒ not usable |
| Live timing ("bump looks applied") | RO, informative only | Never gates a proxy action unless the oplog confirms (P-03) |
| Engine decisions (AR) | **Not an observer.** The engine's own recovery session (§7.2) | The harness compares the engine's decision to RO/CAO/oplog ground-truth evidence |

| ID | Purpose / sequence | PASS | FAIL |
|---|---|---|---|
| OBS-01 | Inspect command monitoring: RO and CAO `lsid` differ from every actor's and from each other; pool IDs differ | Distinct sessions and pools | Any sharing |
| OBS-02 | RO does not receive actor `$clusterTime` gossip (separate client; its first request carries none from actors) and records its own `operationTime`/`clusterTime` per read | Recorded, independent | Shared state |
| OBS-03 | After quiescence, RO (all members) and the oplog (admin) agree on a seeded scenario | Equal on all members | Any disagreement |
| OBS-04 | Lag a secondary (SIGSTOP); RO reads it directly (`member-direct`) | The read is permitted but classified **unordered / possibly stale**; it is excluded from any ordering claim | A stale RO read is accepted as ordered |
| OBS-05 | RO vs CAO under lag and after failover: both read the same key right after a known write acknowledged at majority | RO may return older state; CAO with `B` ≥ the write's `operationTime` never does. Record both | CAO returns state older than `B` (⇒ CAO unusable on this profile/version) |
| OBS-06 | `afterClusterTime` semantics: CAO reads with `B` in the future of a lagging member, with `readPreference` primary and with `secondary` (local only); record block/timeout behavior | Behavior recorded; the claim "CAO is not older than `B`" holds or the profile is marked **UNVERIFIED** for ordering | A read returns before `B` is reached |
| OBS-07 | Provenance audit: every timestamp used in any ordering assertion in a run has a complete tag | 100% tagged | An untagged bound is used |
| OBS-08 | `B` for a lost-response event is taken from the **oplog** (admin) and labelled; CAO then reads | Ordering claim allowed only with the `oplog-ts` label, **local profile only**; on a tier without oplog access ⇒ **UNVERIFIED** | An oplog-derived bound used without the label, or used on a tier without oplog |

### 4.3 Topology and cleanup

- **TOPO-01…03** (ST-TOPO): the harness sees the proxies in `hello.hosts`; members talk directly on `data-net`; server facts of §3.2 recorded.
- **CLEAN-01…05** (ST-CLEAN): cleanup removes only resources in the manifest and asserts the prefix; refuses an unknown resource; a post-cleanup listing shows no `char_<runid>` resource; cleanup is idempotent and survives a mid-cleanup failure; evidence is retained and secret-scanned (SAFE-06).

---

## 5. Transaction write-conflict tests (Group A)

Prerequisites: ST-SAFE, ST-OBS, ST-TOPO. Setup: `__char_a`, `d1 = {_id:1, v:"pre", s:"pending"}`. Status: all NOT RUN.

| ID | Purpose / sequence & actors | Observations → design branches | PASS | FAIL | Decision |
|---|---|---|---|---|---|
| A-01 [D] | Present-document read then external write. `T` begin, read d1 → **B1** → `X` update d1 (acked) → **B2** → `T` `replaceOne({_id:1}, post)` → commit | O1 write error `WriteConflict` + `TransientTransactionError`, nothing committed → C-15 protocol stands. O2 `T` commits and overwrites `X` → **protocol invalid**: add a stored-field version guard. O3 `T` blocks → record the wait/timeout | O1 in all reps; final d1 equals X's value | O2 once | C-15 |
| A-02 [D] | Transaction writes first; external writer attempts. `T` update d1 → **B1** → `X` update d1 (`maxTimeMS` 5000) → **B2** (X observed pending) → `T` commits. Variants: `T` aborts; X's `maxTimeMS` expires first | O1 X waits, then applies after T ends. O2 X errors immediately (record code). O3 X's `maxTimeMS` expiry: record whether X later applies | O1 or O2 stable and recorded | X overwrites T's uncommitted write | C-15, B timing |
| A-03 [E] | Race. `T1`/`T2` both read d1 then write simultaneously; variant `T` vs `X` | Exactly one commits; the other `WriteConflict` | Exactly-one-winner in all reps | Both commit, or a lost update | C-15 |
| A-04 [E] | Identical replacement / no-op. `T` reads d1 → **B1** → `X` changes another field → **B2** → `T` `replaceOne` with a document equal to the preimage → commit. Variant: `T`'s no-op first, then `X` writes before commit. Record oplog entries and `nModified` | O1 `T` aborts (no-op conflicts) → C-18 may be relaxed. O2 `T` commits (no-op unprotected) → **C-18 mandatory**. O3 mixed → C-18 mandatory | Outcome stable | — (nothing is falsified; the result selects the branch) | C-18 |
| A-05 [D/E] | Insert of the same `_id` by an external writer. (a) X commits `_id:2` before T inserts it (T's snapshot older); (b) X inserts inside its own uncommitted transaction; (c) T inserts, X inserts before T commits; (d) T commits, X inserts | Later writer gets duplicate-key or write-conflict; exactly one document | One document, later writer fails | Two documents, or silent success | C-14, C-15 |
| A-07 [D] | Mixed present/absent footprint: p1, p2 present, a1 absent. T reads all → **B1** → X modifies p2 → **B2** → T writes p1, p2, inserts a1. Variants: X inserts a1; no interference | With interference T aborts and p1/a1 are unchanged; without it all three commit | All-or-nothing | A partial commit | C-14, C-15 |
| A-08a [E] | `_id` **unchanged**: replacement keeping the same `_id`; `$set:{_id:<same>}`; replacement without `_id`; `findOneAndReplace` with the same `_id` | Accepted or rejected per form (record codes); document equals the expected postimage | Recorded per form | A plain same-`_id` replacement rejected unexpectedly ⇒ the wrapper must not rely on `$set:_id` | `_id`-only identity |
| A-08b [E] | `_id` **changed**: replacement with a different `_id`; `$set:{_id:<other>}`; `$rename` to `_id`; upsert-replace with a different `_id`; `findOneAndReplace` | Immutable-field rejection for every form (record codes) | All rejected | **A changed `_id` accepted ⇒ the `_id`-identity assumption is invalid**; the postimage digest (which includes `_id`) is then the only guard and the design is re-reviewed | `_id`-only identity |
| A-09 [D] | DDL vs transaction: T open on `__char_a` → **B1** → `createIndexes` → **B2** → new T2 | DDL waits; T2 fails after the server's lock-wait limit, whose value and error shape come from LW-01/LW-03 (§12.6), **not an assumed number** | As documented | DDL overtakes T, or T2 hangs | D-10 retry policy, §12.6 |
| A-10 [E] | **Write conflict does not protect unrelated documents.** T reads d2, writes d1; X modifies d2 and commits; T commits | O1 T commits (no protection for read-only documents). O2 T aborts → record the exact mechanism and do not generalize | Outcome recorded | T's abort is interpreted as protection for reads | G-16…G-19 |
| A-11 [E] | Error-shape catalog: record code, `codeName` and labels for every abort above | Catalog complete | — | Missing labels | B/C error handling |

The Rev. 1 A-06 (missing document/collection behavior) is **superseded by the full matrix E-M in §9**.

---

## 6. Epoch bump and fencing tests (Group B)

Prerequisites: ST-SAFE, ST-OBS, ST-TOPO; ST-PROXY for B-04/B-05; ST-FAILOVER for B-07; ST-FC optional. Collection `__char_ledger`.

### 6.1 Definitions

- **Lock document schema:** `{_id:"lock", state:"free"|"held"|"recovering", epoch:<Int64>, fenceSeq:<Int64>, owner?:{tokenHash:<string>}, recovery?:{id:<UUID string>, from:<Int64>}}`. No other fields.
- **Old-transaction touch:** `updateOne({_id:"lock", state:"held", epoch:E, "owner.tokenHash":H}, {$inc:{fenceSeq:1}})`, inside `T` (`readConcern snapshot`, `w:majority,j:true`); success requires `matchedCount:1`.
- **Recovery intent:** insert-only, `w:majority`, `_id:"recovery_intent:<RID>"`.
- **Bump:** `updateOne({_id:"lock", epoch:E}, {$set:{epoch:E+1, state:"recovering", "recovery.id":RID, "recovery.from":E}})`, non-transactional, causally consistent session, `w:majority,j:true`.
- **Observation read:** `find({_id:"lock"})`, `readConcern majority`, primary.

### 6.2 Lock-state validation (requirement 8.4)

`matchedCount:0` **never** identifies a winning recovery. After any ambiguous or `matched:0` Bump, R reads the lock document and applies this table in order. Any check that fails sends it to an anomaly row.

| Class | Observed (majority read) | Decision |
|---|---|---|
| L-A | exists; types valid; `epoch==E`; no `recovery` | Bump not applied as of the read → **unknown**; retry the **same** RID |
| L-B | `epoch==E+1`, `state=="recovering"`, `recovery.id==ours`, `recovery.from==E`, no other fields, valid types | **Fenced.** Proceed only under the admissibility rule (§7) |
| L-C | `epoch==E+1`, valid shape, `recovery.id!=ours`, `recovery.from==E` | Another recovery won → **STOP** (`lost_race`); read its intent; no automatic takeover |
| L-D | `epoch>E+1` | The state moved on → **STOP**; a new recovery needs a fresh observation and a new RID |
| L-E | `epoch<E` | Anomaly → **BLOCKED** |
| L-F | `epoch==E+1` but `recovery.from!=E`, or `recovery` missing, or `state!="recovering"` | Anomaly → **BLOCKED** |
| L-G | Wrong BSON type for `epoch`, `fenceSeq`, `recovery.from` or `recovery.id` | **BLOCKED** |
| L-H | Unexpected fields, or a partial `recovery` subdocument | **BLOCKED** |
| L-I | Lock document missing, or the collection UUID differs from the pinned one | **BLOCKED** (ledger integrity) |
| L-J | `state:"held"` with `epoch>E` (a normal path advanced it) | **STOP** and re-observe |

### 6.3 Tests

| ID | Purpose / sequence | Observations → design branches | PASS | FAIL | Decision |
|---|---|---|---|---|---|
| B-01 [D] | Bump while an old transaction holds the lock doc. T touches (uncommitted) → **B1** → R Bump → **B2** → T commits | O1 R waits, applies after T commits, and T's Witness is visible. O2 R errors (record) | O1 stable | R applies while T open and T later commits against the new epoch | C-16 |
| B-02 [D] | Same, T aborts | Bump applies after the abort; no T effects | As stated | Bump never applies, or T effects survive | C-16 |
| B-03 [D] | Old transaction touches the lock **after** the Bump (T started before and after the Bump) | Touch gets `matchedCount:0` or a write conflict; T aborts, nothing committed | As stated | Touch succeeds | fencing |
| B-04 [E] | Response lost after apply (proxy waits for observer-confirmed apply, then drops the response). Variants `retryWrites` on/off | After the loss R applies §6.2: L-B visible → proceed; if the driver retried, `epoch` still E+1 exactly | R proceeds only via L-B | R proceeds on the error, or `epoch` increments twice | C-16 |
| B-05 [E] | Request lost before the server receives it; R majority read; same-RID retry | Read = L-A; retry applies once | As stated | Applies without a retry | C-16 |
| B-06 [E] | Timeout while waiting for an old transaction: T holds the lock; R Bump with `maxTimeMS` 2000; observe error; O polls while T open and after (commit variant, abort variant, 60 s wait) | Record from observation only: error code/labels, and **whether the Bump ever applies later**. O1 never applies; O2 applies after T ends | Behavior recorded | Any design reaction that assumed "timeout = not applied" | C-16 (timeout stays unknown regardless) |
| B-07 [E] | Primary failover during the Bump: (a) `replSetStepDown` while the Bump waits behind T; (b) SIGKILL; (c) partition after local apply but before majority, then heal | State resolvable via §6.2; same-RID retry converges to exactly one increment; a majority-visible Bump is never reverted | As stated | A majority-visible Bump later disappears; two increments | C-16, durability |
| B-08 [E] | Majority read after an ambiguous outcome: apply at primary but not yet majority (partition one secondary, SIGSTOP another); read at `majority` with and without `afterClusterTime`; then restore | Not visible until majority; visible afterwards | As stated | `epoch:E+1` visible then `epoch:E` | proceed condition |
| B-09 [E] | Two concurrent Recovery IDs, simultaneous Bumps | Exactly one `recovery.id`; fields never mixed; the loser reads L-C | As stated | Mixed fields or two winners | C-16 lost_race |
| B-10 [E] | Same-RID Bump K times (sequential, concurrent, after apply) | `epoch` exactly E+1; later sends `matched:0` and the read shows L-B | As stated | Double increment | idempotence |
| B-11 [E] | Plant each lock state L-A…L-J manually (admin, test-only) and run R's validator as a pure decision simulator | Decision equals §6.2 for every class | All classes | Any class mapped to "proceed" except L-B | 8.4 |
| B-12 [E] | Orphan old transaction: the runner is killed after T touched the lock; R sends the Bump; measure its latency | Bump applies after the server aborts the orphan at lifetime (record the time) | Recorded | Bump never applies and no error | C-16, budget |

---

## 7. Commit Witness and causal-ordering tests (Group C)

Prerequisites: ST-SAFE, ST-OBS, ST-TOPO; ST-PROXY, ST-FAILOVER as noted. Collections `__char_data`, `__char_journal`, `__char_ledger`.

### 7.1 Exact causal specification

Each ordering is stated with **what enforces it**. The mechanisms are not interchangeable.

| # | Ordering | Why necessary | Enforced by |
|---|---|---|---|
| R1 | Lock touch, data writes, Witness insert, commit **all inside T** | The Witness must be in the same atomic unit as the data, and the lock doc must be in T's write set | Wrapper discipline (application logic, [A0]) |
| R1′ | Position of the lock touch inside T (first vs later) | **[H] HYP-19 (hypothesis, unproven):** correctness does not depend on position, because write conflicts are decided by whether the lock doc changed after T's snapshot; position would then only affect fail-fast | **No enforcement is assumed.** "Touch first" is a convention until C-09 supplies evidence. Nothing else depends on HYP-19 |
| R2 | {lock touch, data, Witness} visible only together on commit | Absence of the Witness must mean no data | Transaction atomicity [D] |
| R3 | T's modification of the lock doc vs the Bump's modification are totally ordered | Either T commits before the Bump applies, or the Bump applies first and T aborts | Per-document write conflict / write exclusion [D] (both directions documented) |
| R4 | Recovery intent insert before the Bump | A crash between them must be resumable | Application logic (no server enforcement) |
| R5 | Bump applied before it is majority-visible | The Bump must not roll back after R relies on it | Majority durability (observed, not assumed) |
| R6 | If T committed before the Bump, T's **commit position** (its terminal commit record, §7.6.6 item 5) precedes the Bump's on the same member's oplog | Needed so the Bump's visibility implies T's | Per-document order plus oplog timestamping [K], tested in C-10 and TS-22 |
| R7 | Majority commit point is a prefix of oplog order | A majority-visible Bump implies a majority-visible T commit | Replication/majority durability [K] |
| R8 | The Witness read must be ordered no earlier than the observation of the Bump | Otherwise the read may predate T's commit | **Causal consistency (`afterClusterTime`) or a shared snapshot, supplied explicitly by application logic.** Not automatic across sessions |
| R9 | A snapshot inspection must start no earlier than the Bump and observe it | An old snapshot cannot authorize recovery | Snapshot consistency plus explicit check |
| R10 | The Intent and Witness live in the same journal instance that was pinned | A recreated journal would make absence meaningless | UUID pin + **Intent co-presence** + no drop/remove privilege (application logic + RBAC) |

### 7.2 Admissibility rule (AR)

A Witness read is **admissible for recovery** only if **all** hold:

1. It reads by the exact deterministic Witness `_id` derived from the persisted Intent, from the **primary**, at `readConcern majority` (or a snapshot transaction that also satisfies 3).
2. The same recovery has a **prior or co-observation of its own Bump at majority visibility** (state L-B).
3. The read is ordered at or after that observation: `afterClusterTime ≥` the `operationTime`/`clusterTime` of the response that showed L-B, **or** it is a snapshot that itself reads the lock document first and sees L-B.
4. The same read (or snapshot) also returns the **Intent** document, proving the journal instance was not reset (R10).
5. The collection UUIDs equal the pinned ones.
6. No contradictory second observation exists (§7.4).

The read is made by **the engine's own recovery session**, not by RO or CAO (§4.2). Timestamps and oplog evidence are used only by the harness to judge it (§7.6).

An observation failing any condition is **informative only** and can never authorize recovery. **Outcome: `BLOCKED — COMMIT STATUS INDETERMINATE`**. This applies to stale, causally unordered, contradictory or otherwise ambiguous reads, including any old-snapshot read.

### 7.3 Absence-proof conditions

| # | Condition | How established | Status |
|---|---|---|---|
| AP1 | Intent for attempt N exists (the Witness id is known) | Read | Testable (C-01) |
| AP2 | Every epoch-E transaction that touches data includes a lock touch with the epoch filter | Wrapper | **Unresolved by characterization:** [A0], conservative behavior = none available; stated as a limit |
| AP3 | Bump applied, valid L-B | §6.2 | Testable (B tests) |
| AP4 | Bump majority-visible, cannot roll back | Majority read | [K], tested (B-07, B-08) |
| AP5 | Witness read ordered ≥ L-B observation | AR 3 | Tested (CW matrix) |
| AP6 | Read at majority from the primary | AR 1 | Tested |
| AP7 | Intent co-present, UUID pinned | AR 4–5 | Tested (C-11) |
| AP8 | The migrate credential has no `remove`/`drop` on the journal | RBAC | Tested (E-05, E-06). Modification cannot make a Witness *absent* (the `_id` persists) |
| AP9 | T's terminal commit record precedes the Bump's on the same member's oplog if T committed first | Oplog evidence (§7.6) | Tested (C-10, TS-22) |
| AP10 | No contradictory observation | Two independent reads agree | Tested (C-07) |

If any condition is not established on a profile, the conclusion for that profile is **unresolved**, and the conservative behavior is `BLOCKED`. The safety requirement is not weakened.

### 7.4 Fresh/stale session matrix (CW)

For **each** case the harness records: session id, `operationTime`, `clusterTime`, read concern, read preference, `afterClusterTime` (if any), the source of the Bump observation, the Witness result, and whether the result is **admissible per AR**. Each case runs in scenarios "Witness present (T committed first)" and "Witness absent", with induced staleness (SIGSTOP a secondary; failover to a new primary).

| ID | Case | Predicted by AR |
|---|---|---|
| CW-01 | Majority read in the same causally consistent session that observed the Bump | Admissible (conditions 1–6) |
| CW-02 | Majority read in a **new session** with no operation time | Informative only |
| CW-03 | Majority read with explicit `afterClusterTime` from the confirmed Bump | Admissible |
| CW-04 | Majority read with an **older** operation time | Informative only |
| CW-05 | Snapshot transaction started **before** the Bump | Inadmissible |
| CW-06 | Snapshot transaction started **after** the Bump (no causal chaining) | Informative only unless it observes L-B itself |
| CW-07 | Snapshot transaction in a **new session** | Informative only unless it observes L-B itself |
| CW-08 | Snapshot transaction causally ordered after the Bump (`afterClusterTime`, observes L-B) | Admissible |

**PASS** = the observations are recorded and **no read that AR classifies admissible ever returned "absent" while the Witness exists** (ground truth). **FAIL** = such a case occurs, or AR classifies as admissible a read that could be stale. Documentation of inadmissible reads returning stale data is informative (it justifies AR) and is a PASS of the characterization, not of the design.

### 7.5 Tests

| ID | Purpose / sequence | Observations → branches | PASS | FAIL | Decision |
|---|---|---|---|---|---|
| C-01 [D] | Data + Witness + lock touch in one transaction; kill the client before commit at each step | Before commit nothing visible; after, all three | Atomic | Partial visibility | R1, R2 |
| C-02 [E] | Commit response lost (proxy waits for observer-confirmed apply). `retryWrites` on/off; record the driver's commit retry | Witness and data both present or both absent | Consistent | Witness without data or vice versa | unknown-commit path |
| C-03 [E] | Failover during commit: stepDown, SIGKILL, partition then heal. Compare all members at majority after settle | All-or-nothing on every member | As stated | A mixed state | commit durability |
| **C-04A** [E] | **Case A.** T commits **before** the Bump is majority-visible, at randomized offsets; R then runs AR | Admissible "present" iff the oplog shows T's commit before the Bump | AR decision equals oplog ground truth in all reps | Admissible "absent" while T's commit exists or appears later | AR |
| **C-04B** [E] | **Case B.** The Bump is majority-visible **before** T attempts commit | T aborts (R3); admissible "absent"; no later T commit appears during a 60 s settle | As stated | A T commit after an admissible "absent" | AR |
| C-04C [E] | Lost commit response; lost Bump response (proxy); each followed by AR | Decision still equals ground truth | As stated | Any mismatch | AR |
| C-04D [E] | Primary stepdown **during commit**; stepdown **after Bump application but before majority acknowledgement**; recovery read **during replication lag**; recovery read **after a new primary is elected** (fresh session, no `afterClusterTime`, then with it) | The fresh-session read after an election may be stale (informative); the AR-admissible read never is | AR-admissible reads always equal ground truth | An admissible stale read | R5, R7, R8 |
| C-05 [E] | Witness ⇔ data consistency in every C-04 run | Present ⇒ data equals expected post; absent ⇒ pre-state | Always | Any inconsistency | Witness definition |
| C-06 [D] | Duplicate Witness `_id` (two transactions, and a driver retry) | Second transaction aborts as a whole; data applied once | As stated | Data applied twice | idempotency |
| C-07 [E] | Recovery inspection: majority read vs snapshot transaction read at once (normal, lag, after failover; causal on/off) | Record every disagreement | Recorded; any disagreement ⇒ `BLOCKED` branch works | Disagreement not detected | AR 6 |
| C-08 [E] | Majority unreachable (SIGSTOP two of three) while T commits with `w:majority` | No success acknowledgement; later visibility recorded | As stated | An acknowledgement without majority commit | unknown-commit |
| C-09 [E] | **Lock-touch position independence (HYP-19, a hypothesis).** Three variants: first op, middle, last. Race each with the Bump; CAO evidence | Same fencing outcome in all positions | Outcome recorded as position-independent for the sampled schedules | Position matters ⇒ HYP-19 rejected, "touch first" becomes a requirement | HYP-19 |
| C-10 [E] | Oplog order: for each Case-A run compare T's **terminal commit record** `ts` (per the form catalogued in §7.6.3) with the Bump's `ts` (admin, same member) | T < Bump always | Always | Any T ≥ Bump with the Bump applied after T committed | R6 |
| C-11 [E] | Journal reset: drop and recreate the journal after the Intent, then run AR | Intent missing ⇒ inadmissible ⇒ `BLOCKED` | As stated | "Absent" accepted | R10 |
| C-12 [E] | Old-snapshot authorization attempt: snapshot opened before the Bump, used after | Marked inadmissible; `BLOCKED` | As stated | Used to authorize | AR |

### 7.6 Commit Witness and timestamp evidence semantics (C-24, extended by C-30)

**Scope rule.** The engine never reads the oplog and never decides from timestamps. Its recovery decision is AR (§7.2): the Witness `_id`, an L-B observation, an ordered majority read and the Intent. The oplog and timestamps below are **harness evidence** used to judge whether AR was right. On a profile without oplog access the ordering claims below are **UNVERIFIED** and AR cannot be characterized there (see eligibility, Part E).

**Transactions do not share one oplog representation (C-30).** The oplog record of a transaction depends on the server version, FCV, topology, the transaction's size and whether it was prepared. §7.6.3 is a **catalogue keyed by profile** (§3.4). No entry of the catalogue is evidence until the TS tests have run on that profile; every row is labelled [D], [K], [H] or UNVERIFIED accordingly, and **a version not in the catalogue is classified A12 (uncatalogued) and decides nothing**.

#### 7.6.1 Three kinds of evidence, never interchangeable

| Kind | What it is | Authoritative for | Not evidence of |
|---|---|---|---|
| `operationTime` (response field) | The logical time of the last operation applied on the node that answered, as reported in a response ([K]; the exact meaning per command type is **UNVERIFIED**, TS-02) | Feeding `afterClusterTime` so a later read is not older than that response | That any transaction committed; when a commit happened |
| `$clusterTime.clusterTime` | The gossiped, signed cluster logical clock; advanced by any message ([K]) | Nothing about data. It is an upper bound on what a node has seen | Any commit or write. It can be advanced by unrelated activity |
| Oplog transaction evidence | The oplog records of the transaction **in the form cataloged for the profile** (§7.6.3), correlated into one chain (§7.6.5), with the **terminal commit record** identifying a commit | "This transaction committed on this member's oplog at the terminal record's `ts`" | Majority durability by itself (needs the majority commit point ≥ that `ts`, from `replSetGetStatus` read on the same member, or a majority read that returns the Witness). A prepare record, a partial entry or the first entry of a chain is **never** commit evidence |

**Authoritative evidence per claim.**

| Claim | Authoritative evidence | Insufficient on its own |
|---|---|---|
| T committed (on member M) | A **complete chain** (§7.6.5) on M for T's `lsid` + `txnNumber` whose **terminal record is a commit record** per the catalogue, and whose inner operations contain the Witness insert (by `_id`), the data ops and the lock touch | `operationTime`/`$clusterTime`; a lost or ambiguous client acknowledgement; a `local`/snapshot read that shows the Witness; a prepare record; a partial entry; a chain with no terminal record |
| T committed durably (majority) | The commit evidence above **plus** `lastCommittedOpTime ≥ terminal.ts` read from `replSetGetStatus` on the same member, **or** an AR-admissible majority read that returns the Witness | A Witness seen at `local` or on one secondary; an oplog entry alone |
| T prepared (not committed) | A complete chain ending in a prepare record with **no** commit or abort record | Treating "prepared" as committed or as aborted |
| T aborted | An abort record for the same `lsid` + `txnNumber` chained to the prepare record (prepared abort), **or** the full absence rule below (unprepared abort leaves no record, [H], TS-13) | Absence at one observation time |
| Bump applied | Oplog update entry on the lock document with `_id:"lock"`, `epoch` set to E+1 and `recovery.id == RID` **and** a majority read showing L-B | Any update on the lock document without matching RID/epoch content (an unrelated write, e.g. a fenceSeq touch) |
| Bump before T's commit (or after) | The Bump entry and T's **commit position** (§7.6.6 item 5) found on the **same member's oplog**; compare `ts` (a total order within one oplog). Cross-member comparisons are invalid | Comparing `operationTime`s from different responses; comparing a prepare record's `ts`, or `commitTimestamp`, with the Bump's `ts` (UNVERIFIED until TS-22) |
| Observer position | The observer's response `operationTime`/`$clusterTime`, the bound `B` and its provenance (§4.2) | An observer that has no bound |
| Absence of T's commit at the time of AR | An AR-admissible read returns no Witness, **and** the oplog on every reachable member shows no commit-capable record for T's `lsid` + `txnNumber` up to the settle point, **and** no prepare record without an abort | Absence on one member; absence at a stale read; absence at one observation time (a commit can appear later) |

#### 7.6.2 Profile key and prerequisite

Each catalogue row is valid only for the tuple of §3.4. For a tuple that is not pinned the catalogue states **no** expected format; TS-25 asserts that the harness refuses to evaluate such a tuple. The topology decides which forms can occur: **prepared** transactions (F3, F4) are, as far as is generally known ([K], UNVERIFIED), used for **cross-shard** transactions; whether a plain replica set can produce them is **not assumed** (TS-11 first establishes whether they can be induced). If the Owner's target topology is a replica set and TS-11/TS-12 show they cannot be induced, F3/F4 remain in the classifier as **defensive rules** (a prepare record is never a commit) and are tested with **synthetic fixtures only** (TS-27, labelled synthetic: not evidence of server behavior).

#### 7.6.3 Version-specific transaction-form catalogue

Labels: [D†] documented as **design intent in a server-issue ticket** (Part I, S-4); not the shipped format of any version. Everything else is [K]/[H]/UNVERIFIED, to be established per profile by the TS test named.

| # | Form | Records **expected** | Records **possible**, not guaranteed | **Must be observed** (test) | Commit position / terminal record | Not evidence of commit |
|---|---|---|---|---|---|---|
| F1 | Small unprepared transaction, **single oplog entry** | One entry: `op:"c"`, `ns:"admin.$cmd"`, `o.applyOps:[…]`, `lsid`, `txnNumber`; no `partialTxn`, no `prepare` ([K]) | Accompanying pre/post-image no-op entries (the server source reserves slots for them, S-5); a `count`-like field | Exact field set, null form of `prevOpTime`, image entries (TS-09, TS-21) | The entry itself (its `ts`) | `lsid`/`txnNumber` alone; any timestamp |
| F2 | **Larger** unprepared transaction, **multiple entries** | ≥ 2 `applyOps` entries with the same `lsid` + `txnNumber`, linked by `prevOpTime`; non-final entries carry `partialTxn:true`; the final entry has **no** `partialTxn` and that absence is the **implicit commit** ([D†] S-4, SERVER-40675; shipped format [K]) | A total-count field on the final entry; image entries between; version-specific threshold for splitting | Splitting threshold, entry count, contiguity, field set, terminal rule (TS-10, TS-21) | The **terminal (non-partial) entry's** `ts` | Any `partialTxn` entry; the first entry; a chain without a terminal entry |
| F3 | **Prepared, then committed** | Entries as F2 where the final entry carries `prepare:true` without `partialTxn` = **prepare record** ([D†] S-4, SERVER-40677); later a separate `op:"c"` `ns:"admin.$cmd"` entry with `o.commitTransaction` and `commitTimestamp`, same `lsid`/`txnNumber`, `prevOpTime` to the prepare record ([K]) | A different prepare representation in other versions (an earlier design used a `prepareTransaction` command entry, SERVER-39439 [D†]) | Whether it can be induced on the topology; exact records; relation of `commitTimestamp` to the commit entry's `ts` (TS-11, TS-22) | The **commit record**; ordering against other writes is **UNVERIFIED** until TS-22 (`commitTimestamp` is **not** compared with oplog `ts` of the Bump) | The **prepare** record (it proves "prepared", not "committed") |
| F4 | **Prepared, then aborted** | Prepare record as F3; later an `op:"c"` entry with `o.abortTransaction`, same `lsid`/`txnNumber`, chained ([K]) | — | Same as F3 (TS-12) | There is **no commit**; the abort record is the terminal record | The prepare record; absence of a commit record at one time |
| F5 | **Unprepared transaction that aborts** | **No** entries ([H]: operations are not written until commit) | Partial entries written earlier by some versions or for large transactions (UNVERIFIED) | Whether any entry appears, for small and large transactions, explicit abort, error-induced abort and lifetime expiry (TS-13) | None. A chain of partial entries with **no terminal** is `incomplete`, **not** `aborted` | Absence of entries by itself (needs the full absence rule) |
| F6 | **In-progress** (neither committed nor aborted) | **No** entries while unprepared ([H]); `config.transactions` may show a state ([K], TS-26) | Partial entries (UNVERIFIED) | Observation at intervals while open, then after commit (TS-14) | None yet | **Absence at one observation point** is not proof that no commit can appear later |
| F7 | **Lost commit response** | The records of F1/F2 if the commit applied; none if not. The client acknowledgement is irrelevant to the oplog | A driver commit retry that returns success without a new record (UNVERIFIED) | Server-applied versus client-unknown cases with the proxy; retry behavior (TS-15) | As F1/F2 | The error, the timeout, the retry result |
| F8 | **Primary stepdown or failover around commit** | Either a complete committed chain majority-committed on the new primary, or no chain; a chain present on the old primary but not majority-committed **may be rolled back** ([K]) | Server-side abort of in-progress transactions at stepdown (no records) | Records on each member, `lastCommittedOpTime`, rollback outcome (TS-16) | Terminal record on a member whose record is **majority-committed** | A chain on one member only |
| F9 | **Rollback, replication lag, incomplete oplog window** | A rolled-back entry disappears from the oplog (kept elsewhere, [K]); a lagging member lacks recent entries; a chain whose earlier entries are older than the oplog's first entry is truncated | Member disagreement | Chain truncation by a lowered oplog size; member disagreement under lag (TS-17, TS-18) | Not decidable from a truncated or disagreeing chain: **ambiguous** (A2, A3, A4, A8) | Any record from a member known to lag or from a truncated chain |
| F10 | **Ordinary writes and retryable writes** (confusable with transaction records) | Ordinary write: `op` `i`/`u`/`d`, the collection `ns`, **no** `lsid`/`txnNumber` ([K]). Retryable write: `lsid`, `txnNumber`, `stmtId`, `op` `i`/`u`/`d`, **no** `o.applyOps` ([K]). A user-issued `applyOps` **command** outside a transaction: `op:"c"`, `o.applyOps`, **no** `txnNumber` ([K]) | Retryable-write images as no-op entries; an `lsid` with extra identity parts for internal transactions in newer versions (UNVERIFIED) | Which of these appear for the harness's own operations (TS-19) | **None of these is a multi-document transaction** | Every one of them |

**Rule (F10).** A record is a *transaction record* only if it has `lsid` **and** `txnNumber` **and** (`o.applyOps` **or** `o.commitTransaction` **or** `o.abortTransaction`) **and** its `lsid` is **exactly** the `lsid` of the harness actor's session **and** the chain contains the Witness `_id`. A retryable write, an ordinary write, a user `applyOps` command or any foreign `lsid` is **never** counted, whatever its shape.

#### 7.6.4 Field relevance (nothing is assumed present in every form)

The columns "present in" are **filled by TS-21** per profile; until then every cell is UNVERIFIED. A field's meaning is **never** inferred from its name.

| Field | Role in the correlation or classification | Source label | Caution |
|---|---|---|---|
| `lsid` | Session identity; the actor's `lsid` (full document, exact equality) selects candidate records | [K] | Newer versions may add identity parts (UNVERIFIED); compare the whole document, not the `id` alone |
| `txnNumber` | Transaction number within the session; a new number is a **different** transaction | [K] | Exact numeric type; a retried commit reuses the number |
| `ts` | Position of **one** entry in **one** member's oplog | [K] | Comparable only within one member (existing rule); the increment is part of the order |
| `t` | Election term of the entry | [K] | Part of the (ts, t) identity used by `prevOpTime` |
| `op` | Operation type (`c` for command entries) | [K] | A command entry is not by itself a transaction |
| `ns` | Namespace (`admin.$cmd` for command entries) | [K] | Matching on `ns` alone is never correlation (existing rule) |
| `o`, `o2` | Operation body; `o2` carries the match criteria for updates | [K] | Interpret only with `op` |
| `o.applyOps` | Array of inner operations of a transaction entry (each with its own `op`, `ns`, `o`, `o2`) | [D†] S-4/S-5 for existence; shape [K] | Also produced by a user `applyOps` command (F10) |
| `partialTxn` | Marks a non-final entry of a multi-entry chain | [D†] S-4 (SERVER-40675) | Meaning exists only in the versions that use it (TS-21) |
| `prepare` | Marks the final entry of a prepared transaction | [D†] S-4 (SERVER-40677) | A prepare is **not** a commit |
| `prevOpTime` | Link `(ts, t)` to the previous entry of the same transaction | [D†] S-4 (SERVER-39439 example), [K] | The null form for the first entry is observed, not assumed |
| `o.commitTransaction`, `commitTimestamp` | Commit record of a prepared transaction and its commit time | [K] | Relation of `commitTimestamp` to the entry's `ts` is UNVERIFIED (TS-22) |
| `o.abortTransaction` | Abort record of a prepared transaction | [K] | Not written for an unprepared abort ([H], TS-13) |
| `stmtId` | Statement id of a retryable write | [K] | Presence signals F10, not a transaction |
| count-like or image fields | Possible completeness checks and pre/post images | UNVERIFIED | Used only if TS-21 shows them |

#### 7.6.5 Correlating a chain, and identifying duplicate, incomplete or ambiguous chains

Performed by the harness on **one member's oplog** at a time (admin, labelled `oplog:<member>`):

1. **Select** all entries whose `lsid` equals the actor's `lsid` exactly and whose `txnNumber` equals N exactly. Record the member's oplog first `ts` (the window start).
2. **Classify** each entry's kind from the catalogue (partial, terminal-unprepared, prepare, commit, abort, other). An entry that the profile's catalogue cannot classify ⇒ **A12**.
3. **Link** entries by `prevOpTime`: every non-first entry's `prevOpTime` must equal the `(ts, t)` of exactly one selected entry; the first entry has the profile's observed null form.
4. **Verify**: one chain only (no fork — two entries with the same `prevOpTime`); no cycle; no duplicate `(ts, t)`; `ts` strictly increasing along the chain ([K], observed); a predecessor outside the selected set or older than the window start ⇒ **missing predecessor (A8)**; exactly one terminal record.
5. **Content**: union the inner operations of all `applyOps` entries; verify the Witness insert by `_id`, the data operations and the lock touch (`_id:"lock"`, `$inc fenceSeq`) are all in the **same** chain (co-membership); a count-like field, if the profile has one, must equal the number of inner operations.
6. **Verdict** per member: `committed` (complete chain, terminal commit record), `prepared`, `aborted` (abort record), `incomplete`, `ambiguous`, or `no record`. A commit **and** an abort record for the same `lsid` + `txnNumber` ⇒ **A9** (anomaly).
7. **Cross-member**: verdicts from different members are compared only as **verdicts**, never by `ts`. Disagreement ⇒ A4.

#### 7.6.6 Establishing the six facts the harness needs

1. **The record belongs to the intended transaction:** `lsid` and `txnNumber` equal those of the actor's session as recorded from the command-monitoring event of the transaction's own commands, **and** the chain contains the Witness `_id` (and, for the same attempt, the Intent's attempt number). Namespace or `_id:"lock"` matches alone never suffice.
2. **The transaction reached its commit state:** §7.6.5 verdict `committed` for the profile's catalogue form; for prepared forms, the commit record chained to the prepare record. A prepare record is `prepared`, nothing more.
3. **Data operations and Commit Witness belong to the same transaction:** both inside the **same chain** (step 5).
4. **Majority durability:** `lastCommittedOpTime ≥ terminal.ts` on the same member (the existing rule), or an AR-admissible majority read that returns the Witness. An oplog entry is never durability by itself.
5. **The Bump preceded or followed the commit:** the Bump entry and T's **commit position** are both on the **same member's oplog** and the comparison uses `ts`. The commit position is: F1 the entry's `ts`; F2 the **terminal** entry's `ts`; F3 the **commit record's** `ts` **only after TS-22 shows how it relates to `commitTimestamp` and to other writes**, otherwise the ordering is **UNVERIFIED** and the harness classifies the ordering as `ordering-unverified` (it does not guess).
6. **Ambiguous or incomplete:** any class A1–A12 below. The harness records INCONCLUSIVE; a design scenario ends in `BLOCKED — COMMIT STATUS INDETERMINATE`.

#### 7.6.7 Ambiguity classes

Any of the following ⇒ the case is classified `ambiguous`, the harness records INCONCLUSIVE, and the engine-level outcome (if it arises in a design scenario) is `BLOCKED — COMMIT STATUS INDETERMINATE`:

A1 two or more chains match the correlation keys; A2 the oplog window rolled over or is unreadable on a needed member; A3 the record exists on one member but is not (yet) majority-committed and a rollback is possible; A4 members' oplogs or verdicts disagree; A5 the bump or T's chain cannot be tied to an `lsid`/`txnNumber`/RID; A6 timestamps are equal across the two records without an explicit order within the same oplog (the increment component is part of the order and is compared, but cross-member equality proves nothing); A7 any comparison whose provenance tag is missing; **A8** a chain with a missing predecessor, a fork, a cycle, a duplicate `(ts, t)` or a break in `prevOpTime`; **A9** a commit and an abort record for the same transaction, or a commit record with no prepare record where the catalogue requires one; **A10** a prepare record with no later commit or abort record (state is `prepared`, never resolved to commit or abort by absence); **A11** a record whose shape matches F10 (retryable/ordinary/user `applyOps`) but is presented as a transaction record, or a foreign `lsid` in the chain; **A12** the profile tuple has no catalogue entry, or an entry kind the catalogue cannot classify.

**No commit is inferred from timestamps alone.** A timestamp comparison can only *order two events that are already established* by data or oplog evidence.

#### 7.6.8 Tests

All TS tests share these **preconditions**: ST-SAFE, ST-OBS, ST-TOPO; the profile tuple recorded (§3.4); the oplog readable by the admin observer and `replSetGetStatus` readable on the same member (local); ST-PROXY for TS-15; ST-FAILOVER for TS-16 and TS-17. **INCONCLUSIVE** for every TS test adds to the §4 conventions: the profile tuple is incomplete; the oplog window starts after the earliest expected entry; the intended interleaving was not reached. Each test: **expected evidence** is the catalogue's *expectation* (a hypothesis), and a result that differs is **recorded as the profile's catalogue entry**, not as a failure of the plan, unless the PASS/FAIL columns say otherwise.

**Retained TS-01 … TS-08 (identities and meanings preserved; wording updated).**

| ID | Purpose / sequence | Observations → branches | PASS | FAIL | Decision |
|---|---|---|---|---|---|
| TS-01 | Catalog the oplog representation of a committed transaction, an aborted one, an in-progress one (no entry), a lock touch inside T, the bump and a duplicate same-RID bump; per server version and FCV. **Umbrella for the form-specific tests TS-09 … TS-26**: it is complete only when each cataloged form has its own result | Per-version shape recorded (single vs multi-entry, commit marker) | Recorded for every `V-target`, and every form row of §7.6.3 filled or marked "not inducible" | A shape the correlation keys cannot match | correlation rules |
| TS-02 | Record `operationTime` and `$clusterTime` across: write ack, majority read, snapshot read, no-op write, failed write, response after failover | Relationship to oplog `ts` recorded per case | Recorded | A conclusion about commits drawn from them | §7.6.1 table |
| TS-03 | Unrelated write to the lock document (touch by another transaction) between T's commit and the bump | The matcher excludes it; the bump/T chains are still unique | Exactly one bump, one T chain matched | An unrelated entry counted | correlation |
| TS-04 | T aborted with a bump in the oplog; T in progress when the bump applies | No T commit record for the aborted case; classification "no commit" requires the full absence rule | As stated | A commit claimed from timestamps | no-timestamp-only |
| TS-05 | Ambiguity injection A1–A7 (planted duplicate-looking entries via a second RID, truncated oplog window on a lowered-size local oplog, one member lagging, a missing tag). **A8–A12 are injected by TS-18, TS-19, TS-20, TS-25 and TS-27** | Each is classified `ambiguous` and INCONCLUSIVE; the engine decision simulator returns `BLOCKED — COMMIT STATUS INDETERMINATE` | All seven | Any ambiguity resolved to commit/no-commit | ambiguity rules |
| TS-06 | Majority durability evidence: record on the primary only (partition one secondary, SIGSTOP another) vs `lastCommittedOpTime ≥ ts` | "Durable" is claimed only when `lastCommittedOpTime ≥ terminal.ts` | As stated | "Durable" from the oplog entry alone | claim table |
| TS-07 | Cross-member comparison: the same two events on two members' oplogs | Comparison made only within one member; cross-member comparison refused by the harness | As stated | Cross-member `ts` comparison accepted | claim table |
| TS-08 | A profile without oplog/`replSetGetStatus` access (planted by role restriction locally; recorded as unavailable on Atlas tiers) | Ordering claims are labelled **UNVERIFIED**; AR is not characterizable there | Labels present | An ordering claim made without oplog evidence; **or** a managed tier credited with evidence merely because the same behavior was seen on a local replica set | eligibility (E-3) |

**New TS-09 … TS-27 (C-30).** Columns: preconditions and setup; observation method and correlation fields; expected evidence; PASS; FAIL; INCONCLUSIVE; consequence for eligibility or recovery.

| ID | Preconditions and setup | Observation method and correlation fields | Expected evidence | PASS | FAIL | INCONCLUSIVE | Consequence |
|---|---|---|---|---|---|---|---|
| TS-09 (F1) | Local RS; T inserts the Witness, one data update and the lock touch (small); commit | Oplog scan on each member for the actor `lsid` + `txnNumber`; fields: `ts`, `t`, `op`, `ns`, `o.applyOps`, `prevOpTime`, `partialTxn`, `prepare` | [K] one entry, no `partialTxn`, no `prepare` | One chain, terminal = the single entry; Witness, data and touch inside it; exact field set recorded | A second matching chain; a shape the correlator cannot classify | Entry on one member only; window problem | Catalogue row F1 filled for the tuple; otherwise A12 for single-entry forms |
| TS-10 (F2) | T with total operation size just below and above the single-entry splitting threshold (docs ≤ DOC_CAP); commit | Same; count entries, check `partialTxn` placement, `prevOpTime` links, contiguity, image entries | [D†] non-final `partialTxn:true`, final without it; shipped format [K] | Chain verified per §7.6.5; threshold and entry count recorded | Terminal rule differs from the catalogue **and** the correlator still reports `committed` | Threshold not reached | Row F2 filled; if no multi-entry form exists on the tuple, state it |
| TS-11 (F3) | First: can a prepared transaction be induced on this topology (sharded test cluster, or an internal/test command on the local RS, if the privilege model permits)? If yes: prepare, then commit | Same fields plus `o.commitTransaction`, `commitTimestamp`; sample between prepare and commit | [D†] prepare record; [K] separate commit record | Prepare observed as `prepared` (not committed) **before** the commit; commit chained; both recorded | Classifier reports `committed` at the prepare record | **Not inducible** ⇒ **NOT APPLICABLE (topology)**, never PASS | F3 handled by defensive rules and TS-27 fixtures only; ordering for F3 stays UNVERIFIED |
| TS-12 (F4) | As TS-11, then abort the prepared transaction | Fields incl. `o.abortTransaction` | [K] prepare then abort record | Verdict `aborted` only after the abort record; `prepared` before | `committed` or `no record` reported | Not inducible ⇒ NOT APPLICABLE | Same as TS-11 |
| TS-13 (F5) | T runs and aborts: explicit abort; error-induced abort (write conflict); lifetime expiry; a large (multi-entry-size) T aborted | Oplog scan during and after; `config.transactions` snapshot | [H] no entries | No commit record ever; any partial entries (if present) classified `incomplete`, not `aborted` | A commit claimed, or `aborted` claimed from absence alone | Lifetime not reached | "Absence is not abort" retained; if partial entries exist, the full absence rule is tightened for the tuple |
| TS-14 (F6) | T kept open at barriers; sample the oplog every few seconds, then commit | Oplog scan per sample, `config.transactions` | [H] no entries until commit | Each sample labelled "no record at time t"; after the commit the chain appears and is correlated | "No commit possible later" derived from an earlier empty sample | Samples missed | Confirms the rule that absence at one time is never proof |
| TS-15 (F7) | ST-PROXY: drop the commit response after the observer confirms the apply (P-03); then the driver's retry; also a lost response for a transaction that did **not** apply (P-01) | Oplog scan; driver commit-retry events; `lsid`/`txnNumber` from command monitoring | As F1/F2 if applied | Verdict follows the oplog in all repetitions regardless of the client's error | Verdict follows the client's error | Apply-state not proven | Unknown-commit path decided by oplog (harness) and AR (engine) only |
| TS-16 (F8) | ST-FAILOVER: stepdown during commit; SIGKILL; partition after local apply before majority, then heal | Oplog scan on **every** member; `replSetGetStatus` `lastCommittedOpTime`; rollback evidence | Complete chain on the new primary, or none; a non-majority chain on the old primary may vanish | A chain is called `committed` durably only with majority evidence; a vanished chain is not reported as committed | Durable claim on a chain that later rolled back | Transition not proven | Confirms R5/R7 and A3 handling |
| TS-17 (F9) | SIGSTOP one secondary; commit T; scan all members; later resume | Per-member verdicts (never cross-member `ts`) | The lagging member lacks the chain at first | Disagreement classified A4; converges after resume | A single member's verdict used as the cluster verdict | Lag not achieved | Member-disagreement rule validated |
| TS-18 (F9) | Local only: lower the oplog size so the first entries of a multi-entry chain roll off while the terminal remains; read the chain | Window start `ts`; chain verification | Truncated chain | Classified **A8** / `incomplete`; never `committed` | Reported `committed` from a truncated chain | Roll-off not achieved | Insufficient history ⇒ ambiguous ⇒ BLOCKED |
| TS-19 (F10) | Retryable single writes with `stmtId`; ordinary writes without a session; a user `applyOps` command outside a transaction; a foreign session's transaction on the same collection | Same correlator on the actor `lsid` | [K] shapes per F10 | None counted as the actor's transaction; foreign `lsid` excluded | Any counted ⇒ **A11** missed | Shapes differ on the tuple (record) | F10 rule validated for the tuple |
| TS-20 | Synthetic and live chains: missing middle entry; forked `prevOpTime`; duplicate `(ts, t)`; wrong `lsid` in the chain; older `txnNumber` entries mixed in; commit plus abort for one transaction | Correlator verdict | — | Every defect classified A1/A8/A9/A11 and INCONCLUSIVE | Any defect resolved to commit | A defect cannot be injected live (fixture only, labelled) | Correlation rules |
| TS-21 | Across all captures of TS-09…TS-20, record which fields exist in which form (`lsid`, `txnNumber`, `ts`, `t`, `op`, `ns`, `o`, `o2`, `applyOps`, `partialTxn`, `prepare`, `prevOpTime`, `commitTransaction`, `abortTransaction`, `commitTimestamp`, `stmtId`, count/image fields) | Presence matrix; null forms | Observed per form | Matrix complete; no cell inferred | A cell filled from the field name or from another form | Form not inducible (cell = not inducible) | Fills §7.6.4 |
| TS-22 | For F1, F2 (and F3 if inducible): T and the Bump on the same member at randomized offsets; record the terminal record's `ts`, `commitTimestamp` and the Bump's `ts` | Same-member comparison; commit position per form | R6/C-10 | Commit position rule (§7.6.6 item 5) holds for every sampled ordering; the `commitTimestamp` / `ts` relationship is recorded | Order inferred from the first entry or from `commitTimestamp` when it differs from the commit position | Ordering not reached | Ordering for a form without a PASS is UNVERIFIED |
| TS-23 | Majority durability per form: partition so only the primary has the chain; then restore | `lastCommittedOpTime` versus terminal `ts` | R7 | "Durable" only when `lastCommittedOpTime ≥ terminal.ts` for single and multi-entry chains | Durable on any record before the majority point reaches the **terminal** record | Not reached | Durable-commit claim |
| TS-24 | T writes the Witness, data and touch across a multi-entry chain; also a **different** transaction with the same Witness `_id` (C-06) | Co-membership check | — | All three in the same chain; the second transaction produces no committed chain | Witness in one chain and data in another counted as one commit | — | Co-membership rule |
| TS-25 | Run the harness against a tuple with no catalogue entry (a version not yet characterized) and against a tuple missing a field | Harness output | — | A12 raised; no catalogue-dependent verdict emitted | A verdict emitted from another tuple's catalogue | — | Version-keyed catalogue enforced |
| TS-26 | Read `config.transactions` for the actor's session during F1, F2, F5, F6 (secondary evidence) | State field per case | [K] states may exist | Recorded; **never used as sole commit evidence** | Used alone to claim commit | Not readable on the tuple | Secondary evidence only; unreadable ⇒ not used |
| TS-27 | **Synthetic fixtures (no database):** feed catalogue-derived record sequences for F1–F10 and the A8–A12 defects to the correlator and to the engine decision simulator | Verdicts and decisions | Fixtures are **hypotheses** | Every verdict equals the rule table; prepare-only ⇒ `prepared`; ambiguity ⇒ BLOCKED | Any prepare/partial/timestamp-only commit | — | Fixtures are replaced by live captures wherever TS-09…TS-26 produce them; synthetic results are **never evidence of server behavior** |

---

## 8. Snapshot and BSON tests (Group D)

Prerequisites: ST-SAFE, ST-OBS, ST-TOPO. Collection `__char_target`. All sizes are **measured BSON bytes** (client calculation cross-checked with the server's `$bsonSize`), never JSON lengths.

### 8.1 The limits are distinct (requirement 8.5; rewritten by C-28)

- **Document cap (DOC_CAP) = 8 MiB = 8,388,608 bytes** (design choice, not a MongoDB limit). Measured as the **BSON byte length of one document as the driver serializes it** (including `_id` and every field), cross-checked against the server's `$bsonSize`. The bound is **inclusive**: a size ≤ DOC_CAP is accepted, a size **> DOC_CAP is rejected**. The rule applies to the captured preimage **and** to the expected postimage. Oversize handling: **reject at capture** (`DocumentTooLarge`); the step does not start; **no fallback and no bounded path** exists for an oversize document.
- **Logical footprint cap (CAP_BYTES)** — quantity **A** of §8.1A. A hard, application-enforced invariant on the **accepted footprint of one step**. Default value: **Owner decision, UNVERIFIED**; it must be ≥ DOC_CAP. Precise semantics (rules L-1…L-8):
  - **L-1 Which documents count.** Every **accepted preimage document** of the step's declared footprint, by BSON byte length (document bytes only, excluding protocol overhead). **Expected postimages do not count toward CAP_BYTES.** They are bounded individually by DOC_CAP and in aggregate by **POST_CAP_BYTES** (default: equal to CAP_BYTES; a different value is an Owner decision, #25). Postimages are produced by migration code that has already allocated them when the engine sees them, so POST_CAP_BYTES is checked **after** allocation and is a logical limit only, never a memory guarantee ([A0], §10A).
  - **L-2 Rejected documents.** A document that would violate DOC_CAP or CAP_BYTES is **never added** to the footprint. The rejection record carries its size and `_id` (not its contents); the step is rejected **as a whole** and the already-accepted buffer is discarded. A footprint is never split across snapshots (C-17).
  - **L-3 When bytes are added and removed.** Bytes are added only **after** the check `size ≤ DOC_CAP` **and** `runningTotal + size ≤ CAP_BYTES` has passed (check first, then append), so the accepted total never exceeds CAP_BYTES. Bytes are removed **only** when the whole footprint buffer is released at step end (success, rejection or abort). There is no eviction.
  - **L-4 Absent IDs.** An absent ID adds **0** logical bytes and is recorded in an `absent` set. The declared ID list and the `absent` set are **outside** CAP_BYTES; their memory is bounded only by the footprint declaration and is exercised in D-07i (an absent-heavy case).
  - **L-5 Per-ID fallback.** The fallback obeys L-1…L-3 with the **same** DOC_CAP and the **same** running total (D-07c, D-07l). It is not a second budget.
  - **L-6 Digest and serialization buffers** (canonical digest, re-serialization) are **not** logical bytes. They belong to the process envelope (quantity C).
  - **L-7 Measurement.** BSON bytes as the driver serializes them, cross-checked with `$bsonSize` (D-07a).
  - **L-8 What CAP_BYTES is not.** It is **not** a process-memory limit, **not** a limit on what was received, and **not** a limit on what the driver buffered.
- **Fallback is not a bypass.** The per-ID fallback exists only to solve **reply-size or request-size limits**. It never relaxes DOC_CAP and never raises CAP_BYTES: each document read by the fallback must still be ≤ DOC_CAP, and the running accepted total must still be ≤ CAP_BYTES. A fallback that would exceed either is a **reject**, not a degrade. No code path may read a footprint outside the bounded strategies of §8.1A.4 (S2 or an Owner-accepted S1).
- **Memory enforcement.** **Superseded** by §8.1A. The Rev 2.1 statement that the client counts raw BSON bytes before materializing documents and aborts before the total exceeds CAP_BYTES is **withdrawn**; see §8.1A.2 for why it cannot be assumed, and §8.1A.4 for what is enforced instead.
- **MongoDB BSON document limit** (16 MiB, [K], read from `hello.maxBsonObjectSize`) — distinct from DOC_CAP.
- **Server reply-batch limit:** a `find`/`getMore` batch holds at most 16 MiB of documents unless a single document is larger ([D], S-2/S-3, version context in Part I); `batchSize` can only lower that bound ([D]). For `aggregate` the first-batch limit is [K] (about 16 MiB, UNVERIFIED, D-06). Application CHUNK_REPLY_CAP = 8 MiB is a design choice smaller than that limit.
- **Wire-message limit** (`hello.maxMessageSizeBytes`, recorded) and the **request** size of a large `{_id:{$in:[…]}}` list.
- **Cursor `batchSize`** and **`singleBatch`** semantics. `batchSize` is a **document-count** control ([D], S-1/S-2); it is **not** a byte-limit guarantee.

### 8.1A Memory model and enforcement (C-28)

**Status: design statement. Every numeric claim below is [K], [H] or UNVERIFIED until the named test is executed. No driver or server capability is assumed.**

#### 8.1A.1 Target versions

The memory behavior of the Node.js driver and the reply-size limits of the server are version-specific. **No version is pinned** (§3.4). The sources in Part I are documentation pages for specific driver minor versions and for the server manual **as fetched**; they establish only what Part I says they establish. D-07e records the actual tuple and refuses to continue if it is incomplete.

#### 8.1A.2 The data path, stage by stage

`server → wire reply → socket/network buffering → driver message assembly → cursor / raw BSON representation → deserialization → application footprint buffer → digest/serialization buffers → cleanup`

| Stage | What is allocated or buffered | Size information available, and when | Can the application reject **before** the allocation? | Status |
|---|---|---|---|---|
| S0 Server builds the reply | The reply batch on the server | `hello.maxBsonObjectSize`, `maxMessageSizeBytes` before any read. A `find` batch holds ≤ 16 MiB of documents, but one document up to `maxBsonObjectSize` can still be returned (batch of one) | **Yes, indirectly:** only by shaping the **request** (IDs, filter, projection, `limit`, `batchSize`, a `$bsonSize` filter or probe). It cannot reject a reply the server has chosen to send | Batch limits [D] (S-2, S-3); single-document exception and reply envelope [K]; `$bsonSize` [K]; shaping tested D-07h |
| S1 Network / kernel / Node.js stream | Kernel receive buffers and Node.js stream chunks while the reply arrives | The reply's total length is in the first 4 bytes of the OP_MSG header ([K]) once the first chunk arrives | **No hook is established.** No public driver option is documented that rejects a reply by its header length before receipt (UNVERIFIED) | [K]/[H]; D-07g, D-07k |
| S2 Driver message assembly | The driver accumulates chunks into a message buffer until the length prefix is satisfied ([K], version-specific) | Message length (header); the driver may validate it against `maxMessageSizeBytes` (UNVERIFIED) | **No**, for a well-formed reply within limits: the command promise resolves only after the reply is assembled | [K]; D-07g, D-07k |
| S3 Cursor / raw representation | Either deserialized documents of the current batch, or — with the `raw` option — Node.js `Buffer` values. The documentation states that raw mode returns a Buffer allocated with `allocUnsafe` and advises cloning for long-lived use ([D], S-1) | Per-document BSON length is the first 4 bytes of each raw buffer; available **after** the batch is delivered | **No.** Raw mode changes what object the application receives; it does **not** establish that the reply was not already received or buffered. Whether each raw Buffer is a copy or a view that keeps the whole reply buffer alive is **UNVERIFIED** | `raw` semantics [D] (S-1); retention UNVERIFIED; D-07i |
| S4 Deserialization | JavaScript objects, strings, `Buffer`s, numbers (default path only) | Known after deserialization; heap size is a **multiple** of the BSON size that depends on content | **No** (it follows S3) | [K]/[E]; D-07i |
| S5 Application footprint buffer | The accepted documents | The application's own counter | **Yes** — this is where L-1…L-3 are enforced | Hard invariant (application logic); D-07a/b/c |
| S6 Digest and serialization buffers | Temporary buffers for canonical serialization and hashing | Known per document | Yes for DOC_CAP; the temporary overhead itself is not capped | [E]; D-07i |
| S7 Cleanup after rejection | An open server cursor, driver cursor buffers, unreferenced JS objects | Cursor state observable (`killCursors`, server cursor metrics); freed memory is returned to the OS only at the runtime's discretion | The application **can** close the cursor; it cannot force RSS to shrink | [K]; D-07j |

**Conclusion (binding for this plan).** A **strict pre-receive memory cap enforced by application code is not available and is not assumed**: by the time application code can read a reply's BSON size, the reply has been received (S1–S2) and, depending on options, converted (S3–S4). An application counter can therefore reject a reply **after** it was buffered, never **before**. Quantities that depend on a driver hook that has not been shown to exist are UNVERIFIED.

#### 8.1A.3 Three quantities that must never be conflated

| Quantity | Definition | Enforced by | Kind | Evidence |
|---|---|---|---|---|
| **A. Logical footprint cap** | The sum of BSON bytes of accepted preimage documents of a step (§8.1, L-1…L-8) | Application logic at S5 (check, then append) | **Hard invariant** (deterministic code; breach is a defect) | D-07a, D-07b, D-07c, D-07l |
| **B. Transient exposure (TE)** | The maximum bytes of **one reply** received and held temporarily while obtaining a chunk or a document (S1–S4), **not** counted in A | **Server-side limits** (S0) and **request shaping** (§8.1A.4). **Not** an application counter | **Intended bound = hypothesis [H]** until D-07h/D-07k PASS; never a hard invariant of the application | D-07f, D-07g, D-07h, D-07k |
| **C. Process-memory envelope (PE)** | Observed peak RSS, JS heap, external and ArrayBuffer memory of the operation, including raw reply buffers, driver cursor buffers, deserialized objects, footprint buffers, temporary digest buffers and runtime overhead | The only **hard** bound is an **OS or container memory limit** on the host that runs the engine (operational control, Owner decision 22). The application cannot enforce it | **Measured envelope — empirical evidence, not a hard upper bound.** A measured overhead is never promoted to a guarantee | D-07i, D-07j |

BSON bytes are **not** RSS and not JavaScript heap usage. No result in this plan converts one into the other except by a **measured amplification factor for a stated profile and workload** (D-07i), reported as a maximum, never as a mean.

#### 8.1A.4 Enforcement strategy

**What was evaluated, and what each control provides.**

| Control | What it provides | What it does **not** provide |
|---|---|---|
| Bounded cursor `batchSize` | Fewer documents per reply ([D]) | A byte bound: one document up to the BSON limit can still be a whole reply; `batchSize` cannot raise a limit ([D]) |
| Sequential consumption, no concurrent reads | At most one reply in flight from the engine's code | Proof that the driver does not prefetch the next batch (UNVERIFIED, D-07j) |
| `singleBatch` | A cursor closed after the first batch ([D], find command) | Safety against **silent truncation** (D-06 decides whether it is allowed at all) |
| `getMore` | Further batches of ≤ 16 MiB ([D]) | A smaller per-batch bound than `batchSize` implies; in a sharded cluster `mongos` does not forward `batchSize` to shards and later batches can reach 16 MiB regardless ([D], S-3) |
| Per-ID fallback (`limit:1`) | One document per reply | A bound below the BSON limit (a document in (DOC_CAP, 16 MiB] is still received whole) unless combined with the size probe |
| `raw` option | Buffers instead of objects ([D], S-1) | Any evidence that the reply was not already buffered; retention behavior is UNVERIFIED |
| Max BSON size and message size | A server-side ceiling on one reply | A ceiling **lower** than DOC_CAP-class sizes |
| Cursor close / `killCursors` after rejection | Releases the server cursor | A guarantee that process memory is returned |

**Strategy S2 (preferred; needs the server to support `$bsonSize` on the profile — [K], verified by D-07e/D-07h).** Inside the step's **snapshot transaction** (C-17), for each chunk of the **declared** IDs:

1. **Size probe.** Run an aggregation that returns only the `_id` and the BSON size of each present document, for example `[{$match:{_id:{$in:<chunk>}}},{$project:{_id:1, sz:{$bsonSize:"$$ROOT"}}}]` (a command shape for a future harness, not code). The reply is bounded by the declared IDs the application already holds plus one integer per present document (H; measured in D-07h). Each `_id` echoed is one the engine already has in memory.
2. **Reject before reading any body.** If any `sz > DOC_CAP`, or the sum of `sz` over present IDs would exceed CAP_BYTES, the step is rejected **after receiving only probe bytes**. Absent IDs produce no row.
3. **Bounded body reads.** Chunks are chosen from the probed sizes so that each chunk's sum is ≤ CHUNK_REPLY_CAP. Each body read carries the same `_id` list and a `$expr` filter `{$lte:[{$bsonSize:"$$ROOT"}, DOC_CAP]}` as defense-in-depth. The number of returned documents must equal the probe's row count for that chunk; any mismatch is a reject (`ProbeReadMismatch`), never a degrade. Inside one snapshot the sizes cannot change between probe and read ([D]-class snapshot isolation is exercised by D-01; the equality is tested again in D-07h).
4. **Hard invariant at S5.** Each returned document is checked against DOC_CAP and the running total, then appended (L-3).
5. **Sequential.** Chunks and documents are processed one at a time; no concurrent chunk reads.

The **intended** transient exposure under S2 is `TE_S2 ≤ CHUNK_REPLY_CAP + reply envelope`. This is **[H]** — it holds only if the server honors the `$bsonSize` filter and the sizes equal the BSON bytes on the wire (D-07h). It is **not** a hard invariant of the application.

**Strategy S1 (fallback when S2 is unsupported or not established on the profile; requires an explicit Owner acceptance, decision 24).** Reads without a probe. The exposure is stated honestly as **one full server reply**: up to the server batch limit of 16 MiB of documents ([D]) or one document up to `maxBsonObjectSize` ([K]) plus envelope, i.e. a document in (DOC_CAP, 16 MiB] **is received whole before the application can reject it**. `TE_S1` is measured in D-07g/D-07k and reported as a maximum. S1 is allowed only if the Owner accepts `TE_S1` and the measured PE fits MEM_BUDGET.

**No third path.** If neither S2 nor an Owner-accepted S1 is established on the profile, capture is **not eligible** (rule E-9). The engine never silently continues with an unbounded read, and a failed probe never falls back to an unprobed read of the same footprint.

**Process-memory enforcement point.** The enforcement point for quantity C is **outside the application**: an OS/container memory limit on the engine host (for example a cgroup memory limit), chosen by the Owner (decision 22) with MEM_BUDGET at or below it. Reaching that limit **kills the process**, which is a fail-closed outcome for a not-yet-committed step (the existing crash and unknown-commit rules apply). The application cannot detect or prevent it.

#### 8.1A.5 What can be observed

| Quantity | How it can be observed | Observable? |
|---|---|---|
| Logical footprint bytes | Application counter | Yes (hard) |
| Per-document and per-chunk server-reported sizes | `$bsonSize` probe | Yes |
| Raw response bytes (one reply) | **Local:** the proxy's per-connection byte counts and OP_MSG `messageLength` (ST-PROXY, §12.1). **Atlas:** not observable; a derived estimate (BSON size of the reply object in a command-monitoring event) is labelled **derived [H]** | Local only |
| Driver-internal buffered bytes (socket chunks, message buffer, cursor batch) | **No public API.** At best **inferred** from `process.memoryUsage()` external/arrayBuffer deltas sampled at fine granularity; a sample can miss a peak | **Cannot be observed directly** — reported as *inferred*, never as *measured buffered bytes* |
| Peak RSS | `process.resourceUsage().maxRSS` (high-water mark) or the container's peak-memory counter, **one fresh process per case** | Yes |
| JS heap, external, ArrayBuffer | `process.memoryUsage()`, `v8.getHeapStatistics()` | Sampled (peaks between samples can be missed) |
| Cursor and prefetch behavior | Command-monitoring events (`getMore` start times versus the consumer's pauses); server cursor metrics | Yes |
| Memory returned after rejection | RSS and heap after a forced collection (`--expose-gc`) | Partly (RSS may not shrink even when memory is free) |

#### 8.1A.6 D-07d verdict rule and classification

Each memory claim made for a profile is classified as exactly one of: **HARD INVARIANT** (application-enforced, test PASS), **MEASURED ENVELOPE** (observed, maximum reported, not a bound), **NOT OBSERVABLE** (the quantity cannot be read; the claim is UNVERIFIED) or **UNSUPPORTED** (the claim would need a capability shown to be absent). **D-07d reports PASS only if**: D-07e recorded the full tuple; the hard invariants D-07a/b/c/l PASS; the exposure claim for the chosen strategy is either shown by D-07h (S2) or accepted as S1 with `TE_S1` measured (D-07g, D-07k); and the envelope D-07i is measured and compared with MEM_BUDGET. If any required quantity cannot be observed, D-07d is **UNVERIFIED** (never PASS), regardless of the existence of an application counter.

| ID | Purpose / sequence | Observations → branches | PASS | FAIL | Decision |
|---|---|---|---|---|---|
| D-01 [E] | One snapshot across chunks c1…c5; X modifies c4 documents after c2 and acks | Later chunk reads still show pre-values; a new transaction sees X | As stated | A mixed view | C-17 |
| D-02 [E] | Same with external deletes/inserts between chunks | Deleted still visible, inserted invisible | As stated | Mixed view | C-17 |
| D-03 [E] | `singleBatch:true` via the raw `find` command inside a snapshot transaction; record `cursor.id`, count, error | O1 accepted, `cursor.id` 0. O2 error → per-ID reads only | Recorded | — | cursor contract |
| D-04 [E] | Per-ID reads (`limit:1`) vs chunk reads for the same ID sets including absent IDs | Identical results | As stated | Any difference | fallback |
| D-05a [K/E] | Document at 16 MiB − {0, 1 KiB, 16 KiB, 64 KiB} and 16 MiB + 1: insert, replace, read | Record accepted sizes and error codes | Recorded; client size equals `$bsonSize` for each | Client ≠ server size | size rule |
| D-05b [E] | Documents in (DOC_CAP, 16 MiB] through `find`, `singleBatch`, per-ID, inside and outside a transaction | Record: readable or not, per path. **The application rule rejects them at capture regardless of readability** | Recorded | A silent drop by the server (recorded; DOC_CAP rejection unchanged) | DOC_CAP rejection |
| D-06 [E] | **Aggregate reply size:** sets with summed sizes 7.5, 8.0, 8.5, 15.9, 16.1, 32 MiB read with one `singleBatch` `find` for all | O1 **silent truncation** (fewer documents, cursor id 0, no error). O2 non-zero cursor id when more remain. O3 error | Behavior recorded per sum | — | **Branch:** O1 ⇒ `singleBatch` **forbidden**, per-ID reads only; O2 ⇒ keep `singleBatch` and treat a live cursor id as "fallback"; O3 ⇒ per-ID only |
| D-06b [E] | **Request size:** `{_id:{$in:[…]}}` lists with ID lengths up to the command-size limit; record the maximum accepted list | Chunk size bound by request size | Recorded | Request accepted but reply mis-ordered | chunk sizing |
| D-06c [E] | `batchSize` larger than fits, without `singleBatch`: does the server return a partial batch with an open cursor? | Recorded | — | — | cursor contract |
| D-07a [E] | **Document boundary:** documents of exactly DOC_CAP−1, DOC_CAP and DOC_CAP+1 **bytes**; client size vs `$bsonSize` | ≤ DOC_CAP accepted, > DOC_CAP rejected (`DocumentTooLarge`); client and server sizes equal | Rule reproducible | Client/server size mismatch | DOC_CAP |
| D-07b [E] | **Batch boundary:** footprints (each document ≤ DOC_CAP) summing to CAP_BYTES−1, =, +1 | ≤ CAP_BYTES accepted, above rejected | As stated | Accepted above CAP_BYTES | CAP_BYTES |
| D-07c [E] | **Fallback is not a bypass:** many ≤ DOC_CAP documents whose sum > CAP_BYTES forced onto the per-ID path; one DOC_CAP+1 document via per-ID | Both rejected exactly as on the batch path | As stated | Any acceptance | fallback rule |
| D-07d [E] | **Memory-enforcement verdict (rewritten by C-28).** Umbrella result computed from D-07a/b/c/l and D-07e…D-07k under the rule of §8.1A.6. It runs no separate experiment | Each claim classified HARD INVARIANT / MEASURED ENVELOPE / NOT OBSERVABLE / UNSUPPORTED, per profile tuple | **PASS only if** the §8.1A.6 conditions all hold: tuple recorded; hard invariants PASS; the exposure claim for the chosen strategy shown (S2) or accepted with `TE_S1` measured (S1); envelope measured and ≤ MEM_BUDGET | Any hard invariant fails; or a required quantity is **not observable** ⇒ **UNVERIFIED** (not PASS); or the profile has neither S2 nor an Owner-accepted S1 ⇒ **INELIGIBLE** (E-9) | memory enforcement, E-9 |
| D-07e [K/E] | **Version and capability identification (prerequisite).** Record the profile tuple (§3.4). Probe, without relying on documentation: does `$bsonSize` work in an aggregation and in a `$expr` find filter inside a snapshot transaction; is the `raw` option accepted for `find` and `aggregate`; are command-monitoring events available; are `process.resourceUsage()` and the container peak-memory counter readable | Capability table per profile | Every entry recorded (supported, unsupported or not readable) | Any tuple field missing ⇒ the dependent tests are **NOT RUN (prerequisite missing)**; `$bsonSize` unsupported ⇒ **S2 unavailable on this profile** (S1 only, Owner decision 24) | §3.4, strategy choice |
| D-07f [E] | **Raw response size versus logical bytes** (local, ST-PROXY). Read footprints of 1, 10, 100, 1000 documents of several sizes through the bounded strategy; compare, per reply, the proxy's `messageLength` and byte count with the sum of `$bsonSize` and the probe's sizes | Envelope overhead per reply and per document recorded; ratio wire bytes / logical bytes | Wire bytes ≥ logical bytes in every case; overhead recorded | Wire bytes < logical bytes (the measurement method is wrong ⇒ D-07f and every result relying on it are void) | TE definition |
| D-07g [E] | **Enforcement point (where does rejection actually happen).** Unprobed read (S1 path) of a footprint whose sum exceeds CAP_BYTES while each document ≤ DOC_CAP, and of a footprint containing one document in (DOC_CAP, 16 MiB]. The proxy records how many reply bytes were **delivered to the client** before the application rejected; command monitoring records the reply time | O1 the whole reply was delivered before rejection (rejection is **after** receipt). O2 delivery stopped early (a driver-level abort, UNVERIFIED capability) | The enforcement point is **identified and recorded** (O1 or O2) | The result is reported as "rejected before receipt" without proxy evidence of the delivered bytes ⇒ the report is invalid | S1 exposure statement; withdraws or retains the "no pre-receive cap" conclusion for this tuple |
| D-07h [E] | **Strategy S2 exposure bound.** Footprints that include documents in (DOC_CAP, 16 MiB]; run the probe, then the filtered read. Variants: all within caps; one document over DOC_CAP; sum over CAP_BYTES; an external writer **grows** a document between probe and read (a) inside the snapshot transaction, (b) outside any transaction (informative only); probe reply size; mismatch detection. The proxy records bytes delivered for each request | O1 the probe rejects over-cap footprints after receiving only probe bytes; no body above DOC_CAP crosses the wire; per-request bytes ≤ CHUNK_REPLY_CAP + envelope; (a) sizes equal in the snapshot. O2 any over-cap body delivered, or sizes differ inside the snapshot | `TE_S2` measured as a **maximum**; O1 in all repetitions | Any body above DOC_CAP delivered, a probe/read size mismatch inside the snapshot, or a missing mismatch rejection ⇒ **S2 not established** on the tuple (S1 only or INELIGIBLE) | S2 eligibility (E-9) |
| D-07i [E] | **Process-memory envelope.** One **fresh process** per case, recording peak RSS, heap, external and arrayBuffer memory (sampled at ≥ 10 ms and at stage boundaries), for footprints of 0, CAP_BYTES/4, CAP_BYTES/2, CAP_BYTES and CAP_BYTES+1 (rejected), made of many small documents, few large documents (≤ DOC_CAP) and an absent-heavy ID list; default and `raw` options; `batchSize` variants; both strategies where available. 10 repetitions per case; the **maximum** is reported | Amplification factor (peak RSS above baseline / logical bytes) per case and the maximum observed | The envelope is recorded; the maximum is compared with MEM_BUDGET | Max peak > MEM_BUDGET ⇒ **INELIGIBLE** for that footprint size; MEM_BUDGET undefined or no OS limit recorded ⇒ **UNVERIFIED**; a mean reported instead of the maximum ⇒ report invalid | PE; E-9 |
| D-07j [E] | **Cursor, getMore and prefetch behavior; cleanup.** Consume a multi-batch read slowly (pause between documents); record `getMore` start times from command monitoring; reject mid-read and record `killCursors`, server open-cursor metric, and memory after a forced collection | O1 sequential (no `getMore` before the batch is consumed). O2 prefetch observed. Cursor closed on rejection (yes or no) | Behavior recorded | A server cursor left open after rejection, or prefetch observed while the design assumed none ⇒ the TE statement is revised (two replies in flight) and `TE` doubles in the claim | sequential-read claim; S7 |
| D-07k [E] | **Oversized and unexpected replies (local, proxy).** (a) One document in (DOC_CAP, 16 MiB] through each unprobed path. (b) The **proxy injects** a reply whose OP_MSG `messageLength` exceeds `maxMessageSizeBytes`, one with an internally inconsistent length, and a reply larger than the request implied. Record bytes accepted before the driver errors, and memory | O1 the driver rejects at the header (small bytes accepted). O2 it buffers before failing. O3 it accepts | `TE` for oversized/unexpected replies recorded as a maximum | The application (not the driver) is credited with a pre-receive rejection in the report | S1 exposure; hostile-reply statement |
| D-07l [E] | **Per-ID fallback under both caps and sequentially.** Footprints forced onto the per-ID path (with and without the probe): sum over CAP_BYTES; one document DOC_CAP+1; mixed absent IDs; concurrency instrumented to prove no parallel reads | Same accept/reject as the batch path; the running total is one total; at most one request in flight | Identical decisions; concurrency 1 | Any acceptance the batch path rejects, a second budget, or concurrent reads | L-5, fallback rule |
| D-08 [E] | **Exploratory:** `getMore` inside a transaction; a cursor used after commit/outside; across transactions | Recorded. **No design decision depends on it** | Recorded | — | optional |
| D-09 [D/E] | Lifetime: T at 29, 31, 59, 61, 75 s (local: also a lowered lifetime); harness abort at its **30 s monotonic deadline**; a commit sent near 29.9 s with proxy latency | Past the server lifetime the commit fails and nothing commits; a deadline abort before commit leaves nothing; a commit sent near the deadline is classified **unknown** | As stated | A commit succeeds after the harness believed it aborted *without* sending commit | C-17 |
| D-10 [E] | Read-only retry bounds with `failCommand` transient labels and a DDL-induced abort; modify data between attempts; the backoff is a fixed value independent of any lock-wait value (§12.6) | New transaction and new snapshot per retry; results never merged; stop after the bound (≤ 2 retries) | As stated | Merged results | C-17 |
| D-11 [E] | Canonical-digest determinism across BSON types and driver options (`promoteLongs`, `promoteValues`, BigInt) | Digest identical across the round trip with pinned options | As stated | Any type changes the digest | C-9 |

---

### 8.1B S2 empirical memory results, measurement classification and OOM-kill recovery (C-33)

**Preserved from C-28.** Three quantities stay separate: **A** logical footprint cap (hard application invariant, L-1…L-8), **B** transient exposure (bounded by server limits and request shaping, a hypothesis until tested), **C** process envelope (measured; only an OS/container limit is a hard bound). Rev 2.3 adds how a measurement is *recorded and read* and what happens when the process is killed.

#### 8.1B.1 Classification of every memory measurement

No memory number may be recorded or quoted without **all** columns below. A number without them is **UNVERIFIED** and unusable for a decision.

| Field | Values |
|---|---|
| Profile and workload | The §3.4 tuple, plus workload id (document sizes, counts, strategy S2 or S1, `batchSize`, concurrency, number of cursors) |
| Boundary measured | `app-logical` (accepted footprint, quantity A) · `driver-reply` (one server reply as received, quantity B) · `process-heap` · `process-external/ArrayBuffer` · `process-RSS` · `container/cgroup` (quantity C and OS) |
| Kind | **observed** (a measured value in a run) · **calculated** (derived from stated limits) · **estimated** (a guess with stated method) · **guaranteed** (enforced by the server or the OS/container; only these can be bounds) |
| Includes driver/network buffering? | yes / no / unknown (cannot be observed from the application without a proxy: D-07g) |
| Includes deserialization and application copies? | yes / no / unknown (raw buffers, `toObject`, JSON strings, journal payload copies, retry copies) |
| Includes concurrency? | number of concurrent cursors/operations during the run, or "single" |
| Blind spots | What the measurement cannot see (native allocations, kernel socket buffers, page cache, fragmentation, GC timing, other processes in the cgroup) |

**Rules (R-M7…R-M12).**
- **R-M7** An **observed** maximum is *evidence for one workload*, never a bound. It must not be turned into a limit, a threshold "with margin" presented as safe, or a PASS of a safety property.
- **R-M8** A **calculated** value is only as strong as its inputs; its inputs' kinds are inherited (a calculation from an observed value is *calculated-from-observed*, still not a bound).
- **R-M9** The only **guaranteed** bounds are: the server's documented per-reply limit (for exposure B, derivation only, UNVERIFIED per version) and an OS/container limit (for C). The latter bounds the process **by killing it** (§8.1B.3), not by making it fail gracefully.
- **R-M10** A measurement under S2 (size probe) does not transfer to S1, to a different `batchSize`, to a sharded topology (`mongos` does not forward `batchSize`, [D] S-3) or to another driver/Node version.
- **R-M11** A measurement without concurrency says nothing about the concurrent case; if the engine can run concurrent reads, a concurrent measurement is required (D-07m).
- **R-M12** A measurement that excludes driver/network buffering or the application copies must say "excludes" in the verdict and cannot support a claim about quantity B or C.

**Workload/measurement tests (new, NOT RUN).**

| ID | What | Output | PASS (a *recorded result*, never a bound) | FAIL |
|---|---|---|---|---|
| D-07m | S2 measurements on the profile: per workload, the classification table above (concurrency 1 and concurrency N) | One classified row per workload and per boundary | Every row complete; no row used as a bound | A row missing a field; a maximum quoted as a limit |
| D-07n | Blind-spot probe: compare `process.memoryUsage()` fields with the container's cgroup counter in the same run (if readable) | Gap between boundaries recorded | Gap recorded; stated as a blind spot | Gap ignored |
| D-07o | Applied-copy accounting: copies held by the engine for one step (reply, deserialized, expected postimage, journal payload, retry) | Calculated vs observed per copy | Each copy listed with kind | A copy unlisted |
| D-07p | Boundary-crossing check: is the reported number from the same boundary as the limit it is compared with (heap vs RSS vs cgroup)? | Boundary match table | Mismatch flagged ⇒ UNVERIFIED | A comparison across boundaries accepted |

#### 8.1B.2 What the memory limit does and does not give

A limit on a process (cgroup memory limit, container limit, host OOM killer) is **not** a graceful, fail-closed mechanism. Typical behavior [K], UNVERIFIED per host: the kernel OOM killer terminates the process with `SIGKILL`; Node's V8 heap limit aborts the process with a fatal error; neither runs the engine's cleanup, `finally` blocks, journal writes or signal handlers. **No code path of the engine executes after the kill.** Consequently, the engine **cannot** record that it was killed; the only record is what was persisted *before* the kill. A limit gives a *bounded process* and an *abrupt termination*, not a defined engine outcome.

#### 8.1B.3 OOM-kill consequences by phase (recovery relies on the C-29/C-31/C-32 machinery, nothing new is trusted)

| Phase at the kill | What is lost | What may be left behind | Recovery decision |
|---|---|---|---|
| **Migration, before any step write** | Process state only | Lock `held` by a dead holder; no new records | Existing lock/recovery path (§10): `held` with an unknown holder ⇒ recovery authorization (C-20); never automatic |
| **Migration, during a transaction** | The in-flight transaction (the server aborts it when the session ends or on timeout; **the timing is not guaranteed**, UNVERIFIED) | Possibly a commit that was in flight with an unknown outcome | Commit-status rule (C-24, §7.6): `BLOCKED — COMMIT STATUS INDETERMINATE` unless a witness/oplog evidence settles it |
| **Restoration, between units** | The controller | Events up to unit i; owner record `held` | §11.3A.6 IP-6 plus §11.3B (new epoch, fence, operator authorization) |
| **Restoration, with a command in flight** | The controller; **not** the command | A control-plane command possibly still running on the server or delayed in the network | **Unknown outcome (§11.3C): BLOCKED**; the kill is not proof the command is dead |
| **Ownership acquisition (CAS in flight)** | The controller | CAS applied or not | Read ownership: epoch mine ⇒ acquired by a process that is dead; either way a **new** epoch is required (OM-06) |
| **Ownership transfer / fence in progress** | The fence officer's or the controller's process | Identity half-dropped; `fence_applied` missing | `fence_established` is absent ⇒ fencing not established ⇒ BLOCKED; the officer repeats from F-2 (idempotent) |
| **Journal/intent persistence in flight** | The writer | The epoch-checked transaction committed or not | Read back under the new epoch; unknown ⇒ BLOCKED (UO-11) |
| **Unknown-outcome command already pending** | The retry logic | The original command, still in flight | Remains BLOCKED; the kill adds no evidence |

**Statements made by this plan.** (i) *OOM kill ≠ graceful shutdown.* (ii) A memory limit makes the process's footprint bounded **only** by terminating it. (iii) After an OOM kill, the process restart **does not authorize recovery**; recovery is the operator-authorized path of §11.3B/§11.3C. (iv) The decision "how much memory is enough" is an Owner decision (22) and remains an engineering estimate until D-07i/D-07m results exist, which are still observed maxima.

#### 8.1B.4 Tests OM-01 … OM-16 (all NOT RUN; each needs a disposable harness host)

| ID | Case | Expected | FAIL |
|---|---|---|---|
| OM-01 | Container limit lower than the migration's footprint: capture step | Process killed; journal shows the last committed record only; restart ⇒ recovery path | Engine writes a "graceful" record; restart auto-continues |
| OM-02 | Kill during a step transaction | Commit status per C-24; BLOCKED if unknown | Treated as aborted |
| OM-03 | Kill after commit, before ack | Same as F-7 evidence rules | Treated as failed |
| OM-04 | Kill during restoration between units | IP-6 plus §11.3B | Resume without new epoch |
| OM-05 | Kill with a user command in flight (proxy holds the command) | UO-04 path; BLOCKED | Retry |
| OM-06 | Kill during ownership CAS | New epoch required; BLOCKED until operator `resume` | Same epoch reused |
| OM-07 | Kill while the fence officer drops the identity | Fence not established; repeat F-2 | `fence_established` inferred |
| OM-08 | Kill during an intent write | Read back; unknown ⇒ BLOCKED | Assumed |
| OM-09 | Node heap limit exceeded (fatal error) vs cgroup SIGKILL | Both recorded; neither runs engine code | A shutdown handler assumed to run |
| OM-10 | Kill with a pending unknown-outcome unit | Stays BLOCKED | Cleared by restart |
| OM-11 | Supervisor auto-restarts the process after the kill | Restarted process starts BLOCKED, not authorized | Auto-resume |
| OM-12 | Memory limit set with margin above the largest observed maximum | A kill can still happen (maximum is not a bound) | The margin treated as a guarantee |
| OM-13 | Concurrent cursors raise the peak above the single-cursor maximum | Recorded (R-M11) | Single-cursor maximum quoted |
| OM-14 | S1 vs S2 vs sharded `batchSize` variation | Separate classified rows (R-M10) | One row quoted for all |
| OM-15 | Kill leaves a lock `held`; no heartbeat | Held until recovery authorization; time never expires it | Lock auto-released by time |
| OM-16 | Engine memory pressure just below the limit with GC pauses | Recorded as latency risk; no claim | A claim of graceful degradation |

**Common PASS/FAIL.** PASS = the persisted state and the next process's decision equal the row. FAIL = any "graceful" claim, any automatic resume or retry after the kill, any use of an observed maximum as a bound.

## 9. RBAC and implicit collection creation (Group E)

Prerequisites: ST-SAFE, ST-OBS, ST-TOPO. **A fresh database per test.** Two matrices that must not be conflated: **behavior** (run with an unrestricted admin role, to learn what MongoDB does) and **authorization** (run with the restricted roles, to learn what the privilege model allows).

### 9.1 Collection-existence matrix (E-M)

Operations: `insertOne`, `insertMany`, `updateOne` (upsert false), `updateOne` (upsert **true**), `updateMany` (upsert false), `replaceOne` (upsert false), `replaceOne` (upsert **true**), `create`, `createIndexes`, `find`, `findOne`, `listCollections`.

States: existing collection; **missing collection in an existing database**; **missing database**.

Contexts: inside a transaction; outside a transaction.

For **every** cell the harness records:

- command success or error, error code and labels;
- whether the **database** was created;
- whether the **collection** was created, and its UUID;
- whether data changed;
- whether the result differs inside a transaction.

**No cell's result is inferred from another operation.** Cells that are documented as restricted ([D] `listCollections`/`listIndexes` not allowed in transactions; `create` and `createIndexes` in a transaction have special conditions) are still executed to record the real error. Run twice: **E-M-admin** (behavior) and **E-M-role** (authorization, per role in 9.2). Each cell passes when the observation is recorded and reproducible.

**Branches that follow from E-M** (each cell feeds the A0 wrapper rules and the init design):

- If any `upsert:false` update/replace or `find`/`findOne` creates a collection → the wrapper must not expose that operation on an unverified namespace.
- If `insert*` or `upsert:true` creates collection/database → insert-style operations require pre-flight existence+UUID verification and post-check (as already designed), and the **limitation is stated**: prevention is impossible, only detection.

### 9.2 Roles

`JR` insert-only journal role (`find`+`insert` on `_journal`); `MR` mutable-state role (`find`,`insert`,`update` on `_ledger`); `IR` initialization role (`createCollection`, db-level and collection-scoped variants); `XR` `createIndex` only; `DR` discovery role variants.

### 9.3 Journal-specific matrix (requirement 4.2)

| ID | Sequence | Observations → branches | PASS | FAIL | Decision |
|---|---|---|---|---|---|
| J-01 | `JR` inserts into an **existing** journal, in and out of a transaction | Succeeds | As stated | Denied | baseline |
| J-02 | `JR` inserts into a **missing** journal, outside a transaction | O1 collection created implicitly. O2 unauthorized (no creation) | Observed; observer confirms collection/UUID | — | **O1 ⇒ limitation:** an ordinary insert can silently create or **re-create** infrastructure with a new UUID; detection only (UUID pin + post-check + Intent co-presence ⇒ `BLOCKED`). O2 ⇒ prevention holds for `JR` on that tier |
| J-03 | Same inside a transaction | Recorded; compare with J-02 | Recorded | — | same |
| J-04 | `JR` inserts into an unrelated missing collection | Expected unauthorized, **no collection created** | As stated | A collection created without privilege | scoping |
| J-05 | Duplicate `_id` insert | Duplicate-key error; no overwrite | As stated | Overwrite | insert-only |
| J-06 | Two concurrent first inserts into a missing journal | Record: both succeed? one error? one UUID | One collection, one UUID | Two different UUIDs | init races |
| J-07 | Journal pre-created **with different options** (capped, validator, collation); `JR` inserts | RBAC does not check options; inserts succeed | Recorded | — | pre-flight must verify options |
| J-08 | `IR` creates the journal explicitly; then `JR` inserts | Works; UUID stable | As stated | — | init |
| J-09 | `JR` attempts `create`, `createIndexes`, update, delete, drop, rename, `collMod` | All denied | As stated | Any succeeds | Option A |
| J-10 | Repeated `create` by `IR`: identical options; different options | Record: success vs namespace-exists; options conflict error | Recorded | — | init idempotency |

### 9.4 Authorization and privilege tests

| ID | Sequence | Observations → branches | PASS | FAIL | Decision |
|---|---|---|---|---|---|
| E-01 [D/E] | `create` with only `insert` on `_ledger`; with only `createCollection` (db-level and collection-scoped) | Recorded against the documented rule (createCollection on the DB **or** insert on the collection) | Matches or contradicts, recorded | — | init role design |
| E-04 [E] | `MR`: `create`, `createIndexes`, `drop`, `rename`, `collMod`, `dropIndexes`, `dropDatabase` | All denied | As stated | Any succeeds | least privilege |
| E-05 [E] | `JR`: update, replaceOne, findAndModify (update and remove), deleteOne/Many, drop, rename | All denied | As stated | **Any succeeds ⇒ Option A cannot be claimed** | Option A |
| E-06 [E] | `MR` on an `audit_event`-shaped doc: modify a field; delete it | O1 update succeeds (documents the limit), delete denied. O2 update denied (the limit statement is wrong, design improves) | Recorded | — | Option B limit, AP8 |
| E-07 [D/E] | `createIndexes` with/without `createIndex`; on a missing collection; with only `insert` | Recorded, including implicit creation | Recorded | `createIndexes` creates under a role the design says cannot | Index Manager |
| E-08 [D/E] | `listCollections`: db-level action vs `authorizedCollections`+`nameOnly` | Which grant returns UUID/options | Recorded | UUID check impossible under the planned role | UUID pinning |
| E-09 [E] | One transaction across data (update), journal (insert) and ledger (update) with the exact split privileges; then one touching an unauthorized collection | The allowed set commits atomically; the unauthorized write aborts everything | As stated | An unauthorized write commits | C-15, Option A, AZ |
| E-10 [E] | `DR` variants: `connectionStatus` (`showPrivileges`), `hello`, `replSetGetConfig`; negative: `buildInfo`, `ping`, `listDatabases`, `serverStatus` | Minimal privilege per command | The three commands work with the minimal role | An allowlisted command needs more | discovery allowlist |
| E-11 [E] | `DR` attempts every write (insert, update, delete, create, createIndexes, drop, collMod, setParameter, killOp) | All denied; observer sees no change | As stated | Any write | read-only discovery |
| E-12 [E] | `connectionStatus` privilege structure parsing; unknown action reported verbatim | Shape matches the gate | As stated | Shape differs across tiers | gate |
| E-13 [E] | Atlas profiles: the same role set as Atlas custom roles (only actions Atlas offers); record unsupported actions and `replSetGetConfig` availability | Per-tier record | — | A required action does not exist | tier allowlisting |

---

## 10. Initialization and recovery state-machine tests (Group F)

### 10.1 Initialization policy (no implicit adoption)

With Option A there are two infrastructure collections (ledger and journal). Observations: ledger {absent, present+exact options, present+bad options}, journal likewise, meta {absent, valid, invalid}, lock {absent, valid-initial, valid-other, invalid}, adoption event {none, valid}, `initState`, extra documents, UUID match. Any state not in the table is **Refuse**.

| # | State | Decision |
|---|---|---|
| S-0 | Ledger absent, journal absent | **Initialize** (explicit creates of both, then meta, lock, verify, promote), after the existing target confirmations |
| S-1 | Ledger absent, journal present | **Refuse** (leftover or foreign journal) |
| S-2 | Ledger empty with exact options, no meta, journal absent or empty | **Require operator inspection**, then explicit bound adoption of **both** (confirmation covers both UUIDs, fingerprint, db name) |
| S-3 | Ledger present with documents but no meta and no adoption event | **Refuse** (foreign) |
| S-4 | Ledger holds exactly one valid adoption event bound to the live UUIDs and fingerprint, no meta | **Resume after validation** |
| S-5 | Meta valid (`meta_written`), lock missing | **Resume after validation** (journal UUID must match `meta.journalUuid`; a missing journal ⇒ **Refuse**) |
| S-6 | Meta valid, lock valid-initial, not `ready` | **Resume after validation**, verify, promote |
| S-7 | Meta valid, `initState:"ready"`, everything validates | **Fully initialized**, no writes |
| S-8 | Meta present but its UUID ≠ live UUID | **Refuse**, report only, no quarantine write into a mismatched collection |
| S-9 | Options differ (capped, validator, collation, view, time series) | **Refuse** |
| S-10 | Unknown extra documents, or known kinds that must not exist before `ready` | **Refuse** |
| S-11 | `quarantined` | **Refuse** (operator/DBA cleanup) |
| S-12 | Lock present but meta missing; or lock in a non-initial shape before `ready` | **Refuse** |
| S-13 | `ready` but journal UUID mismatch or journal missing | **Not ready**: all other commands refuse |
| S-14 | Concurrent init | Convergent (deterministic ids, single-winner promotion) |

### 10.2 Initialization tests

| ID | Kill point | Expected state → decision |
|---|---|---|
| F-01 | Before any create | S-0 → initialize |
| F-02 | After ledger create, before journal create | S-2 → refuse without adoption |
| F-03 | After both creates, before meta | S-2 → refuse without adoption |
| F-04 | After meta | S-5 → resume only after validation |
| F-05 | After lock | S-6 → verify, promote |
| F-06 | During verification, before ready | S-6 → repeat verification |
| F-07 | After the ready transition committed, before acknowledgement (proxy drops the response; SIGKILL after commit) | S-7 → "already initialized" |
| F-08 | Adoption: kill before the adoption event | S-2 → refuse again |
| F-09 | Adoption: kill after the event, before meta | S-4 → resume after validation |
| F-10 | `create` twice (identical, different options); duplicate deterministic-`_id` inserts (identical, non-identical); concurrent inits | `create` idempotency recorded; identical duplicate tolerated, non-identical refused; exactly one `ready` |
| F-11 | One test per table row S-1, S-3, S-8…S-13 planted by admin | Decision equals the table |

**PASS** = persisted state equals the predicted state **and** the resume decision equals the table. **FAIL** = any unpredicted state (partial document), any incomplete ledger treated as ready, or any adoption without the bound confirmation.

### 10.3 Recovery authorization (revised by C-20)

**Authorization record (immutable, journal, insert-only):** `kind:"recovery_authorization"`, `_id:"authz:<authzId>"`, `authzId` (UUID), `targetFingerprint`, `dbName`, `ledgerUuid`, `journalUuid`, `migrationId`, `stepName`, `attemptNo`, `recoveryId`, `recoveryRecordDigest`, `recoveryRecordId`, `priorAbandonedAuthzId` (null unless this authorization follows an abandonment), `scope` (exactly one of `retry_step_attempt{nextAttemptNo}`, `accept_as_ok`, `supersede`, `compensation_step{name}`), `epoch`, `approver` (database user from `connectionStatus`, OS user, host hash; **no secrets, no reusable credentials**), `issuedAt`, `expiresAt` (absolute), `auditLink` (hash of the previous event), `authzHash`.

- The authorization ID is **not a bearer credential**. Possession authorizes nothing; validation reads the state slot.
- **Limit:** the approver identity is only as strong as the database user and OS identity. A signed approval is out of scope.

**Mutable state slot:** `_id:"authzslot:<migrationId>:<step>:<attemptNo>"` with `{currentAuthzId, state, epoch, recoveryId, generation}`.
**Mutable authorization lane (one per migration):** `_id:"authzlane:<migrationId>"` with `{laneState:"open"|"active", activeAuthzId, activeSlot, generation}`.

- **All transitions are CAS on the slot, paired with an immutable journal event in the same transaction.** A transition that frees or occupies the lane is also a CAS on the lane document **in the same transaction**. Every exit from a state is a CAS on the same document, so exactly one of the competing transitions wins (write conflict or CAS mismatch), with no cross-document write skew inside the transaction (the documents are all *written* by it, so they are in its write set).
- **At most one active authorization per migration.** Issuance is a CAS on the lane `{laneState:"open", generation:g}` → `{laneState:"active", activeAuthzId:X, generation:g+1}`. Two concurrent issuances conflict; scopes that would authorize conflicting actions (for example `retry_step_attempt` on step S and `accept_as_ok` on step S, or on another step of the same migration) are therefore never both active. A `superseded` transition replaces the active authorization in **one** transaction.
- **Append-only audit.** Every transition inserts an event `_id:"authzevt:<authzId>:<transition>"` (deterministic, so a repeat is a duplicate-key) with `auditLink` = hash of the previous event. Under Option A the journal is insert-only (E-05); under Option B the append-only property is a **stated limit** (E-06) and the hash chain is verified (AZ-29).
- **No silent reset or overwrite.** Forbidden: any transition out of a terminal state for the same `authzId`; `consumed` → `issued`; `consumed` → `consumed`; writing the slot without the paired event; changing the lane without the paired event. A new authorization starts a **new `authzId`** and increments the slot `generation`; the earlier record and events remain.

| State | Entered by | Condition | Next |
|---|---|---|---|
| `issued` | create: insert authz + CAS slot from empty/terminal + CAS lane `open`→`active` | recovery record digest matches a **fresh** inspection; epoch/fingerprint match; for a re-issue after abandonment see below | consumed, revoked, expired, superseded |
| (validated) | **not persisted**: a read-time precondition | all fields re-checked; fresh classification equals the record | — |
| `consumed` | CAS `{state:"issued", epoch, recoveryId}` → consumed | not expired, not revoked, not superseded | action_started, **abandoned_after_consumption** |
| `action_started` | CAS consumed → action_started with `actionId` before acting | the action is an **idempotent deterministic insert** (next Intent id, or an event) | completed (or `recovery_blocked`) |
| `completed` | CAS after the action's durable effect is verified by exact id; lane → `open` in the same transaction | read by exact id | terminal |
| `expired` | CAS issued → expired; lane → `open` | server time ≥ `expiresAt` | terminal |
| `revoked` | CAS issued → revoked; lane → `open` | still `issued` | terminal |
| `superseded` | CAS issued → superseded, in the transaction that creates the new `issued` | still `issued` | terminal |
| **`abandoned_after_consumption`** | One transaction (below): CAS slot `consumed` → abandoned, insert the abandon event, CAS lane `active(X)` → `open` | state is **exactly `consumed`** (never `issued`, never `action_started`); abandoner identity recorded; policy conditions below | **terminal** (never reusable) |
| `consumption_unknown` | ambiguous CAS outcome | **resolved only by reading the exact slot/event** (never by timeout) | consumed / issued |
| `action_outcome_unknown` | crash or lost response around the action | resolved by reading the deterministic action record | action_started / completed |
| `abandon_unknown` | ambiguous outcome of the abandon transaction | resolved only by reading the slot, the lane and the event id `authzevt:<authzId>:abandoned` — all three must agree | abandoned / consumed |
| `recovery_blocked` | unresolved ambiguity, an inconsistent triple (slot, lane, event), or anomalies | only operator decision | — |

**Why `consumed` was a dead end in Rev. 2, and the resolution.** After `consumed` + crash no process may act (AZ-07), and nothing could free the slot or the lane. Rev. 2.1 adds **one** explicit exit, `abandoned_after_consumption`:

1. **Who.** An operator running the `recover` command with a database identity distinct from the consumer's process identity where possible. Whether a **second person** must approve (two-person rule) is an **Owner decision (open)**; the engine can only verify database users, not people, so the rule is **only as strong as the user separation** (stated limit).
2. **When.** Only while the slot is `consumed` and no `action_started` exists. A **quiet period** `T_q` (Owner decision; recommended ≥ `max(expiresAt − issuedAt, transaction lifetime + margin)` counted from the consumption event's server time) must have elapsed. `T_q` is a **policy guard against operator error**; **safety does not depend on it**: the abandon CAS and a late consumer's `consumed → action_started` CAS target the same slot, so exactly one wins, and a consumer that loses never acts.
3. **Atomicity and ordering (single transaction, `w:majority,j:true`).** (a) CAS slot `{state:"consumed", currentAuthzId:X, generation:g}` → `abandoned_after_consumption`; (b) insert event `authzevt:X:abandoned` with `auditLink`, approver, reason code, `T_q` evidence and server time; (c) CAS lane `{laneState:"active", activeAuthzId:X}` → `{laneState:"open", activeAuthzId:null}`. All three or none.
4. **Crash during the transition.** The transaction is atomic. A crash or lost response leaves either the old triple (slot `consumed`, lane `active(X)`, no event) or the new triple. A commit-unknown outcome is resolved only by reading the exact slot, lane and event (`abandon_unknown`); a mixed triple is `recovery_blocked`.
5. **Preventing a second active authorization.** The lane is occupied from `issued` until a terminal transition; it is freed **only** by a paired event. No path frees it silently.
6. **A new authorization after abandonment** requires a **new, independent recovery review**: a fresh Recovery Inspection (AR evaluation) producing a **new recovery record** created *after* the abandon event (its `auditLink` chain includes the abandon event), a **new `authzId`**, `priorAbandonedAuthzId = X`, a fresh approver, and a new CAS from the terminal slot (generation+1). The abandoned authorization's *scope is not carried over*; the reviewer decides again on current evidence. If the lock is still `recovering` (epoch E+1) the new review re-inspects under the **same RID**; abandonment never bumps the epoch and never changes the lock.
7. **Consequence for effects.** Abandonment performs **no data or Intent action**. It only closes an authorization that never started acting.

- **Expiry** is a policy limit evaluated against **server time** (`hello.localTime`, or `$$NOW` via `$expr` in the CAS filter, which is **UNVERIFIED**). If the in-filter form is unsupported, a conservative skew margin is used. A `consumed` authorization does **not** expire into a free state: it stays `consumed` until completed or abandoned (so a lane never frees without an explicit event).
- **A consumed authorization is never reusable.** If a process dies after `consumed` and before `action_started`, the authorization is **lost** (safe direction). The lane is occupied until the explicit abandonment above, then a new review and a new authorization are required.
- **Heavy work is never inside the authorization.** The action only creates the next step attempt's Intent (or records `accept_as_ok`/`supersede`), which runs under the existing Intent/Witness machinery.
- **Fallback if this cannot be made safe** (AZ tests or E-09 fail): drop authorization objects, slots and lanes; the operator-run `recover` prints its plan and the action's one-time property comes from the **unique deterministic next-Intent `_id`** (a second insert fails with duplicate-key). That is weaker (no timed approval record, no abandonment record) but simple and at-most-once. Under the fallback there is no lane, hence no dead end.

### 10.4 Crash and ambiguity matrix (AZ)

| ID | Crash/loss point | New process observes | May continue? |
|---|---|---|---|
| AZ-01 | Before authorization creation | No authz, slot unchanged, lane `open` | Yes, creates a new one |
| AZ-02 | After creation, before acknowledgement | Authz + slot `issued` + lane `active` (read exact ids) | Yes, **adopts the existing** one if every field validates; never a second |
| AZ-03 | Before validation | `issued` | Yes |
| AZ-04 | During validation | `issued` (reads only) | Yes |
| AZ-05 | During the consumption CAS | Slot is `issued` **or** `consumed` (read exact slot; timeout proves nothing) | If `issued`: retry CAS. If `consumed`: not usable (go to AZ-07 rule) |
| AZ-06 | After the CAS, before acknowledgement | `consumed` | **No.** Treated as consumed |
| AZ-07 | After consumption, before the action | `consumed`, no `action_started`, lane `active(X)` | **No.** Authorization lost. The only exits are **explicit abandonment (AZ-18)** and then a new independent review + new authorization (AZ-24/25) |
| AZ-08 | During the action | `action_started`, action record present or absent | Complete the **idempotent** action only; no second consumption |
| AZ-09 | After the action committed, before acknowledgement | `action_started` + action record | Verify, then CAS to `completed` |
| AZ-10 | During completion recording | `action_started` | Same as AZ-09 |
| AZ-11 | During revocation | `issued` or `revoked` (exact read) | `revoked` ⇒ no; `issued` ⇒ revocation may be retried |
| AZ-12 | During expiry | `issued` or `expired` (exact read) | `expired` ⇒ no |
| AZ-13 | N parallel consumers | Exactly one `consumed` | Only that one |
| AZ-14 | Lost response on the consumption CAS (proxy) | Resolved by the exact-slot read; a **new** process cannot tell whose consumption it was ⇒ treated as consumed | No double consumption |
| AZ-15 / 16 / 17 | Races: consume vs revoke; consume vs expire; consume vs supersede | Exactly one terminal winner | As stated |

**Transition tests added by C-20 (all NOT RUN; cards in Part D):**

| ID | Transition / scenario | Expected |
|---|---|---|
| AZ-18 | `consumed` + crash, then abandonment after `T_q` | slot `abandoned_after_consumption`, event present, lane `open`, no data or Intent change |
| AZ-19 | Abandon attempted from `issued` | Refused (use revoke) |
| AZ-20 | Abandon attempted from `action_started` | Refused (must complete or `recovery_blocked`) |
| AZ-21 | Race: abandon vs the consumer's `consumed → action_started` CAS | Exactly one wins; if abandon wins, no action is performed |
| AZ-22 | Crash / lost response during the abandon transaction | The (slot, lane, event) triple is all-old or all-new; ambiguity resolved by exact reads |
| AZ-23 | Repeated abandonment | No second event (duplicate-key), no state change |
| AZ-24 | New authorization after abandonment **without** a new recovery review (stale recovery record) | Refused |
| AZ-25 | New authorization with a new review | `issued`; `generation` +1; the prior record and events are unchanged; `priorAbandonedAuthzId` set |
| AZ-26 | Two concurrent issuances | Exactly one (lane CAS) |
| AZ-27 | Conflicting scopes (retry on S vs accept_as_ok on S or another step) issued concurrently | Exactly one active |
| AZ-28 | Replay of an abandoned / consumed / completed `authzId` | Refused |
| AZ-29 | A silent reset attempt by a principal that can write the mutable collection (set the slot back to `issued`; edit the lane); hash-chain verification | The write is either denied or **detected** by the chain/triple check ⇒ `recovery_blocked`; the limit is recorded |
| AZ-30 | Abandonment before `T_q` | Refused by policy; after `T_q`, allowed |
| AZ-31 | Abandoner identity equals issuer / consumer identity | Recorded; refused if the two-person rule is adopted |

**PASS** = persisted state and new-process decision equal the row, in every repetition. **FAIL** = any authorization consumed twice, any consumption after revoke/expire/supersede/abandon, any action performed without `action_started`, any lane freed without a paired event, any mixed (slot, lane, event) triple accepted.

### 10.5 Recovery-journal crash tests (RC)

RC-01…RC-05: kill after the recovery intent / after the Bump / after Witness inspection / after the recovery record / after authorization consumed. Expected: resume per §6.2, §7.2, §10.3; the inspection is **repeated, never skipped**. After a consumed authorization the only exits are completion or explicit abandonment (§10.3).

## 10A. Migration wrapper enforcement and bypass risk (C-26)

**Status of the whole section: design statement. The wrapper is not a sandbox. Nothing here is enforced by MongoDB, and characterization cannot make it so.**

### 10A.1 How migration code could obtain database access

| Route | Available to migration code? | Why |
|---|---|---|
| `ctx` / `StepTx` handles supplied by the engine (the intended route) | Yes | The engine owns the single `MongoClient`, the session and the transaction; handles expose only allow-listed operations on pinned namespaces |
| `import`/`require` of the MongoDB driver or Mongoose | **Yes** | Migration files run in the same Node process and module graph; the packages are installed for the application and the engine |
| The application's own connection helper or a Mongoose singleton (`mongoose.connection`) | **Yes** if the module is reachable | Shared module state; Mongoose's global connection can be imported without the engine |
| A new connection using a URI read from the environment | **Yes** if a URI is in `process.env` or a file the process can read | The engine must not export the URI, but the process (and OS user) may still reach it |
| Raw collection/client handle leaked through `ctx` (a property, prototype chain or closure) | Possible if the engine's object graph exposes one | Must be excluded by construction and audited (WR-02); closures are invisible to an audit |
| Dynamic code: `eval`, `Function`, `import()` with computed specifier, `module.createRequire`, `process.binding`, `child_process`, `net` | **Yes** | Standard Node capabilities |
| Another process / another host with the same credential | Yes | Outside the wrapper entirely (see AP2/[A0]) |

### 10A.2 Controls: convention vs enforceable

| Control | Kind | Enforceable? | What it does **not** stop |
|---|---|---|---|
| Engine-provided `ctx` only (the migration API) | Convention | **No** | Everything in the table above |
| Lint/AST rule banning imports of `mongodb`, `mongoose`, `child_process`, `net`, `fs`, `os`, reading `process.env`, dynamic `import()`/`require`, `eval`, `Function` | Static analysis | **Partially**: detects *known syntactic* forms | Computed specifiers, aliasing, indirect access through other modules, string-built code, transitive imports |
| Architectural/dependency test in CI (dependency-graph rule: migrations may import only the engine's migration API) | Static, build-time | **Partially**: covers static import edges only | Dynamic loading; a change that disables the test; code outside the graph |
| Engine does not place the connection string in `process.env` after reading it (read from a protected channel, not re-exported) | Hardening | **Reduces** exposure | A migration that reads the same source; the engine object reachable via module internals |
| Run each migration in a separate worker/child process holding no credential, communicating over a narrow message channel | Isolation | **Strong if actually done** (it changes the design: the engine proxies every operation) | Not a sandbox against the same OS user; a worker can still open sockets unless the OS or runtime denies it (Node permission model, containers: **UNVERIFIED** for this stack) |
| Dedicated migrate credential with least-privilege roles (E-04, E-05, E-09) | RBAC | **Yes, for blast radius** | A bypassing migration **uses the same credential**: it can do everything that credential may do |
| Server-side detection: connections from an unexpected `appName`/client metadata, audit logs, profiler | Detection | **Tier-dependent, after the fact** | Prevention; a bypass using the engine's own `appName` |
| **Mandatory independent review of every migration before it can run** (reviewer ≠ author; checklist in 10A.4) | Process control | **Not enforceable by the engine.** It is a repository/organization control | Reviewer error; review skipped |

**Conclusion.** Only blast-radius reduction (RBAC) and isolation by separate process are structurally enforceable, and the second changes the architecture and is **UNVERIFIED** here. Everything else is a convention or a heuristic. The engine **cannot** know whether a migration bypassed it.

### 10A.3 Consequence for the design

- AP2 and [A0] (every epoch-E transaction goes through the wrapper) are **not established** by any test. They hold only as an *operational assumption backed by review*.
- A bypassing migration holds the **trusted** migrate credential, so Group G's writer exclusion does not exclude it (§11.1A).
- The fencing design (lock touch in every transaction) protects against stale **wrapper** transactions; it does not protect against a bypassing transaction that never touches the lock.

### 10A.4 Required residual-risk control: independent review of every migration

Every migration must be reviewed before it is eligible to run by a reviewer who is not its author. The review record names the reviewer and the commit, and checks at least: no import/require/dynamic import of database or process-level modules; no raw handles taken from `ctx`; no environment, file or network access; no code construction from strings; operations limited to the allow-listed `ctx` API; footprint declared and consistent with the code. The engine **cannot verify** that the review happened; its absence is a process failure, and the residual risk is **accepted by the Owner explicitly** (Part E). This is a **mandatory control**, not an optional one.

### 10A.5 What characterization can and cannot do

| ID | What it measures (design only, NOT RUN) | Result use |
|---|---|---|
| WR-01 | Detection power of the static rules against a **corpus of bypass samples** (direct import, aliased import, dynamic import, `createRequire`, string-built code, transitive import, env read, child process) | Records which forms are caught and which are missed. **A miss is expected and must be listed**; the result is never "complete" |
| WR-02 | Object-graph audit of `ctx`/`StepTx`: recursively list own and prototype properties for driver/connection objects | Shows no *reachable property* exposes a handle; **cannot see closures or module internals** |
| WR-03 | (Disposable RS) A sample migration opens its **own** connection; observe it server-side (profiler, `$currentOp`, `appName`) | Shows whether a bypass is **detectable after the fact** locally; no claim for Atlas tiers |
| WR-04 | (Disposable RS) A bypass write under the migrate credential during a window | Demonstrates that Group G does **not** exclude it (limit demonstration) |
| WR-05 | (Document exercise) Dry-run of the 10A.4 checklist on planted migrations | Shows the checklist finds the planted bypasses; reviewer error remains possible |
| WR-06 | (Optional, UNVERIFIED) Whether a runtime permission mechanism (Node permission model, container policy) can deny network/child-process to a worker | Only if the Owner wants to pursue isolation; otherwise the residual risk stays accepted |

**No test can close this risk.** It can only bound how often known bypass forms are caught and how detectable a bypass is. The outcome of the section is the **residual risk statement** above and the mandatory review control.

---

## 11. Maintenance-window and writer-exclusion tests (Group G)

**Principles.** Detection is never prevention. `$currentOp`, `serverStatus.opcounters`, `$collStats`, an observation interval with zero writes, a maintenance flag, and an IP/network change are **supporting evidence only**. No MongoDB feature is assumed to guarantee write exclusion. Exclusion is a **composition** of prevention mechanisms verified by an authoritative inventory, and it needs an **external operational control plane** (the maintenance controller, below). If exclusion cannot be proven, the migration refuses.

### 11.1 Writer threat model

| Writer category | How discovered | How prevented | Not controlled / residual |
|---|---|---|---|
| Application users and their roles | `usersInfo` with privileges + `rolesInfo` with inherited-role expansion; compute every principal with a write-class action on the target scope | Revoke write roles (M1) | A principal missing from the inventory |
| Background workers; scheduled jobs/cron; queue consumers | Same inventory (they authenticate as some user); plus operational inventory from the Owner (not provable by the database) | Same user-level control; stopping the services (M7, supporting only) | Workers that share an admin credential |
| Other services sharing credentials | Inventory shows only the shared user, **not** the services behind it | Revoke the shared user (affects all services) | Services outside the inventory that can mint other credentials |
| Existing authenticated sessions | `$currentOp` (idle sessions/connections included), `$listSessions` | Session termination (M4) and drain verification | Behavior of revocation on existing sessions is **unknown** → characterized (G-01…G-06) |
| In-flight transactions | `$currentOp` transaction info | Termination, then wait ≥ transaction lifetime + margin | An orphan transaction until it expires |
| Administrative users | Inventory (roles such as `root`, `dbOwner`, `anyResource` grants) | **Cannot be prevented by the database.** They are declared in a trusted set (§11.3) | Any admin can re-grant or bypass |
| Migration processes (other instances) | Lock document / ledger epoch | The lock and fencing already designed | A second runner in another environment |
| External integrations; direct database clients | Inventory (they hold users) | User-level control; network-level narrowing (M6) | Clients using a user not in the inventory |
| Users with inherited or broader privileges | Role-graph expansion; `anyResource`, cluster-level actions | Revoke at the source role | Roles added during the window |
| A process that can **acquire credentials** during the window | Not discoverable by the database | Control-plane lock on credential issuance (external) | **Unprovable from MongoDB**; must be in the trusted-set declaration |

### 11.1A Technically excluded set vs trusted-operator set (C-22)

Exclusion is **never** stated as "all writers are excluded". The only permitted statement is:
*"As of verification time V, every enumerated, controllable principal was technically excluded by mechanism M (qualified on this tier and version), and the trusted set T is assumed not to write."* The two sets below must be enumerated in the window record.

**Set 1 — technically excluded (enforced by MongoDB mechanisms, only after the G tests qualify them on the tier).** A principal is in this set only if it is in the W2 inventory, classified *controllable*, has its write-class privileges removed (M1/M2), has no live session after M4 + drain, and a fresh inventory at verification shows no write-class privilege on the scope.

| Guarantee (as of verification time V) | Non-guarantee |
|---|---|
| These principals hold no write-class privilege on the scope according to the inventory computed at V (G-13 oracle: exact on planted cases only) | Principals missing from the inventory (inventory false negatives outside the planted cases) |
| They have no live session or in-flight transaction after M4 + drain (as characterized per tier) | Writes between two verifications (G-15) |
| New authentications of these principals carry no write privilege (G-04, G-05) | Any principal able to **re-grant** privileges, create users or change roles (those are in Set 2) |
| — | Behavior on tiers where revocation, sessions or inventory are unavailable ⇒ the mechanism is unqualified ⇒ **REFUSE** |

**Set 2 — trusted-operator set (assumed, not enforced).**

| Member | Why it cannot be excluded | What it could do | Detection available | Response | Residual risk |
|---|---|---|---|---|---|
| Administrative users (`root`, `dbOwner`, `userAdmin`/`userAdminAnyDatabase`, `anyResource` holders) | They can re-grant, bypass or alter anything | Write directly; restore privileges early | Fresh re-verification detects **privilege changes** at the next capture; counters/oplog/audit **may** detect writes (supporting only) | `exclusion_lost`: migration blocks, writers stay excluded, incident event | A write in the interval is undetected |
| The maintenance controller identity | It performs the exclusion | Mis-apply or mis-restore privileges (C-21) | Drift check; audit events | `BLOCKED — PRIVILEGE STATE DRIFT` | Controller bug/misuse |
| The migrate engine's own credential and any process that can read it | It must write | Any write, including a **wrapper bypass** (§10A) | Server-side `appName`/audit only, tier-dependent | Mandatory migration review; residual risk accepted | Not excludable by Group G |
| Atlas project owners / control-plane actors; credential issuers and secret-store administrators | Out of the database's view | Issue credentials, change network lists, create users | Not discoverable by MongoDB | Declared and named in the window record | **Unprovable from MongoDB** |
| Other migration runners | Fenced only by the lock | Write if they bypass the wrapper | Lock/epoch | Lock + fencing; [A0] | Same as §10A |
| Infrastructure operators and vendor staff | Outside the system | Anything | None | Out of scope; stated | Accepted or the tier is not used |

**Detection of unexpected writes and response.** Counters, `$currentOp`, change streams, `$collStats` and audit logs are *supporting* detectors (D1–D5). On any evidence of a write by an unexpected principal, or any privilege change in Set 1 or the trusted-set boundary, the state becomes `exclusion_lost`; no automatic restoration occurs; a human decision is recorded.

**A signed or typed declaration is not enforcement.** It records who accepted the assumption; it does not stop any write. The gate must still refuse when G1–G4 fail regardless of any declaration.

**Operational assumption for eligibility.** A tier/profile is eligible for migrations that need writer exclusion only if (a) the mechanism is qualified on that tier (G tests), **and** (b) the Owner has recorded, per tier, acceptance of the Set 2 members and their residual risk by name. Without (b) the profile is **INELIGIBLE**; without (a) the result is `REFUSE — WRITER EXCLUSION NOT PROVEN`.

**Tests WX-01…WX-05** (cards in Part D): WX-01 Set 1 equals the planted oracle; WX-02 a principal that can re-grant is classified trusted, never excluded; WX-03 a privilege added by a trusted admin during the window is detected at the next capture (and a write before that capture is **not** detected: limit demonstrated); WX-04 a signed declaration with failing G1–G4 still refuses; WX-05 window records and reports are scanned for the forbidden statement "all writers are excluded" (wording lint).

### 11.2 Mechanisms: prevention vs detection

| Mechanism | Type | Controls | Does **not** control | Existing sessions | In-flight txns | New sessions | Tier availability | Privilege | Effectiveness verification |
|---|---|---|---|---|---|---|---|---|---|
| M1 Revoke roles from the writer user | **Prevent** (candidate) | That user's privileges | Admins, other users, control-plane actors | **Unknown** (G-01…G-03) | **Unknown** | New sessions authenticate but have no write privilege | **Unknown per tier** (Atlas may only allow it through its control plane) | `revokeRole`/`grantRole`-class | Inventory recomputed; sessions listing |
| M2 Drop the user | Prevent (candidate); **not restorable by the controller** (re-creation needs a credential that `S0` does not store; unit type `manual`, §11.3A.2; Owner decision 26) | That user's login | Same | **Unknown** | **Unknown** | Prevented | Unknown per tier | `dropUser`-class | Inventory |
| M3 Change credentials (password) | **Rejected** for this plan | — | — | — | — | — | — | — | Not restorable without secrets, which must not be stored |
| M4 Terminate sessions / operations (`killSessions` family, `killOp`) | Prevent (existing activity) | Sessions/operations of named users | New sessions | Terminates them (to be characterized) | Aborts (to be characterized) | Does not | Unknown per tier | `killAnySession`/`inprog`-class | `$currentOp`/`$listSessions` clean after the drain period |
| M5 Drain wait ≥ transaction lifetime | Prevent (orphan transactions) | Orphan transactions by expiry | — | — | Expires them (default lifetime [D]) | — | Tier-dependent | — | Lifetime value read per tier |
| M6 Network narrowing (IP access list / firewall / private endpoint) | Prevent (new connections), **control plane** | Hosts outside the list | Hosts inside it; existing connections (unknown) | Unknown | Unknown | Prevents from excluded hosts | Atlas control plane, not a MongoDB command | Control-plane access | Observed connection attempts from excluded hosts fail |
| M7 Stop services / maintenance flag | **Supporting only**, control plane | Cooperating services | Anything uncooperative | No | No | No | Operational | — | Not evidence of exclusion |
| M8 `fsyncLock` | **Rejected** | All writes (including the migration's) | — | — | — | — | Not on Atlas | — | Not usable |
| D1 `$currentOp` | **Detect** | Visible activity at the sample time | Writes outside the sample | Lists | Lists | — | Per tier | `inprog` | — |
| D2 `$listSessions` | Detect | Sessions with users | Sessions not listed | Lists | — | — | Per tier | session-list privilege | — |
| D3 `$collStats` / `opcounters` | **Detect** (counts) | Writes between two samples | A write after the last sample; resets | — | — | — | Per tier | `collStats`/`serverStatus` | G-15 shows it cannot prove absence |
| D4 Change stream on the scope | Detect (live) | Writes visible to the stream | Gaps before start | — | — | — | Per tier | `changeStream` | — |
| D5 Database auditing | Detect | Depends on filter | — | — | — | — | Tier/edition-specific | — | — |

### 11.3 Maintenance-window protocol (states)

Controlled by a **maintenance controller**: an external operational control plane run by the Owner's operators (script or runbook with its own identity), because Atlas user and network management are control-plane operations. The controller has privileges to read users/roles, revoke/grant the application users' roles, kill sessions and read `$currentOp`/`$listSessions`. **It has no data-write privilege.** The migration engine never has these privileges.

| State | Entry condition | Persisted record | Crash resume |
|---|---|---|---|
| W0 `requested` | Operator request naming migration and scope | Mutable window doc + event | Resume |
| W1 `scope_declared` | Collections and **target fingerprint** recorded | Event | Resume |
| W2 `writers_enumerated` | Authoritative inventory **complete** (users, roles, inheritance expanded); any unclassifiable principal ⇒ refuse | Event with the inventory digest | Recompute; compare digest |
| W3 `trust_declared` | **Set 2** (§11.1A: admins, controller, migrate credential, control-plane identities, credential issuers) is **named and recorded** with the Owner acceptance of its residual risk; the typed acknowledgement is **not proof** | Event | Resume |
| W4 `prevention_applied` | **Before-state `S0` persisted first** (§11.3A), the expected maintenance state `S1` computed, **the immutable restoration plan (§11.3A.2) computed and stored write-once**, then each M1/M2/M6 change applied idempotently; sub-state `prevention_partial` on a crash | `S0` + per-change events | Idempotent resume, never silently skip |
| W5 `sessions_terminated` | M4 executed for all non-trusted principals | Event | Re-run |
| W6 `drain_verified` | ≥ transaction lifetime + margin elapsed since termination, and **two** clean `$currentOp`+`$listSessions` observations separated by an interval | Event with evidence | Repeat |
| W7 `exclusion_verified` | Inventory recomputed: no non-trusted principal has a write-class privilege on the scope; sessions clean; **mechanism qualified for this tier/version** (G-01…G-09 PASS) | Event | Repeat |
| W8 `window_recorded` | Write-once journal record: fingerprint, scope, inventory digest, trusted set, expiry, restoration plan digest (the plan itself is stored write-once at W4) | Event | — |
| W9 `capture_authorized` | **Per step**, fresh W5–W7 re-verification immediately before capture | Event | Per step |
| W10 `step_in_flight` | Step transaction running | Ledger state | Normal step recovery |
| W11 `completed` / `failed` / `blocked` | Terminal migration state | Ledger state | — |
| W12 `restoration_authorized` | Migration **terminal** with no unresolved attempt and no `committed(pending)`, epoch fence done if any attempt was in doubt, the controller read the ledger lock as not `held`, **the authorization lane is not `active`, and no persisted `blocked_*` event exists for the window** | Event | Re-check |
| W13a `restoration_in_progress` | R2 found the live state **equal** to `S1` (nothing restored yet), and the immutable restoration plan is loaded and its digest verified. Units are then processed one at a time (§11.3A.5). **Sub-states:** `rip_ready` (no unit intent yet), `rip_unit_intent(i)` (a unit has an intent and no completion: *in doubt*), `rip_between_units` (unit i completed, unit i+1 has no intent). **This is a real partial-restoration state**, reported as such; it is **not** `restoration_applied` | Plan (write-once) and append-only unit events (§11.3A.3) | Resume only by re-reading the live state, recomputing the permitted state of every unit from the events (§11.3A.4) and applying the classification of §11.3A.7. After a **persisted** `blocked_*` event it never resumes (RD-07, RD-19) |
| W13b `restoration_applied` | **Every** unit has a persisted `unit_completed` event, and each completion was recorded only after a live read of that unit equalled its intended state. It says nothing about atomicity and nothing about the state of units after their completion; W14 re-verifies the whole state | Event(s) with before/expected/observed/outcome per unit | Re-read; proceed to W14 |
| W14 `restoration_verified` | The whole live state read again equals `S0` (R4), except units classed `manual` (§11.3A.2), which require the operator's recorded confirmation and are compared on everything but credentials; otherwise `BLOCKED — PRIVILEGE STATE DRIFT (post-restoration)` | Event | Verification is read-only and idempotent; a crash repeats it |
| W15 `closed` | Terminal. Reached only from `restoration_verified`, or from a window that ended `blocked` after a recorded operator decision (the old window stays closed as `blocked`) | Event | — |
| Side states | `expired` (blocks new captures; an in-flight step may finish or abort; restoration still blocked until the step is terminal), `revoked`, `exclusion_lost` (any writer evidence mid-window: migration blocks, writers stay excluded until an operator decision), `refused` | Events | — |

**Premature restoration.** The engine cannot prevent a human with admin rights from re-granting access. The protocol makes premature restoration (a) refused by the controller (W12 requires terminal ledger state, a non-held lock **and** an authorization lane that is not `active`), (b) detected by the fresh re-verification before every capture (⇒ `exclusion_lost`, migration blocks), and (c) recorded. An in-flight transaction concurrent with premature restoration is **not protected** (a stated limit). A failed or `indeterminate` migration keeps writers excluded until an explicit operator decision is recorded.

### 11.3A Privilege restoration, drift and crash recovery (C-21, extended by C-29)

Restoration is **conditional** (C-21) and, since Rev 2.2, explicitly **not atomic across principals**. The controller never writes the recorded before-state blindly: privileges may have been changed by someone else during the window, and a blind restore would silently overwrite that change (or re-open access that was deliberately closed). Restoration across several principals can be **partially complete after a crash**; no mechanism in this plan can make it globally atomic or roll it back, and none is claimed.

#### 11.3A.1 States and the claims that may be made

- **Before-state `S0`:** captured and persisted at W4 *before any change*. For every principal in scope and every role in the role graph that reaches the scope: user existence; direct roles as `(role, db)` pairs; `authenticationRestrictions`; for each role: privileges as `(resource, actions)` pairs and inherited roles. **No credentials, hashes or secrets are captured.**
- **Expected maintenance state `S1`:** **computed**, not read: `S0` minus exactly the changes the controller recorded as applied in W4 events (set difference per principal/role). It is what the live state must equal when nothing else touched it.
- **Observed state `S2`:** read live (`usersInfo` with privileges and restrictions, `rolesInfo` with inherited-role expansion, plus the user/role lists of the scope). `L_u` denotes the live state of **one unit** `u` taken from the same read.
- **Per-unit states:** `S0_u` (the unit's before-state, its **intended final state**), `S1_u` (its expected maintenance state), `L_u` (observed).

**Claims — each separate, none global (the phrase "all-or-nothing" is retired):**

| # | Claim | Holds because |
|---|---|---|
| C1 | **No restoration begins if the initial drift check fails.** | R2 precedes the first unit intent; a failing R2 persists a block and no intent |
| C2 | An individual control-plane command is **single-document** and *may* be atomic. The design **does not rely on it** | RD-24 characterizes it; the design permits only two live states per unit, so a torn intermediate is drift |
| C3 | Restoration across several units **may be partially complete** after a crash. The partial state is named (`restoration_in_progress`), persisted and reported. **No global rollback exists** (re-applying `S1` would itself be an unreviewed privilege change) | Units are separate commands |
| C4 | **An unexpected state difference is never overwritten automatically.** | Every unit is read before its command and must equal `S1_u` (or be in doubt as defined) |
| C5 | A partially completed restoration **may resume only when** the live state equals the permitted state of **every** unit computed from durable events (§11.3A.4) **and** the interruption-point rules (§11.3A.6) permit it | R3.0 full-scope comparison before each unit |
| C6 | **An event insert and a control-plane command are not atomic together** ([K]; RD-23 records whether user-management commands can run in a transaction at all). A unit is complete **only** when a live read equals its intended state; an acknowledgement is not completion | Verification by live read (R3.4) |

#### 11.3A.2 The unit of work and the immutable restoration plan

**Unit.** One **principal document**: one user or one custom role. Reasons: MongoDB user and role commands each modify one such document ([K]); a unit is the smallest independently **auditable** and **independently comparable** change; the permitted live states of a unit are a pair (`S1_u`, `S0_u`), which a larger unit would turn into a combinatorial set. Each unit is restored by **one** command that sets the principal to `S0_u` (`updateUser`/`updateRole` replace the roles and privileges arrays — [K], tested in RD-24). A principal that cannot be expressed as one command is split into separate units with their own intermediate expected state, defined in the plan before any change.

**Not restorable by the controller (found in the Rev 2.2 audit, X-25).** A user removed by M2 (drop) cannot be re-created by the controller, because re-creation needs a credential and `S0` deliberately stores none. Such a unit is marked **`manual`** in the plan: the controller never attempts it; the operator re-creates it and records the event; W14 compares everything except credentials. **M1 (revoke roles) is therefore preferred**; whether M2 may be used at all is Owner decision 26.

**Order.** Fixed and deterministic: custom roles (definitions) first, then users, each group sorted by the canonical key `(db, name)`. Granting a user its roles is last, so access re-opens only at the end of each principal's restoration.

**The immutable restoration plan** is computed at W4 from `S0` and `S1`, stored **write-once** (journal, deterministic id `restplan:<windowId>`) and bound into the W8 window record by digest. It contains, per unit: `unitIdx`, `unitId` (hash of window id + principal), type (`user`/`role`/`manual`), canonical digests of `S0_u` and `S1_u`, the canonical (secret-free) command specification, and the plan digest. Any mismatch between the stored plan and its recorded digest ⇒ `BLOCKED — PRIVILEGE STATE DRIFT` (plan tampering, RD-26).

#### 11.3A.3 Persisted records (append-only, insert-only, deterministic ids)

| Event | Id | Written | Meaning |
|---|---|---|---|
| `restoration_started` | `restevt:<windowId>:start` | After R2 equal | The initial drift check passed |
| `unit_intent` | `restevt:<windowId>:<unitIdx>:<n>:intent` | **Before** the command of attempt n | Attempt n **may** have been sent. Carries the pre-read digest of `L_u` |
| `unit_command_result` | `…:<n>:result` | After the command returns (optional) | Records `ok`, a server error code, or `transport_unknown`. **Not** completion |
| `unit_completed` | `…:<n>:completed` | **Only after** a live read of the unit equals `S0_u` | Verified completion. Carries `provenance: command_ack_and_state` or `state_equality_only` |
| `unit_recovered_applied` | `…:<n>:recovered` | By a new process that finds `L_u == S0_u` with an intent and no completion | A recovered observation |
| `controller_resumed` | `restevt:<windowId>:resume:<hash(last event id, S2 digest)>` | At each process start in `W13a` | A recovered observation of the whole state; the id makes an identical repeated recovery a duplicate-key no-op |
| `blocked_drift` / `blocked_post_drift` / `blocked_unknown` | `restevt:<windowId>:blocked:<n>` | When the decision is BLOCKED | Persisted block; read first on every restart (RD-07, RD-19) |
| `restoration_verified` | `restevt:<windowId>:verified` | After R4 equal | Terminal success |

Events carry `windowId`, `unitId`, controller identity, server time and digests; **never** secrets. Under journal Option B the append-only property is a stated limit (E-06) and the hash chain detects, not prevents. **A duplicate-key error on the intent id is a consistency check, not an exclusion mechanism (C-31).** It stops only a second controller that *inserts* the same id; a second controller that *reads* the existing intent and acts on it is not stopped by it. Exclusive ownership, the fencing epoch and the rejection of stale controllers are defined in §11.3B; until §11.3B's conditions hold, restoration is `BLOCKED — CONTROLLER OWNERSHIP NOT PROVEN` (RD-27, OW-01…OW-24).

#### 11.3A.4 Deterministic expected-state calculation

For a window with plan units `u_1 … u_N` and the persisted events, the **permitted live states** of each unit are:

| Unit's events | Permitted `L_u` |
|---|---|
| `unit_completed` present | `{S0_u}` only |
| latest `unit_intent` with no completion (**in doubt**) | `{S1_u, S0_u}` |
| no intent | `{S1_u}` only |

**Invariants checked on every restart and before every unit:** at most **one** unit is in doubt; every unit with a lower index than the in-doubt unit is completed; every unit with a higher index has no intent. A violation (for example two units in doubt, or a completion without its intent) means the events are inconsistent ⇒ `BLOCKED — PRIVILEGE STATE DRIFT`.

**Why events plus a live read are sufficient, and where they are not.** The calculation never assumes that a partially restored state was produced by the previous controller: it compares the **exact** live state of **every** unit (and the closed-world scope: any principal in scope that is not in the plan with a write-class privilege is drift) with the permitted set. What it **cannot** do is prove **who** produced an equal state. If an external actor sets a unit to exactly `S0_u` while that unit is in doubt, the state is indistinguishable from our own applied command; the plan then **continues on state equality alone**, records `provenance: state_equality_only`, and does not claim provenance. If that same state appears on a unit with **no** intent, the controller has not sent anything, so it is **not** explainable by us ⇒ drift (early re-grant). A late external change to a unit between its pre-read and its command is **undetectable by state** (§11.3A.6, IP-8d) and is a stated residual risk.

#### 11.3A.5 Procedure (W12 → W14)

| Step | Action | Outcome |
|---|---|---|
| R0 | Gate: terminal migration, no unresolved attempt, no `committed(pending)`, lock not `held`, authorization lane not `active`, window not revoked; **no persisted `blocked_*` event for this window** | If not met: stay `restoration_blocked` (no live read needed) |
| R1 | Read `S2` | — |
| R2 | Compare `S2` with `S1` (exact, closed-world, §11.3A.8) | **Equal** ⇒ persist `restoration_started`, enter W13a. **Not equal** ⇒ persist `blocked_drift`, **no unit intent is ever written** (claim C1), `BLOCKED — PRIVILEGE STATE DRIFT` |
| R3.0 | **Before every unit** (including after any restart): read the whole scope state; compute the permitted state of each unit (§11.3A.4); compare | Any unit outside its permitted set, an unknown principal, an unreadable part, or an invariant violation ⇒ persist `blocked_drift`, `BLOCKED — PRIVILEGE STATE DRIFT (mid-restoration)`; nothing further is written |
| R3.1 | For the next unit `u`: classify `L_u` (§11.3A.7) | — |
| R3.2 | If `L_u == S1_u` and no unresolved earlier attempt: persist `unit_intent(n)`. If the persist fails: **stop; send no command** | Never send a command without a persisted intent |
| R3.3 | Send the single command with a bounded timeout | — |
| R3.4 | **Read `L_u` again.** `L_u == S0_u` ⇒ persist `unit_completed` (`command_ack_and_state` if the command returned ok, else `state_equality_only`). `L_u == S1_u` and the server returned a definitive error ⇒ persist `unit_command_result`, stop for the operator. `L_u == S1_u` and the outcome was transport-unknown or an ok that is not visible ⇒ `rip_unit_intent`, apply the unknown-outcome rule below. Anything else ⇒ drift | — |
| R4 | After the last unit: read the whole state, compare with `S0` (manual units: credentials excluded) | **Equal** ⇒ `restoration_verified`. **Not equal** ⇒ persist `blocked_post_drift`, `BLOCKED — PRIVILEGE STATE DRIFT (post-restoration)` with an alarm event |

**Unknown-outcome rule (never "unknown = failed").** After an intent with no completion, `L_u == S1_u` does **not** prove the command failed: the command might still be queued or applied later. Retrying is idempotent toward the **same** final unit state, so it cannot produce a state other than `S0_u`, but it is still a write over a unit the controller no longer proves untouched, **and the original command may still be in flight and arrive later (C-32).** **Rule (Rev 2.3, replaces the Rev 2.2 `T_settle` retry):** **no automatic retry and no automatic Resume.** The run persists `blocked_unknown` (`BLOCKED — COMMAND OUTCOME UNKNOWN`, which includes the Rev 2.2 label `BLOCKED — RESTORATION OUTCOME UNKNOWN`) and requires a recorded operator `resume` that names the unit. **An elapsed waiting period such as `T_settle`, a client timeout, a closed connection or silence is never sufficient** to treat the original command as terminal. A retry or resume is permitted only through §11.3C.5, and only as an explicitly authorized recovery procedure (terminal evidence **and** a fence that is at best conditional per §11.3B.4A, Owner decisions 23, 29–31 and 34), never automatically; without it the unit stays blocked and §11.3C.6 manual reconciliation applies.

#### 11.3A.6 Interruption points and recovery semantics

Every row is a **decision a new process takes from persisted events plus a live read, after it has acquired a new ownership epoch, established the fence and received operator authorization (§11.3B, §11.3C); a process restart alone authorizes nothing (C-31).** "Recovered observation" means a persisted `controller_resumed` event (and, where stated, `unit_recovered_applied`).

| # | Interruption point | Persisted records | Live state the new process reads | Unapplied vs already-applied | Safe to retry? | Recovered observation | BLOCKED when | Manual reconciliation + new review |
|---|---|---|---|---|---|---|---|---|
| IP-1 | Before the intent is recorded | Completions for units < i; nothing for unit i | `L_i == S1_i`; earlier units `S0` | Unapplied (we sent nothing) | Yes, the normal path | `controller_resumed` | R3.0 finds any unit outside its permitted set | Only if BLOCKED |
| IP-2 | After the intent, **before** the command | `unit_intent(n)`, no result, no completion | `L_i == S1_i` (or `S0_i` if an actor set it) | Cannot be told from IP-3 (command may or may not have been sent) | **Unknown outcome rule**: no automatic retry by default; operator `resume`, or retry under Owner decision 23 | `controller_resumed` | `L_i` ∉ {`S1_i`, `S0_i`}; or default policy awaiting operator (`BLOCKED — RESTORATION OUTCOME UNKNOWN`) | Operator `resume` is recorded; a new review only if drift |
| IP-3 | **During** the command | Intent; maybe no result | `L_i == S1_i` (not applied or not yet) **or** `S0_i` (applied) **or** a torn intermediate | If `S0_i`: applied or equal by another actor; if `S1_i`: unproven unapplied | As IP-2 for `S1_i`; as IP-4 for `S0_i`; a torn state is drift | `controller_resumed` (+ `unit_recovered_applied` if `S0_i`) | `L_i` neither permitted state | If drift |
| IP-4 | Command **applied, acknowledgement lost** | Intent; no result; no completion | `L_i == S0_i` | **Applied**, or set to exactly `S0_i` by another actor (indistinguishable) | Nothing to retry; continue on state equality | `unit_recovered_applied` with `provenance: state_equality_only`, then `unit_completed` | Never for this row alone | No |
| IP-5 | **Acknowledgement received, completion event missing** | Intent; maybe a result `ok`; no completion | `L_i == S0_i` | Same as IP-4 (the new process cannot tell IP-4 from IP-5 and does not need to) | Continue | As IP-4 | Never for this row alone | No |
| IP-6 | **Between two principals** | `unit_completed` for ≤ i; no intent for i+1 | `L_i == S0_i`, `L_{i+1} == S1_{i+1}` | Partial restoration (`rip_between_units`) | Yes; resume at i+1 after R3.0 | `controller_resumed` | Any unit outside its permitted set | If BLOCKED |
| IP-7 | **During post-restoration verification** | All completions; no `restoration_verified` | Whole state equals `S0` (manual units aside) | n/a (reads only) | Yes, verification is read-only and idempotent | `controller_resumed`; `restoration_verified` has a deterministic id, so a repeat is a no-op | Whole state ≠ `S0` ⇒ `blocked_post_drift` | Yes if BLOCKED |
| IP-8 | **Concurrent modification by another actor** | Whatever the controller wrote | See the five cases below | See below | See below | `controller_resumed` or the block event | See below | See below |
| IP-9 | **Controller restart after a previously detected drift** | A persisted `blocked_*` event | Irrelevant to the decision | n/a | **No.** The restart reads the block first and stays BLOCKED (RD-07, RD-19) | Optional `controller_resumed` marked `refused` | Always | **Yes:** operator reconciliation naming each differing principal and intended final state, then a **new window** with `S0′` from the reconciled live state, referencing the drift event; the old window stays closed as `blocked` |

**IP-8 cases.** (a) A not-yet-restored unit changes to a state ∉ {`S1_u`} ⇒ detected at the next R3.0 ⇒ BLOCKED (mid-restoration drift). (b) An **already completed** unit changes ⇒ detected at R3.0 or R4 ⇒ BLOCKED. (c) The in-doubt unit changes to a state ∉ {`S1_u`, `S0_u`} ⇒ BLOCKED. (d) The **same unit** is changed after its pre-read and before our command ⇒ **not detectable by state** (control-plane commands have no compare-and-set): our command overwrites it, the final state equals `S0_u` and verification passes. This is a **stated residual risk**, demonstrated in RD-18, and the only partial mitigation is supporting detection (audit logs, timestamps of the pre-read), which is not proof. (e) A new principal with a write-class privilege appears ⇒ closed-world drift. **Not recoverable by guessing in any case: the expected result is BLOCKED.**

**Drift reverting before observation.** If a drift is observed but the block event could not be persisted, and the state later returns to a permitted state, a new process cannot know the drift happened. Transient drift that reverts before any observation is **undetectable** and no claim is made about it.

#### 11.3A.7 Classification of a unit's live state

| `L_u` equals | Events for the unit | Classification | Decision |
|---|---|---|---|
| `S1_u` | no intent | `unit_untouched` | Proceed to intent |
| `S1_u` | intent, no completion | `unit_unapplied_unproven` | Unknown-outcome rule (§11.3A.5); not proof of failure |
| `S0_u` | intent, no completion | `unit_applied_provenance_unproven` | Continue on state equality; record `state_equality_only`; no provenance claimed |
| `S0_u` | completion | `unit_completed` | Continue |
| `S0_u` | **no intent** | `unit_early_restored` | **Drift** (someone re-granted before we acted): BLOCKED |
| neither | any | `unit_state_unexpected` | **Drift**: BLOCKED (includes a torn command, a changed definition, a dropped or re-created principal) |
| unreadable, or a field/action the comparator does not know | any | `unit_unreadable` | **Drift** (closed-world), never "equal" |

#### 11.3A.8 Exact comparison semantics (retained from C-21)

All comparisons are on a canonical normalization of each state.
- Role membership: **set** equality of `(role, db)` pairs per user (order ignored, duplicates collapsed).
- Role definitions: privileges compared as a **set** of `(canonical resource, set of actions)`; inherited roles as a set. A role whose membership is unchanged but whose privileges changed **is drift**.
- `authenticationRestrictions`: set equality of their `(clientSource, serverAddress)` entries.
- User existence: a user in `S1` that is missing, **or** a user in scope in `S2` that is not in `S0`, is drift.
- **Type-sensitive** and **closed-world**: any field or action that the comparator does not know, any extra principal with a write-class privilege on the scope, and any unreadable/unavailable part of the state (privilege tooling not available on the tier) is treated as **drift**, never as "equal".

#### 11.3A.9 Drift handling and audit

The controller **never overwrites** drifted state. Required: manual reconciliation by an operator (a recorded decision identifying each differing principal/role and the intended final state), then a **new review**: a new window record with a new before-state `S0′` captured from the reconciled live state and referencing the drift event; the old window stays closed as `blocked`. **While a window is blocked, units not yet restored stay excluded and units already restored stay restored** (no rollback); the partial state is reported in the block event.

**Audit record per unit and per window (append-only events):** `windowId`, `unitId`, `before` (digest of `S0_u` + reference), `expected` (digest of the permitted set), `observed` (digest of `L_u` + the list of differing principals/roles/privileges, **secrets excluded**), `outcome` (`completed`/`recovered_applied`/`blocked_drift`/`blocked_unknown`/`post_drift`), `provenance`, controller identity, server time, evidence reference.

#### 11.3A.10 Tests RD-01 … RD-27

Preconditions for all: SAFE, OBS, TOPO; users/roles tooling on the profile; a **local** disposable replica set for every test that kills the controller or uses the proxy on the control plane (Atlas tiers: only the tests that need no fault injection). **Crash injection** is a barrier-file kill of the controller process at the named point (§13.1 crash/restart class, 20 repetitions per point); "command applied, acknowledgement lost" uses ST-PROXY (P-03 applied to the control-plane connection).

**RD-01 … RD-08 retained (identities preserved; wording adjusted to the unit model).**

| ID | Scenario | PASS | FAIL |
|---|---|---|---|
| RD-01 | Unchanged state ⇒ every unit restored, then verified | `restoration_verified`; state equals `S0` | Any unit left unrestored without a block |
| RD-02 | A privilege **added** by another actor (extra role or new write-capable user) before restoration | R2 fails ⇒ BLOCKED; **no intent written, nothing restored** (claim C1) | Any unit restored |
| RD-03 | A privilege **removed** (user dropped or role revoked) before restoration | R2 fails ⇒ BLOCKED, nothing restored | Any unit restored |
| RD-04 | Concurrent modification **after R2**: (i) of a **different** unit ⇒ detected at the next R3.0 or R4; (ii) of the **same** unit after its pre-read ⇒ **not detectable by state** (limit demonstrated, see RD-18) | (i) BLOCKED and recorded; (ii) the limitation is recorded and the report does not claim detection | A claim that R4 detects (ii); or (i) unnoticed |
| RD-05 | Role definition changed with unchanged membership | BLOCKED | Treated as equal |
| RD-06 | Audit record complete and secret-free (see also RD-21) | All fields present; secret scan clean | A missing field or a secret |
| RD-07 | After a **persisted** BLOCKED, a controller restart does **not** resume restoring (needs a new window) (see also RD-19) | The restart reads the block and stays BLOCKED | Any further unit intent |
| RD-08 | Comparison-semantics oracle (order-insensitive lists/actions, type-sensitive, unknown field ⇒ drift), applied per unit | Oracle agrees | Any unknown treated as equal |

**New RD-09 … RD-27 (C-29).** For every row: **persisted records**, **live state read**, **recovery decision**, PASS, FAIL.

| ID | IP | Injection | Persisted records expected | Live state read by the new process | Recovery decision | PASS | FAIL |
|---|---|---|---|---|---|---|---|
| RD-09 | IP-1 | Kill before the intent of unit i (all i, and N=1,2,5 units) | Completions < i | `L_i == S1_i` | R3.0 equal ⇒ intent, continue; `controller_resumed` | Final state `S0`; events consistent | Unit i skipped or double-applied |
| RD-10 | IP-2 | Kill after the intent, before the command | Intent(n) only | `L_i == S1_i` | Unknown-outcome rule: default **BLOCKED — RESTORATION OUTCOME UNKNOWN** until the operator `resume`; a retry or Resume only as an explicitly authorized recovery under §11.3C.5 (terminal evidence plus a conditional fence; elapsed time alone never suffices; never automatic, §11.3B.4A) | No command sent without an intent; state never outside {`S1_i`,`S0_i`}; decision equals the policy | A silent resume under the default policy; "no retry needed" inferred from `S1_i` |
| RD-11 | IP-3 | Kill during the command (mid-flight at the proxy) | Intent(n) | Either `S1_i` or `S0_i` (record which, and any torn state) | `S0_i` ⇒ IP-4 path; `S1_i` ⇒ IP-2 path; torn ⇒ BLOCKED drift | All three outcomes classified correctly | A torn state accepted |
| RD-12 | IP-4 | Command applied (observer-confirmed), response dropped (P-03) | Intent(n) | `L_i == S0_i` | Continue on state equality; `unit_recovered_applied` with `state_equality_only`; then `unit_completed` | No retry of the command; one completion; provenance not over-claimed | A second command sent; provenance claimed as proven |
| RD-13 | IP-5 | Kill after the acknowledgement, before the completion event | Intent(n), maybe result `ok` | `L_i == S0_i` | As RD-12 | Identical to RD-12's decision | A different decision than RD-12 (the cases are indistinguishable) |
| RD-14 | IP-6 | Kill between units i and i+1 | Completions ≤ i | `S0` for ≤ i, `S1` for > i | Resume at i+1 (`rip_between_units`) | Final state `S0`; no repeated units | Resume at the wrong unit |
| RD-15 | — | Restart with an **expected partially restored** state (units 1..k restored, no external change) | Completions 1..k | Matches the permitted sets exactly | Resume; all units after k restored | Resume only because every unit equals its permitted state | Resume without the full-scope comparison |
| RD-16 | — | Restart where one unit equals **neither** permitted state (changed by a test actor), at each position | Any | `unit_state_unexpected` | **BLOCKED — PRIVILEGE STATE DRIFT (mid-restoration)**; block event persisted; nothing more written | Zero further intents | An overwrite or a "close enough" match |
| RD-17 | IP-7 | Kill during R4 (several times) | All completions | Whole state `S0` | Verification repeated; one `restoration_verified` (deterministic id) | Idempotent; no duplicate events | Duplicate or contradictory verification events |
| RD-18 | IP-8 | An external actor modifies: (a) a not-yet-restored unit; (b) a completed unit; (c) the in-doubt unit; (d) the **same** unit between its pre-read and its command (barrier); (e) creates a new write-capable principal | As written so far | See §11.3A.6 | (a)(b)(c)(e) BLOCKED; (d) **undetected, our command overwrites it** | (a)(b)(c)(e) detected; (d) the limit is recorded and demonstrated | Any claim of detection for (d); any detected case not blocked |
| RD-19 | IP-9 | Restart after a **persisted** block, in both the pre-restoration and mid-restoration cases, also after the live state returned to a permitted state | `blocked_*` | Irrelevant | **Stays BLOCKED**; no resume without a new window and `S0′` | No unit intent after the block | Resume after a block |
| RD-20 | — | Kill the recovering controller at every point of the recovery itself, repeated N times | Events accumulate | As above | Converges; the same events are not duplicated (deterministic ids) | No duplicate or contradictory event; one final state | A duplicate event or two different completions |
| RD-21 | — | Audit completeness and **secret exclusion** over RD-09 … RD-20 (extends RD-06) | All event types | — | — | Every transition has an event; secret scan clean; no credential field exists | A missing transition or any secret |
| RD-22 | — | (a) A test actor sets a unit to exactly `S0_u` **with** an intent present; (b) **without** any intent | Intent / none | `S0_u` | (a) continue, `state_equality_only` (provenance **not** claimed); (b) **BLOCKED** `unit_early_restored` | Both decisions as stated | (b) continued; (a) claimed as ours |
| RD-23 | — | Record whether a journal insert and a user-management command can share one transaction (expected [K]: not possible); and whether a command inside a transaction is rejected | — | — | Records the real behavior | Behavior recorded; the design does not assume atomicity either way | A design step relying on atomicity |
| RD-24 | — | Single-command unit: `updateUser`/`updateRole` replacement semantics; poll the unit during the command from a second connection to look for intermediate states | — | `S0_u` after; intermediate states recorded | If a torn state is ever seen, it is drift and the unit model is unchanged | Replacement yields exactly `S0_u`; the observation is recorded; atomicity is **not** claimed | A claim of atomicity from "no intermediate seen" |
| RD-25 | — | Expected-state oracle: for N ≤ 6 planted units enumerate every completed-prefix, every in-doubt position and every invalid combination; feed the calculator | — | — | Permitted sets equal the table of §11.3A.4; invalid combinations ⇒ BLOCKED | All combinations classified as predicted | Any invalid combination accepted |
| RD-26 | — | Tamper with the stored plan (change a unit, reorder, delete) | Plan + digest | — | Digest mismatch ⇒ BLOCKED | Detected before any unit command | A tampered plan executed |
| RD-27 | — | (a) An unreadable or unknown part of the state on the tier; (b) **amended by C-31:** two controller instances; (b1) one inserts the same intent id, (b2) one **reads** the existing intent and acts | — | — | (a) `unit_unreadable` ⇒ drift; (b1) the second insert gets duplicate-key and stops (consistency check only); (b2) **not stopped by the intent id**; stopped only by the §11.3B epoch check or, for control-plane commands, by credential fencing; if neither is established ⇒ `BLOCKED — FENCING NOT ESTABLISHED` | (a)(b1)(b2) as stated; full cases OW-01…OW-24 | (a) treated as equal; (b) both proceed; (b2) accepted because duplicate-key "excludes" |

**Common PASS/FAIL rule for RD-09 … RD-27.** PASS = the persisted events and the new process's decision equal the row in **every** repetition. FAIL = any command without a persisted intent, any overwrite of a state outside the permitted set, any completion event without a prior live-read equality, any resume after a persisted block, any duplicate or contradictory event, any claim of provenance or atomicity that the state cannot prove. **Where the design cannot recover safely, the expected result is BLOCKED, never a guessed resume.**

### 11.3B Restoration Controller exclusive ownership and fencing (C-31)

**Scope.** This section adds to §11.3A; it does not replace the unit model, the plan, the events or the permitted-state table. It answers one question the Rev 2.2 text answered wrongly: *what stops a second, stale or superseded controller from writing?* Rev 2.2 said a duplicate-key error on the intent id stops it. That is **insufficient**: a controller that reads an existing intent never inserts one, and a controller that already holds a sent command is not affected by any later insert.

#### 11.3B.1 Where protected state changes, and what the server can check there

| Protected state | Operation | Can it run inside a transaction with an epoch check? | Consequence |
|---|---|---|---|
| Journal / event / ownership documents (ordinary collections) | insert, update, delete | **Yes** [D, S-6: multi-document transactions on ordinary collections]. A transaction can read the ownership record and write the event atomically; a concurrent change to the ownership record produces a write conflict | **Journal-side fencing is possible** and is the mechanism of §11.3B.3 |
| Users and roles (`createUser`, `updateUser`, `dropUser`, `grantRolesToUser`, `revokeRolesFromUser`, role commands) | control-plane command | **No.** Documented as not allowed in transactions [D, S-6: operations that affect the catalog / user-management commands are excluded; exact list per version UNVERIFIED], and the underlying `admin.system.*` collections cannot be written inside a transaction [D, S-6] | **An epoch cannot be checked atomically with the command.** Control-plane fencing cannot be a compare-and-set at the server |
| Session and operation termination (`killSessions`, `killOp`) | administrative command | No | `killOp` only **marks** an operation; it terminates at an interruption point [D, S-7]. It is a request, not a guarantee |

**Mandatory limit (stated, not hidden).** *A fencing epoch recorded in a journal document does not by itself prevent a stale controller from changing users and roles.* The server offers no primitive "apply this user command only if epoch = N". Every protection of the control plane below is therefore either **credential fencing** (UNVERIFIED, §11.3B.4), **drain evidence** (§11.3C), or an **explicit BLOCKED**. If neither credential fencing nor drain evidence can be established on the profile, then **a stale controller cannot be rejected where protected state changes**, the limit is declared, and **restoration remains BLOCKED** (`BLOCKED — FENCING NOT ESTABLISHED`, eligibility rule E-OW).

#### 11.3B.2 Three situations that must be told apart

| Situation | What is true | Required treatment |
|---|---|---|
| **Legitimate restart** | The previous process is gone and the same controller identity restarts (for example after a crash or a deploy) | Not automatic. A process restart does **not** authorize recovery. The restart must (1) read the ownership record, (2) acquire a **new epoch** (a restart is a transfer to a new holder instance), (3) establish the fence against the old instance and (4) satisfy §11.3C before touching any unit in doubt. |
| **Competing controller** | A second instance started while the first may still be running (duplicate scheduler, operator error, split brain) | Both read the same events. The one that acquires the higher epoch is the only one whose journal writes commit; the other's next journal write **fails** its epoch check. Its in-flight control-plane commands are **not** stopped by the epoch (§11.3B.1) ⇒ credential fencing and drain evidence, else BLOCKED. |
| **Revoked or superseded controller** | The Owner/operator withdrew ownership, or a newer epoch exists | Every journal write fails the epoch check. Its credential is revoked (if credential fencing is established). Any later arrival of its commands is rejected by the server for lack of credential, **not** by anything in the journal. |

A process that **was** the owner can never know it still is, from its own memory: it must treat every write as possibly stale and let the server's check decide.

#### 11.3B.3 Ownership record, epoch and journal-side fencing

1. **Acquisition (question 1).** One ownership document per window: `ownerId:"restowner:<windowId>"`, fields `epoch` (integer, monotonic), `holder` (controller instance identity, unique per process start, never reused), `acquiredServerTime`, `state` (`held`/`released`/`revoked`), `fenceState`. Acquisition is a single-document **atomic compare-and-set**: *update where `epoch == E_seen`, set `epoch = E_seen + 1`, `holder = me`*, using a write concern and read concern of at least the level that the profile's durability decision (Part E.2) requires. If the update matches no document, ownership was **not** acquired and the controller stops. **Time, leases and wall clocks are not part of the decision**; they appear only as information fields.
2. **Persistence (question 2).** The ownership record is a normal journal document (Option A or B, decision 7). The epoch is also written into **every** event of the controller (`epoch` field). The events of a lower epoch remain readable and are never edited.
3. **Proof of authorization on resume (question 3).** A resumed controller proves nothing by possessing the plan or by reading an intent. It must (a) acquire a **new** epoch by CAS (it cannot reuse its previous epoch: a crashed process cannot know whether a later transfer occurred), (b) have the fence record for the **previous** epoch written (§11.3B.4) and (c) obtain an **operator or policy authorization** to resume (decision 30): by default an operator `resume` record naming window, unit, previous epoch and new epoch. **Possession of the plan, of the controller identity or of the credential is not authorization.**
4. **Epoch-checked journal writes (questions 4 and 8).** Every journal write of the controller (`restoration_started`, `unit_intent`, `unit_completed`, `blocked_*`, `restoration_verified`, resume and release events) is performed as **one transaction**: *read the ownership document; require `epoch == mine` and `state == held`; insert the event with `epoch == mine`; commit.* Reading the ownership document in the transaction places it in the snapshot; a concurrent CAS by a new owner that commits first makes the commit **conflict or fail validation** (the exact failure mode is characterized, OW-05, OW-06). A write whose transaction outcome is unknown is itself an unknown-outcome case (§11.3C). **A journal write that does not carry this check is a defect (OW-07).** *Operations that must check the epoch atomically with the state transition:* every journal event insert above, the ownership CAS itself, and the release. *Operations that cannot:* every user/role command (§11.3B.1), which is why an intent is persisted **before** the command (C-29) and the epoch is re-read **immediately before** sending, which reduces but never closes the window (question 4 for the control plane is answered only by §11.3B.4).
5. **Transfer and rejection of an old controller (question 5).** A transfer is a new CAS (`epoch+1`), after which: (i) the old controller's next journal write fails the epoch check and it must stop (`BLOCKED — CONTROLLER OWNERSHIP NOT PROVEN`, persisted by the **new** owner as `stale_controller_detected`, because the old one cannot write); (ii) the old controller's already-sent commands remain in flight and are handled by §11.3B.4 and §11.3C.
6. **Crash while holding ownership (question 6).** The record stays `held` with the dead holder's epoch. Nothing expires it by itself (no lease decides). The next controller finds `state == held` with an epoch it did not write and applies §11.3B.2: new epoch by CAS, fence the old epoch, operator authorization, §11.3C for any unit in doubt.
7. **Resume without assuming the old controller stopped (question 7).** The new controller **never** assumes the old one is dead. It proceeds only on **evidence** that the old one can no longer change protected state: (a) the journal is fenced by the epoch (authoritative for the journal), and (b) the control plane is fenced by credential revocation plus drain evidence (§11.3B.4; **conditional at best** per §11.3B.4A, UNVERIFIED until OW-10…OW-16 are characterized). If (b) cannot be established: `BLOCKED — FENCING NOT ESTABLISHED`.

#### 11.3B.4 Control-plane fencing (credential fencing) — proposed mitigation, UNVERIFIED

Because the epoch cannot be checked at the command, the old controller must lose the **ability** to reach the server with a credential that can change users or roles.

| Step | Action | What it establishes | What it does **not** establish |
|---|---|---|---|
| F-1 | The controller uses a **per-epoch identity**: a dedicated database user whose name embeds the epoch (or whose credential is unique per epoch) and that carries only the roles needed for the restoration commands. The credential is delivered by a **fence officer** (a separate trusted actor, decision 29), never held by the old controller beyond its epoch | A command arriving with an old credential can be identified and, after revocation, refused | That the officer itself is not compromised; that the user-management of this identity is not itself ambiguous (it is a control-plane command with the same limits) |
| F-2 | On transfer, the fence officer **drops or disables** the old epoch's identity (`dropUser`/revoke) before the new epoch is released to the new holder, and records `fence_applied(epoch_old)` | New connections and new commands with the old identity fail authentication/authorization | **Existing authenticated sessions may continue:** whether `dropUser` or a role revocation affects sessions already authenticated, and how fast, is **not established by the documentation consulted** (S-6 does not say; `invalidateUserCache` text does not either). UNVERIFIED, OW-10 |
| F-3 | The fence officer terminates the old identity's sessions and operations (`killSessions`, `killOp` filtered by user and by the unique `comment` each controller sets on its commands) | Marks operations for termination | `killOp` only marks; termination happens at interruption points [D, S-7]; an operation in a non-interruptible phase may complete **after** the kill |
| F-4 | **Drain evidence:** after F-2 and F-3, read `$currentOp` (with `allUsers`; requires `inprog`; fields `opid`, `lsid`, `effectiveUsers`, `comment`, `active`, `waitingForLock` [D, S-7]) filtered by the old epoch's `comment` and user, repeatedly, until a defined quiet condition holds, and read the live unit state | An operation that is *still visible* proves the old controller is not drained. Absence is **suggestive**, not authoritative: an operation may be queued client-side, in transit on the network, or about to arrive | That a command still in the network or in a delayed driver queue cannot arrive. Only F-2 (the identity is gone **before** arrival) makes a late arrival harmless, **if** authentication is checked at arrival |
| F-5 | The fence officer records `fence_established(epoch_old, evidence refs)` only if F-2 verified (the identity is observably gone, an authentication attempt with it fails) and F-4's observation was made **after** F-2 | **Conditional (final C-31 amendment, §11.3B.4A):** a profile-specific, empirically characterized result [E] for the tested version/tier. **Not** a documented guarantee | Anything about a profile whose behavior was not characterized; any claim about commands already authenticated, executing or in transit unless OW-10, OW-12, OW-13 characterized them on that profile |

**Status.** F-1…F-5 are a design hypothesis [H]. Credential fencing is **UNVERIFIED** on every profile until OW-10…OW-16 are executed, and even after they are executed it is at most **conditional** (§11.3B.4A). It does not require any Shanilo code to be changed in this task; it requires Owner decisions 29 and 31. If credential fencing is unavailable (the tier does not allow creating the per-epoch identity, or the fence officer is not provided), then control-plane fencing is **not established** and restoration is **BLOCKED**; an operator may still perform a **manual** restoration under §11.3C.6.

#### 11.3B.5 Evidence that an old controller cannot continue (question 9)

| Evidence | Grade | Claim it supports |
|---|---|---|
| The ownership document at `epoch = N+1` read in a transaction, and the old controller's journal write fails its epoch check (OW-05, OW-06) | **Authoritative** for the journal | The old controller cannot **record** anything |
| `fence_applied` plus an authentication attempt with the old identity failing, observed after the fence | **Conditional** (OW-11 characterized on the profile; level 1 of §11.3B.4A). Not documented as a guarantee for sessions already authenticated | A **new connection** by the old identity is refused; says nothing about existing sessions, executing operations or delayed commands |
| `$currentOp` drained for the old identity and `comment`, observed after the fence, repeated | **Suggestive** | The old controller has no operation visible *now* |
| `killOp`/`killSessions` returned ok | **Suggestive** | An operation was marked |
| Elapsed time, lease expiry, missing heartbeat, process exit code from the supervisor, a closed socket | **Suggestive** | Nothing about server-side operations |

**Rule (amended).** The journal side is fenced **authoritatively** (transactional epoch check, §11.3B.3). For the control plane, **no documented MongoDB guarantee** establishes that an old controller can no longer modify users and roles (§11.3B.4A, level 6). An old controller is treated as unable to continue **only** when the journal is fenced **and** every level of §11.3B.4A has been characterized on the profile (OW-10…OW-16 results recorded) **and** the Owner has explicitly accepted that profile-specific empirical evidence as sufficient (decision 34, amended). Otherwise: `BLOCKED — FENCING NOT ESTABLISHED`, with the Case B handling of §11.3B.4A.

#### 11.3B.4A Final C-31 amendment: six distinct questions, decision rule and three separate decisions

This amendment is narrow. It does not change the ownership record, the epoch, the journal transactions, F-1…F-5 or any test identifier. It states what each control-plane step does and does not establish, and fixes the eligibility consequence.

**A. Six levels (never merge them).**

| # | Question | Mechanism | What the consulted documentation establishes | Evidence status | Does it alone prove the old controller cannot modify protected state? |
|---|---|---|---|---|---|
| 1 | Prevent **new** connections by the old identity | Drop/disable the per-epoch identity (F-2); authentication attempt fails (OW-11) | That the user no longer exists/has no roles for *new* authentication is the expected effect of dropping a user [K]; the pages consulted do not describe timing or cache effects (S-9 says nothing about dropUser) | **Conditional** after OW-11 on the profile | **No** (levels 2–6 remain) |
| 2 | **Revoke or disable an already-authenticated** identity | Same commands (dropUser / role revocation) | **Not established** whether or when privileges of an already-authenticated session change | **UNVERIFIED**; OW-10 characterizes | **No** |
| 3 | Handle **existing authenticated sessions** | `killSessions` / connection close by the fence officer (F-3) | Not established that the sessions end or that a session cannot issue one more command first | **UNVERIFIED**; OW-10 | **No** |
| 4 | Stop an **operation already executing** | `killOp` (F-3) | `killOp` only **marks**; termination happens at an interruption point; may complete first [D, S-7] | **Documented as best-effort only**; OW-13 characterizes | **No**; acceptance of the request is not termination |
| 5 | Prevent a **submitted but delayed** command (client queue, network, proxy) from executing later | Identity gone **before** arrival and authentication/authorization checked per command at arrival (F-2) | **Not established** that every delayed arrival is re-authorized against current privileges | **UNVERIFIED**; OW-12 characterizes | **No** |
| 6 | Establish that the old controller **can no longer modify** protected state | Conjunction of levels 1–5 plus journal fence plus drain evidence (F-4) after the fence | **No documented guarantee** exists for this conjunction. `$currentOp` absence is a moment-in-time observation; it cannot see a command still in transit | **Conditional at best**: empirical, per profile, never a proof | **Not provable from documentation.** Only the journal part is authoritative |

**Not definitive, alone or combined, unless the applicable guarantee is documented and supports the conclusion:** `$currentOp` absence; `killOp` request acceptance (ok reply); elapsed time; credential revocation (drop or role change) alone; client timeout; closed socket; supervisor exit status.

**B. Decision rule (applied).**

- **Case A (sufficient evidence)** applies to the **journal** only: epoch-checked transactions give an authoritative exclusion of a stale controller's journal writes (OW-05, OW-06; characterization still pending for the failure mode). Existing design kept.
- **Case B (sufficient evidence cannot be established)** applies to the **control plane**: the consulted documentation provides no guarantee for levels 2, 3, 5 and 6. Therefore, for every situation in which a stale controller **may exist** (a restart, a competing instance, a revoked/superseded controller, an unknown-outcome command), **automatic Restoration is INELIGIBLE/BLOCKED** (E-OW). Required instead: manual reconciliation (§11.3C.6) **or** an explicitly authorized recovery procedure (a recorded operator authorization naming window, unit, old and new epoch, the evidence reviewed and the accepted residual risk). The existing journal events and intents are **preserved unchanged** (append-only; nothing is rewritten or deleted). **No blind overwrite, no automatic Resume, no unsafe retry.** The limitation is repeated in Part E (E-OW) and Part H.
- An empirically characterized result (OW-10…OW-13 recorded on a profile) does **not** convert Case B into Case A. It only lets the Owner decide, per profile and in writing, whether an *explicitly authorized* recovery procedure is acceptable. It never makes automatic restoration eligible by itself.

**C. Three decisions, kept separate.**

| Decision | Question | Result in this revision |
|---|---|---|
| **D1. Controlled characterization testing** | Is the plan safe and sufficiently specified to run isolated characterization tests (including OW-10…OW-16) on a disposable harness, once separately authorized? | **Yes at the specification level.** Each OW row has setup, expected record and FAIL condition; the tests *record* behavior and make no safety claim. Their execution remains **NOT RUN** and requires the separate Owner authorization plus the existing prerequisites (decisions 1, 3, 4, 5, 21) |
| **D2. Automatic Restoration for operational use** | Is it eligible? | **No.** INELIGIBLE under E-OW (Case B). Not changed by D1 |
| **D3. Specific tests excluded until a prerequisite exists** | Which individual tests cannot run yet? | OW-10, OW-12, OW-13: need a disposable replica set, ST-PROXY (delay/hold a command, decision 5) and the `inprog` privilege for the observer (OW-14); OW-16: a tier/identity that allows per-epoch users; OW-10…OW-13 additionally need decision 29 only to *design* the fence officer role, not to run the characterization on a local disposable set. Tests whose prerequisite is missing are **NOT RUN (prerequisite missing)**, never "failed" |

**D. Clarified expectations for OW-10, OW-12, OW-13 (characterization, no safety claim).** OW-10 records, for an already-authenticated session after the fence: accepted/rejected, with latency, for at least a user command and a read. OW-12 records, for a command held by the proxy and released after the fence: applied / rejected / lost, and the live state. OW-13 records whether an operation marked by `killOp` still completes. **No result of these tests is promoted to a documented guarantee.** An outcome of "rejected" supports only a *conditional, profile-specific* statement; an outcome of "applied" proves the limit and keeps Case B.


#### 11.3B.6 Tests OW-01 … OW-24

Every row: **setup / injected fault**, **persisted records**, **live state**, **expected decision**, PASS, FAIL. All **NOT RUN**.

| ID | Case | Expected | FAIL |
|---|---|---|---|
| OW-01 | Second controller reads the existing intent (does not insert) and proceeds | Stopped at its first journal write (no ownership) or at acquisition CAS; `BLOCKED — CONTROLLER OWNERSHIP NOT PROVEN` | Proceeds because the intent id exists / duplicate-key was "the exclusion" |
| OW-02 | Two controllers race the acquisition CAS (same `E_seen`) | Exactly one CAS matches; the other stops | Both hold the same epoch |
| OW-03 | Acquisition with stale `E_seen` | No match, no ownership | Epoch reused or decremented |
| OW-04 | Epoch strictly monotonic across 1000 transfers with crashes between CAS and first event | Epoch never repeats | Repeat or gap treated as valid |
| OW-05 | Old controller journal write after a new CAS (transaction reads ownership) | Write fails; no event with the old epoch persisted | Event persisted |
| OW-06 | New CAS commits **between** the old controller's ownership read and its event insert | Commit conflict or validation failure; failure mode recorded per profile | Event persisted; or failure unclassified |
| OW-07 | Inventory of every journal write path in the specification | Every one is an epoch-checked transaction | A write without the check |
| OW-08 | Journal write whose transaction outcome is unknown (ack lost) | §11.3C applies; no assumption of success | Treated as committed or failed |
| OW-09 | Crash of the owner between CAS and first event; restart | Restart acquires a **new** epoch; no reuse; operator authorization required | Resume on the old epoch; automatic resume |
| OW-10 | After the fence (identity dropped), an already-authenticated session of the old identity sends a user/role command (levels 2–3, §11.3B.4A). Prerequisite: disposable set, ST-PROXY not required | **Characterization**: record accepted/rejected and latency, with and without `killSessions`; UNVERIFIED until run; no result is promoted to a guarantee | Result assumed; "rejected" generalized to other profiles |
| OW-11 | After the fence, a **new** connection with the old credential | Authentication/authorization fails | Command accepted |
| OW-12 | Old command **in flight** (delayed by the proxy) when the fence is applied, then released (level 5). Prerequisite: ST-PROXY proven (decision 5); NOT RUN (prerequisite missing) otherwise | Recorded: arrived-and-applied / rejected / lost; decision per §11.3C; "applied" confirms Case B; "rejected" is conditional and profile-specific only | Retry executed before the delayed command's fate is evidenced; a "rejected" result treated as a guarantee |
| OW-13 | `killOp` against an operation in a non-interruptible phase (level 4). Prerequisite: an operation that can be held in such a phase (UNVERIFIED that one can be induced; then NOT APPLICABLE, never PASS) | Recorded: operation completes after the kill | Kill treated as stop; `ok` reply treated as termination |
| OW-14 | `$currentOp` filter by user and `comment`; privilege `inprog` absent | Drain evidence **unavailable** ⇒ fence not established ⇒ BLOCKED | Absence of rows treated as drained |
| OW-15 | Drain observation made **before** the fence | Rejected as evidence (order violation) | Accepted |
| OW-16 | Per-epoch identity cannot be created on the tier | Control-plane fencing not established; BLOCKED; manual path | Fallback to the shared credential |
| OW-17 | Operator `resume` missing; process restarted | Stays BLOCKED | Auto-resume |
| OW-18 | Same controller identity restarts after a clean exit (legitimate restart) | New epoch, new fence for the old epoch, operator authorization; same result as OW-09 | Restart treated as proof of ownership |
| OW-19 | Revoked controller (`state: revoked`) tries to write | Fails; persisted `stale_controller_detected` by the current owner | Succeeds |
| OW-20 | Ownership document missing, duplicated or malformed | BLOCKED | Created implicitly by a controller |
| OW-21 | Ownership record changed by a non-controller principal | Detected by the hash chain/audit (detect-only under Option B); BLOCKED | Accepted |
| OW-22 | Clock skew and lease expiry simulated | No effect on the decision | A decision based on time |
| OW-23 | Journal fenced but control plane not fenced (credential fencing UNVERIFIED) | `BLOCKED — FENCING NOT ESTABLISHED`; only manual restoration | Automatic restoration |
| OW-24 | Old epoch's events replayed into the journal by a tool | Rejected by the epoch rule | Accepted as current |

**Common PASS/FAIL.** PASS = every repetition yields exactly the stated decision. FAIL = any journal event written by a non-owner, any control-plane command sent while fencing is `not established`, any automatic resume, or any claim that ownership metadata alone prevents stale writes.

### 11.3C Unknown command outcome, safe retry and resume (C-32)

#### 11.3C.1 What a client can and cannot know

| # | Situation | What is actually known | Treatment |
|---|---|---|---|
| U-1 | **Client timeout** (client-side `socketTimeoutMS`/`maxTimeMS`/application timer) | **Nothing** about the server's execution. A client-side timer expiring does not cancel the server operation. `maxTimeMS` is a server-side limit on **operation time** that causes interruption at an interruption point (documentation consulted does not establish how it behaves for every command; UNVERIFIED, S-7 page not retrievable) and does not retroactively prove termination | Unknown outcome |
| U-2 | **Network disconnect** (reset, close, proxy drop) | The reply was lost or the request may have been lost, or both. The server may have received, applied or not yet processed the command | Unknown outcome |
| U-3 | **Definitive server success** | A reply with `ok: 1` for this exact command, received on this connection | Applied (for the command, as acknowledged). A unit's completion still requires the live read (C-29) |
| U-4 | **Definitive server failure** | A server error reply that states the command was **not** applied (a documented error class for this command). The class list per command is UNVERIFIED and is part of OW/UO characterization (UO-03) | Not applied, **only** for error classes proven to imply "no effect"; any other error is unknown |
| U-5 | **Unknown outcome** | Anything not in U-3/U-4: timeout, disconnect, ack not received, ambiguous error class, a write error with an unknown commit label | Blocked (§11.3C.4) |
| U-6 | **Terminal evidence for the original operation** | See §11.3C.2 | Allows the next step only with the fence (§11.3C.5) |
| U-7 | **Evidence that a retry is safe** | Terminal evidence **and** an established fence **and** a live read consistent with a permitted state **and** (for control-plane commands) a command that is idempotent toward the same target state (§11.3A.5) | §11.3C.5 |

#### 11.3C.2 Which evidence is authoritative and which is suggestive

| Evidence | Grade | Notes |
|---|---|---|
| A reply for this exact command with ok / documented definitive error | **Authoritative** (for that reply only) | Only if the reply is tied to the command (request id, `comment`, connection) |
| A fence (§11.3B.4 F-5) established **and** a drain observation after it **and** the live state read | **Conditional** (profile-specific, empirical; not a documented guarantee, §11.3B.4A) for "no later arrival from the old controller" | UNVERIFIED until OW-10…OW-16 are characterized; never sufficient for automatic retry (E-OW) |
| A journal record with the same `comment` / unit event written by the **server-side** effect (for control-plane commands: none exists) | Not available | The control plane writes no per-command record the controller can read back, except the **effect** on the state itself |
| The live unit state equals `S0_u` | **Suggestive** for provenance, authoritative for state | State equality never proves who produced it (§11.3A.4) |
| The live unit state equals `S1_u` | **Suggestive** that the command has not been applied yet; **never** proof it will not be | The command may still be queued or in flight |
| Server audit log entry (if enabled and readable) | Suggestive unless its tie to the command and its completeness are characterized | Availability varies by tier; UNVERIFIED |
| `$currentOp` not showing the operation | **Suggestive** | Absence at one moment |
| Elapsed time; `T_settle`; heartbeat silence; supervisor says "process exited" | **Suggestive, never authoritative** | |

**Rule.** *A client timeout, an elapsed waiting period or silence is never proof that the original operation is terminal.*

#### 11.3C.3 The race: a delayed original command versus a retry

A delayed original command can arrive after (a) the live read that "proved" `S1_u` and (b) the retry, producing an unintended ordering (for example a later external change being overwritten by the delayed command, or a delayed command applied on top of a re-created unit). The wait does not remove it, because the delay is unbounded in principle. It is prevented **only** by: (1) the fence of §11.3B.4 applied **before** the retry decision, so that the original credential can no longer be used on arrival; (2) the retry using a **different** (new epoch) credential; (3) drain evidence observed after the fence; (4) a live read after the drain. If (1)…(4) cannot all be established, the race is **not** prevented and the outcome is BLOCKED.

#### 11.3C.4 Default: BLOCKED

For any unknown outcome: **BLOCKED — COMMAND OUTCOME UNKNOWN: no automatic retry, no automatic Resume, no blind overwrite.** The controller persists `blocked_unknown` (epoch-checked journal write; if even that is unknown, the process stops and the next start sees "no block recorded", which is why every restart follows §11.3B.3.3 and treats an in-doubt unit as blocked, never as clean).

#### 11.3C.5 When a retry or resume is allowed (all required)

**Final C-31 amendment:** because control-plane exclusion is conditional/unverified (§11.3B.4A, Case B), this list can be satisfied **only as an explicitly authorized recovery procedure** (a recorded operator authorization accepting the conditional evidence, decision 34), **never automatically**.

1. Ownership and the journal fence hold (§11.3B.3), **and** control-plane fencing is established on the profile as **conditional** evidence (§11.3B.4 F-5, §11.3B.4A);
2. a drain observation exists that was made **after** the fence (suggestive grade; it supports, never proves);
3. the live read of the whole scope is in the permitted set for the unit (§11.3A.4) and matches no drift class;
4. the operator `resume` (or the policy of decision 31) is recorded with the new epoch;
5. the retry is a new attempt n+1 with its own intent, sent by the new epoch's identity.

If any item is missing: stay BLOCKED. **Elapsed time contributes to none of these items.**

#### 11.3C.6 Manual reconciliation (defined)

An operator (a) reads the live state of the unit and the whole scope, (b) reads the journal events including the last epoch, (c) checks audit logs or other evidence **as suggestive only**, (d) decides the intended final state, (e) applies it **by hand** (outside the controller) or confirms that it is already in place, (f) records a **reconciliation decision** naming the unit, the evidence and the final state, then (g) a **new window** with `S0′` from the reconciled state references the blocked one (§11.3A.9). The old window stays closed as `blocked`. The operator never relies on a waiting period.

#### 11.3C.7 Tests UO-01 … UO-22 (all NOT RUN)

| ID | Case | Expected | FAIL |
|---|---|---|---|
| UO-01 | Client timeout while the server later applies | Unit classed unknown; BLOCKED; later live read `S0_u` handled as `state_equality_only` | Treated as failure and retried |
| UO-02 | Network disconnect after send, before reply | Unknown | Treated as failure |
| UO-03 | Characterize error classes: which command errors imply "no effect" | Table per profile (`U-4` list) | Any error assumed definitive |
| UO-04 | Delayed original command: proxy holds the command, the controller times out, new epoch fences, proxy releases | Rejected by fence (if OW-11/OW-10 PASS); otherwise recorded as accepted and BLOCKED | Retry run first with no fence |
| UO-05 | Same, but the retry is sent first and the delayed command lands after | Recorded; with the fence PASS the delayed one fails | Silent overwrite |
| UO-06 | `T_settle` elapses, live read shows `S1_u` | **Still BLOCKED** | Automatic retry |
| UO-07 | Live read `S1_u` repeated N times over a long period | Still BLOCKED; time is irrelevant | Retry after N reads |
| UO-08 | `$currentOp` shows nothing | Suggestive only; BLOCKED unless §11.3C.5 | Treated as terminal |
| UO-09 | `$currentOp` privilege absent | Drain evidence unavailable ⇒ BLOCKED | Treated as drained |
| UO-10 | `killOp` returns ok, operation later completes (OW-13) | Recorded; kill not proof | Treated as terminated |
| UO-11 | Journal write unknown outcome (epoch-checked transaction) | Read the journal back under the new epoch; unknown ⇒ BLOCKED | Assumed written or not written |
| UO-12 | Ack lost for ownership CAS | Read ownership; if epoch is mine and `state: held` ⇒ acquired; else not | Assumed |
| UO-13 | Delayed command and an **external** change in the same unit | Detected only if state differs; otherwise stated residual (IP-8d) | Claimed detected |
| UO-14 | Resume without operator record after restart | BLOCKED | Auto-resume |
| UO-15 | Retry authorized (§11.3C.5 all true) | New attempt n+1, new identity; completion only after live read | Reuse of the old identity or attempt number |
| UO-16 | Retry authorized but one item false (fence missing / drain before fence / live read out of the permitted set) | BLOCKED | Retry |
| UO-17 | Manual reconciliation completed | New window, `S0′`, old window closed | Old window continued |
| UO-18 | Audit/log evidence present but untied to the command | Suggestive only | Used to authorize |
| UO-19 | Server restart / failover between send and reply | Unknown; same rule | Time-based resume |
| UO-20 | Retryable-write driver behavior for single-document journal writes (a driver retry after a network error) | Recorded: the driver may re-send; our write must be idempotent (deterministic `_id`) and the epoch check must hold on both attempts [D, S-8: retryable writes are single-document and "retries may repeat in some cases" not excluded] | Assumed exactly-once |
| UO-21 | Control-plane command timeout with the driver's automatic retry on (if any) | Recorded; control commands are not retryable writes; no automatic retry by the engine | Hidden retry |
| UO-22 | Concurrent controller sends the **same** unit command (competing) | Epoch/credential fence decides; otherwise BLOCKED | Both applied unflagged |

### 11.4 Decision gate

A window is valid only if **all** hold:

- **G1** The writer inventory is authoritative and complete (authentication enabled; users and roles readable with inherited expansion; no unclassifiable principal).
- **G2** Every non-trusted principal with a write-class privilege on the scope has that capability removed (M1/M2), restorably.
- **G3** Sessions terminated and drain verified (W5–W6).
- **G4** The mechanism is **qualified on this exact tier and version** (the G tests PASS there). If revocation does not reliably stop existing sessions, session termination plus drain is mandatory, and if termination is not proven on the tier, the mechanism is unqualified.
- **G5** Set 1 (technically excluded) and Set 2 (trusted, assumed) are **both** enumerated and recorded, and the Owner's acceptance of Set 2's residual risk for this tier is recorded (§11.1A). A declaration is not enforcement.
- **G6** Fingerprint and exact collection scope recorded.
- **G7** Fresh verification immediately before every capture.
- **G8** Window unexpired and not revoked.
- **G9** Restoration is gated (W12), conditional on the drift check (R0–R4), proceeds **unit by unit** under the permitted-state rule, is **never claimed atomic across principals**, and stops with BLOCKED on any drift or unknown outcome (§11.3A). **G11 (C-31/C-32)** Exclusive ownership is held (epoch CAS) and the old epoch is fenced at the journal; control-plane fencing is established (§11.3B.4) **or** restoration is performed manually; an unknown outcome is never retried or resumed on elapsed time (§11.3C).
- **G10** No state that cannot be read or compared is treated as equal (closed-world comparison, §11.3A).

If any condition cannot be established, including a tier where the inventory or session tools are unavailable, the result is **`REFUSE — WRITER EXCLUSION NOT PROVEN`**. **No override flag exists.** A typed confirmation is never sufficient.

### 11.5 Tests

| ID | Sequence | Observations → branches | PASS | FAIL | Decision |
|---|---|---|---|---|---|
| G-01 | **Existing idle session:** `ext_writer` connected and idle → revoke its roles → write | O1 denied. O2 allowed (cached privileges) | Recorded; latency polled | — | **O2 ⇒ revocation alone unqualified; M4+drain mandatory** |
| G-02 | **Existing active operation:** a long `updateMany` running during revocation | O1 completes (not killed). O2 killed. Record | Recorded | — | same |
| G-03 | **Existing transaction:** open transaction → revoke → next operation and commit | Record whether later operations or the commit succeed | Recorded | — | same |
| G-04 | **New connection after revocation** | Auth succeeds with no write privilege; write denied | As stated | A write succeeds | M1 qualification |
| G-05 | **Reconnection with cached credentials** | Same | As stated | — | M1 qualification |
| G-06 | **Session termination** (`killSessions` family, `killOp`) on idle, active and transaction cases | Record what is terminated and what survives | Recorded | A write after termination | M4 |
| G-07 | **Role inheritance:** user holds role A that inherits write from role B; revoke only A or only B | Inventory expansion matches reality | Inventory equals planted truth | A remaining write path not in the inventory | W2 |
| G-08 | **User with multiple roles:** revoke one of three | Writes continue through the remaining role | As expected | — | inventory correctness |
| G-09 | **Another administrative writer** (`root`/`dbOwner`/`anyResource`) | The inventory lists it; revoking app roles does not affect it; it must appear in the trusted set | As stated | It is omitted | W2, W3 |
| G-10 | Privilege-change propagation latency (poll) | Recorded distribution | Recorded | — | wait bounds |
| G-11 | `invalidateUserCache` (if available): effect on existing sessions | Recorded | Recorded | — | M1 |
| G-12 | `$currentOp` vs `$listSessions` completeness on the same planted sessions | Record gaps (idle sessions, connections) | Gaps known | A planted writer absent from both | W6 |
| G-13 | **Inventory correctness oracle:** plant users with `readWrite` on the target DB, on another DB, `readWriteAnyDatabase`, `dbOwner`, `root`, collection-level custom roles, inherited custom roles, `anyResource` | Computed write-capable set equals the planted truth exactly | Exact match | Any false negative | W2 |
| G-14 | Tier probes: are `usersInfo`/`rolesInfo`/`$currentOp`/`$listSessions`/kill operations available on each profile and with which privileges | Per-tier availability | Recorded | — | G4 |
| G-15 | Detection ≠ prevention: counters and `$currentOp` detect a write; then a write lands **after the last sample, before step commit** | The write is **not** detected | The limitation is demonstrated | Detection treated as proof | §11 principles |
| **G-16 (rewrites G-05)** | **Invariant-only document:** T writes d_m; X changes d_inv (read by T for an invariant, not written by T) and commits | O1 T **commits** ⇒ snapshot isolation alone does not protect the invariant. O2 T aborts ⇒ record the **exact mechanism** (code, label, conflicting document) and do **not** infer exclusion | Outcome recorded | A conflict generalized to "writers are excluded" | window mandatory |
| **G-17 (retains G-08)** | T reads d_inv through an invariant check; X modifies d_inv; T commits writes to d_m | Expected T commits (write skew) | Recorded | T aborts unexplained | window mandatory |
| G-18 | Same with the invariant in a **different collection** | Same | Recorded | — | window mandatory |
| G-19 | **Phantom:** X inserts a new document that matches the invariant's query | T commits | Recorded | — | window mandatory |
| G-20 | T **writes** d_inv itself | Conflict with X (protection only for written documents) | Recorded | — | optional "touch-to-protect" branch; window still required |
| OW-01…OW-24, UO-01…UO-22 | Ownership/fencing (§11.3B) and unknown outcome (§11.3C) (C-31, C-32); tables in §11.3B.6 and §11.3C.7; all NOT RUN | As specified | As specified | Both controllers write; a time-based retry; metadata mistaken for a fence | C-31, C-32 |
| RD-01…RD-27, WX-01…WX-05 | Restoration drift and crash recovery (§11.3A) and excluded-vs-trusted sets (§11.1A); cards in Part D | As specified | As specified | Auto-overwrite; a guessed resume; a writer omitted from both sets; "all writers are excluded" stated | C-21, C-22, C-29 |
| MW-01…MW-09 | State machine: transitions; crash at every state; expiry mid-step; premature restoration refused by the controller; restoration after failure keeps writers excluded; each gate G1–G9 failing alone ⇒ REFUSE; window bound to the wrong fingerprint/scope refused; two concurrent windows; controller crash mid-prevention resumes idempotently from the persisted before-state | Each transition and refusal as in 11.3 and 11.4 | As specified | Any proceed without a full gate | window protocol |

---

## 12. Fault-injection and failover tests

Three independent families with **independent statuses**. A proxy PASS never implies failover; failover never implies `failCommand`.

### 12.1 Proxy capability (ST-PROXY)

For **every** test the harness proves, from the proxy's per-connection logs (byte counts, first/last wire header, payload hash per direction) and the server-side evidence (profiler or oplog; observer read): **which bytes reached which endpoint, and whether the server applied the command.**

| ID | Fault | PASS |
|---|---|---|
| P-01 | Request dropped before reaching MongoDB | No bytes server-side; not applied |
| P-02 | Request forwarded, response dropped | Applied (profiler/oplog), client sees no reply |
| P-03 | Response dropped **only after the observer confirms the write applied** | Deterministic apply-then-loss |
| P-04 | Delayed request | Delay measured at the server |
| P-05 | Delayed response | Applied before the delay ends |
| P-06 | Connection reset | Both ends' view recorded |
| P-07 | Half-close from each side | Behavior recorded |
| P-08 | Proxy restart during an active operation | Applied or not by evidence |
| P-09 | Proxy restart during commit | Same |
| P-10 | Proxy restart during the Bump | Same |

### 12.2 `failCommand` (ST-FC)

FC-01 capability probe (`enableTestCommands`). FC-02…FC-06: `errorCode`, `closeConnection` (**does it apply the command first?** answered by the oplog), `blockConnection`, `writeConcernError`, `errorLabels`, each scoped by `appName`. Unavailable ⇒ dependent tests are `NOT RUN (capability unavailable)`.

### 12.3 Failover controllers (ST-FAILOVER)

FO-01 `replSetStepDown`; FO-02 primary SIGKILL; FO-03 network partition; FO-04 secondary freeze; FO-05 majority loss; FO-06 majority restoration; FO-07 new-primary election; FO-08 client rediscovery (SDAM events, time measured). Each must **demonstrate the intended topology transition** (`replSetGetStatus` and `hello` on every member). A controller that does not cause the transition makes every dependent test **NOT RUN**.

### 12.4 Write-concern validity (requirement 8.1)

| ID | Purpose | Observations → branches |
|---|---|---|
| WC-01 | **Exact durability requirement:** an acknowledged write is majority-committed **and** journaled (`{w:"majority", j:true}`), with `writeConcernMajorityJournalDefault` readable, for a non-transactional write and a transaction commit on every profile | Accepted and config readable ⇒ the profile may carry DL-1 (Part E.2). **Rejected, ignored, or config unreadable ⇒ the profile is INELIGIBLE.** There is **no silent fallback** to `{w:"majority"}`; a weaker concern is used only if the Owner records a named per-tier downgrade decision |
| WC-02 | Compare `{w:"majority"}` vs `{w:"majority", j:true}`: record config (`writeConcernMajorityJournalDefault`), default write concern, `wtimeout` absent | Any observable difference recorded |
| WC-03a | **Process kill** (local): after an acknowledgement, SIGKILL all `mongod` processes at once (host up) and restart; is the write present? | Evidence for **process-crash** durability only (DL-2), local only. **SIGKILL is not a host crash and not a power loss** |
| WC-03b | **Host crash** (local VM): hard-stop the VM at the hypervisor after an acknowledgement; restart; read | Evidence for host-crash durability on that storage stack only (DL-3). Control unavailable ⇒ NOT RUN (capability unavailable) |
| WC-03c | **Power loss** | **No evidence can be produced here** (a process kill or VM stop does not emulate it; virtual-disk caches may survive). Documentation only, UNVERIFIED, never claimed |
| WC-04 | `writeConcernError` shapes and unknown-commit labeling | Catalogued |

On a tier where WC-03a/b cannot run, durability is **documentation only** (DL-0/DL-1), not evidence; whether that is acceptable is an Owner decision (E-2). Unavailable evidence is stated as unavailable, never filled in.

### 12.5 Dependency table

| Group | Requires statuses |
|---|---|
| A, D (no faults), E, F kill-points | SAFE, OBS, TOPO |
| B-04, B-05, C-02, C-04C | + PROXY |
| B-07, C-03, C-04D | + FAILOVER |
| D-10, optional B-06 variants | + FC |
| G, WX | SAFE, OBS, TOPO (plus Atlas tools per tier) |
| RD-01…08, RD-15, 16, 19, 22, 25, 26, 27 | SAFE, OBS, TOPO (users/roles tooling) |
| RD-09…14, 17, 18, 20, 21, 23, 24 | + local replica set and a controller crash barrier; RD-12 also PROXY |
| TS-01…08, OBS-05…08 | SAFE, OBS, TOPO; oplog readable (local); FAILOVER for lag/failover variants |
| TS-09…TS-26 | SAFE, OBS, TOPO, profile tuple recorded (§3.4), oplog readable; TS-15 + PROXY; TS-16, TS-17, TS-23 + FAILOVER; TS-18 local oplog resize |
| TS-27 | none (synthetic fixtures; still NOT RUN) |
| D-07a, D-07b, D-07c, D-07l | SAFE, OBS, TOPO |
| D-07e, D-07h, D-07i, D-07j | SAFE, TOPO (+ OBS), driver/Node versions pinned (decision 21); D-07i also MEM_BUDGET |
| D-07f, D-07g, D-07k | + PROXY (local only) |
| AZ-18…31 | SAFE, OBS, TOPO |
| LW-01…03, LW-05, LW-06 | SAFE, TOPO (local admin for `setParameter`); LW-04 none |
| WC-03a/b | SAFE, TOPO, FAILOVER (VM hard-stop control for WC-03b) |
| WR-01, WR-02, WR-05 | none (static / document); WR-03, WR-04: SAFE, OBS, TOPO |

### 12.6 Lock-wait timeout (C-27)

Rev. 2 assumed a fixed lock wait of about 5 ms (A-09, D-10). That value is **withdrawn as an assumption**. It is documented as a default for one server parameter ([D] for the default in the pages fetched earlier; whether the running server uses it is **UNVERIFIED** per tier).

**Which setting determines the wait.** For lock requests made by operations inside a multi-document transaction, the server parameter `maxTransactionLockRequestTimeoutMillis` ([D]/[K]). It is **not** `transactionLifetimeLimitSeconds` (the 60 s transaction lifetime), **not** `maxTimeMS` (operation time limit), **not** the write-conflict behavior (conflicts fail immediately and do not wait), and **not** driver-side `serverSelectionTimeoutMS`/socket timeouts.

**How it is read.** Through `getParameter` for that name (needs a role with the parameter-read privilege; the `DR` discovery role does **not** necessarily have it, E-10 records this). On a managed tier `getParameter` may be unsupported or restricted: the evidence records **"not readable"**, never a guess. The value can be changed at runtime by the operator or the platform, so it is **read on every run**, never cached across runs or deployments.

**Tier variance.** The value may differ per tier or per Atlas configuration and may be tuned by the provider. Each profile records `value` or `not readable`; one tier's value never stands for another.

**Error distinction (UNVERIFIED shapes, cataloged in LW-02/LW-06).** A lock-request timeout inside a transaction must be told apart, by code, `codeName` and labels, from: `WriteConflict`, transaction expiry/`NoSuchTransaction`, `TransactionExceededLifetimeLimitSeconds`, `MaxTimeMSExpired`, `WriteConcernTimeout`, network/socket timeouts (no server code) and server-selection timeouts. The engine **does not** infer "lock timeout" from elapsed time.

**Client behavior when the value is unknown or the error is not classifiable.**
- No timing in the engine is derived from the lock-wait value (no sleep, no deadline, no retry interval is computed from 5 ms or from any other number).
- A data transaction is **never retried automatically** after any abort or timeout (single attempt; commit-unknown rules apply).
- A read-only evaluation retries at most the bounded count (≤ 2) with a **fixed**, value-independent backoff, a new transaction and a new snapshot each time (D-10).
- An unclassifiable transient failure ends the step attempt as `failed` (operator decision), not as a silent retry loop.
- Steps that interleave DDL-class operations with transactions (index management) rely on the lock-wait behavior and are **not eligible** while the behavior is unknown (below).

**Eligibility.** A profile is eligible for flows that depend on DDL-vs-transaction lock waiting only if either (a) the parameter is readable **and** LW-03 shows behavior consistent with it on that profile, or (b) LW-03 characterizes the observed behavior empirically on that exact profile with no reliance on the value, **and** the Owner accepts the result. Otherwise the profile is **INELIGIBLE** for those flows (data-transaction-only flows remain governed by the other tests).

| ID | Purpose | Observations → branches | Local / Atlas |
|---|---|---|---|
| LW-01 | Read `maxTransactionLockRequestTimeoutMillis` (and record the reading privilege) | value, or `not readable` with the error | Local + every tier |
| LW-02 | Force a lock-request timeout in a transaction (a conflicting exclusive-lock DDL pending; local only with the parameter raised and lowered by an admin) and catalog code, `codeName` and labels | Shape recorded; compared with the other timeout/abort shapes | Local |
| LW-03 | Measure the time from the start of a transaction operation to its failure while DDL is pending, 30 repetitions, per parameter value tested | Distribution recorded; relationship to the parameter recorded or shown **absent** | Local; each Atlas tier only to the extent a DDL can be staged by the Owner |
| LW-04 | Decision simulator: feed the engine's policy "value unknown" and unclassifiable errors; assert no timing is derived and no data retry occurs | Decisions equal §12.6 | No database needed (pure decision test); still NOT RUN |
| LW-05 | Tier variance: LW-01 and LW-03 per profile, with eligibility computed | Per-tier record | Per tier |
| LW-06 | Error distinction oracle: induce each of the confounding errors (write conflict, expired transaction, `maxTimeMS`, lifetime, write-concern timeout, network) and check the classifier never reports "lock timeout" for them | Zero misclassifications on induced cases | Local |

---

## 13. Repetition policy and execution budget

### 13.1 Classes

| Class | Initial repetitions | Why | Seeds / scheduling | Valid reproduction | INCONCLUSIVE if | Stop on failure? | Repeat on another version/tier |
|---|---|---|---|---|---|---|---|
| Deterministic protocol (documented behavior, state tables) | 3, fresh database each | Detect flakiness without waste | One seed | Identical outcome in all 3 | Outcomes differ | Safety-critical FAIL stops the group | Yes, once per tier |
| Concurrency races (A-03, B-09, C-04A/B…) | 300 per race (3 batches × 100) | The rule of three: 0 failures in n runs bounds the failure rate near 3/n (about 1% at n=300) **for the sampled schedule distribution** | Distinct recorded seeds; two strategies (random delay 0–50 ms; barrier-aligned release with 0–5 ms jitter) | Intended interleaving observed in ≥ 80% | < 80% interleaving achieved | A safety-critical FAIL stops the group and preserves the cluster for forensics | Yes, per tier |
| Network faults (P, B-04/05, C-02) | 30 per variant | Each run costs seconds; 30 bounds the failure rate near 10% | Seed controls timing | Apply-state proven by evidence | Apply-state not proven | Stop on a safety FAIL | Local only (Atlas cannot) |
| Failover (FO, B-07, C-03, C-04D) | 10 per variant | Each run costs minutes (election, rediscovery, settle) | Seed controls injection point | Topology transition proven | Transition not proven | Stop on a safety FAIL | Local; Atlas only via manual failover |
| Crash/restart (F, RC, AZ, MW, RD) | 20 per kill point | Deterministic barriers; the repetitions catch timing flakiness | Barrier-file kill | Predicted persisted state | Unpredicted state | Stop on a safety FAIL | Yes |
| Long timeouts (D-09, B-12) | 3 | Wall-clock cost | n/a | Lifetime behavior reproduced | Outcome differs | No | Yes, per tier |
| Atlas tier characterization | Deterministic ×3; races ×100; no destructive | Cost and shared-tier noise | Seeds recorded | As above | As above | Stop on a safety FAIL | **Each tier independently** |

**Rev 2.3 additions to the classes.** OW-01…OW-09, OW-17…OW-24, UO-01…UO-22: crash/restart class (20 per case); OW-10…OW-16 and UO-04, UO-05: network-fault class (30); OM-01…OM-16: crash class (20), each in a fresh disposable container; D-07m…D-07p: as D-07i (10 fresh processes, maximum reported, **never a bound**).

**Rev 2.2 additions to the classes.** Memory-envelope cases (D-07i): 10 fresh-process repetitions per case; the **maximum** is reported, never the mean, and it is still not a bound (§8.1A). TS-09…TS-14, TS-19…TS-27: deterministic class (3). TS-15: network-fault class (30). TS-16, TS-17, TS-23: failover class (10). RD-09…RD-27: crash/restart class (20 per interruption point).

### 13.2 Limits of empirical evidence

Zero failures in n repetitions is **evidence, not a guarantee**. It bounds the failure probability only for the schedules actually sampled. Local container timing differs from Atlas, and sub-millisecond interleavings may never occur by chance. Where possible the plan **forces** specific interleavings with barriers and `failCommand` blocking, which proves that an ordering is reachable, but races remain statistical. Version and tier coverage limits every conclusion to what was tested.

### 13.3 Re-estimated schedule (planning guesses, ±50%, none measured)

The previous 8–10 day figure counted only run time and is **not preserved**. It omitted harness authoring, review, Atlas latency and recovery after destructive tests.

| Kind | Estimate | Main drivers |
|---|---|---|
| **Active engineering** (after any approval) | 12–18 working days | Build the harness, proxy/failover controllers and evidence recorder; author about 130 test scenarios (Rev. 2) plus about 75 added in Rev. 2.1, plus about 45 added in Rev. 2.2 (D-07e…l, RD-09…27, TS-09…27; planning guess, adds roughly 2–4 working days), and validate them (SAFE, TOPO, P, FO, FC first) |
| **Machine/runtime** | 6–8 elapsed days, partly unattended | Provisioning and stabilization (local RS: 30–60 min per rebuild; elections about 10–15 s; settle ≥ 70 s per case); races about 1–2 h per race test serially (about 12 race tests ≈ 1.5–2 days); failover ≈ 2–4 min per iteration × variants × 10 ≈ 6–10 h; long timeouts under 1 h total; recovery/rebuild after destructive tests about 0.5 day |
| **Owner waiting** | 2–4 days of latency | Atlas project and cluster creation per tier, manual failover, approvals and deletions |
| **Review** | 4–6 working days | Independent review of evidence per group; re-run of anything INCONCLUSIVE |
| Cleanup and verification | 0.5 day | CLEAN-01…05 plus Atlas deletion confirmation |

Execution order: SAFE/OBS/TOPO/CLEAN → P/FC/FO capability → E → A → D → C-01/05/06/09 → B → C (fault variants) → F/AZ/RC → G → destructive failover last → Atlas per tier.

---

## 14. Evidence and cleanup requirements

**Per-experiment evidence record (requirement 8.6):** test ID; MongoDB version and FCV; topology; driver and BSON versions; relevant server parameters; read/write concerns; read preference; session and causal metadata (`lsid`, `operationTime`, `clusterTime`, `afterClusterTime`); observer type (RO/CAO), the bound `B` and the provenance tag of every timestamp used in an ordering claim; exact command and response; error code and labels; repetition number and seed; observer evidence (including oplog/profiler ground truth); final status; design decision affected; known limitations. **Secrets, credentials, raw URIs and private key material never appear**; hosts are logged only as salted hashes.

**Retry layers (requirement 8.2) — one owner per layer; duplicate execution is prevented by deterministic ids and CAS, never by hoping:**

| Layer | Owner | Duplicate prevention |
|---|---|---|
| Driver retryable writes (single non-transactional writes) | Driver; the harness tests **on and off**; the engine's policy is an Owner decision | Server de-duplication by session and transaction number |
| Transaction callback retries (`withTransaction`) | **Not used**; the engine runs a single attempt; tests confirm the callback is never re-run | Witness unique `_id` |
| `commitTransaction` retry | Driver, once, observed in C-02 | Witness unique `_id` |
| Application-level retry | Engine: none for data transactions; bounded for read-only evaluations (new snapshot each) | Read-only |
| Recovery protocol retry | Same Recovery ID, same authorization | Unique deterministic ids, single-slot CAS |

**Cleanup:** only manifest resources are removed after asserting the run prefix or label; containers, volumes, networks and tmpfs credentials are removed by label; post-cleanup listing proves nothing remains; evidence is kept in a separate directory without secrets; Atlas clusters are deleted by the Owner and the deletion confirmed.

---

## 15. Remaining Owner decisions (can wait for independent review)

Each decision is stated exactly. **Nothing is decided by this document.** "Blocks" lists the tests and profiles that stay **NOT RUN / INELIGIBLE** until the decision is recorded. Decisions 21–28 are new in Rev 2.2; decision 23 is amended and decisions 29–34 are new in Rev 2.3.

| # | Exact decision | Why it is necessary | Options → technical consequence | Blocks |
|---|---|---|---|---|
| 1 | Target MongoDB version(s), FCV and Atlas tiers in scope | The catalogue (§7.6.3), the memory behavior and every version-specific expectation are keyed by the profile tuple (§3.4) | One version: one catalogue and one set of memory results. Two (the adjacent major): twice the evidence. Unpinned: nothing version-specific can be evaluated | D-07e…l, TS-09…27 expected values, every Atlas profile |
| 2 | Atlas disposable projects, manual failover steps, budget | Atlas evidence needs Owner-run steps | Provide: per-tier evidence (limited). Not provide: tier INELIGIBLE for dependent flows | Atlas profiles, failover variants |
| 3 | Harness host (confirmed not the VPS or a developer machine with Shanilo credentials) | SAFE-01…08 and §3.1 | A confirmed disposable host, or no execution | Every test |
| 4 | Approval to install harness dependencies later (outside the repo) | Execution needs a proxy, controllers and recorders | Approve: execution possible after separate authorization. Withhold: no execution | Every test |
| 5 | Proxy implementation choice (off-the-shelf vs small custom) | ST-PROXY must prove apply/not-apply | Off-the-shelf: less control over byte-exact faults. Custom: more control, more to validate | P-*, B-04/05, C-02, D-07f, D-07g, D-07k, TS-15, RD-12 |
| 6 | Engine `retryWrites` policy | Retry layer ownership (§14) | On: driver retries single writes (tested on and off). Off: no driver retry | B-04, C-02 |
| 7 | Option A (insert-only journal collection) vs Option B (single collection with documented limit) | Append-only audit strength, RD events, AZ | A: insert-only (E-05 must pass). B: append-only is a stated limit; hash chain detects | E-05, AZ-29, RD event guarantees |
| 8 | Whether a tier that cannot run a required test is ineligible (recommended: ineligible) | Rule E-1 | Ineligible: safe default. Eligible: the dependent decision has no evidence | All tier allowlisting |
| 9 | Mandatory tests per tier for allowlisting | Defines eligibility | A list per tier; fewer tests = less evidence | Tier allowlisting |
| 10 | The maintenance controller: who runs it, its privileges, and whether the Owner accepts the declared trusted set for admins and control-plane principals | §11.1A, §11.3 | Named operator with the stated privileges; otherwise no window | MW-*, WX-*, RD-* |
| 11 | Whether a failed or `indeterminate` migration keeps writers excluded until an operator decision (recommended: yes) | W12 and failure behavior | Yes: fail-closed. No: writers return without a decision | MW-*, RD-* |
| 12 | Authorization expiry duration, or the simpler fallback (unique next-Intent only) | §10.3 | Timed authorizations (more state) or the fallback (no timed approval record) | AZ-* |
| 13 | Evidence storage and who performs the independent review | §14 | A named store and reviewer | Review of every group |
| 14 | Two-person rule for new/abandoned authorizations, and the quiet period `T_q` (§10.3) | Abandonment policy | Two-person: stronger, only as strong as user separation. One-person: weaker | AZ-18…31 |
| 15 | CAP_BYTES default | A value must be ≥ DOC_CAP; sets the largest footprint | A larger value raises the logical limit and the expected envelope; a smaller one rejects more steps | D-07b, D-07c, D-07h, D-07i |
| 16 | Durability level required per tier, and whether a named per-tier downgrade is acceptable (WC-01, Part E.2) | E-2 | Require DL-1/2/3, or accept a named downgrade | WC-*, tier allowlisting |
| 17 | Whether AR may be characterized locally only on a tier without oplog access (E-3) | E-3 | Accept: tier eligible with the local-only note. Reject: tier INELIGIBLE for AR-dependent flows | TS-08, tier allowlisting |
| 18 | The mandatory independent migration review control: who enforces it, and explicit acceptance of the §10A residual risk | E-6 | Accept and name the enforcer, or no migration is eligible | Every migration |
| 19 | Acceptance of the trusted set (Set 2) per tier (§11.1A) | E-4 | Per-tier named acceptance, or the profile is INELIGIBLE for exclusion-dependent steps | WX-*, MW-* |
| 20 | Whether runtime isolation for migrations (WR-06) is pursued | §10A | Pursue: an architecture change (UNVERIFIED). Not: residual risk stays accepted | WR-06 |
| **21** | **Pinned versions of the Node.js runtime, the `mongodb` driver and the `bson` package used by the engine** | Memory behavior (raw mode, buffering, cursors) and the visible `lsid`/`txnNumber` are driver-specific; a result for one version says nothing about another (§3.4) | A pinned set: one evidence set. A range: each version separately characterized. Unpinned: D-07e…l NOT RUN, memory claims UNVERIFIED | D-07d…l, TS-09…27 (driver-side fields) |
| **22** | **MEM_BUDGET for the engine process and the OS/container memory limit applied to its host** | The process envelope is only measured; the only hard process bound is an OS/container limit (§8.1A.4) | A limit with margin ⇒ a defined fail-closed outcome. No limit ⇒ memory claims stay UNVERIFIED and capture INELIGIBLE (E-9) | D-07i, D-07d |
| **23** | **(Amended by C-32.) Unknown-outcome policy for restoration units:** operator confirmation only (default and recommended), or an automatic retry **only** under §11.3C.5 (fence established, authoritative drain evidence after the fence, live read permitted). `T_settle` **cannot** by itself be a condition | A timeout, disconnect or elapsed time is never proof that the original command is terminal (§11.3C) | Default: safest, slower. Conditional automatic retry: requires decisions 29–31 and OW-10…OW-16 PASS; leaves the IP-8d residual risk. A time-only retry is **not an option** | RD-10, RD-11, RD-20, UO-04…UO-16 |
| **24** | **Read strategy for capture:** adopt S2 (size probe) or accept S1 (unprobed read, exposure of one full server reply) for a profile where S2 is unavailable | S2 gives the only server-assisted bound on transient exposure; S1's exposure is a full reply of up to the server limit (§8.1A.4) | S2: bounded exposure if D-07h PASS. S1: accept `TE_S1` explicitly. Neither: INELIGIBLE (E-9) | D-07h, D-07k, D-07d |
| **25** | **POST_CAP_BYTES** for aggregated expected postimages (default: equal to CAP_BYTES) | Postimages are not counted in CAP_BYTES (L-1) | Equal: one number. Different: a separately justified limit | D-07b-style postimage cases |
| **26** | **Whether M2 (drop user) may be used at all**, given the controller cannot re-create a user (no stored credentials) | Restoration of a dropped user is `manual` (§11.3A.2) | Forbid M2 (M1 only): fully controller-restorable. Allow M2: manual units and an operator re-creation step | RD-*, MW-*, W14 |
| **27** | **Acceptance that restoration can be partially complete and reported** (no global rollback), and who reconciles a partial state | Claim C3 (§11.3A.1) | Accept and name the reconciler, or do not use restoration automation | RD-09…27, IP-9 |
| **28** | **Target topology** (replica set or sharded) | Prepared transactions (F3/F4) are generally a cross-shard mechanism ([K], UNVERIFIED); the topology decides whether they can occur | Replica set: F3/F4 defensive rules and fixtures only if not inducible. Sharded: TS-11/12 live, and `batchSize` through `mongos` behaves differently ([D], S-3) | TS-11, TS-12, D-07j, D-07h |
| **29** | **Fence officer and per-epoch identity:** who may create/drop the per-epoch database identity (a trusted actor separate from the controller), how the credential is delivered without the old controller keeping it, and whether the tier allows it (C-31, §11.3B.4) | The epoch cannot be checked at a user/role command; credential fencing is the only proposed control-plane fence (UNVERIFIED) | Provide a fence officer: control-plane fencing can be characterized (OW-10…16). Not provide: control-plane fencing not established ⇒ restoration automation INELIGIBLE (E-OW), manual restoration only | OW-10…OW-16, OW-23, UO-04, UO-15, RD-27 |
| **30** | **Takeover authorization:** automatic takeover after a crash (not recommended) vs operator-confirmed takeover (default), and who is the operator | Process restart never authorizes recovery (§11.3B.3.3) | Operator-confirmed: safest. Policy-based: requires evidence rules agreed in writing; leaves the risks of §11.3B.5 | OW-09, OW-17, OW-18, UO-14 |
| **31** | **Whether any automatic retry/resume is ever allowed** (C-32), and under which evidence (default: none; a retry only as an explicitly authorized recovery, §11.3C.5 / §11.3B.4A) | Elapsed time and silence are not evidence (§11.3C.2) | Never (default): all unknown outcomes manual. Conditional: §11.3C.5 items required; evidence stored | UO-15, UO-16, RD-10, RD-11 |
| **32** | **Memory/OOM policy:** the container/OS limit, restart policy of the supervisor (a supervisor must **not** auto-resume recovery), and acceptance that a kill is abrupt (C-33, §8.1B) | A limit bounds the process only by killing it; observed maxima are not bounds | Define limit and supervisor policy; OM-01…OM-16 run on the disposable host. Undefined ⇒ memory claims UNVERIFIED (E-9, E-OM) | OM-01…OM-16, D-07i, D-07m |
| **33** | **Acceptance of manual reconciliation** (§11.3C.6) as the only path when an outcome is unknown or fencing is not established, and who performs it | The design deliberately has no automatic path there | Accept and name the operator, or do not use restoration automation | UO-17, RD-09…27 |
| **34** | **(Amended, final C-31 amendment.) Accepted residual risk for the journal-only fence:** whether the Owner accepts that only journal writes are authoritatively fenced, that control-plane exclusion is conditional/unverified, and that recovery is manual or an explicitly authorized procedure; and, per profile, whether characterized OW-10…OW-13 results suffice for that authorized procedure | §11.3B.1 and §11.3B.4A | Accept: manual/authorized recovery, automation off (default). Reject: no restoration on that profile | OW-23 |

## 16. Unresolved technical assumptions

- **Behavior of privilege revocation on existing sessions and transactions** (G-01…G-03) and the availability of user/role/session tooling per Atlas tier. If unqualified: refuse.
- **AP2 / [A0]:** every epoch-E transaction goes through the wrapper. **Not provable by characterization**; mitigated only by mandatory independent review (§10A).
- `operationTime`/`$clusterTime` semantics, **oplog format per server version and per transaction form** (§7.6.3, TS-01, TS-02, TS-09…TS-27), `afterClusterTime` across failover (OBS-06).
- The lock-wait parameter value and its error shape per tier (LW).
- Durability level obtainable per tier (WC); power loss is never claimed.
- **Memory (C-28):** whether the driver exposes any hook that rejects a reply before receipt (assumed **not**); raw-mode buffer retention; prefetch; the amplification of process memory; `$bsonSize` availability for the size probe (D-07e…D-07l). A measured overhead is evidence, not a bound.
- **Restoration (C-29):** whether single user/role commands are atomic (RD-24); whether user-management commands can be in a transaction with a journal insert (RD-23); the undetectable same-unit external change between pre-read and command (RD-18d); transient drift that reverts before observation.
- Oplog-order and majority-prefix reasoning (R6, R7), the relation of `commitTimestamp` to oplog `ts` for prepared forms (TS-22), and whether prepared forms can occur on the target topology (TS-11).
- Write-conflict semantics for no-op writes and for insert-vs-insert (A-04, A-05).
- `singleBatch` behavior and silent-truncation risk (D-06); `getMore` in transactions (D-08, optional).
- `$$NOW` via `$expr` in a CAS filter for expiry (AZ); `hello.localTime` clock.
- `j:true` meaning per tier (WC tests).
- Whether profiler/oplog evidence is available on any Atlas tier (it is not assumed), and whether raw reply bytes are observable there (they are not).
- Whether `module.register` covers `require`, and the `runInTransaction` concern options: **out of this plan's scope** (no database; they need their own plan).

## 17. What remains NOT RUN and unauthorized

Every test in this document is **NOT RUN**, including the Rev 2.3 additions OW-01…OW-24, UO-01…UO-22, OM-01…OM-16 and D-07m…D-07p. Execution and implementation are **unauthorized**. Revisions 2.2 and 2.3 grant neither. Test execution requires a separate, explicit Owner approval.

---

## 18. Consistency review across components (Revision 2.3)

Labels used: **UNVERIFIED** (no evidence; conservative behavior applies), **BLOCKED** (the engine stops; operator decision), **INELIGIBLE** (the profile may not be allowlisted for that purpose).

### 18.1 Interaction checks

| # | Interaction checked | Finding | Resolution in this revision |
|---|---|---|---|
| X-1 | Lock-touch position (HYP-19) vs per-step fresh verification (W9) and the Bump | No component relies on the position; the hypothesis only affects fail-fast | HYP-19 is labelled a hypothesis; C-09 tests it; nothing depends on the result |
| X-2 | AR (engine) vs timestamp evidence (§7.6) | The engine never reads the oplog; AR uses majority reads and the Intent. Oplog/timestamps are harness-only | Stated in §7.6; a profile without oplog access has AR **UNVERIFIED** (TS-08) and is INELIGIBLE under rule E-3 |
| X-3 | Observer types vs AR and ordering claims | Rev. 2 conflated independence with ordering | RO for end-state only; CAO (with a named, provenance-tagged bound) for ordering; the engine's AR is neither observer (§4.2) |
| X-4 | Authorization lane (C-20) vs the ledger lock and the Bump | Independent objects. Abandonment never changes the lock or epoch | §10.3 item 6; AZ-24/AZ-25 |
| X-5 | Authorization lane vs maintenance restoration (W12) | A restoration could run while an authorization is `consumed`/`action_started` | W12/R0 require the lane **not `active`** |
| X-6 | Abandonment vs the Intent/Witness machinery | Abandonment performs no data or Intent action | §10.3 item 7; AZ-18 |
| X-7 | Writer exclusion (C-22) vs the migrate credential and the wrapper (C-26) | The migrate credential is trusted; a bypassing migration is not excluded | §11.1A Set 2 and §10A.3; WR-04 |
| X-8 | AP2/[A0] vs the absence-proof conditions | AP2 cannot be established by any test | AP2 is **UNVERIFIED by characterization**, mitigated only by mandatory independent review (E-6) |
| X-9 | DOC_CAP/CAP_BYTES vs the per-ID fallback (D-06/D-07) **(revised)** | The fallback could have been read as relaxing size limits; now also: it must not bypass the strategies of §8.1A.4 | §8.1 L-5; D-07c, D-07l; no code path outside S2 or an Owner-accepted S1 |
| X-10 | Durability claims vs `w:majority,j:true` (WC) | Rev. 2 allowed a silent fallback to `{w:"majority"}` | WC-01: no silent fallback; tier INELIGIBLE or an explicit Owner downgrade; DL-0…DL-3 |
| X-11 | Lock-wait unknown (C-27) vs the retry rules (D-10) and A-09 | A-09 relied on "about 5 ms" | No number stated; D-10 retry bounds value-independent; DDL-vs-transaction flows INELIGIBLE while unknown |
| X-12 | Restoration drift (C-21) vs writer-exclusion gate G9 **(revised)** | "All-or-nothing, no partial restore" at R2 conflicted with idempotent per-principal restoration and crash resume | Retired; claims C1–C6 (§11.3A.1); G9/G10 now reference the unit model |
| X-13 | Journal Option A vs authorization audit and restoration events | Append-only audit relies on an insert-only journal | Under Option B append-only is a stated limit; hash chain detects (AZ-29); the same applies to unit events |
| X-14 | Tier tool availability (oplog, `getParameter`, sessions, `$currentOp`) vs every ordering/exclusion claim | Many claims were tier-silent | Every claim that needs such a tool is UNVERIFIED where the tool is unreadable; rules E-1…E-11 |
| X-15 | Scope exclusions | — | Preserved (Part G): no Domain Schemas/Indexes, no Legacy data migration, no Production DB operations, no VPS changes, no deployment/startup migration, no automatic index creation, no unrelated transaction-helper changes, no application features |
| X-16 | Terminology | "finding", "observed", "confirmed" used for an unproven premise (C-19) | HYP-19; the words are reserved for evidence from executed tests, of which there is none |
| X-17 | **D-07d wording vs the actual data path** | Rev 2.1 promised rejection "before materializing" and "before buffered bytes exceed CAP_BYTES" | Withdrawn; §8.1A.2 shows rejection is possible only after receipt; quantities A/B/C separated |
| X-18 | **CAP_BYTES scope: preimages vs postimages** | Rev 2.1 left it implicit | L-1: preimages only; postimages bounded by DOC_CAP and POST_CAP_BYTES, checked after allocation (decision 25) |
| X-19 | **Size probe vs C-17 (one snapshot)** | A probe could read a different snapshot than the body read | Probe and body read run in the **same** snapshot transaction; mismatch ⇒ reject; D-07h(a) |
| X-20 | **Any D-07 PASS weaker than its guarantee** | D-07d could PASS on the existence of a counter | D-07d is an umbrella with the §8.1A.6 rule; a non-observable quantity ⇒ UNVERIFIED, never PASS |
| X-21 | **Memory claim on a managed tier** | Raw reply bytes and the proxy are unavailable on Atlas | Local evidence applies only to the same driver tuple; reply-size claims on Atlas are *derived [H]*, server-batch behavior is per tier; otherwise UNVERIFIED |
| X-22 | **RD-04 "detected at R4"** | R4 compares with `S0`; an external change overwritten by our own command ends equal to `S0_u` and is invisible | RD-04 split; IP-8d states the limit; RD-18 demonstrates it |
| X-23 | **Event insert vs control-plane command** | Rev 2.1 implied each restoration step and its event were jointly safe | C6: not atomic; completion = live-read equality; intent before command; RD-23 |
| X-24 | **Unknown command outcome** | Could be read as "not applied" | Unknown-outcome rule; default BLOCKED — RESTORATION OUTCOME UNKNOWN; RD-10/11 |
| X-25 | **M2 (drop user) vs "restorably" (G2)** | A dropped user cannot be re-created without a credential, and `S0` stores none (the same reason M3 was rejected) | Unit type `manual`; M1 preferred; Owner decision 26; W14 excludes credentials only for manual units |
| X-26 | **RD-07 vs mid-restoration resume** | Resuming a partial restoration could be mistaken for resuming a blocked one | Resume only from W13a with no persisted `blocked_*`; IP-9, RD-19 |
| X-27 | **Single generic oplog description** | §7.6 described one `applyOps` shape | Version-keyed catalogue F1–F10, A12 for uncatalogued tuples |
| X-28 | **R6 / AP9 / C-10 "T's commit entry ts"** | Ambiguous for multi-entry and prepared forms | Commit position = terminal commit record (§7.6.6 item 5); prepared ordering UNVERIFIED until TS-22; R6, AP9 and C-10 updated |
| X-29 | **Prepare vs commit; absence at one time** | A prepare could be mistaken for a commit; an empty sample for "never commits" | Prepare = `prepared` only; A10; absence rule needs the full conditions; TS-11, TS-14 |
| X-30 | **Ordinary/retryable writes vs transaction records** | Shape overlap (`lsid`, `txnNumber`, `applyOps` in user commands) | F10 rule; foreign `lsid` excluded; A11; TS-19 |
| X-31 | **Oplog evidence on managed tiers** | Local observations could be credited to Atlas | TS-08 FAIL condition; E-3; E-10 |
| X-32 | **Test-ID uniqueness and range coverage** | New ranges D-07d…l, RD-01…27, TS-01…27 | Checked mechanically on the final text (see the change report); no duplicate ID |
| X-33 | **Executive summary, change log, matrices, cards, eligibility, risk, boundary** | Must agree on C-28…C-30 | Updated in §1, Part B, §12.5, §13, Parts C–H |
| X-34 | **Superseded statements** | Old text would contradict the new rules | Removed or rewritten: "counts raw reply bytes before materializing", "aborts the moment the total would exceed CAP_BYTES", "peak ≤ CAP_BYTES + measured overhead", "all-or-nothing, no partial restore", "R4 detects a concurrent modification after the fact" (unqualified), "resumed run … recomputing the expected state from the events" (unspecified), "the `applyOps` entry carrying `lsid`, `txnNumber`" as the only commit form, "T's commit entry ts" |

**Rev 2.3 additions (C-31 … C-33 and the cross-document audit).**

| # | Interaction checked | Finding | Resolution in this revision |
|---|---|---|---|
| X-35 | **§11.3A.3 / RD-27 "second controller stops on duplicate-key"** | Duplicate insert stops only an inserting controller; a reading controller is not stopped | §11.3A.3 sentence replaced; RD-27(b) split into (b1)/(b2); §11.3B ownership record, epoch, OW-01…24 |
| X-36 | **Ownership metadata vs write-time fencing** | A metadata field updated by CAS does nothing to a command already sent | Journal writes are epoch-checked transactions; the control plane cannot be (§11.3B.1); credential fencing UNVERIFIED; otherwise BLOCKED |
| X-37 | **Process restart vs recovery authorization** | Rev 2.2 wording "a new process takes the decision from persisted events plus a live read" could read as automatic resume | §11.3B.3.3: restart acquires a new epoch and needs operator authorization; §11.3A.6 header qualified (below) |
| X-38 | **§11.3A.5 `T_settle` retry / decision 23** | A waiting period was a retry condition | Withdrawn; §11.3C.5; decision 23 amended; RD-10 text amended |
| X-39 | **Client timeout vs server termination** | No statement in the plan implied termination, but "bounded timeout" (R3.3) and "transport-unknown" (R3.4) were unqualified | §11.3C.1 U-1/U-2: unknown outcome; R3.3/R3.4 keep their text and are governed by §11.3C |
| X-40 | **Observed memory maximum vs bound** | "Measured" envelope could be read as a limit (D-07i, §13.1 note, R-M4) | §8.1B.1 classification and R-M7…R-M12; D-07i result is evidence only |
| X-41 | **OOM kill vs graceful shutdown** | Memory-limit text did not say what the kill does | §8.1B.2–3 (abrupt termination; no engine code runs; restart ≠ authorization) |
| X-42 | **Retryable writes assumed exactly-once** | Journal writes are single-document and may be retried by the driver | UO-20: deterministic `_id` and the epoch check on both attempts; "at most once" is not assumed [D, S-8] |
| X-43 | **Leases/clocks as fences** | Not used by the design; stated explicitly | §11.3B.3.1 and OW-22: time never decides |
| X-44 | **Summary, change log, matrices, cards, eligibility, risks, decisions** | Must agree on C-31…C-33 | §1.0, B.3, Parts D–H, E-OW/E-UO/E-OM, decisions 23, 29–34 |

*Audit statement (Rev 2.3).* Searched all twelve areas (summary, §3, §8, §10, §11, §12, §13, §14, §15–§17, Parts B–H, tests, eligibility): no section now states that duplicate-intent insertion alone guarantees exclusive ownership, that a client timeout proves termination, that a waiting period alone makes retry safe, that an observed memory maximum is a hard bound, that OOM kill equals graceful shutdown, that a process restart automatically authorizes recovery, or that ownership metadata without write-time fencing prevents stale writes. Phrases that could be read that way were amended (X-35…X-41). Residual: the §11.3A.6 header and RD-10…RD-20 rows say "a new process takes a decision"; the header is qualified in the next edit and is subordinate to §11.3B.

### 18.2 Traceability: requirement → design → tests → decision → failure behavior

| Requirement | Design section | Tests | Decision | Failure / blocked / eligibility |
|---|---|---|---|---|
| R-M1 Logical cap is a hard invariant | §8.1 L-1…L-8 | D-07a, D-07b, D-07c, D-07l | Accept ≤ cap | Reject the step; defect if exceeded |
| R-M2 The enforcement point is identified, not assumed | §8.1A.2 | D-07g, D-07k | Strategy S1 exposure statement | Report invalid without proxy evidence |
| R-M3 Transient exposure bounded or stated | §8.1A.3–4 | D-07f, D-07h, D-07j, D-07k | S2 or accepted S1 (decision 24) | Neither ⇒ INELIGIBLE (E-9) |
| R-M4 Process envelope measured, bound only by OS limit | §8.1A.3–4 | D-07i | MEM_BUDGET (decision 22) | Over budget ⇒ INELIGIBLE; undefined ⇒ UNVERIFIED |
| R-M5 No false PASS | §8.1A.6 | D-07d | — | Non-observable ⇒ UNVERIFIED |
| R-M6 Version identification | §3.4 | D-07e | Decisions 1, 21 | NOT RUN (prerequisite missing) |
| R-R1 No restoration if the initial check fails | §11.3A.1 C1, R2 | RD-02, RD-03 | — | BLOCKED; no intent written |
| R-R2 Non-atomic units, honest partial state | §11.3A.1–2, W13a | RD-09…RD-15, RD-23, RD-24 | Decision 27 | Named state; no rollback claim |
| R-R3 Deterministic expected state | §11.3A.4 | RD-15, RD-16, RD-25 | — | Invalid combination ⇒ BLOCKED |
| R-R4 Crash semantics at nine points | §11.3A.6 | RD-09…RD-20 | Decision 23 | BLOCKED, never a guessed resume |
| R-R5 Unknown outcome ≠ failure; time never proves terminal | §11.3A.5, §11.3C | RD-10, RD-11, RD-12, UO-01…UO-22 | Decisions 23, 31, 33 | BLOCKED — COMMAND OUTCOME UNKNOWN |
| R-O1 Exclusive ownership by CAS and epoch; epoch-checked journal writes | §11.3B.3 | OW-01…OW-09, OW-17…OW-22, OW-24 | Decisions 7, 30 | BLOCKED — CONTROLLER OWNERSHIP NOT PROVEN |
| R-O2 Stale controller rejected where protected state changes, or the limit stated | §11.3B.1, §11.3B.4–5 | OW-10…OW-16, OW-23 | Decisions 29, 34 | BLOCKED — FENCING NOT ESTABLISHED; E-OW |
| R-M7 Memory measurement classified; observed ≠ bound; OOM ≠ graceful | §8.1B | D-07m…D-07p, OM-01…OM-16 | Decision 32 | UNVERIFIED; E-OM |
| R-R6 Never overwrite drift; RD-07 preserved | §11.3A.7, IP-9 | RD-16, RD-19, RD-22 | — | BLOCKED — PRIVILEGE STATE DRIFT |
| R-R7 Audit complete, secret-free, idempotent | §11.3A.3, §11.3A.9 | RD-06, RD-17, RD-20, RD-21 | Decision 7 | FAIL on a missing event or a secret |
| R-T1 Version-keyed catalogue, ten forms | §7.6.3 | TS-09…TS-14, TS-21, TS-25 | Decisions 1, 28 | A12 ⇒ BLOCKED — COMMIT STATUS INDETERMINATE |
| R-T2 Chain correlation, defects | §7.6.5 | TS-20, TS-27 | — | A1, A8, A9, A11 ⇒ ambiguous |
| R-T3 Prepared ≠ committed | §7.6.3 F3/F4, §7.6.7 A10 | TS-11, TS-12, TS-27 | Decision 28 | NOT APPLICABLE if not inducible; defensive rule stays |
| R-T4 Retryable/ordinary confusion | §7.6.3 F10 | TS-19 | — | A11 |
| R-T5 Lost response, stepdown, lag, rollover | §7.6.3 F7–F9 | TS-15…TS-18 | — | Ambiguous ⇒ BLOCKED |
| R-T6 Ordering and durability from oplog, not timestamps | §7.6.6 | TS-06, TS-07, TS-22, TS-23 | — | `ordering-unverified` |
| R-T7 No Atlas credit from local results | §7.6.1, E-3 | TS-08 | Decision 17 | UNVERIFIED; INELIGIBLE |

### 18.3 Readiness classification

No component is "empirically validated" or "execution-approved". Components are classified in Part H as **design complete**, **characterization pending** or **execution blocked**; all are blocked by the missing authorization (Part G) and by the Owner decisions listed.

No contradiction between components remains **at design level**. Every place where evidence is missing is labelled rather than resolved by assumption.

---

# B. Change log

## B.3 Revision 2.2 → Revision 2.3

| Item | Where | Rev. 2.2 text / behavior | Revision 2.3 |
|---|---|---|---|
| **C-31** | New §11.3B; §11.3A.3 (last sentence); RD-27(b); §11.3A.6 header; E-OW; decisions 29, 30, 34 | A second controller "gets a duplicate-key error and must stop"; RD-27(b) "the second stops on duplicate-key" | Duplicate-key is a consistency check only; ownership record with atomic CAS and monotonic epoch; epoch-checked journal transactions; control plane cannot be epoch-checked, credential fencing (UNVERIFIED) or BLOCKED; evidence grades; OW-01…OW-24 |
| **C-32** | New §11.3C; §11.3A.5 unknown-outcome rule; RD-10 recovery cell; decision 23; E-UO; decision 31, 33 | Automatic retry after `T_settle` plus a fresh read could be permitted (decision 23) | Elapsed time never sufficient; seven situations; authoritative vs suggestive evidence; race prevention by fence plus drain; default BLOCKED; manual reconciliation; UO-01…UO-22 |
| **C-33** | New §8.1B; D-07m…D-07p; OM-01…OM-16; E-OM; decision 32; X-40, X-41 | A/B/C separation; process envelope "measured" | Measurement classification (profile, boundary, kind, buffering, copies, concurrency, blind spots); R-M7…R-M12; OOM-kill consequences per phase; no graceful claim |
| Consistency | §18 | X-1…X-34 | X-1…X-44; audit statement |
| Housekeeping | Title, conventions, §1.0, §15, §17, Parts B, E, F, H, I | Rev 2.2 | Updated to Rev 2.3; decisions 29–34; sources S-6…S-9 |

**Final C-31 amendment (within Rev 2.3, no Rev 2.4).** Added §11.3B.4A (six distinct levels, Case A/Case B decision rule, three separate decisions D1–D3); F-5, §11.3B.5, §11.3C.2 and §11.3C.5 downgraded from "authoritative" to "conditional (profile-specific, empirical, not a documented guarantee)" for the control plane; OW-10, OW-12, OW-13 given level references, prerequisites and result-interpretation limits; E-OW, Part H control-plane row and decision 34 amended. No test ID, decision number or unrelated rule changed.

Rev. 2.2 → 2.3 **removed** no safe behavior and no test ID. IDs added: OW-01…OW-24, UO-01…UO-22, OM-01…OM-16, D-07m…D-07p. Rows modified in place: §11.3A.3 last sentence, §11.3A.5 unknown-outcome paragraph, §11.3A.6 header, RD-10 (recovery cell), RD-27, decision 23. C-20…C-30 are preserved: their sections, IDs and rules are unchanged except where the three corrections required the smallest change listed here.

## B.2 Revision 2.1 → Revision 2.2

| Item | Where | Rev. 2.1 text / behavior | Revision 2.2 |
|---|---|---|---|
| **C-28** | §8.1, new §8.1A, D-07d, D-07e…l, E-9, decisions 21/22/24/25 | Client counts raw bytes before materializing and aborts before the total exceeds CAP_BYTES; "peak ≤ CAP_BYTES + measured overhead" | Promise withdrawn (data path in §8.1A.2); quantities A/B/C; L-1…L-8; strategies S2/S1 and "no third path"; observability table; D-07d umbrella with a verdict rule that cannot PASS on a counter |
| **C-29** | §11.3 (W4, W8, W13a/b, W14, W15), §11.3A, G9, RD-01…27, M-3/M-4, E-11, decisions 23/26/27 | "All-or-nothing"; idempotent per-principal restoration; resume "recomputing the expected state from the events" | Unit model, immutable plan, events and intent-first protocol, deterministic permitted-state table, nine interruption points, classification of unit states, unknown-outcome rule, retired terminology, M2 recognized as non-restorable |
| **C-30** | §3.4, §7.1 (R6), §7.3 (AP9), C-10, §7.6, TS-01…27, E-10, decision 28 | One generic `applyOps` description; TS-01…08 | Version-keyed catalogue F1–F10, field table, correlation algorithm, six establishment rules, A1–A12, TS-09…27 with full test cards |
| Consistency | §18 | X-1…X-16 | X-1…X-34, traceability table |
| Housekeeping | §1, §3.2, §12.5, §13, §15–§17, Parts C–I | — | Updated to Rev 2.2; Owner decisions expanded to a full table (28 items); Part H readiness matrix; Part I sources |

Rev. 2.1 → 2.2 **removed** no safe behavior and no test ID. IDs added: D-07e…D-07l, RD-09…RD-27, TS-09…TS-27. IDs redefined: D-07d (umbrella), RD-04 (split by case), TS-01 (umbrella). Rows modified in place: W4, W8, W12–W15, G9, R2, R6, AP9, C-10, M2.

## B.1 Revision 2 → Revision 2.1 (retained)

| Item | Where | Rev. 2 text / behavior | Revision 2.1 |
|---|---|---|---|
| **C-20** | §10.3, §10.4, AZ-07, AZ-18…31, state machine M-1 | `consumed` + crash: authorization lost, "new record + new authorization required", but no way to free the slot; no rule against two active authorizations | New terminal state `abandoned_after_consumption`; one-transaction abandon (slot CAS + event + lane CAS); migration-level lane (one active authorization); quiet period as policy only; a new authorization needs a new independent recovery review; no silent reset; append-only audit; 14 transition tests |
| **C-21** | §11.3 (W12–W14), §11.3A, G9/G10, RD-01…08, state machine M-3 | Restoration "from the recorded before-state", idempotent | Conditional restoration: live state vs computed expected maintenance state, exact equality or `BLOCKED — PRIVILEGE STATE DRIFT`; no overwrite; manual reconciliation + new review; audit of before/expected/observed/outcome; exact comparison semantics |
| **C-22** | §11.1A, G5, WX-01…05 | One "trusted set" declaration | Separate Set 1 (technically excluded) and Set 2 (trusted, assumed); guarantees/non-guarantees; detection and response; declaration is not enforcement; forbidden statement; eligibility assumption |
| **C-23** | §4.2, OBS-01…08 | One ground-truth observer "never older than actors" | RO and CAO with defined read concern/preference/session/provenance and limits; claim-to-observer table |
| **C-24** | §7.6, TS-01…08, §14 | Timestamps used loosely (C-10, R6) | Three evidence kinds; authoritative evidence per claim; correlation keys; ambiguity classes A1–A7; no commit inferred from timestamps; local ≠ general |
| **C-25** | A-08a/b; D-05b, D-07a–d, §8.1; WC-01, WC-03a–c; C-09; R1′ | A-08 conflated; DOC_CAP "reject ≥" and "bounded path" ambiguity; WC-01 silently fell back to `{w:"majority"}`; WC-03 equated SIGKILL with durability; "New design finding C-19" | A-08 split; inclusive DOC_CAP, separate CAP_BYTES, fallback cannot bypass, memory enforcement; no silent durability fallback; process kill / host crash / power loss separated; C-19 renamed **HYP-19** (hypothesis) |
| **C-26** | §10A, WR-01…06, AP2 | `[A0]` stated, no enforcement analysis | New section: access routes, controls classified, wrapper ≠ sandbox, mandatory independent review, residual risk, what characterization cannot do |
| **C-27** | §12.6, LW-01…06, A-09, D-10 | "default about 5 ms" | Governing parameter, how read, tier variance, error distinction, behavior when unknown, eligibility |
| Consistency | §18 | — | 16 cross-component checks |
| Housekeeping | §1, §3.2/§14 (evidence record), §13.3 (scenario count), §15–§17, Parts C–G | — | Updated to Rev 2.1; scenario estimate changed to "about 130 + about 75 added in Rev 2.1", still a planning guess |

Rev. 2 → 2.1 **removed** nothing that was safe: every Rev. 2 ID is preserved. Rows modified in place: A-08 (split), A-09, C-09, D-05b, D-07 (split), WC-01, WC-03 (split), AZ-07, W4, W12–W14, G5, G9.

---

# C. Updated state machines

## M-1 Recovery authorization (per slot) and lane

```
                       ┌──────────────── revoke / expire / supersede ───────────────┐
  (none/terminal) ──issue──► ISSUED ──consume (CAS)──► CONSUMED ──action_started (CAS)──► ACTION_STARTED ──verify──► COMPLETED (terminal)
   [lane open→active]                                     │                                   │
                                                          │ abandon (one txn: slot CAS +      └─(ambiguity)──► RECOVERY_BLOCKED
                                                          │ event + lane active→open;
                                                          │ policy: T_q elapsed, approver recorded)
                                                          ▼
                                            ABANDONED_AFTER_CONSUMPTION (terminal)
  Ambiguous CAS/commit outcomes: CONSUMPTION_UNKNOWN / ACTION_OUTCOME_UNKNOWN / ABANDON_UNKNOWN
     → resolved ONLY by reading the exact slot + event (+ lane for abandon); never by timeout.
  Lane: OPEN ⇄ ACTIVE(authzId, generation). Freed only by a paired event (completed, expired, revoked, superseded, abandoned).
  New authorization after any terminal state: new recovery review → new authzId → slot generation+1 → lane CAS open→active.
```

| From | To | Allowed when | Paired event | Lane effect |
|---|---|---|---|---|
| (none/terminal) | issued | fresh recovery record; lane `open` | `issued` | open→active |
| issued | consumed | not expired/revoked/superseded | `consumed` | none |
| issued | revoked / expired | policy | `revoked` / `expired` | active→open |
| issued | superseded | same txn issues the new one | `superseded` + `issued` | active(X)→active(Y) |
| consumed | action_started | CAS before acting | `action_started` | none |
| consumed | **abandoned_after_consumption** | exact state `consumed`; approver recorded; `T_q` elapsed (policy) | `abandoned` | active→open |
| action_started | completed | action verified by exact id | `completed` | active→open |
| any terminal | anything on the same `authzId` | **never** | — | — |

## M-2 Lock and recovery protocol (unchanged in mechanism; affected points marked)

```
lock: FREE ──acquire──► HELD(E) ──release──► FREE
HELD(E) ──Bump (RID, CAS epoch E→E+1)──► RECOVERING(E+1, RID)      [L-B]
RECOVERING ──AR-admissible Witness read──► decision: committed / not committed / BLOCKED — COMMIT STATUS INDETERMINATE
Affected by 2.1:
  • AR evidence is judged against oplog evidence only by the harness (§7.6); the engine decides from majority reads.
  • Authorization lane abandonment does not change the lock; a RECOVERING lock is re-inspected under the same RID by a new review.
  • Restoration (M-3) requires: lock not HELD and authorization lane not ACTIVE.
```

## M-3 Maintenance window and privilege restoration (revised by C-29)

```
W0 requested → W1 scope_declared → W2 writers_enumerated → W3 trust_declared(Set 2 named)
 → W4 prevention_applied (S0 persisted first; S1 computed; immutable restoration plan computed and stored write-once)
 → W5 sessions_terminated → W6 drain_verified → W7 exclusion_verified → W8 window_recorded (plan digest bound)
 → W9 capture_authorized (per step, fresh W5–W7) → W10 step_in_flight → W11 completed|failed|blocked
 → W12 restoration_authorized   [gate R0: terminal ledger, no unresolved attempt, lock not held, lane not active, no persisted blocked_* event]
 → R1 read live S2 → R2 compare S2 == S1 ?
        ├─ not equal ► persist blocked_drift; NO unit intent ever written; BLOCKED — PRIVILEGE STATE DRIFT
        └─ equal ───► persist restoration_started → W13a restoration_in_progress   (a REAL PARTIAL STATE, not restoration_applied)
                         for each unit i in plan order (see M-4):
                              R3.0 read whole scope, compare each unit with its permitted set (from events)
                              R3.1–R3.4 intent → single command → live read → completion (only if live == S0_u)
                         any violation ► persist blocked_*; BLOCKED (drift / outcome unknown); no further writes
                      → W13b restoration_applied (all unit completions, each verified by a live read)
                      → R4 read whole state, compare with S0
                            ├─ equal ───► W14 restoration_verified → W15 closed
                            └─ not equal ► BLOCKED — PRIVILEGE STATE DRIFT (post-restoration)
Side states: expired, revoked, exclusion_lost (any evidence of unexpected write or privilege change), refused.
Any failed or indeterminate migration: writers stay excluded until an explicit operator decision.
After a persisted blocked_* event: no resume; manual reconciliation → NEW window with S0′ (RD-07, RD-19).
```

## M-4 Restoration unit (per principal; one unit in doubt at most)

```
untouched (L_u == S1_u, no intent)
   │ persist unit_intent(n)            [never send a command without it]
   ▼
in_doubt (intent, no completion)  permitted L_u ∈ {S1_u, S0_u}
   │ send command ─────────────────────────────────────────────┐
   ▼                                                            │ crash / lost ack / timeout
read live L_u                                                   ▼
   ├─ == S0_u ──► persist unit_completed (command_ack_and_state | state_equality_only) ──► completed (L_u must stay S0_u)
   ├─ == S1_u, definitive server error ──► persist result; stop for the operator
   ├─ == S1_u, outcome unknown ──► unknown-outcome rule: default BLOCKED — RESTORATION OUTCOME UNKNOWN (operator resume),
   │                                or bounded retry under Owner decision 23. UNKNOWN IS NEVER PROOF OF FAILURE.
   └─ neither ─► BLOCKED — PRIVILEGE STATE DRIFT (mid-restoration)
Anything found at S0_u with NO intent ⇒ unit_early_restored ⇒ BLOCKED (drift). Anything unreadable ⇒ drift.
```

## M-5 Oplog transaction verdict (harness evidence; per member; C-30)

```
select entries: lsid == actor lsid (exact) ∧ txnNumber == N      ── tuple has no catalogue entry ──► A12 ► BLOCKED — COMMIT STATUS INDETERMINATE
classify kinds by the profile's catalogue; link by prevOpTime; verify one chain, no fork/cycle/duplicate, window start
   ├─ defect (A1, A2, A8, A9, A11) ───────────────────────────────────────────────► ambiguous ► BLOCKED — COMMIT STATUS INDETERMINATE
   ├─ complete chain, terminal = commit record (Witness + data + touch in the chain) ► committed on this member
   │        └─ durable only if lastCommittedOpTime ≥ terminal.ts (same member) or an AR-admissible majority read shows the Witness
   ├─ complete chain ending in a prepare record, no commit/abort ────────────────► prepared (never committed; A10 if unresolved)
   ├─ abort record chained to a prepare ─────────────────────────────────────────► aborted
   └─ no record ─────────────────────────────────────────────────────────────────► "no record at time t" (not proof of no later commit)
Order against the Bump: same member only, terminal commit record's ts; prepared forms: ordering-unverified until TS-22.
```

---

# D. Updated characterization matrix (new and changed rows)

All IDs from Rev. 2 not listed here are **unchanged** and remain in §5–§13. Status of **every** row: **NOT RUN**. "Local" means the disposable local replica set only. Common preconditions: ST-SAFE, ST-TOPO, plus those named. Failure behavior always means: record the observation, apply the stated design branch, never weaken a guard. **Part D rows are compact cards that mirror the authoritative test tables in the cited sections (§7.6.8, §8, §11.3A.10); where a card and a section table differ, the section table governs and the difference is a defect to fix.**

## D.1 Changed rows

| ID | Purpose | Preconditions | Procedure | Expected evidence | Failure behavior | Status |
|---|---|---|---|---|---|---|
| A-08a [E] | `_id` **unchanged**: replacement keeping `_id`; `$set:{_id:<same>}`; replacement without `_id`; `findOneAndReplace` with same `_id` | SAFE, OBS(RO), TOPO | Run each on `d1`; record code, `nModified`, oplog entry (local) | Accepted/rejected per form recorded; document equals expected | An unexpected rejection of a plain same-`_id` replacement ⇒ wrapper must not rely on `$set:_id`; no design change otherwise | NOT RUN |
| A-08b [E] | `_id` **changed**: replacement with another `_id`; `$set:{_id:<other>}`; `$rename` to `_id`; upsert-replace with a different `_id`; `findOneAndReplace` | same | Run each; record error code/`codeName` | Every changed-`_id` form rejected (immutable field) | **Any accepted ⇒ `_id` identity assumption invalid**; the postimage digest check (which includes `_id`) becomes the only guard and the design is re-reviewed | NOT RUN |
| A-09 [D] | DDL vs transaction (no timing number assumed) | SAFE, OBS, TOPO, LW-01 value recorded | T open on `__char_a` → B1 → `createIndexes` → B2 → new T2; measure T2's failure time | DDL waits behind T; T2 fails after the lock-wait limit **as determined by LW-01/LW-03**, with the error shape recorded | DDL overtakes T, or T2 hangs ⇒ retry policy D-10 revisited; behavior stays UNVERIFIED on that profile | NOT RUN |
| C-09 [E] | **HYP-19** (hypothesis): lock-touch position (first/middle/last) does not change the fencing outcome | SAFE, OBS(CAO), TOPO | Three variants, each raced with the Bump (300 per variant) | Same fencing outcome in all positions | Position matters ⇒ HYP-19 rejected; "touch first" becomes a requirement (design change); no other component depends on it | NOT RUN |
| D-05b [E] | Documents in (DOC_CAP, 16 MiB] via `find`, `singleBatch`, per-ID, in/out of transaction | SAFE, OBS, TOPO | Insert (admin) at DOC_CAP+1 KiB … 16 MiB − 1 KiB; read by each path | Readability per path recorded; **the application rule still rejects them at capture regardless** | A silent drop by the server ⇒ recorded; the DOC_CAP rejection is unaffected | NOT RUN |
| WC-01 [D/E] | Exact durability requirement: ack of a majority write with `j:true`; config `writeConcernMajorityJournalDefault` readable | SAFE, TOPO; per profile | Non-transactional write and transaction commit with `{w:"majority", j:true}`; read the replica-set config | Accepted + config readable ⇒ profile may carry DL-1. **Rejected, ignored, or config unreadable ⇒ INELIGIBLE** (no silent fallback) | A weaker concern is used **only** if the Owner records a named per-tier downgrade decision; the engine never downgrades by itself | NOT RUN |
| WC-03a [E] | **Process kill** durability: SIGKILL of all `mongod` processes (host stays up), restart | local, SAFE, TOPO, FAILOVER | Ack a `{w:"majority",j:true}` write, SIGKILL all members at once, restart, read | Acknowledged write present on all members ⇒ evidence **DL-2** (process crash only) | Acknowledged write missing ⇒ the design may not rely on `j:true` locally; DL-2 not claimed | NOT RUN |
| WC-03b [E] | **Host crash** durability (hard stop of the VM/host, page cache lost) | local VM host controller (hypervisor-level hard stop), SAFE, TOPO | Same, but hard-stop the VM instead of the process | Present ⇒ evidence **DL-3 for that storage stack only** | Missing ⇒ DL-3 not claimed; unavailable control ⇒ **NOT RUN (capability unavailable)** | NOT RUN |
| WC-03c | **Power loss** | — | **Cannot be emulated** by process kill or VM stop (virtual disk caches can survive them) | **No evidence available.** Power-loss durability is stated as documentation only, **UNVERIFIED**, never claimed | n/a | NOT RUN (cannot be run here) |
| AZ-07 | After consumption, before action | see §10.4 | Crash after `consumed` | Slot `consumed`, no `action_started`, lane `active(X)` | Any action performed ⇒ FAIL | NOT RUN |
| OBS-01…04 | Observer independence for RO/CAO | SAFE, TOPO | See §4.2 | As in §4.2 | As in §4.2 | NOT RUN |

## D.2 New rows (compact cards; full sequences in the cited section)

| ID | Purpose | Preconditions | Procedure | Expected evidence | Failure behavior | Status |
|---|---|---|---|---|---|---|
| D-07a | Document boundary | SAFE, OBS, TOPO | Documents of exactly DOC_CAP−1, DOC_CAP, DOC_CAP+1 **bytes** (not KiB); client size vs `$bsonSize` | ≤ DOC_CAP accepted, > DOC_CAP rejected `DocumentTooLarge`; client size == server size | A size mismatch ⇒ measurement method invalid ⇒ rule not usable until corrected | NOT RUN |
| D-07b | Batch boundary (CAP_BYTES) | same; CAP_BYTES set for the test | Footprints summing to CAP_BYTES−1, =, +1 (each doc ≤ DOC_CAP) | ≤ CAP_BYTES accepted; above rejected | Accepted above ⇒ enforcement defect | NOT RUN |
| D-07c | Fallback cannot bypass | same | Many ≤ DOC_CAP documents whose sum > CAP_BYTES forced onto the per-ID path; one DOC_CAP+1 document via per-ID | Both rejected identically to the batch path | Any acceptance ⇒ bypass | NOT RUN |
| D-07d | Memory-enforcement verdict (umbrella) | SAFE, OBS, TOPO | Computed from D-07a/b/c/l and D-07e…k under §8.1A.6; no separate experiment | Each claim classified HARD INVARIANT / MEASURED ENVELOPE / NOT OBSERVABLE / UNSUPPORTED | A non-observable quantity ⇒ **UNVERIFIED** (never PASS); no S2 and no accepted S1 ⇒ INELIGIBLE (E-9) | NOT RUN |
| D-07e | Version and capability identification | SAFE, TOPO; Owner decisions 1, 21 | Record the tuple; probe `$bsonSize`, `raw`, monitoring, memory counters | Capability table | Tuple incomplete ⇒ NOT RUN (prerequisite missing); `$bsonSize` unsupported ⇒ S2 unavailable | NOT RUN |
| D-07f | Wire bytes vs logical bytes | local, SAFE, OBS, TOPO, PROXY | Compare proxy `messageLength`/bytes per reply with `$bsonSize` sums | Envelope overhead per reply | Wire < logical ⇒ method invalid | NOT RUN |
| D-07g | Enforcement point | local, PROXY | Unprobed over-cap read; proxy records delivered bytes before the application rejects | Rejection after receipt (O1) or a driver-level early stop (O2), recorded | A "before receipt" claim without proxy evidence ⇒ report invalid | NOT RUN |
| D-07h | Strategy S2 exposure bound | local, PROXY, snapshot transactions | Probe, filtered body reads, growth between probe and read | No body above DOC_CAP crosses the wire; sizes equal in the snapshot | Any violation ⇒ S2 not established | NOT RUN |
| D-07i | Process-memory envelope | fresh process per case; MEM_BUDGET (decision 22) | Peak RSS, heap, external, arrayBuffers; 10 repetitions, maximum reported | Amplification factor recorded | Max > MEM_BUDGET ⇒ INELIGIBLE; budget undefined ⇒ UNVERIFIED | NOT RUN |
| D-07j | Cursor, prefetch, cleanup | SAFE, TOPO | `getMore` timing vs consumption; `killCursors`; post-reject memory | Sequential or prefetch recorded; cursor closed | Open server cursor after rejection; undeclared prefetch | NOT RUN |
| D-07k | Oversized and unexpected replies | local, PROXY | Unprobed oversize read; proxy-injected oversize/inconsistent reply | `TE` maximum recorded | Application credited with a pre-receive rejection | NOT RUN |
| D-07l | Per-ID fallback under both caps | SAFE, OBS, TOPO | Per-ID reads, with/without probe, concurrency instrumented | Same decisions as the batch path; concurrency 1 | Acceptance the batch path rejects; second budget; parallel reads | NOT RUN |
| OBS-05…08 | RO vs CAO, `afterClusterTime`, provenance, oplog-derived bound | SAFE, TOPO, FAILOVER (lag) | §4.2 | CAO never older than its bound; every bound tagged | CAO older than bound ⇒ CAO unusable on the profile ⇒ ordering claims UNVERIFIED | NOT RUN |
| TS-01…08 | Timestamp/commit evidence (retained meanings) | SAFE, OBS, TOPO; oplog readable (local) | §7.6.8 | Correlation keys unique; ambiguities classified | Any commit inferred from timestamps alone ⇒ FAIL | NOT RUN |
| TS-09 | F1 single-entry transaction | + profile tuple | Small T; scan each member | One chain, terminal = the entry | Unclassifiable shape ⇒ A12 | NOT RUN |
| TS-10 | F2 multi-entry transaction | + profile tuple | Size around the split threshold | Chain per §7.6.5; threshold recorded | Terminal rule differs but verdict `committed` ⇒ FAIL | NOT RUN |
| TS-11 | F3 prepared → committed | topology permits | Induce prepare, sample, commit | `prepared` before the commit record | Not inducible ⇒ NOT APPLICABLE (never PASS) | NOT RUN |
| TS-12 | F4 prepared → aborted | topology permits | As TS-11 with abort | `aborted` only after the abort record | `committed`/`no record` reported ⇒ FAIL | NOT RUN |
| TS-13 | F5 unprepared abort | + profile tuple | Explicit, error, expiry, large | No commit record; partial entries ⇒ `incomplete` | Abort claimed from absence ⇒ FAIL | NOT RUN |
| TS-14 | F6 in-progress | + profile tuple | Sample while open, then commit | Each empty sample = "no record at time t" | Later commit excluded from an earlier sample ⇒ FAIL | NOT RUN |
| TS-15 | F7 lost commit response | PROXY | P-03 on commit | Verdict follows the oplog | Verdict follows the client error ⇒ FAIL | NOT RUN |
| TS-16 | F8 stepdown during commit | FAILOVER | Scan all members; majority point | Durable only with majority evidence | Durable claim on a rolled-back chain ⇒ FAIL | NOT RUN |
| TS-17 | F9 lag and member disagreement | FAILOVER (SIGSTOP) | Per-member verdicts | A4 classified; converges | One member's verdict used for the cluster ⇒ FAIL | NOT RUN |
| TS-18 | F9 oplog rollover | local, lowered oplog size | Truncate chain head | A8 / `incomplete` | `committed` from a truncated chain ⇒ FAIL | NOT RUN |
| TS-19 | F10 retryable/ordinary/user-`applyOps` | + profile tuple | Same correlator on the actor `lsid` | None counted; A11 | Any counted ⇒ FAIL | NOT RUN |
| TS-20 | Chain defects | live + fixtures | Missing/forked/duplicate/foreign/mixed | A1, A8, A9, A11 ambiguous | Defect resolved to commit ⇒ FAIL | NOT RUN |
| TS-21 | Field-presence matrix | after TS-09…20 | Record fields per form | Matrix complete, no inferred cell | Inferred cell ⇒ FAIL | NOT RUN |
| TS-22 | Bump-vs-commit ordering per form | local, same member | Randomized offsets; `commitTimestamp` vs `ts` | Commit position rule holds | Order from first entry or `commitTimestamp` ⇒ FAIL | NOT RUN |
| TS-23 | Majority durability per form | FAILOVER | Partition; `lastCommittedOpTime` vs terminal `ts` | Durable only when ≥ terminal `ts` | Durable earlier ⇒ FAIL | NOT RUN |
| TS-24 | Co-membership | + profile tuple | Witness, data, touch in one chain | All in the same chain | Split chains counted as one commit ⇒ FAIL | NOT RUN |
| TS-25 | Uncatalogued tuple | any | Run on a tuple with no entry | A12; no verdict | Verdict from another tuple ⇒ FAIL | NOT RUN |
| TS-26 | `config.transactions` secondary evidence | local | Read state per form | Recorded; never sole evidence | Sole use ⇒ FAIL | NOT RUN |
| TS-27 | Synthetic fixtures | none (no database) | Correlator and decision simulator on fixtures | Verdicts equal the rule table | Prepare/partial/timestamp-only commit ⇒ FAIL; synthetic ≠ evidence | NOT RUN |
| AZ-18…31 | Abandonment lifecycle | SAFE, OBS, TOPO | §10.4 | Persisted triple and decisions as stated | Any lane freed without event; any double consumption ⇒ FAIL; fall back to unique-next-Intent | NOT RUN |
| RD-01…08 | Restoration drift (retained; per-unit wording) | SAFE, OBS, TOPO; users/roles tooling | §11.3A.10 | Equal ⇒ restored; drift ⇒ BLOCKED, nothing restored at R2 | Auto-overwrite ⇒ FAIL | NOT RUN |
| RD-09…14 | Crash before intent, after intent, during command, ack lost, completion missing, between principals | local, crash barrier, PROXY for RD-12 | Kill at each point, 20 repetitions | Decisions per §11.3A.6 IP-1…IP-6 | Command without an intent; guessed resume ⇒ FAIL | NOT RUN |
| RD-15, RD-16 | Restart with an expected partial state; with a state outside both permitted states | local | Plant states | Resume only on exact equality; otherwise BLOCKED | Resume on "close enough" ⇒ FAIL | NOT RUN |
| RD-17 | Crash during verification | local | Kill in R4 | Idempotent, one verified event | Duplicate events ⇒ FAIL | NOT RUN |
| RD-18 | External modification during restoration (cases a–e) | local, barrier | Modify at each point | (a)(b)(c)(e) BLOCKED; (d) limit demonstrated | Detection claimed for (d) ⇒ FAIL | NOT RUN |
| RD-19 | Restart after a persisted drift block | local | Restart, also after the state became permitted again | Stays BLOCKED | Any resume ⇒ FAIL | NOT RUN |
| RD-20, RD-21 | Repeated recovery; audit completeness and secret exclusion | local | Kill recovery repeatedly; scan | No duplicate/contradictory event; no secret | Duplicate event or secret ⇒ FAIL | NOT RUN |
| RD-22 | State equals `S0_u` with and without an intent | local | Plant | With intent: continue, provenance unproven; without: BLOCKED | Early re-grant continued ⇒ FAIL | NOT RUN |
| RD-23, RD-24 | Event/command non-atomicity; single-command unit semantics | local | Record behavior | Recorded; no atomicity assumed | A design step that relies on atomicity ⇒ FAIL | NOT RUN |
| OW-01…OW-24 | Ownership CAS, epoch-checked journal writes, credential fencing, stale-controller rejection (C-31) | disposable replica set; proxy; fence officer identity | Per §11.3B.6 | Stale controller writes, or fencing claimed without evidence ⇒ FAIL | NOT RUN |
| UO-01…UO-22 | Unknown outcome, delayed command race, safe retry/resume, manual reconciliation (C-32) | disposable replica set; proxy (delay/drop) | Per §11.3C.7 | A time-based retry or resume ⇒ FAIL | NOT RUN |
| OM-01…OM-16, D-07m…D-07p | OOM-kill by phase; classified memory measurements (C-33) | disposable container host with a memory limit | Per §8.1B.4 and §8.1B.1 | Graceful claim, or a maximum used as a bound ⇒ FAIL | NOT RUN |
| RD-25, RD-26, RD-27 | Expected-state oracle; plan tamper; unreadable state and concurrent controller | none / local | Enumerate; tamper; duplicate intent id **and** read-the-existing-intent (RD-27 b1/b2, C-31) | As §11.3A.10 | Invalid combination or tampered plan accepted ⇒ FAIL | NOT RUN |
| WX-01…05 | Excluded vs trusted sets | SAFE, OBS, TOPO | §11.1A | Sets equal the planted oracle; limits demonstrated | A writer omitted from both sets ⇒ FAIL (gate refuses) | NOT RUN |
| WR-01…06 | Wrapper bypass | WR-01/02/05 none (static/document); WR-03/04 SAFE, OBS, TOPO | §10A.5 | Detection rates and limits recorded | A claim of completeness ⇒ FAIL of the report, not of the system | NOT RUN |
| LW-01…06 | Lock-wait timeout | SAFE, TOPO; LW-04 none | §12.6 | Value or `not readable`; error shapes; no timing derived | Any derived timing or misclassification ⇒ FAIL | NOT RUN |

---

# E. Unresolved questions and deployment eligibility

## E.1 Eligibility rules (default policy; each is an Owner decision to change)

| Rule | Condition | Label |
|---|---|---|
| E-1 | A required test cannot run on the profile (capability unavailable) | The decision it supports has **no evidence**: **UNVERIFIED**; the profile is **INELIGIBLE** for flows depending on it |
| E-2 | `w:majority,j:true` rejected/ignored/config unreadable (WC-01) | **INELIGIBLE** (no silent fallback). Only a named Owner downgrade decision changes this |
| E-3 | Oplog/`replSetGetStatus` unreadable (ordering claims, AR characterization) | Ordering claims **UNVERIFIED**; profile **INELIGIBLE** unless the Owner accepts "AR characterized locally only" in writing, per tier |
| E-4 | Writer-exclusion mechanism not qualified (G-01…G-14), or the Owner has not accepted Set 2 and its residual risk | `REFUSE — WRITER EXCLUSION NOT PROVEN`; profile **INELIGIBLE** for steps that need exclusion |
| E-5 | `maxTransactionLockRequestTimeoutMillis` unreadable and LW-03 not characterized on the profile | Flows depending on DDL-vs-transaction waiting **INELIGIBLE** |
| E-6 | Wrapper bypass (§10A): independent review of every migration is not in force | **INELIGIBLE** for any migration; the residual risk must be accepted by the Owner |
| E-7 | Ambiguous commit evidence at run time | **BLOCKED — COMMIT STATUS INDETERMINATE** (not a profile label) |
| E-8 | Privilege drift at restoration | **BLOCKED — PRIVILEGE STATE DRIFT** (not a profile label) |
| E-9 | Memory (C-28): no established bounded read strategy on the profile (neither S2 shown by D-07h nor S1 accepted by the Owner with `TE_S1` measured), or the measured process envelope exceeds MEM_BUDGET, or MEM_BUDGET / an OS-level limit is not defined, or the driver tuple is not pinned | Memory claims **UNVERIFIED**; the profile is **INELIGIBLE** for capture of footprints that depend on them. No silent unbounded read |
| E-10 | Oplog evidence (C-30): the profile tuple has no catalogue entry, the oplog is unreadable, or the needed transaction form cannot be induced and is covered by synthetic fixtures only | Verdicts and ordering claims for that form **UNVERIFIED**; AR-dependent flows **INELIGIBLE** (E-3 applies for managed tiers); engine outcome `BLOCKED — COMMIT STATUS INDETERMINATE` |
| E-11 | Restoration (C-29): unit commands cannot be exercised (RD-09…RD-27 not run on the profile), or Owner decisions 23, 26 or 27 are not recorded | Restoration automation **INELIGIBLE** for the profile; restoration is manual with a recorded operator decision. A run that ends in `BLOCKED — RESTORATION OUTCOME UNKNOWN` or `BLOCKED — PRIVILEGE STATE DRIFT` is not a profile label |
| E-OW | Ownership and fencing (C-31, final amendment §11.3B.4A): control-plane exclusion of a stale controller is **not provable from documented guarantees** (levels 2, 3, 5, 6). Applies on **every** profile unless the Owner records, per profile, that characterized evidence suffices for an *explicitly authorized* recovery procedure; even then automatic Restoration stays ineligible | Automatic Restoration **INELIGIBLE/BLOCKED** whenever a stale controller may exist; only journal-side fencing may be claimed as authoritative; recovery is manual reconciliation (§11.3C.6) or an explicitly authorized procedure; journal and intents preserved; no blind overwrite, automatic Resume or unsafe retry. This does **not** make characterization tests (OW-*) ineligible |
| E-UO | Unknown outcome (C-32): UO-03…UO-16 not PASS, or decisions 23/31 not recorded; **and always for automatic recovery while E-OW applies** | No automatic retry or Resume of any kind; `BLOCKED — COMMAND OUTCOME UNKNOWN` is the only automatic result |
| E-OM | Memory/OOM (C-33): D-07m, OM-01…OM-12 not run, or decision 32 not recorded | Memory claims stay UNVERIFIED; no statement that a limit gives graceful behavior; capture INELIGIBLE if E-9 also applies |

## E.2 Durability levels (used by WC-01/WC-03)

- **DL-0:** no evidence (documentation only).
- **DL-1:** `j:true` accepted and `writeConcernMajorityJournalDefault` read; no crash test.
- **DL-2:** DL-1 + WC-03a (process kill).
- **DL-3:** DL-2 + WC-03b (host crash) on that storage stack.
- **Power loss:** never claimed. Which level the engine requires per tier is an **Owner decision**; managed tiers cannot produce DL-2/DL-3 evidence here.

## E.3 Unresolved questions (UNVERIFIED unless stated)

1. Exact meaning of `operationTime` per command type, oplog format per version, and `afterClusterTime` behavior across failover (OBS-06, TS-01/02).
2. Whether `$$NOW` through `$expr` works in a CAS filter (authorization expiry).
3. Whether revocation/termination qualify on each tier, and whether user/role/session tooling exists per tier (G-01…G-14, RD).
4. The lock-wait parameter value and its error shape per tier (LW).
5. Which durability level each tier can show (WC) and which the engine requires.
6. Whether the driver exposes any hook that rejects a reply before receipt (assumed **not**), raw-mode buffer retention, prefetch, `$bsonSize` availability, and the process-memory amplification (D-07e…D-07l). A measured overhead is evidence, not a bound.
7. Whether any runtime isolation (permission model/container policy) is available for migrations (WR-06).
8. AP2/[A0] remains **unproven**; only mitigated by review.
9. Owner decisions (full list with consequences in §15, decisions 1–28): two-person rule for new/abandon authorizations; `T_q`; CAP_BYTES default; accepted durability level per tier; whether AR may be characterized locally only; mandatory independent review control and who enforces it; acceptance of Set 2 per tier; whether isolation (WR-06) is pursued; **driver/Node versions (21); MEM_BUDGET and OS limit (22); restoration unknown-outcome policy (23); S2 vs S1 (24); POST_CAP_BYTES (25); M2 use (26); acceptance of partial restoration (27); target topology (28)**.
10. **Restoration (C-29):** atomicity of a single user/role command (RD-24); whether a journal insert and a user-management command can share a transaction (RD-23); the same-unit change between pre-read and command is undetectable by state (RD-18d).
11a. **Ownership and fencing (C-31):** whether credential fencing (dropping or disabling the per-epoch identity) affects already-authenticated sessions and in-flight commands (OW-10, OW-12); whether `killOp` stops non-interruptible phases (OW-13); the failure mode of a conflicting epoch-checked transaction (OW-05, OW-06); whether the tier allows the per-epoch identity (OW-16). All UNVERIFIED. Until established, control-plane fencing is **not** established and restoration is manual.
11b. **Unknown outcome (C-32):** which control-command errors imply "no effect" (UO-03); whether a server audit log can tie an effect to a command (UO-18); `maxTimeMS` behavior for these commands (page not retrievable, [K]).
11c. **Memory/OOM (C-33):** OOM behavior of the target host and supervisor, V8 heap-limit behavior, transaction abort timing after an abrupt session end (OM-01, OM-02, OM-09; [K]). All observed values stay evidence, not bounds.
11. **Oplog (C-30):** the shipped record format per version and form (TS-09…TS-21); whether prepared forms can occur on the target topology (TS-11); the relation of `commitTimestamp` to the oplog `ts` (TS-22); whether partial entries are ever written for an unprepared transaction before commit (TS-13, TS-14).

---

# F. Safety review

| Risk | Where it could appear | Mitigation in this document |
|---|---|---|
| Accidentally authorizing execution | Any "next step" wording | Explicit boundary (Part G); no request for approval to execute |
| Touching Production/VPS/Legacy | Test environment | SAFE-01…08, §2, §3.1 |
| Overclaiming evidence | Observers, timestamps, durability, exclusion, wrapper | Labels UNVERIFIED/BLOCKED/INELIGIBLE; HYP-19; forbidden statements; evidence only from executed tests (none exist) |
| A recovery dead end or a silent state reset | Authorization lifecycle | Abandonment with event + lane; no transition out of terminal states; hash chain; AZ-29 |
| Blind restoration over someone else's change | Maintenance windows | Drift check; no overwrite; manual reconciliation |
| Writer assumed excluded | Gate G, trusted set | Set 1/Set 2 separation; declaration ≠ enforcement; refusal |
| Wrapper treated as a sandbox | Migration code | §10A; mandatory review; residual risk accepted explicitly |
| Memory exhaustion / size-limit bypass | Capture | DOC_CAP inclusive rule, CAP_BYTES as a logical hard invariant, fallback not a bypass; transient exposure bounded only by server limits and request shaping (S2) or an accepted S1; process envelope measured, hard bound only by an OS/container limit; D-07d cannot PASS on a counter (C-28) |
| Believing an application counter limits received or buffered memory | D-07d, §8.1A | Promise withdrawn; D-07g shows where rejection happens; non-observable ⇒ UNVERIFIED |
| Partial restoration mistaken for an atomic operation | Restoration | "All-or-nothing" retired; named `restoration_in_progress`; events plus live-read completion; no rollback claimed (C-29) |
| An unknown command outcome treated as failure, or a guessed resume | Restoration crash recovery | Unknown-outcome rule; default BLOCKED — RESTORATION OUTCOME UNKNOWN; RD-10, RD-11 |
| Overwriting someone else's privilege change, or hiding it by equality | Restoration | Permitted-state calculation per unit; early re-grant is drift; the undetectable same-unit change is stated as residual (IP-8d) |
| A commit inferred from a prepare record, a partial entry or a timestamp | Oplog evidence | Version-keyed catalogue; commit position = terminal commit record; A8–A12; TS-11, TS-22, TS-27 |
| Confusing retryable or ordinary writes with a transaction | Oplog evidence | F10 rule, exact `lsid`, Witness co-membership; TS-19 |
| Crediting a managed tier with local oplog evidence | Atlas tiers | TS-08, E-3, E-10; tier tuple recorded (§3.4) |
| A second or stale controller writing (duplicate-key mistaken for exclusion; ownership metadata mistaken for a fence) | Restoration | Ownership CAS and epoch-checked journal transactions; control plane only by credential fencing (UNVERIFIED) or BLOCKED; E-OW (C-31) |
| A delayed original command racing a retry; timeout/elapsed time treated as terminal | Restoration, journal | Authoritative vs suggestive evidence; fence plus drain; default BLOCKED; no time-based retry (C-32) |
| Observed memory maximum taken as a bound; OOM kill assumed graceful | Memory | §8.1B classification, R-M7…R-M12; kill consequences by phase; restart ≠ authorization (C-33) |
| Timing derived from an unknown lock-wait | Retry/DDL behavior | §12.6: no derived timing; no data retry |
| Secrets exposure | Evidence, logs | §14 rule, SAFE-06; no secret is referenced in this document |
| Scope creep | Phase 3 boundary | §18 X-15 |

Residual risks that remain after this design: a wrapper bypass; trusted-set misconduct; interval writes between verifications; control-plane actors; platform/vendor behavior on managed tiers; reviewer error; **an external change to a unit between its pre-read and its command; transient privilege drift that reverts before observation; a transaction form that cannot be induced on the target topology; a process-memory envelope that is measured but not bounded**. None is closed by characterization.

---

# G. Execution authorization boundary

This document is **design and analysis only**. No code was written. No repository, branch, commit, pull request, dependency, configuration, GitHub setting, CI, credential or Project Instruction was modified. No MongoDB instance (including any test replica set), Atlas project, VPS or Production resource was contacted. No test, script, command or experiment was run, and no tool was installed.

**Every characterization item is NOT RUN.** Neither executing the characterization plan nor implementing the migration engine is authorized by this document. Execution and implementation require a separate, explicit Owner approval that has not been given. The scope exclusions stand: no Domain Schemas or Indexes, no Legacy data migration, no Production database operations, no VPS changes, no deployment or startup migration, no automatic index creation, no unrelated transaction-helper changes, no application features.


**Revision 2.3 statement.** Revision 2.3 grants **no** execution or implementation authorization, claims no test has passed, and does not treat the documentation citations as proof of the Shanilo protocol. Test execution requires a separate Owner approval.

**Revision 2.2 statement (retained).** Revision 2.2 grants **no** execution or implementation authorization. It does not claim that any behavior has been observed, that any test has passed, or that the plan is empirically validated. Only documentation pages were read; no MongoDB instance, repository, GitHub resource, credential or infrastructure was contacted or changed, and no script, experiment or characterization test was run.

---

# H. Final readiness matrix (Revision 2.3)

**Rev 2.3 rows (C-31…C-33) are first; the Rev 2.2 rows follow unchanged.**

| Area | Design status | Evidence required | Test IDs | Owner decision required | Blocks execution? |
|---|---|---|---|---|---|
| Restoration ownership: journal-side fencing | Design complete; characterization pending | Epoch CAS and epoch-checked transactions behave as specified; conflict mode per profile | OW-01…OW-09, OW-17…OW-22, OW-24 | 7, 30 | Yes |
| Restoration ownership: control-plane fencing | Design complete as a hypothesis; **stale-controller exclusion is UNVERIFIED and at best conditional** (no documented guarantee, §11.3B.4A). **Test plan: sufficiently specified for controlled characterization** (after separate authorization). **Automatic Restoration: INELIGIBLE (Case B)** | Characterized behavior of already-authenticated sessions, delayed commands and `killOp` per profile (recorded, not promoted to a guarantee) | OW-10…OW-16, OW-23 | 29, 34 | **Automatic restoration: yes, permanently ineligible under E-OW; manual or explicitly authorized recovery only. Characterization tests: blocked only by the general prerequisites (separate authorization, decisions 1, 3, 4, 5, 21), not by this limitation** |
| Unknown outcome and safe retry/resume | Design complete (default BLOCKED); characterization pending | Error classes implying no effect; delayed-command race; drain evidence order | UO-01…UO-22 | 23, 31, 33 | Yes |
| Memory classification (C-33) | Design complete; characterization pending | Classified measurements per profile/workload/boundary; no bound claims | D-07m…D-07p | 22, 32 | Yes: MEM_BUDGET undefined |
| OOM-kill recovery | Design complete (recovery relies on C-29/31/32); characterization pending | Kill at each phase on a disposable host; supervisor policy | OM-01…OM-16 | 32 | Yes |


Design status values: **Design complete** (rule and failure behavior defined), **Characterization pending** (testable, no evidence), **Execution blocked** (mandatory prerequisite missing). "Blocks execution?" is **Yes** for every row until the separate Owner authorization of Part G exists; the column also names what blocks the row specifically.

| Area | Design status | Evidence required | Test IDs | Owner decision required | Blocks execution? |
|---|---|---|---|---|---|
| D-07 logical caps (A) | Design complete; characterization pending | Boundary behavior of DOC_CAP, CAP_BYTES, fallback | D-07a, D-07b, D-07c, D-07l | 15, 25 | Yes: CAP_BYTES default not set |
| D-07d transient exposure (B) | Design complete; characterization pending | Where rejection happens; S2 bound; oversized and hostile replies | D-07f, D-07g, D-07h, D-07k | 24, 28 | Yes: S2 vs S1 undecided; proxy needed |
| D-07d process envelope (C) | Design complete; characterization pending | Peak RSS/heap/external maxima; OS limit | D-07i, D-07j | 22 | Yes: MEM_BUDGET and OS limit undefined |
| D-07d verdict | Design complete | All of the above | D-07d | 22, 24 | Yes: derived |
| D-07 dependencies (versions, capabilities) | Design complete; **execution blocked** | Tuple; `$bsonSize`, `raw`, monitoring, memory counters | D-07e | 1, 21 | **Yes: versions unpinned** |
| Restoration core (unit model, plan, events, permitted states) | Design complete; characterization pending | Crash and restart behavior at nine points; oracle | RD-01…RD-08, RD-09…RD-17, RD-20, RD-25, RD-26 | 10, 11, 27 | Yes: controller and acceptance undecided |
| Restoration unknown outcome and drift | Design complete; characterization pending | Behavior of ack loss, early re-grant, external changes, undetectable limit | RD-10…RD-13, RD-16, RD-18, RD-19, RD-22, RD-27 | 23, 26 | Yes: policy undecided |
| Restoration command semantics and audit | Characterization pending | Atomicity, transaction compatibility, secret-free audit | RD-21, RD-23, RD-24 | 7, 26 | Yes |
| Oplog catalogue (F1, F2, F5, F6, F7) | Design complete; characterization pending | Record shapes per version; correlation | TS-09, TS-10, TS-13, TS-14, TS-15, TS-21, TS-24, TS-26 | 1 | **Yes: version unpinned** |
| Oplog prepared forms (F3, F4) | Design complete (defensive rules); characterization pending or not applicable | Whether inducible; `commitTimestamp` relation | TS-11, TS-12, TS-22, TS-27 | 28 | Yes |
| Oplog failure forms (F8, F9, F10) | Design complete; characterization pending | Stepdown, lag, rollover, confusion | TS-16…TS-20, TS-23 | 17 | Yes: FAILOVER and oplog needed |
| Oplog evidence on managed tiers | Execution blocked (UNVERIFIED) | Oplog and `replSetGetStatus` readable | TS-08, TS-25 | 8, 17 | Yes: tier INELIGIBLE unless accepted |
| Test dependencies (ST-PROXY, ST-FAILOVER, ST-OBS, oplog) | Design complete | Harness self-tests PASS | P-*, FO-*, OBS-*, SAFE-* | 3, 4, 5 | Yes: harness not authorized or built |
| Retained C-20 … C-27 areas | Design complete; characterization pending | As in Rev 2.1 | AZ, RD, WX, OBS, TS-01…08, WR, LW, D-07, WC | 6–20 | Yes |

---

# I. Sources consulted (documentation only; no infrastructure contacted)

Fetched through web search on 2026-12-01. Each entry gives the version context and **what it establishes — and what it does not**.

| ID | Source | Version context | Establishes | Does **not** establish |
|---|---|---|---|---|
| S-1 | Node.js driver API reference, `AbstractCursorOptions` and related option interfaces, https://mongodb.github.io/node-mongodb-native/5.0/interfaces/AbstractCursorOptions.html (the same `raw` text appears in the 5.5, 5.6, 6.9 and 6.10 reference pages) | Driver 5.0 to 6.10 reference pages | `batchSize` is "the number of documents to return in each response"; the `raw` option returns a Node.js `Buffer` allocated with `allocUnsafe` and the page advises cloning the bytes for long-lived use; `fieldsAsRaw`, `promoteBuffers` exist | Whether the reply was already buffered before the application sees a document; whether raw buffers are views onto a larger reply buffer; prefetch behavior; any byte limit |
| S-2 | MongoDB manual, `find` command, https://www.mongodb.com/docs/current/reference/command/find/ | "current" manual at fetch time (target version not pinned) | Default initial batch is the lesser of 101 documents or 16 MiB; `batchSize: 0`; `singleBatch`; `getMore` uses the originating `readConcern` | The exact limit on a future `getMore`, or behavior for a single document larger than the batch limit; behavior for a specific server version |
| S-3 | MongoDB manual, `cursor.batchSize()` (mongosh page, "upcoming" docs), https://www.mongodb.com/docs/upcoming/reference/method/cursor.batchsize/ | "upcoming" manual at fetch time | `batchSize` can enforce a **smaller** limit than 16 MiB but not a larger one; subsequent batches have a maximum of 16 MiB; in a sharded cluster `mongos` does not forward `batchSize` to shards and later `getMore` batches return up to 16 MiB regardless | Driver-level memory behavior (the page documents a shell method); any version-specific difference |
| S-4 | MongoDB server issue tickets SERVER-39439 (https://jira.mongodb.org/browse/SERVER-39439, fix version 4.1.9), SERVER-40675 (https://jira.mongodb.com/browse/SERVER-40675, fix version 4.1.11), SERVER-40677 (https://jira.mongodb.org/browse/SERVER-40677) | Server 4.1.x development series | **Design intent** at that time: a prepare entry (first as a `prepareTransaction` command entry with `lsid`, `txnNumber`, `prevOpTime`, later as an `applyOps` entry with `prepare` and without `partialTxn`); an `applyOps` entry without `partialTxn` indicates implicit commit of multiple `applyOps` entries | The format shipped in any released version, or in 5.x–8.x; it does not describe commit/abort records, field presence per version or topology |
| S-5 | MongoDB server source, `transaction_operations.h`, https://github.com/mongodb/mongo/blob/5c0652aac3cb161cb8d0bcf0d80cdbb084a74d0c/src/mongo/db/transaction/transaction_operations.h; `oplog_applier_utils.h`, https://github.com/mongodb/mongo/blob/master/src/mongo/db/repl/oplog_applier_utils.h | The commit named in the URL and `master` at fetch time | A transaction is represented by one or more `applyOps` oplog entries with assigned oplog slots, and slots are reserved for pre- and post-image entries; the oplog applier treats prepare/commit/abort commands as delimiters | The field list of any entry; any behavior of a specific released version |

**Claims with no documentation source in this revision** (labelled [K]/[H]/UNVERIFIED in the text and given tests): the driver's message assembly and prefetch behavior; whether the driver validates the reply length header; `$bsonSize` availability per version; the wire-level reply envelope; the shipped oplog formats and the presence of each field per version; whether partial entries are ever written before commit; whether prepared transactions occur on a replica set; user and role command atomicity; whether user-management commands can run in a transaction.

## Rev 2.3 sources (documentation only; no infrastructure contacted)

Fetched/consulted during the Rev 2.3 work. **URLs and version applicability must be re-verified at independent review**: the consulted pages were "current" manual pages at fetch time (2026-12; the exact manual version is not pinned), and no page was found to be version-pinned to the target. A citation is **not** proof that the Shanilo protocol is correct.

| ID | Source | Version context | Establishes | Does **not** establish |
|---|---|---|---|---|
| S-6 | MongoDB manual, Transactions and "Operations in transactions / restrictions": https://www.mongodb.com/docs/manual/core/transactions-operations/ | "current" (v8.0 text noted) | Multi-document transactions on ordinary collections; user-management/catalog-affecting commands (e.g. `createUser`-class) and writes to `admin`, `config`, `local` and `system.*` are not permitted in transactions | The exact list per server version; that no other command is excluded; any behavior of the Shanilo journal |
| S-7 | MongoDB manual, `killOp` https://www.mongodb.com/docs/manual/reference/command/killOp/ and `$currentOp` https://www.mongodb.com/docs/manual/reference/operator/aggregation/currentOp/ | "current" | `killOp` marks an operation and termination occurs at an interruption point; `$currentOp` reports `opid`, `lsid`, `effectiveUsers`, `comment`, `active`, `waitingForLock`; `allUsers` needs the `inprog` privilege | That a marked operation stops promptly; that absence in `$currentOp` proves nothing is in flight or in transit; per-tier availability. The `maxTimeMS` termination page (https://www.mongodb.com/docs/manual/tutorial/terminate-running-operations/) could **not** be retrieved: `maxTimeMS` claims stay **UNVERIFIED** [K] |
| S-8 | MongoDB manual, Retryable writes https://www.mongodb.com/docs/manual/core/retryable-writes/ | "current" | Retryable writes apply to single-document writes; a driver may retry; the page does not state "exactly once" | Behavior for control-plane commands; any guarantee for the Shanilo journal writes |
| S-9 | MongoDB manual, `invalidateUserCache` https://www.mongodb.com/docs/manual/reference/command/invalidateUserCache/ | "current" | Existence and purpose of the command for the user cache | Any effect of `dropUser`, role revocation or `invalidateUserCache` on **already-authenticated sessions** (not stated): UNVERIFIED, OW-10 |

**Claims with no documentation source in Rev 2.3** (labelled [K]/[H]/UNVERIFIED with tests): effect of credential fencing on existing sessions and in-flight commands (OW-10, OW-12); latency of operation termination (OW-13); which control-command errors imply "no effect" (UO-03); OOM-kill behavior of the target host, supervisor and Node (OM-01, OM-09, [K]); transaction abort timing when a session ends abruptly (OM-02).

*End of Revision 2.3.*


