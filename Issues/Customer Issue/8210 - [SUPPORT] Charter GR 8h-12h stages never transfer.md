# #8210 [SUPPORT] Charter: GR 8h/12h stages (core/logs/misc) never transfer - grd interval timer + grd restarts

- **URL:** https://github.com/lightriversoftware/netflex/issues/8210
- **State:** OPEN
- **Milestone:** 5.4.0
- **Labels:** bug 
- **Assignees:** dnuzzo-LR 
- **Created:** 2026-10-14 (jgomillion-LR)

## Body

### Priority

Important

### Customer Affected

Charter

### Issue Type

Support (bug)

### Product

netFLEX

### Process Group

Other

### Software Release Detected

5.4.0

### Build Number

30

### Issue Simulated

No

### Hostname

_No response_

### Is this related to an existing issue? Enter that ID #

_No response_

### Description

**Summary:** On Charter GR (core-01 ACTIVE), grd never starts the 8h/12h stages on its own. Only pmhist/nebackups/alarmhist (3/4/5 AM) transfer. The standby fell behind with no GR alarm.

**Evidence (core-01, 10/14):**
- `gr --config`: core=8h, logs=12h, misc=12h, both enabled.
- `/usr/cnc/gr/last.*`: core/alarmdata/provisioning/user/features = Oct 1 (manual run), logs/misc = Aug 12.
- grd trace from Aug 13: every `Running gr_transfer` line is pass 7, 8 or 9. Zero others.
- core-02 pgbackrest newest = 20261001-124636F until a manual `gr_transfer 2` on 10/14.

**Cause 1 - timer (gr_daemon2.cpp ACTIVE loop):** `WaitTimer[iidx] -= next_wait` takes off the select timeout (<= 5 s) per pass, not real time. A pass takes ~105 s here, so 8h/12h never come due. Clock stages work because `seconds_until_hour()` is recomputed every pass.

**Cause 2 - grd restarts ~7x/day** (460 since Aug 13), which also resets the timers. 447 are `GRD mode does not match system mode, Restarting.` The `psGrepPid "dacs ACTIVE"` run dies mid-check: 50,245 started, 49,782 finished. Example: 10/13 19:56:18.935 psGrepPid pid 5175 logs grepStr, no EXIT_SUCCESS; grd restarts 21 ms later. dacs was up (next check Count:4). Nothing in dmesg.

**Versions:** same code in inc54.030, inc54.129/130 (5.4.1) and inc55.011.

**Workaround in place:** cron on both cores runs `gr_transfer 0-6` when the box is grd ACTIVE.

**Expected:** core every 8h, logs/misc every 12h.
**Actual:** never, unless run by hand.
**Ask:** use wall-clock time for the interval timers, and retry the dacs check before restarting grd.


## Comments

_Only bot comments (project routing; Issue RCA workflow failed at "Post RCA comment" — run 38601119817). Omitted._

## Root cause analysis (2026-10-29, inc54.0 @ ce1d5f81f, code-read only)

Two independent defects; **both** must be fixed — either alone still leaves 8h/12h stages starved.

### Defect 1 — interval timers count passes, not time (`cnc/gr/src/gr_daemon2.cpp`)

- `ACTIVE_mode()` loop: `next_wait = min(smallest positive WaitTimer, g.select_tmout)` (2486-2496), then every positive `WaitTimer[i] -= next_wait` (2499-2501).
- `g.select_tmout = gr_rdb_probe_interval` = 5 s default (2392, 169). So each pass removes ≤5 s from the timers no matter how long the pass really took.
- The pass does SSH remote checks, `obtain_remote_db()`, remote `fsusage`, plus a **blocking** `wait()` loop (2473) that holds the loop until every gr_transfer child exits. ~105 s/pass at Charter.
- core (8h = 28800 s): 5760 passes × 105 s ≈ 7 days. logs/misc (12h): 8640 passes ≈ 10.5 days.
- Clock stages 7/8/9 work because `obtain_gr_data()` (2355 → 3100) recomputes `Schedule[i] = seconds_until_hour()` every pass from wall clock, and 2439 clamps `WaitTimer` down to it. Interval stages get a constant `timecode_to_seconds()` value (3091-3096), so the clamp never helps.
- Restart resets: `WaitTimer[i] = Schedule[i]` at entry (2108-2110), and `RmtWorking` starts at 1 (160), so the "remote came back → fire everything" path (2334-2338) never runs after a restart. Matches trace: only passes 7/8/9 ever run.

### Defect 2 — `psGrepPid` exits 1 on a /proc race → grd thinks dacs isn't in its role → restart

- `check_lcl_host()` (3152-3158) runs `/usr/cnc/mbin/psGrepPid "dacs <ROLE>"` through `popen()` and restarts grd (`GR_SINGLE_SWITCH`) when the exit code is ≤ 1. That rests on the #2215 assumption that a healthy box returns ≥2 (dacs + the popen `sh`, whose cmdline also contains the string), and 1 means "only the shell matched".
- `psGrepPidList()` (`cnc/utility/src/system_defines.c` ~465-540, Linux branch) walks `/proc`. If a short-lived process is reaped between `open("/proc/N/stat")` and `read()`, `read()` returns -1 (ESRCH), and the code does `printf(...); exit(1);` (also for `cmdline` and `opendir` failures).
- `exit(1)` happens before the tool's `trace(0,"EXIT_SUCCESS Count:%d")`. So the trace shows `grepStr[...]` with no EXIT_SUCCESS, grd gets exit code 1 and logs "GRD mode does not match system mode, Restarting." Exactly the Charter evidence (50,245 started − 49,782 finished = 463 early exits ≈ 460 restarts, 447 of them this message).
- The `psGrepPid` tool also calls `psGrepPid()` **N=10 times** in a loop (`cnc/tools/src/psGrepPid.c` ~88) and keeps only the last count, so each check does 10 full /proc walks. That's 10× the race window.
- Overloaded exit code: 1 means both "dacs not in this role" and "tool error". Any tool failure turns into a restart.
- Wider exposure: `exit(1)` inside the **library** function also hits every daemon that calls `psGrepPid()` in-process (snmpsb, pm_radio, powr, restcland_child, mtosi CGIs…).

