# Issue #5925 — Problem RT stalls the MGNE, triggering repeated LAN resets

**Status:** design, pending approval
**Date:** 2026-12-09
**Customer:** Lumen · **NE:** Infinera DTNx · **netype:** 51 (Generic TL1)
**Milestone:** 5.5.0
**Worktree/branch:** `5925-mgne-invalid-tid-rt` / `worktree-5925-mgne-invalid-tid-rt`

## Intent and why

An Infinera DTNx controller card flakes out randomly. When it does, the RT (remote
terminal) under an MGNE stops responding for **4–7 minutes**, then finally answers a
login with `INPUT, INVALID TARGET IDENTIFIER` (TL1 error code **IITA**).

The MGNE is **single-threaded** — it processes one command at a time. While it waits
for the stalled RT's `ACT-USER` reply, it cannot answer netFLEX's periodic `RTRV-HDR`
"ping." Today netFLEX treats those unanswered pings as a dead MGNE: after
`PingRetries` timeouts it resets the whole LAN connection (`CANC-USER` to every RT,
disconnect, reconnect). The reset loop repeats every time the bad RT is re-acquired,
destabilizing a healthy MGNE and all its *other* RTs because of one faulty RT.

The fix lets a slow RT login run to completion so the MGNE is never falsely declared
dead, and permanently sidelines the faulty RT (until the customer fixes it) so it
stops re-triggering the cycle.

## Goals

1. **Don't reset a busy-but-healthy MGNE.** While an RT under an MGNE is mid-`ACT-USER`,
   suppress the MGNE ping-timeout → LAN-reset for up to a bounded grace window.
2. **Give the RT login its full response window** (the "7 minutes"), controlled by a
   new tunable rather than a hardcoded value.
3. **Disable an RT that returns Invalid TID** so it stops stalling the MGNE; it stays
   disabled until the customer re-enables it.
4. Apply the fix to **both** LAN implementations: classic `lanalive.c` and the newer
   multi-session `tl1land.cpp`.

## Non-goals

- Changing the ping cadence, retry count, or LAN-reset sequence for the normal case.
- Making the MGNE multi-threaded or pipelining commands to it (vendor behavior).
- Auto re-enabling the RT. Re-enable is a manual customer action (leave `AUTO_ENABLE` off).
- Touching the c-tree ADP database from the LAN process (explicitly forbidden, see
  `iita_request_neighbor_adp` comment, `lanalive.c:2120`).

## Anti-goals (would make this a failure)

- Masking a **genuinely dead MGNE** forever. The suppression MUST be bounded by the
  grace window so a truly hung MGNE still eventually resets.
- Disabling the **wrong** NE (e.g. the MGNE, or an RT whose TID merely needs quoting).
  The existing quote-TID retry must run first; only a confirmed IITA on an RT disables it.
- Regressing non-DTNx Generic TL1 NEs: with the new tunable at its default (0 = off),
  behavior is byte-for-byte unchanged.

## Constraints

- **Both daemons.** `tl1land` replaces per-NE `lan.c`/`lanalive.c` when the `TL1LAND`
  system_define is on and the NE is in a tl1land range (`lan.c:750-755`,
  `using_tl1land()`). Lumen prod today (53.0.32) runs classic lanalive, but 5.5.0 may
  run tl1land, so both must behave identically.
- **gcc 4.8.5 baseline** (RHEL7) through gcc 11 (RHEL9). lanalive is C; tl1land is C++.
- **nmake** build system. Products: `lanalive` and `tl1land` under `3b2/bin`.
- `lanalive` is **one GNE per process** (file-static per-GNE state is safe — see the
  `project_sdi_one_gne_per_process` note). `tl1land` is **multi-session** (many GNEs
  per process) — per-GNE state must live in the `Tl1Session` struct, never file-static.

## Approaches considered

### The grace-window (chosen: Option A — single bounded tunable)

- **(A) One grace-window tunable** — `RTLOGINGRACE=<secs>` (default 0 = off; Lumen ~420).
  While any RT under the MGNE is in the logging-in state, suppress the MGNE
  ping-timeout → reset for up to that many seconds measured from when the RT login was
  sent. Past the window, today's reset behavior resumes. **One knob; bounded, so a dead
  MGNE still resets.** *Chosen.*
- **(B) Two knobs** — separate RT-login-response wait and a ping-suppression enable.
  More flexible, more config surface, no benefit here. Rejected.

### Suppress the *ping send* vs. suppress only the *reset* (builder's-call, decided here)

The ticket says "stop sending pings." Two implementations:
- Suppress only the **reset decision** — keep sending pings, just don't count their
  timeouts toward a reset while in grace. Simplest diff, but piles up unanswered pings
  and log noise against a GNE we already know is busy.
