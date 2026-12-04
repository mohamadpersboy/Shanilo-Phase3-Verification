# Phase 3 Characterization Test Plan — Revision 2.3 Change Report

Deliverable: `Phase3_Characterization_Test_Plan_Rev2.3.md`. Baseline: Rev 2.2 (unchanged, preserved). Rev 2.1 is also preserved.
Status: documentation and analysis only. **All tests and experiments are NOT RUN.**

## 1. Summary of C-31 / C-32 / C-33

**C-31 — Restoration Controller exclusive ownership and fencing.** Rev 2.2 said a second controller "gets a duplicate-key error and must stop". That stops only a controller that *inserts* the same intent id; one that *reads* the existing intent proceeds. Rev 2.3 separates three cases (legitimate restart, competing controller, revoked/superseded controller) and defines: an ownership record acquired by a single-document atomic compare-and-set with a monotonic fencing epoch; every journal write as an epoch-checked transaction; a new epoch and operator authorization at every restart; and evidence grades. **Key limit, stated:** user/role commands cannot run in a transaction (documented), so the server offers no atomic "apply only if epoch = N". The only proposed control-plane fence is credential fencing (per-epoch identity dropped by a fence officer, plus `$currentOp` drain evidence made after the fence). It is **UNVERIFIED**. If it cannot be established, restoration stays **BLOCKED** and is manual.

**C-32 — Unknown command outcome and safe retry/resume.** The Rev 2.2 rule allowing an automatic retry after `T_settle` plus a fresh read is withdrawn. Seven situations are distinguished (client timeout, disconnect, definitive success, definitive failure, unknown, terminal evidence, evidence a retry is safe). Evidence is graded authoritative vs suggestive. **A client timeout, an elapsed waiting period or silence is never proof of termination.** The delayed-command race is prevented only by the C-31 fence applied before the retry, a retry from a new epoch identity, and drain evidence observed after the fence. Default: `BLOCKED — COMMAND OUTCOME UNKNOWN`: no automatic retry, no automatic Resume, no blind overwrite. Manual reconciliation is defined.

**C-33 — S2 empirical memory results and OOM-kill recovery.** A/B/C separation is kept. Every memory measurement must carry profile/workload, boundary, kind (observed/calculated/estimated/guaranteed), whether driver/network buffering, deserialization/app copies and concurrency are included, and blind spots (rules R-M7…R-M12). An observed maximum is never a bound. OOM-kill consequences are tabulated for migration, restoration, ownership acquisition/transfer, journal/intent persistence and unknown-outcome commands. The plan states that a memory limit bounds a process only by killing it; no graceful fail-closed behavior is claimed, and a restart never authorizes recovery.

## 2. Exact sections changed

| Where | Change |
|---|---|
| Title, Conventions | Rev 2.3; new BLOCKED sub-labels; evidence grades; measurement kinds |
| §1.0 (new) | Rev 2.3 summary table; §1.1 relabelled "retained"; §18 range note |
| §8.1B (new), D-07m…D-07p, OM-01…OM-16 | C-33 |
| §11.3A.3 last sentence | Duplicate-key reclassified as a consistency check |
| §11.3A.5 unknown-outcome paragraph | `T_settle` retry removed; points to §11.3C |
| §11.3A.6 header | Restart alone authorizes nothing |
| RD-10 (recovery cell), RD-27(b) | Amended (b1/b2; no time-based retry) |
| §11.3B (new), OW-01…OW-24 | C-31 |
| §11.3C (new), UO-01…UO-22 | C-32 |
| §11.4 G9 | G11 added |
| §11.5 table | OW/UO row |
| §13.1 | Rev 2.3 repetition classes |
| §15 | Decision 23 amended; 29–34 added |
| §16 / Part E.3 | Items 11a–11c |
| §17 | NOT RUN statement extended |
| §18 | Title Rev 2.3; X-35…X-44; audit statement; traceability rows |
| Part B | B.3 (new) |
| Part D | OW/UO/OM/D-07m–p cards; RD-27 card |
| Part E | E-OW, E-UO, E-OM |
| Part F | Three risk rows |
| Part G/H/I | Rev 2.3 statement; Rev 2.3 readiness rows; sources S-6…S-9 |

## 3. Why each change was necessary