Restarts every ~3.4 h (7/day) mean that even wall-clock 8h/12h timers would never come due unless they also survive a restart.

## Proposed fix

**A. Wall-clock timers (gr_daemon2.cpp, ACTIVE_mode)**
- Keep a `time_t last_tick`. Each pass, `elapsed = now - last_tick` and decrement positive `WaitTimer[i]` by `elapsed` instead of `next_wait`, clamped at 0. Change the due test at 2449 from `== 0` to `<= 0` (keep the `-1` = disabled sentinel distinct: decrement only when `> 0`, clamp to 0).
- Seed on entry from `/usr/cnc/gr/last.<group>` mtime (gr_transfer touches it at start of a pass and removes it on failure, gr_transfer.cpp:838-846, 2087): `WaitTimer[i] = max(0, Schedule[i] - (now - mtime))`. Missing file → 0 (due now). This makes the interval survive grd restarts. Interval stages only (i ≤ GR_NUM_VITAL+1); clock stages keep `seconds_until_hour()`.
- Optional: change `while ((kid = wait(&status)) > 0)` to `waitpid(-1,&status,WNOHANG)` so a long transfer doesn't freeze the loop. That's a behaviour change (it also serialises transfers today), so make it a separate decision.

**B. Restart only on a confirmed mismatch (gr_daemon2.cpp, check_lcl_host)**
- Retry the dacs check (e.g. 3 tries, 1-2 s apart) and restart only if every try says mismatch. That's the issue's explicit ask.
- Better: call `psGrepPid("dacs <ROLE>", ...)` in-process (grd already links `$(UTILLIB)`), so there's no shell, no off-by-one self-match, and an error (-1) is distinct from count 0. Only practical together with fix C, otherwise the race would `exit(1)` grd itself.

**C. Fix the library race (system_defines.c, psGrepPidList Linux branch)**
- `read()` failure on `/proc/N/stat` or `/proc/N/cmdline` → `close(fd); continue;` (process vanished), not `exit(1)`. Also fix the fd leak on that path.
- `opendir` failure → `return -1` instead of `exit(1)`.
- Optional: drop the 10× loop in `cnc/tools/src/psGrepPid.c` (one call is enough on Linux, since pidContext isn't used).

**Sketch (A, core of it)**
```cpp
time_t last_tick = time(0);
/* seed interval stages from last.<group> mtime */
for (i = 0; i <= GR_NUM_VITAL + 1; i++) {
    struct stat sb; char p[128];
    snprintf(p, sizeof(p), "/usr/cnc/gr/last.%s", GR_groups[i]);
    if (Schedule[i] > 0)
        WaitTimer[i] = (stat(p, &sb) == 0)
            ? std::max(0L, (long)Schedule[i] - (long)(time(0) - sb.st_mtime)) : 0;
}
...
/* bottom of loop, replaces 2499-2503 */
time_t t = time(0);
int elapsed = (int)(t - last_tick);
last_tick = t;
for (i = 0; i < GR_MAX_PASSES; i++)
    if (WaitTimer[i] > 0)
        WaitTimer[i] = (WaitTimer[i] > elapsed) ? WaitTimer[i] - elapsed : 0;
```
(The `last_tick` update must also run on the `continue` paths at 2261 and 2400, e.g. move the decrement to the top of the loop.)

**Risk / blast radius**
- A: grd only. Clock stages are unchanged. After deploy, a box with stale `last.core` fires core/logs/misc right away (desired, since Charter is weeks behind). Watch for 3+ concurrent transfers on the first pass. They share semaphores in gr_transfer (gr_transfer.cpp:251), so they serialise.
- B: grd only. A genuine dacs/role mismatch is detected a few seconds later.
- C: `libutil` is linked by essentially every process, so rebuild + restart is broad. The behaviour change is strictly "don't die on a vanished pid". Can be split out (A+B in grd fully fix Charter, *if* B retries rather than going in-process).

**Recommended scope for the inc54.0 patch:** A + B (retry form) in `grd` only, which is the smallest patch and fixes both symptoms. File C (library `exit(1)` + 10× loop) as a follow-up on main/inc55, or include it if a libutil rebuild is acceptable.

**Verify**
- Lab GR pair: set `gr --config` core=1h logs=2h. Add a test delay (or `GR_RDB_PROBE_INTERVAL`) so each pass takes ~60 s, and confirm core fires ~hourly by wall clock in the grd trace ("Running gr_transfer [core/0]").
- Kill/restart grd mid-interval and confirm the next core run is at `last.core` mtime + 1h, not +1h from restart.
- Race: run a fork-storm loop (`while :; do /bin/true; done` ×N) while looping `psGrepPid "dacs ACTIVE"`. Before the fix, look for exit 1 with no EXIT_SUCCESS. After the fix (C), there should be none, and with B grd must not restart.
- Charter: after the patch, `/usr/cnc/gr/last.{core,logs,misc}` mtimes advance every 8h/12h, and the count of "GRD mode does not match" lines per day drops to ~0. Then the cron workaround can be removed.