- Suppress the **ping itself** during grace (don't send `RTRV-HDR`), AND don't let an
  already-outstanding ping's timeout trigger the reset. Matches the ticket's wording,
  avoids noise, and still resumes normally when grace expires.

**Decision: suppress the ping send during the grace window and gate the reset.**
Reuses the existing access-time-deferral pattern (`PingPauseSecs`, which already pushes
`acc_time` forward to skip a ping — `lanalive.c:1334` et al.). Reasoning: the MGNE
provably won't answer while the RT login is outstanding, so sending is wasted and noisy.

### Disable-on-Invalid-TID (chosen: unconditional for the IITA case)

The IITA→disable path already exists in both files but is gated by the global
`AUTO_DISABLE` tunable, which would disable *all* NEs on login failure — too broad for
Lumen. **Decision: for the IITA-on-RT case specifically, disable the RT regardless of
`AUTO_DISABLE`**, while keeping the existing safety guards (no disable during cpymem
backup or software download) and the quote-TID retry that runs first.

## The design

### 1. New tunable: `RTLOGINGRACE`

- **Keyword:** `RTLOGINGRACE=<seconds>` in the comm_tunable / `.ping` config.
- **Default:** `0` → feature off, zero behavior change.
- **Meaning:** max seconds to (a) stop pinging an MGNE and (b) suppress its
  ping-timeout → LAN-reset, while an RT under that MGNE is logging in. Measured from the
  RT-login-sent time.
- **lanalive:** add `int RtLoginGrace = 0;` in `comm_tunable_s.c` (alongside
  `GneRtLoginGap`, `RtLoginDelay`, `PingPauseSecs`); parse near `comm_tunable_s.c:323`;
  `extern` into `lanalive.c`.
- **tl1land:** add `int rtLoginGrace` to `Tl1SessionTunables`; default in
  `init_session_tunables()`; parse in `load_comm_tunes_session()` (near the
  `GNERTLOGINGAP` parse, `tl1land.cpp:3049`).
- **Clamp?** Unlike `GNERTLOGINGAP` (clamped to 10s), this legitimately needs ~420s, so
  no low clamp. Consider a sane upper bound (e.g. ≤ 900s) to catch typos. *Builder call.*

### 2. Suppress MGNE ping + reset while an RT is logging in (within grace)

Define a predicate **"an RT under this MGNE is mid-login and within grace"**:
- An RT under this GNE has `LAN_LOGGING_IN` / `TL1_LAN_LOGGING_IN` set, **and**
- `now - <that-RT's-login-sent-time> < RtLoginGrace`, **and** `RtLoginGrace > 0`.

**Grace is per-outstanding-RT, measured from that RT's own login-sent time (decided).**
The existing timestamps (`gne_last_rt_login`, tl1land `sess.gneLastRtLogin`,
`last_down[pi]`) are *per-GNE / per-attempt* and get overwritten as the pacing loop
cycles through RTs — reusing them would let a *healthy* RT logging in 30s later re-arm
the window and keep a dead MGNE suppressed indefinitely, violating the anti-goal. So the
window must key off the specific stalled RT. This needs a **dedicated per-RT
"login-sent" timestamp** that is set when that RT's `ACT-USER` goes out and cleared when
its login resolves (COMPLD/DENY/disable):
- **lanalive:** a per-RT field (frame_link) or a small per-RT map in the process (one GNE
  per process, so process-local per-RT state is fine).
- **tl1land:** a per-RT timestamp (frame_link field or a `Tl1Session`-owned map keyed by
  RT neid). Must not be file-static (multi-session).

**lanalive** (one GNE per process):
- At the ping-send decision: if the predicate holds, defer the ping by pushing the GNE's
  `acc_time` forward (same mechanism as `PingPauseSecs`) instead of sending `RTRV-HDR`.
  *Best-effort:* lanalive's GNE ping is not a single tidy call (`send_ping(1,gne,1)` at
  `:726`, with ping/`acc_time` handling spread across many `LAN_LOGGING_IN` branches).
  If a clean single gate can't be found without risking the normal-case timing, **gating
  the reset site alone is the mandatory, sufficient fix**; suppressing the send is a
  nice-to-have.
- At the reset decision (`lanalive.c:512`, `ping_tries >= PingRetries`): if the predicate
  holds, skip `send_exit()` and reset/hold `ping_tries` so timeouts don't accumulate
  across the window. **This reset-site gate is the mandatory core of part 2.**

**tl1land** (multi-session):
- Add a per-session timestamp (e.g. `time_t rtLoginGraceStart` in `Tl1Session`), set when
  an RT `ACT-USER` is sent under this session; clear when no RT remains logging-in.
- In `ring_tick()` (`tl1land.cpp:7925`), before the GNE ping block (`:7947-7961`): if the
  predicate holds, skip the GNE ping send.
- In `tl1_ping_timeout(... isGne=true)` (`tl1land.cpp:7899`), before
  `disconnect_session(PING_FAILED)`: if the predicate holds, treat as "retry next cycle"
  (like the `tries < pingRetries` branch) instead of tearing the session down.

When grace expires, both paths fall through to today's behavior → a truly hung MGNE
still resets.

### 3. Unconditional disable of an RT returning Invalid TID

