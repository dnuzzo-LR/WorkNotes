# #5925 MGNE Invalid-TID RT Handling — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Stop a stalled Infinera DTNx RT from triggering repeated MGNE LAN resets, by giving a slow RT login a bounded grace window (new `RTLOGINGRACE` tunable) during which the MGNE is not pinged-to-reset, and by disabling an RT that returns Invalid TID so it stops re-triggering the cycle.

**Architecture:** Three coordinated changes applied identically to the two LAN daemons — classic `lanalive.c` (one GNE per process) and the newer `tl1land.cpp` (multi-session). (1) A new `RTLOGINGRACE=<secs>` tunable, default 0 = off. (2) While an RT under an MGNE has its login outstanding and is within the grace window — tracked by a dedicated per-RT "login-outstanding-since" anchor — suppress the RT-login give-up AND the MGNE ping-timeout → LAN-reset. (3) Force-disable an RT whose `ACT-USER` returns IITA, bypassing the global `AUTO_DISABLE` gate but keeping the backup/SWDL safety guards.

**Tech Stack:** C (lanalive) and C++ (tl1land) under Lucent/AT&T **nmake**; netFLEX SDI subsystem (`cnc/sdi/src`).

**Spec:** `~/WorkNotes/designs/2026-12-09-5925-mgne-invalid-tid-rt-design.md`

## Global Constraints

- **Default-off = zero behavior change.** With `RTLOGINGRACE=0` (the default) every code path must be byte-for-byte equivalent to today. This is the single most important constraint and every task's verification includes it.
- **Both daemons, identical semantics:** `lanalive` and `tl1land` must behave the same.
- **gcc 4.8.5 baseline** (RHEL7) through gcc 11 (RHEL9). No C++ features newer than C++11 in tl1land; C89/C99-compatible in lanalive. Must compile on all three.
- **nmake** build. Executor MUST export `BASE=$(git rev-parse --show-toplevel)` and `VPATH=$BASE` for this worktree before any build, and run the SDI 64-bit setup (`L64_SETUP=1`) per the `nmake-build` skill. Products: `lanalive`, `tl1land` under `3b2/bin`.
- **Grace anchor is process-local, not a `frame_link` field** — adding to the shared-memory `frame_link` struct would change shm layout for all consumers. lanalive: a `calloc(NeAvail)` array like `IitaLastSent` (`lanalive.c:156`); tl1land: a `std::unordered_map<int,time_t>` owned by `Tl1Session`.
- **Scope the grace behavior to Generic TL1** (`IS_GENERIC_TL1(frm_dtype(rt))`, `include/dtype.h:119`) so other NE families are untouched even when the tunable is set.
- **Doxygen** `/** */` headers on every new function (`@brief`/`@param`/`@return`), per project rules.
- **Naming:** new tunable keyword `RTLOGINGRACE`; lanalive global `RtLoginGrace`; tl1land field `rtLoginGrace`; macro `RT_LOGIN_GRACE_MAX`.

## Testing model

These daemons have **no unit-test framework**. Per-task verification is therefore:
1. **Compiles clean** under nmake on the baseline (the hard gate for every task).
2. **Default-off equivalence** — read the diff and confirm every new branch is guarded by `RtLoginGrace > 0` (or the IITA case), so `=0` is unchanged.
3. **Behavior** — confirmed via TRACE assertions in a simulated-NE run in the final integration task (Task 8), using a TL1 NE simulator configured to (a) stall an RT login for > the normal `WaitForLogin` then (b) return `DENY ... IITA`. Where a task can be checked in isolation with a trace, its steps say so.

Because there is no `pytest`-style red/green, each task's "failing test" is the **named behavioral assertion + the build/trace command that would expose its absence**; the "pass" is that command after implementing.

## Review Focus

