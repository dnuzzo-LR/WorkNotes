# Issue #5925 — Problem RT stalls the MGNE, triggering repeated LAN resets

**Status:** approved — proceeding to implementation plan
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

### 2. Extend the RT login wait (ticket #2) + suppress the MGNE reset while it runs

**Key insight — the two ticket items are one mechanism.** By default an RT is only in
the "login outstanding" state (`LAN_LOGGING_IN`) for `WaitForLogin` seconds (default 60);
at `lanalive.c:1208` (`if (ntime < WaitForLogin)`) netFLEX otherwise gives up —
`TIME_OUT_LOGIN`, logs the RT out, marks it DOWN, clears the flag — and retries later. So
the state flickers (60s on, gap, 60s on…) and would NOT hold for the 4–7 min stall. The
fix for that flicker **is ticket item #2**: extend the RT login wait to `RtLoginGrace`.
Extending the wait keeps `LAN_LOGGING_IN` set continuously for the whole window, which is
exactly what makes the ping-suppression (#1) hold the whole time. The two reinforce each
other; no separate durable-state machinery is needed.

**Grace anchor — a dedicated per-RT "login-outstanding-since" timestamp.** Neither
daemon has a stable existing anchor: lanalive's `acc_time` and tl1land's `last_down[pi]`
are both overwritten by the ping/retry machinery each cycle. So add one per-RT field,
set when the RT's login first goes outstanding (clear→set of `LAN_LOGGING_IN` /
`TL1_LAN_LOGGING_IN`) and cleared when the login resolves (COMPLD / DENY / disable). This
single anchor drives both 2a and 2b and makes the window bounded and non-re-armable by
other RTs.

**Part 2a — don't give up on the RT login before grace elapses (#2).** The two daemons
give up differently:
- **lanalive** `:1208` (`if (ntime < WaitForLogin)`): otherwise `TIME_OUT_LOGIN`, log out,
  mark DOWN, clear the flag at ~60s.
- **tl1land** has no per-RT login-wait timeout; `tl1_rt_login` (`:7507`) re-sends every
  `rtDelay` and gives up via the `login_trys >= loginTrys` cap (`:7515`) → auto-disable.

For a Generic-TL1 RT with `RtLoginGrace > 0`, **suppress the give-up while
`now - anchor < RtLoginGrace`** (lanalive: don't take the `:1208` timeout branch; tl1land:
don't trip the `:7515` cap / don't count the attempt). This keeps the RT "logging in" for
the whole window so the slow `ACT-USER` reply (COMPLD or the IITA) can arrive. With
`RtLoginGrace = 0` (default) behavior is unchanged.

**Part 2b — suppress the MGNE ping/reset while an RT login is outstanding (#1).** The
predicate is: *some RT under this MGNE has its login outstanding and
`now - anchor < RtLoginGrace`* (with `RtLoginGrace > 0`). Bounded by the same anchor as
2a — once grace elapses the predicate goes false and normal reset resumes, so a truly dead
MGNE still resets.
- **lanalive reset site** (`lanalive.c:512`, `ping_tries >= PingRetries`): if the
  predicate holds, skip `send_exit()` and reset/hold `ping_tries` so timeouts don't
  accumulate across the window. **This reset-site gate is the mandatory core of part 2b.**
- **lanalive ping-send** (best-effort): if the predicate holds, defer the ping by pushing
  the GNE's `acc_time` forward (`PingPauseSecs` mechanism) instead of sending `RTRV-HDR`.
  lanalive's GNE ping path is scattered across many `LAN_LOGGING_IN` branches; if a clean
  single gate can't be found without risking normal-case timing, the reset-site gate
  alone is sufficient and send-suppression is a nice-to-have.
- **tl1land**: in `ring_tick()` (`:7947-7961`) skip the GNE ping send when the predicate
  holds; in `tl1_ping_timeout(... isGne=true)` (`:7899`) treat the timeout as
  "retry next cycle" instead of `disconnect_session(PING_FAILED)` when the predicate holds.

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

- **[RESOLVED] Does the stalled RT stay "login outstanding" for the whole 4–7 min?** By
  default no — lanalive gives up at `WaitForLogin` (~60s, `:1208`); tl1land re-sends every
  `rtDelay` and gives up at the `login_trys` cap (`:7515`). Part 2a suppresses both give-ups
  while `now - anchor < RtLoginGrace`, holding the state for the whole window. So the
  predicate is kept true *by the fix itself*, not assumed.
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
- The concrete per-RT anchor field in each daemon (frame_link field vs. session-owned map).
- Upper-bound clamp value for `RTLOGINGRACE`.
- Doxygen headers for any new functions; `.ping` sample/docs updated for the new keyword.
- Tests (TDD): default-off = no behavior change; grace suppresses reset within window;
  reset resumes after window; IITA-on-RT disables unconditionally; quote-TID retry still
  precedes disable.

## Build / deploy notes (for the PR)

- **Rebuild products:** `lanalive`, `tl1land` (confirm against the sdi makefiles).
- **Restart processes:** the LAN processes (lanalive / tl1land) — confirm with Dan.
- Base branch decides whether a Patchbuild-notes block is required (inc/patch base = yes).