**The `!AutoDisable` check lives in TWO functions, both must be bypassed** for the IITA
case (confirmed): `auto_disable_ne()` (`lanalive.c:10263`) *and* the `AUTO_DISABLE_NE`
branch inside `set_auto_disable_ne()` (`lanalive.c:10316-10319`). tl1land mirrors this:
`tl1_auto_disable_ne()` (`:4068`) and `tl1_set_auto_disable_ne()` (`:4174`). The cleanest
shape is a **force flag / dedicated entry point** that bypasses both `!AutoDisable` gates
while preserving the cpymem/SWDL safety guards.

**lanalive** (`lanalive.c:2272-2278`): for the IITA-on-RT (`ZT` ctag) case, force the
disable even when `AutoDisable` is off. Keep the quote-TID retry at `:2256` ahead of it.

**tl1land** (`tl1land.cpp:4584`): `tl1_handle_bad_tid_deny()` is already called **first**
in `tl1_send_to_screen()` (`:5856`), so the RT's `ZT`-ctag IITA DENY reaches it before the
login-response handlers (the earlier "ordering" risk does not exist — the DENY does reach
the disable path). So this is essentially: force past the `autoDisable` gate (keep the
BACKUP/SWDL guards) so `tl1_set_auto_disable_ne()` runs unconditionally.

**Disable side effects (decided: keep the normal visible-disable semantics).** The
`AUTO_DISABLE_NE` path fires `tell_master2()` (FEP notify) / `register_auto_disabled_ne()`
(DB registration) and raises the link alarm. These are *desired* here — the customer must
see the RT is disabled in order to re-enable it after fixing the controller. **Open
confirm:** the `DisableSOC`-gated `exit_lan(0)` at `lanalive.c:10350-10355` must NOT be
triggered for an RT disable (we don't want the IITA disable to also kill the lan); scope
the force path to avoid the `DisableSOC` exit.

Result: the RT gets `DISABLE_PRIMARY` + `AUTO_DISABLE` flags; with `AUTO_ENABLE` off it
stays disabled until manual re-enable, and the poll loops skip it
(`if (rp->disable) continue;` — `tl1land.cpp:7979`; equivalent in lanalive), so it no
longer stalls the MGNE.

### How the three parts combine

Grace window (part 2) keeps the MGNE alive long enough for the slow RT to finally return
its IITA; part 3 then disables that RT; being disabled, it drops out of the poll and
stops re-triggering the cycle. Together they end the reset loop.

## Risks / things to verify

- **[LOAD-BEARING] Does the stalled RT stay "login outstanding" for the whole 4–7 min?**
  The grace predicate keys off the RT being in `LAN_LOGGING_IN` / `TL1_LAN_LOGGING_IN`
  continuously for the stall. If the `WaitForLogin`/retry/pacing machinery clears or
  re-enters that state mid-stall, the predicate goes false, the ping resumes, and the MGNE
  resets anyway — the fix silently doesn't work for the real scenario. If so, the predicate
  needs a dedicated "ACT-USER sent, awaiting reply" state that survives the retry
  machinery (and the per-RT login-sent timestamp from part 2 can anchor it). **Must be
  validated against the real DTNx stall (support/Bob, or a trace) before or early in
  implementation.** This is the top implementation risk.
- **"INPUT, INVALID TARGET IDENTIFIER" ⇒ `IITA` with a `ZT` ctag.** The TL1 DENY carries
  the `IITA` error-code mnemonic (the detector matches on `strstr(msg,"IITA")`) and echoes
  the `ZT<neid>` ctag netFLEX put on the RT `ACT-USER`. Expected to match; sanity-check
  against a real captured response. If the fault response differs textually, widen the
  detector.
- **RT-login-sent timestamp.** Part 2 decided a dedicated per-RT timestamp (not the
  per-GNE/per-attempt stamps). Confirm the chosen field survives a protect-slot reconnect
  and is cleared on login resolution so a disabled/resolved RT doesn't hold the window open.

*Resolved during design (were open in the builder-check):* tl1land DENY ordering — the
bad-TID handler runs first (`:5856`), so the IITA DENY reaches the disable path. The
`!AutoDisable` gate is double (`auto_disable_ne` + `set_auto_disable_ne`) — both bypassed.
Grace semantics — per-outstanding-RT, not re-armable by other RTs.

## What's left to the builder

- Exact predicate helper and where to hoist it so both the ping-send and reset sites call it.
- The concrete field/structure for the dedicated per-RT login-sent timestamp in each daemon.
- Upper-bound clamp value for `RTLOGINGRACE`.
- Doxygen headers for any new functions; `.ping` sample/docs updated for the new keyword.
- Tests (TDD): default-off = no behavior change; grace suppresses reset within window;
  reset resumes after window; IITA-on-RT disables unconditionally; quote-TID retry still
  precedes disable.

## Build / deploy notes (for the PR)

- **Rebuild products:** `lanalive`, `tl1land` (confirm against the sdi makefiles).
- **Restart processes:** the LAN processes (lanalive / tl1land) — confirm with Dan.
- Base branch decides whether a Patchbuild-notes block is required (inc/patch base = yes).