- **`RTLOGINGRACE=0` default** — the untouched path. Every task: new logic must be behind `RtLoginGrace > 0`. (Covered by every task's step 2.)
- **Grace expiry still resets a truly dead MGNE** — once `now - anchor >= RtLoginGrace`, the suppression must stop and the normal ping-reset must fire. (Tasks 2 and 5, explicit "after grace" assertion.)
- **Non-Generic-TL1 NEs unaffected even with the tunable set** — the grace path is gated by `IS_GENERIC_TL1`. (Tasks 2 and 5.)
- **Protect slot (`ProtectIndex`/slot 1)** — anchor and predicate must be per-slot-correct so a protect-slot login doesn't falsely suppress, and a reconnect doesn't leave a stale anchor. (Tasks 2 and 5.)
- **Force-disable still blocked during cpymem backup / software download** — the "unconditional" IITA disable must keep the BACKUP/SWDL guards and must NOT trigger the `DisableSOC` `exit_lan`. (Tasks 3 and 6.)

---

### Task 1: lanalive — `RTLOGINGRACE` tunable + clamp

**Files:**
- Modify: `include/comm_tunable.h` (add `RT_LOGIN_GRACE_MAX`)
- Modify: `cnc/sdi/src/comm_tunable_s.c` (global + parse near `:323` `GNERTLOGINGAP`)
- Modify: `cnc/sdi/src/lanalive.c` (add `extern int RtLoginGrace;` near `:158`)

**Interfaces:**
- Produces: `int RtLoginGrace` (seconds; 0 = off), parsed from `RTLOGINGRACE=<secs>`, clamped to `[0, RT_LOGIN_GRACE_MAX]`. `#define RT_LOGIN_GRACE_MAX 900`.

- [ ] **Step 1: Assertion** — a `.ping`/comm_tunable line `RTLOGINGRACE=420` sets `RtLoginGrace=420`; `RTLOGINGRACE=99999` clamps to `900`; absent keyword leaves it `0`.
- [ ] **Step 2: Build-fails check** — `grep -n RtLoginGrace cnc/sdi/src/comm_tunable_s.c` returns nothing yet.
- [ ] **Step 3: Implement** — add `#define RT_LOGIN_GRACE_MAX 900` to `comm_tunable.h`; add `int RtLoginGrace = 0;` to `comm_tunable_s.c`; add an `else if (sscanf(buf, "RTLOGINGRACE=%d", &RtLoginGrace))` arm next to the `GNERTLOGINGAP` arm, clamping `>RT_LOGIN_GRACE_MAX` to the max and `<0` to 0, with a `TRACE(D2, ...)`. Add `extern int RtLoginGrace;` to `lanalive.c`. Add `RtLoginGrace` to the STARTING banner (`lan.c:625` / `lan_s.c:569` arg lists) if trivial; otherwise skip. Doxygen not needed (data + inline parse).
- [ ] **Step 4: Build** — nmake `lanalive`; confirm clean compile.
- [ ] **Step 5: Commit** — `#5925 lanalive: add RTLOGINGRACE comm tunable`.

---

### Task 2: lanalive — grace suppression (anchor + extend RT-login wait + suppress MGNE reset)

**Files:**
- Modify: `cnc/sdi/src/lanalive.c` — anchor storage + helpers near `:156`; RT-login give-up at `:1204-1248`; the RT `LAN_LOGGING_IN` set site (`:8470-8471`); the ping-reset site at `:512-523`.

**Interfaces:**
- Consumes: `RtLoginGrace` (Task 1).
- Produces:
  - `static time_t *RtGraceStart;` (calloc(NeAvail) on first use).
  - `static void rt_grace_mark(int rt);` — stamp `RtGraceStart[rt]=now` when an RT's login first goes outstanding.
  - `static int rt_login_outstanding_in_grace(int gne);` — TRUE if some RT in `Frm[gne].cgrp_list` has `LAN_LOGGING_IN` set and `now - RtGraceStart[rt] < RtLoginGrace`; always FALSE when `RtLoginGrace <= 0`.

- [ ] **Step 1: Assertions** —
  (a) *Extend wait:* a Generic-TL1 RT with `RtLoginGrace=420` that has not answered stays in `LAN_LOGGING_IN` past `WaitForLogin` (no `TIME_OUT_LOGIN`) until 420s elapse, then times out normally.
  (b) *Suppress reset:* while such an RT is outstanding, the GNE ping-timeout path does **not** call `send_exit()`.
  (c) *Bounded:* once `now - RtGraceStart[rt] >= 420`, both the wait and the suppression stop (normal reset resumes).
  (d) *Default-off / non-generic:* with `RtLoginGrace=0`, or a non-Generic-TL1 RT, behavior is unchanged.
- [ ] **Step 2: Build-fails check** — `grep -n rt_login_outstanding_in_grace cnc/sdi/src/lanalive.c` returns nothing.
- [ ] **Step 3: Implement anchor + helpers** — add `RtGraceStart` (lazy calloc like `IitaLastSent`), `rt_grace_mark()`, `rt_login_outstanding_in_grace()` with Doxygen. Call `rt_grace_mark(node)` at `:8471` only when `LAN_LOGGING_IN` was not already set (fresh episode). Iterate RTs with the `for (node = Frm[gne].cgrp_list; node > 0; node = Frm[node].cgrp_list)` idiom (cf. `:8501`).
- [ ] **Step 4: Implement extend-wait (2a)** — at `:1208`, replace the `WaitForLogin` threshold with `int rtwait = (RtLoginGrace > 0 && IS_GENERIC_TL1(frm_dtype(rt_index))) ? RtLoginGrace : WaitForLogin;` and test `ntime < rtwait`. (During a stall `ntime = now - acc_time` grows because no frames arrive.)
- [ ] **Step 5: Implement suppress-reset (2b)** — at `:512`, before `LinkDownReason = PING_FAILED; ... send_exit();`, add `if (RtLoginGrace > 0 && rt_login_outstanding_in_grace(gne)) { reset ping_tries (set_frmlnk_ping_tries_1/2 to 0) and SKIP the reset; }`. *Best-effort:* if a single clean GNE ping-send gate is found, also defer the send by pushing `acc_time` forward (`PingPauseSecs` pattern); if not, the reset-site gate alone is sufficient — note which was done.
- [ ] **Step 6: Build** — nmake `lanalive`, clean compile.
- [ ] **Step 7: Default-off review** — confirm each new branch is guarded by `RtLoginGrace > 0`; diff shows no change when 0.
- [ ] **Step 8: Commit** — `#5925 lanalive: grace window — extend RT login wait, suppress MGNE reset`.

---

### Task 3: lanalive — force-disable RT on Invalid TID (Part 3)

**Files:**
- Modify: `cnc/sdi/src/lanalive.c` — IITA-on-RT handling at `:2272-2278`; new force-disable helper near `set_auto_disable_ne` (`:10281`).

**Interfaces:**
- Produces: `void force_auto_disable_ne(int neid, struct frame_link *fptr);` — disables `neid` (`DISABLE_PRIMARY_NEID` + `AUTO_DISABLE_PRIMARY_NEID`) regardless of `AutoDisable`, keeping the cpymem (`BACKUP_ALLOWED && cpymem_inprogress`) and SWDL (`SWDL_ALLOWED && (apply_running||revert_running)`) guards and the already-disabled short-circuit, firing the visible-disable notifications (`tell_master2` / `register_auto_disabled_ne` as `set_auto_disable_ne` does), and **never** calling `exit_lan`/`DisableSOC`.

- [ ] **Step 1: Assertions** —
  (a) An RT `ACT-USER` DENY with `IITA` + `ZT` ctag disables that RT even when `AUTO_DISABLE=0`.
  (b) The quote-TID retry at `:2256` still runs first (one retry before disable).
  (c) cpymem/SWDL in progress ⇒ no disable (guard honored).
  (d) The lan process does **not** exit as a side effect.
- [ ] **Step 2: Build-fails check** — `grep -n force_auto_disable_ne cnc/sdi/src/lanalive.c` returns nothing.
- [ ] **Step 3: Implement helper** — add `force_auto_disable_ne()` (Doxygen) mirroring the `AUTO_DISABLE_NE` branch of `set_auto_disable_ne` (`:10316-10349`) minus the two `!AutoDisable` returns and minus the `DisableSOC` exit block (`:10350-10355`).
- [ ] **Step 4: Wire it in** — at `:2276`, replace `if (auto_disable_ne(lneid, ...)) set_auto_disable_ne(...)` with a call to `force_auto_disable_ne(lneid, &Frm[lneid])` for the IITA-on-RT (`ZT` ctag) path. Keep the existing quote-TID retry ahead of it unchanged.
- [ ] **Step 5: Build** — nmake `lanalive`, clean compile.
- [ ] **Step 6: Commit** — `#5925 lanalive: force-disable RT on Invalid TID (IITA)`.

---

### Task 4: tl1land — `RTLOGINGRACE` tunable

**Files:**
- Modify: `cnc/sdi/src/tl1land.cpp` — `Tl1SessionTunables` struct (`:324-378`); `init_session_tunables()` (`:2906-2942`); `load_comm_tunes_session()` (near the `GNERTLOGINGAP` parse `:3049`).

**Interfaces:**
- Produces: `int Tl1SessionTunables::rtLoginGrace` (0 = off), parsed from `RTLOGINGRACE=<secs>`, clamped `[0, RT_LOGIN_GRACE_MAX]` (reuse the `comm_tunable.h` macro).

- [ ] **Step 1: Assertion** — a session `.ping` with `RTLOGINGRACE=420` yields `sess.tunables.rtLoginGrace == 420`; absent ⇒ 0; `99999` ⇒ 900.
- [ ] **Step 2: Build-fails check** — `grep -n rtLoginGrace cnc/sdi/src/tl1land.cpp` returns nothing.
- [ ] **Step 3: Implement** — add `int rtLoginGrace;` to the struct; `t.rtLoginGrace = 0;` in `init_session_tunables()`; an `else if (sscanf(buf, "RTLOGINGRACE=%d", &t.rtLoginGrace))` arm with clamp in `load_comm_tunes_session()`.
- [ ] **Step 4: Build** — nmake `tl1land`, clean compile.
- [ ] **Step 5: Commit** — `#5925 tl1land: add RTLOGINGRACE tunable`.

---

### Task 5: tl1land — grace suppression (anchor + hold RT login + suppress GNE ping/reset)

**Files:**
- Modify: `cnc/sdi/src/tl1land.cpp` — `Tl1Session` struct (anchor map, near `:457`); `tl1_set_logging_in`/`tl1_clear_logging_in` (`:7367-7380`); `tl1_lan_login` RT-set site (`:4784`); `tl1_rt_login` give-up (`:7507-7523`); `ring_tick` GNE ping (`:7947-7961`); `tl1_ping_timeout` GNE branch (`:7899-7903`).

**Interfaces:**
- Consumes: `rtLoginGrace` (Task 4).
- Produces:
  - `std::unordered_map<int,time_t> Tl1Session::rtGraceStart;`
  - `bool tl1_rt_login_outstanding_in_grace(Tl1Session& sess, time_t now);` — TRUE if some RT under this session's GNE (reuse the `ring_tick` RT filter: `COMMID==sess.commid`, `GNE_NODE==gne`, `!disable`) has `TL1_LAN_LOGGING_IN` set and `now - rtGraceStart[rt] < sess.tunables.rtLoginGrace`; FALSE when `rtLoginGrace <= 0`.

- [ ] **Step 1: Assertions** —
  (a) *Hold login:* a Generic-TL1 RT with `rtLoginGrace=420` that hasn't answered keeps `TL1_LAN_LOGGING_IN` and is **not** re-sent/counted toward the `loginTrys` cap until 420s elapse.
  (b) *Suppress GNE reset:* while such an RT is outstanding, `tl1_ping_timeout(... isGne=true)` does **not** call `disconnect_session(PING_FAILED)` (returns retry instead), and `ring_tick` skips the GNE ping send.
  (c) *Bounded:* after 420s the predicate is false → normal give-up and normal GNE reset resume.
  (d) *Default-off / non-generic:* `rtLoginGrace=0` or non-Generic-TL1 ⇒ unchanged.
- [ ] **Step 2: Build-fails check** — `grep -n tl1_rt_login_outstanding_in_grace cnc/sdi/src/tl1land.cpp` returns nothing.
- [ ] **Step 3: Implement anchor** — add `rtGraceStart` to `Tl1Session`; in `tl1_set_logging_in` (RT, `:7371`) stamp `sess.rtGraceStart[neid]=now` only on a fresh clear→set; in `tl1_clear_logging_in` (`:7376`) erase the entry. Add `tl1_rt_login_outstanding_in_grace()` with Doxygen.
- [ ] **Step 4: Hold RT login (2a)** — in `tl1_rt_login` (`:7515`), when `rtLoginGrace > 0 && IS_GENERIC_TL1(frm_dtype(rt))` and the RT is already `TL1_LAN_LOGGING_IN` within grace, `return true` **before** the `login_trys` cap/auto-disable and before re-sending (so trys don't accumulate and no premature auto-disable). Pass `now` is already available.
- [ ] **Step 5: Suppress GNE ping/reset (2b)** — in `tl1_ping_timeout` (`:7899`, `isGne` branch) return the retry outcome (`tl1_set_acc_time(fp,node,pi,0); return 1;`) instead of `disconnect_session(...)` when `tl1_rt_login_outstanding_in_grace(sess, now)`; in `ring_tick` (`:7947-7961`) skip the GNE ping send under the same predicate.
- [ ] **Step 6: Build** — nmake `tl1land`, clean compile.
- [ ] **Step 7: Default-off review** — every new branch guarded by `rtLoginGrace > 0`.
- [ ] **Step 8: Commit** — `#5925 tl1land: grace window — hold RT login, suppress GNE reset`.

---

### Task 6: tl1land — force-disable RT on Invalid TID (Part 3)

**Files:**
- Modify: `cnc/sdi/src/tl1land.cpp` — `tl1_handle_bad_tid_deny` (`:4584`); `tl1_auto_disable_ne`/`tl1_set_auto_disable_ne` (`:4066`, `:4169`) add a force path.

**Interfaces:**
- Produces: a force disable — either `tl1_set_auto_disable_ne(sess, neid, /*force=*/true)` or a `tl1_force_auto_disable_ne(sess, neid)` wrapper — that bypasses both `!autoDisable` gates, keeps the BACKUP/SWDL guards, fires the normal visible-disable side effects, and does not exit the daemon.

- [ ] **Step 1: Assertions** — mirror Task 3 (a)-(d) for tl1land: IITA+ZT disables with `AUTO_DISABLE=0`; quote-TID retry first; cpymem/SWDL guard honored; daemon stays up. Note `tl1_handle_bad_tid_deny` already runs first in `tl1_send_to_screen` (`:5856`), so the DENY reaches this path.
- [ ] **Step 2: Build-fails check** — confirm current `tl1_auto_disable_ne` returns false when `!autoDisable` (the gate to bypass).
- [ ] **Step 3: Implement force path** — add a `force` parameter (default false) threaded through `tl1_auto_disable_ne` and `tl1_set_auto_disable_ne` that skips the `!autoDisable` early-returns while preserving the BACKUP/SWDL guards; Doxygen updated.
- [ ] **Step 4: Wire it in** — in `tl1_handle_bad_tid_deny` (`:4584`), call the force path for the IITA-on-RT (`ZT`) case; keep the quote-TID retry at `:4573` ahead of it.
- [ ] **Step 5: Build** — nmake `tl1land`, clean compile.
- [ ] **Step 6: Commit** — `#5925 tl1land: force-disable RT on Invalid TID (IITA)`.

---

### Task 7: Documentation + sample config

**Files:**
- Modify: the shipped comm-tunable/`.ping` sample and any tunable reference doc (locate via `grep -rln "GNERTLOGINGAP" --include=*.ping --include=*.txt --include=*.md .` and the `def.lan.ping`/`def.snc.ping` defaults tl1land reads).

**Interfaces:** none (docs only).

- [ ] **Step 1: Locate** the files that document/ship `GNERTLOGINGAP` / `AUTO_DISABLE`.
- [ ] **Step 2: Implement** — document `RTLOGINGRACE=<secs>` (default 0 = off; purpose: max seconds to hold a Generic-TL1 RT login and suppress the MGNE reset while it is outstanding; clamp 900) alongside the existing tunables; add a commented sample line.
- [ ] **Step 3: Commit** — `#5925 docs: document RTLOGINGRACE tunable`.

---

### Task 8: Integration validation (simulated NE)

**Files:** none (validation only; capture findings in the PR body / a run log).

**Interfaces:** Consumes the built `lanalive` and `tl1land`.

- [ ] **Step 1:** Stand up a TL1 NE simulator (atas / clansim / the project's TL1 sim) modeling an MGNE with ≥2 RTs, one configured to (a) not answer an `ACT-USER` for longer than `WaitForLogin` but shorter than `RTLOGINGRACE`, then (b) reply `DENY ... IITA` with the `ZT` ctag.
- [ ] **Step 2:** With `RTLOGINGRACE=420`, run against `lanalive`. Assert from TRACE: no `send_exit()` / LAN reset while the RT login is outstanding; the healthy RT and MGNE stay up; on the IITA, the bad RT is disabled and stays disabled; `RTLOGINGRACE=0` run shows the old reset-loop behavior (regression baseline).
- [ ] **Step 3:** Repeat Step 2 against `tl1land` (TL1LAND system_define on, NE in a tl1land range); assert the same outcomes (no `disconnect_session(PING_FAILED)` during grace; RT disabled on IITA).
- [ ] **Step 4:** Record results; file any gaps as follow-up. Commit the run log if kept in-repo, else attach to the PR.

---

## Self-review notes

- **Spec coverage:** tunable (T1/T4) ↔ spec §1; grace extend+suppress (T2/T5) ↔ spec Part 2a/2b (ticket #1+#2); force-disable (T3/T6) ↔ spec Part 3 (ticket #3); docs (T7); validation (T8) ↔ spec Risks. Both-daemon constraint ↔ T1-3 (lanalive) + T4-6 (tl1land).
- **Review Focus coverage:** default-off (every task step 2/7); grace-expiry reset (T2 §1c, T5 §1c); non-generic untouched (T2/T5 §1d); protect slot (anchor is per-`ProtectIndex`/slot — verify in T2/T5); cpymem/SWDL + no-exit (T3/T6 §1c-d).
- **Type consistency:** `rt_login_outstanding_in_grace(int gne)` (lanalive) / `tl1_rt_login_outstanding_in_grace(Tl1Session&, time_t)` (tl1land); anchor `RtGraceStart[]` (lanalive) / `rtGraceStart` map (tl1land); `RtLoginGrace` (global) / `rtLoginGrace` (field); `RT_LOGIN_GRACE_MAX` shared macro — used consistently across tasks.