- §11.3A.3 / RD-27: duplicate-key insertion does not stop a controller that reads the intent; the sentence overstated exclusion.
- §11.3A.5 / decision 23: a waiting period cannot prove that a delayed command is gone; a retry could race it.
- §11.3B: ownership metadata without write-time fencing does not stop a stale writer; the control plane cannot be fenced atomically, so the limit had to be declared.
- §11.3C: timeouts and silence had no defined treatment beyond "unknown"; the evidence ranking and the manual path were missing.
- §8.1B: "measured envelope" could be read as a limit; an OOM kill is abrupt and the plan said nothing about what survives it.

## 4. How C-20 … C-30 were preserved

No section, ID or rule of C-20…C-30 was deleted. Only these existing items were modified, each by the smallest change: §11.3A.3 last sentence, §11.3A.5 unknown-outcome paragraph, §11.3A.6 header, RD-10 recovery cell, RD-27, decision 23, §15 intro, §17, Parts G/H headings. C-20 (authorization slot/lane CAS) is untouched; C-21 (no blind overwrite) and RD-07 are reinforced; C-24 commit-status rules are referenced by OM-02/OM-03; C-28 (A/B/C) is kept and extended; C-29 events, plan and permitted-state table are untouched; C-30 catalogue and TS-01…TS-27 are untouched. Full row list: Part B.3.

## 5. Audit results (twelve areas)

Areas searched: executive summary, §3, §8, §10, §11, §12, §13, §14, §15–§17, Parts B–H, test tables, eligibility rules. Findings and fixes are X-35…X-44 in §18. None of the following statements remains: duplicate-intent insertion alone guarantees exclusive ownership; a client timeout proves termination; a waiting period alone makes retry safe; an observed maximum is a hard bound; OOM kill equals graceful shutdown; a process restart authorizes recovery; ownership metadata without write-time fencing prevents stale writes. Remaining occurrences of `T_settle` appear only as historical text or as an explicit prohibition. A text search of the Rev 2.3 file was done with the Grep tool; I did **not** run a full mechanical duplicate-ID check this time (no shell command was permitted beyond the one `cp`), so ID uniqueness for the new families was checked only by searching for the new prefixes (OW-, UO-, OM-), which had no prior use. The `E-OW`, `E-UO`, `E-OM` names avoid the existing test rows E-12/E-13. Source ids S-6…S-9 share numbers with the initialization-scenario table S-6…S-9 (a different namespace, as with S-1…S-5 already in Rev 2.2).

## 6. New or modified tests

New (all NOT RUN): OW-01…OW-24 (24), UO-01…UO-22 (22), OM-01…OM-16 (16), D-07m, D-07n, D-07o, D-07p. Modified: RD-10 (recovery cell), RD-27 (split b1/b2; references OW tests). No ID removed.

## 7. Owner decisions still required

Amended: **23** (operator-only default; a time-only retry is not an option). New: **29** fence officer and per-epoch identity; **30** takeover authorization; **31** whether any automatic retry/resume is ever allowed; **32** memory/OOM policy and supervisor policy; **33** acceptance of manual reconciliation; **34** acceptance of the journal-only-fence residual risk. Decisions 1–28 remain open as recorded in Rev 2.2 (notably 1, 3, 4, 21, 22, 24, 26, 27, 28).

## 8. Unverified claims

- Effect of credential fencing (dropUser / role revocation) on already-authenticated sessions and in-flight commands (S-9 and the transactions page do not say) — OW-10, OW-12.
- Whether `killOp` stops non-interruptible phases promptly — OW-13 (documentation: marks only).
- Which control-command errors imply "no effect" — UO-03.
- `maxTimeMS` behavior for these commands: the page could not be retrieved; [K].
- Failure mode of an epoch-check conflict (write conflict vs validation) — OW-05, OW-06.
- OOM behavior of the target host, supervisor and Node heap-limit abort; transaction abort timing after an abrupt session end — OM-01, OM-02, OM-09 ([K]).
- Exact per-version list of commands excluded from transactions.
- The consulted pages were "current" manual pages; URLs and versions must be re-verified at review. A citation is not proof that the Shanilo protocol is correct. Rev 2.2 unverified items (driver buffering, `$bsonSize`, oplog formats, etc.) remain.

## 9. Final readiness assessment

| Dimension | Assessment |
|---|---|
| Documentation completeness | Complete for C-31…C-33 at design level; consulted sources need re-verification |
| Technical design completeness | Journal-side ownership/fencing: complete. Control-plane fencing: **incomplete by nature** (no server primitive); a hypothesis plus an explicit BLOCKED. Unknown-outcome and OOM recovery: complete as BLOCKED/manual paths |
| Test-plan completeness | OW/UO/OM/D-07m–p specified; none run |
| Restoration-ownership safety | **Not established.** Journal writes can be fenced; user/role commands cannot be, so automatic restoration is INELIGIBLE (E-OW) until credential fencing is characterized and decisions 29/34 recorded |
| Unknown-outcome-recovery safety | Safe by default (BLOCKED, manual); any automatic retry is ineligible until fence and drain evidence are characterized |
| Memory/OOM recovery completeness | Classification and phase table complete; no empirical evidence; no bound claimed |
| External-evidence completeness | Partial: four documentation sources; several claims UNVERIFIED/[K]; one page not retrievable |
| Outstanding Owner decisions | Open: 1–34 as listed (29–34 new) |

**Conclusion: READY FOR OWNER REVIEW.** This is a statement about the *documents*: every ambiguity named in C-31…C-33 is now handled either by a defined mechanism or by an explicit BLOCKED default, and no section claims more than the evidence allows. The control-plane fencing gap is **not a hidden design blocker**: it is declared, restoration automation is INELIGIBLE by default, and the manual path is the specified outcome. If the Owner requires *automatic* restoration, the answer today is **NOT READY — DESIGN BLOCKERS REMAIN** (control-plane fencing unproven). This does not authorize test execution; execution needs separate, explicit approval.

## 9A. Final C-31 amendment (narrow, applied in place; no Rev 2.4)

**What changed (plan):** new §11.3B.4A (six distinct levels: new connections; revoking an authenticated identity; existing sessions; an executing operation; a delayed submitted command; proof that the old controller cannot modify state), the Case A/Case B decision rule, and three separate decisions D1–D3. F-5, §11.3B.5, §11.3C.2 and §11.3C.5 were downgraded from "authoritative" to **conditional (profile-specific, empirical, not a documented guarantee)** for the control plane. OW-10, OW-12, OW-13 received level references, prerequisites and result-interpretation limits. E-OW, E-UO, the Part H control-plane row, decisions 23/31/34 wording and Part B.3 were aligned. No test ID, decision number or C-20…C-30, C-32, C-33 rule was changed.

**Findings.** (1) Journal-side stale-controller exclusion: **proven by design, characterization pending** (Case A). (2) Control-plane stale-controller exclusion: **unverified; at best conditional**. The consulted documentation gives no guarantee for levels 2, 3, 5 and 6; `killOp` only marks; `$currentOp` absence, an ok reply, elapsed time or credential revocation alone are not proof. (3) **Automatic Restoration: INELIGIBLE/BLOCKED (Case B)**; manual reconciliation or an explicitly authorized recovery procedure; journal and intents preserved; no blind overwrite, automatic Resume or unsafe retry. (4) **Controlled characterization testing is sufficiently specified** to proceed once separately authorized; this limitation does not exclude it. (5) Tests with a missing prerequisite stay NOT RUN (prerequisite missing): OW-12 (needs ST-PROXY, decision 5), OW-13 (needs an inducible non-interruptible phase, else NOT APPLICABLE), OW-16 (needs a tier allowing per-epoch users). (6) **Genuine remaining blocker:** only for automatic Restoration (permanent unless MongoDB documents a suitable guarantee); the general execution prerequisites (separate authorization; decisions 1, 3, 4, 5, 21) still apply to testing.

The readiness conclusion in §9 is unchanged: READY FOR OWNER REVIEW (documents), with automatic Restoration ineligible. No tests or experiments were run; no shell command was used.

## 10. Safety declaration

All tests and experiments are **NOT RUN**. No MongoDB, Atlas, VPS, production or other environment was contacted. No repository file or Git/GitHub resource was read or modified. No configuration, dependency, environment variable or infrastructure was changed. No code (migration runner, restoration controller, index manager) was implemented. Only public documentation pages were read. The single shell command used was the one `cp` of the Rev 2.2 documentation file, which the Owner explicitly permitted as a limited exception; no other command was run. No test is claimed to have passed. **Test execution has NOT been authorized.**
