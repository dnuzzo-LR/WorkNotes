# #8929 ncland re-seed on drop Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** a CLI session that ncland drops on a failure (keepalive timeout, NE EOF, connect or login failure), or that disappears because a group child was respawned, comes back by itself. Today it stays DOWN until ncland is fully restarted.

**Architecture:** the warehouse keeps no NE list; its only per-NE state is `conn[]`, filled by `app.ne.seed` / `app.ne.*` events from nclan-seed. So recovery means asking nclan-seed to walk again. A warehouse publishes `app.ncland.reseed` with body `<lo>|<hi>` (its neid range) over niimxd. It does this once at startup and on every failure drop, rate-limited. nclan-seed already SUBs niimxd. It coalesces these requests, re-walks just the requested range, and publishes `app.ne.seed`. `try_open()` ignores NEs that already have a session, so only missing ones re-open. The seed also re-walks everything periodically as a safety net for lost requests. There are no signals and no router involvement, so this works the same when the seed runs on the FEP over ssh (multibox).

**Tech Stack:** C++17, ZMQ SUB (existing), nfdb REQ `PUBLISH` (`-lnfdb`), AT&T nmake (`cnc/ncland/src/Makefile`).

**Spec:** the design agreed in the 2026-11-10 session for #8929 (summary in this header). Root cause: `~/WorkNotes/Issues/8929 - [QA Testing] LW CLAN link goes down after commands sent.md` plus the RCA discussion. The 11/05 trace chain: command timeout at 15:20:19 → keepalive timeout drop at 15:20:49 → no notify events → recovered only by the restart at 15:24:30.

## Global Constraints

- Branch `54.1/bug/8929-ncland-link-down-after-cmds` in `~/Git/netflex-8929` (base origin/inc54.1 308c81877).
- gcc 4.8.5 compatible C++ (no C++17-only library features beyond what ncland already uses; ncland builds `-std=c++17` on RHEL8/9 only; keep to it).
- Doxygen `/** @brief … */` on every new/changed function and struct; members `/**< */`.
- Topic `app.ncland.reseed`; body `"<lo>|<hi>"` decimal; `0|0` = whole range. `app.` prefix required (niimxd rejects client `db.*` PUBLISH).
- `NCLAND_RESEED_MIN_S = 30` in both processes (warehouse rate limit, seed coalesce window).
- Seed periodic re-walk: sysdef `NCLAN_SEED_REWALK_S=`, default `600`, `0` disables.
- Never re-seed for an operator action: DISABLE/DELETE/IP-change go through `try_close*` (not `warehouse_drop_conn`) and must not request.
- Never request while `wh->shutting_down`.
- Builds: r9bld01, `L64_SETUP=1`, `VPATH=$BASE:/inc/inc54.1/inc54.128_corelinux64_rhel9:/inc/inc54.1/inc54.128`, local `3b2/lib/liblua.so` staged first. Makefile edits follow the writing-nmake-makefiles skill.

## Review Focus

- A burst of drops (e.g. an NE flapping, or a whole group losing its network) must produce at most one request per child per 30 s and at most one walk per 30 s. Pinned by Task 1 (gate coalesce) and Task 3 (warehouse rate limit).
- A request that arrives while a walk is impossible (e.g. seed walk mid-run, or ranges from two groups) must not be lost; it is folded into the next due walk. Pinned by Task 1 (two ranges merge).
- A malformed or foreign body on `app.ncland.reseed` (`""`, `"abc"`, `"5"`, `"9|3"`) must be ignored, not crash or walk everything. Pinned by Task 1 (parse rejects).
- A drop during graceful shutdown must not request (else every SIGTERM triggers a seed walk across all groups). Pinned by Task 3.
- An operator DISABLE of a connected NE must not request (else the walk would skip it anyway, but it costs a walk and muddies traces). Pinned by Task 3.

---

### Task 1: Re-seed request gate (pure policy, seed side)

**Files:**
- Create: `cnc/ncland/src/nclan_seed_reseed.h`, `cnc/ncland/src/nclan_seed_reseed.cpp`
- Create: `cnc/ncland/src/nclan_seed_reseed_tests.cpp`
- Modify: `cnc/ncland/src/Makefile` (add `nclan_seed_reseed.o` + `_tests.o` to `ncland_unit_tests`; `nclan_seed_reseed.o` to `$(PBIN)/nclan-seed`)

**Interfaces:**
- Produces:
  - `#define NCLAND_RESEED_TOPIC "app.ncland.reseed"`, `#define NCLAND_RESEED_MIN_S 30`
  - `bool nclan_reseed_parse(const std::string &body, int *lo, int *hi)`: accepts `"<lo>|<hi>"` with `0 <= lo <= hi`, or `0|0`; anything else → false.
  - `class NclanReseedGate { public: NclanReseedGate(int min_s, int rewalk_s, time_t now); void request(int lo, int hi, time_t now); bool due(time_t now, int *lo, int *hi); };`
    - Two clocks: `last_walk_` (coalesce window, starts at 0, so the first request is due at once) and `periodic_base_` (starts at `now`, because the startup `-s` walk just ran). Every walk `due()` returns updates both.
    - `request` merges into one pending range (`0|0` = all wins; otherwise min lo / max hi).
    - `due` returns true (and clears pending, records last walk) when pending and `now >= last_walk + min_s`; or when `rewalk_s > 0` and `now >= last_walk + rewalk_s` (full range `0|0`). The first request with no prior walk is due immediately.

- [ ] **Step 1: Write the failing tests** (suite `reseed`)
  - `RS1 parse accepts lo|hi and 0|0`: `"100|200"` → true,100,200; `"0|0"` → true,0,0.
  - `RS2 parse rejects junk`: `""`, `"abc"`, `"5"`, `"9|3"`, `"-1|4"`, `"1|2|3"` → false.
  - `RS3 first request is due immediately`: gate(30,0,1000); `request(10,20,1000)`; `due(1000)` → true, 10,20; `due(1000)` again → false.
  - `RS4 requests inside the window coalesce`: gate(30,0,0), `request(1,1,1000)`+`due(1000)` (walk at t=1000); `request(10,20,1005)`, `request(5,15,1010)`; `due(1020)` → false; `due(1030)` → true, 5,20.
  - `RS5 0|0 swallows ranges`: `request(10,20)`, `request(0,0)` → due gives 0,0.
  - `RS6 periodic rewalk`: gate(30,600,1000) (`due(1000)` false); `due(1599)` false; `due(1600)` → true, 0,0; disabled when rewalk_s=0.
  - `RS7 a request resets nothing about the periodic clock beyond the walk it causes`: after a request-driven walk at t=1100, the next periodic walk is due at 1700.

- [ ] **Step 2: Run, expect compile failure / FAIL** (`nmake ncland_unit_tests && ./ncland_unit_tests -s reseed`).
- [ ] **Step 3: Implement** `nclan_seed_reseed.{h,cpp}` (the gate is time-injected, no clock calls). Add the Makefile objects (writing-nmake-makefiles skill).
- [ ] **Step 4: Run** `./ncland_unit_tests -s reseed` → all PASS; full suite unchanged otherwise.
- [ ] **Step 5: Commit** `[inc54.1] #8929 nclan-seed: re-seed request gate (parse + coalesce + periodic)`.

### Task 2: nclan-seed walks on request

**Files:**
- Modify: `cnc/ncland/src/nclan_seed.cpp:182-350` (extract the walk), `cnc/ncland/src/nclan_seed_watch.{h,cpp}` (subscribe + dispatch)
- Test: `cnc/ncland/src/nclan_seed_watch_tests.cpp`

**Interfaces:**
- Consumes: Task 1 (`nclan_reseed_parse`, `NclanReseedGate`, `NCLAND_RESEED_TOPIC`).
- Produces:
  - `using NclanSeedWalkFn = void (*)(void *ctx, int lo, int hi);`
  - `int nclan_seed_watch_run(NFDB *nfdb, const char *sub_endpoint, NclanSeedWalkFn walk, void *walk_ctx, int rewalk_s);` (replaces the 2-arg form; one caller)
  - `int nclan_seed_watch_on_reseed(NclanReseedGate &gate, const std::string &body, time_t now);`: parses and requests; returns 0 on accepted, -1 on bad body (logged).
  - In `nclan_seed.cpp`: `static void nclan_seed_walk(void *ctx, int lo, int hi)`, the existing loop body bounded to `[max(1,lo), min(NeAvail-1,hi)]` (whole range when `hi == 0`), with log lines `"nclan-seed: walk lo=%d hi=%d done (published=%d skipped=%d)"`.

- [ ] **Step 1: Write failing tests** (suite `watch`)
  - `W-8929a on_reseed accepts a range and the gate fires`: gate(30,0,1000), `on_reseed(gate,"11735|11735",1000)` → 0; `gate.due(1000)` → 11735,11735.
  - `W-8929b on_reseed rejects a bad body without touching the gate`: `on_reseed(gate,"x",1000)` → -1; `gate.due(1000)` → false.
- [ ] **Step 2: Run → FAIL**.
- [ ] **Step 3: Implement**
  - `watch_run` subscribes `NCLAND_RESEED_TOPIC` next to T1/T2.
  - A topic equal to it goes to `on_reseed` instead of the frmlnk path.
  - Each loop pass (it already wakes every 1 s) calls `gate.due(time(NULL), &lo, &hi)` and invokes `walk`.
  - `main` builds the walk context: Frmlnk, have_es64, use_ssh_flag, conn, dry_run.
  - The initial `-s` walk calls `nclan_seed_walk(ctx, 0, 0)`.
  - Read `NCLAN_SEED_REWALK_S=` with `get_sysdef_int` (default 600).
  - Log each request: `"nclan-seed: reseed request lo=%d hi=%d"`.
- [ ] **Step 4: Run** the full suite → PASS. Build `$(PBIN)/nclan-seed`.
- [ ] **Step 5: Commit** `[inc54.1] #8929 nclan-seed: re-walk on app.ncland.reseed + periodic safety walk`.

### Task 3: Warehouse requests a re-seed at startup and on failure drops

**Files:**
- Create: `cnc/ncland/src/ncland_reseed.h`, `cnc/ncland/src/ncland_reseed.cpp`
- Modify: `cnc/ncland/src/ncland.h` (`ncland_wh_t`: `time_t reseed_last; /**< … */`), `cnc/ncland/src/ncland_warehouse.cpp:219` (`warehouse_drop_conn`) and warehouse startup after `ncland_notify_init`, `cnc/ncland/src/Makefile` (`ncland_reseed.o` into `NCLAND_OBJS`; `-lnfdb` on `$(PBIN)/ncland`)
- Test: `cnc/ncland/src/ncland_unit_tests.cpp` (suite `reseed`)

**Interfaces:**
- Consumes: `NCLAND_RESEED_TOPIC`, `NCLAND_RESEED_MIN_S` (include `nclan_seed_reseed.h`).
- Produces:
  - `int ncland_reseed_request(ncland_wh_t *wh, const char *why);`: no-op returning 1 when `wh->shutting_down` or within `NCLAND_RESEED_MIN_S` of `wh->reseed_last`; otherwise publishes body `"<neid_lo>|<neid_hi>"` (`0|0` when `neid_hi == 0`), sets `reseed_last`, returns 0; -1 on publish failure (logged, `reseed_last` still set so a dead bus doesn't spin).
  - Test seam: `extern int (*g_ncland_reseed_publish)(const char *topic, const char *body);` defaulting to the real nfdb publish (lazy `nfdb_connect("ipc:///usr/cnc/data/nfdb.sock")`, reconnect on failure). Tests swap in a recorder.
  - Trace: `NFTRACE(NF_D1, "reseed: requesting lo=%d hi=%d (%s)", …)`.

- [ ] **Step 1: Write failing tests** (suite `reseed`)
  - `RW1 request publishes the group range`: wh neid 11735..11735 → recorder got (`app.ncland.reseed`, `"11735|11735"`), returns 0.
  - `RW2 no group filter sends 0|0`.
  - `RW3 second request inside 30 s is suppressed`: returns 1, recorder count stays 1; after `reseed_last -= 30` it publishes again.
  - `RW4 no request while shutting down`.
  - `RW5 keepalive-timeout drop requests a re-seed`: conn in CS_KEEPALIVE with past `ka_deadline` → `warehouse_drop_conn` → recorder count 1, why contains `drop`.
  - `RW6 operator DISABLE does not request`: open conn, dispatch `NCLAND_EVT_NE_DISABLE` → recorder count 0.
  - `RW7 drop during shutdown does not request`.
- [ ] **Step 2: Run → FAIL**.
- [ ] **Step 3: Implement** `ncland_reseed.{h,cpp}`.
  - Call `ncland_reseed_request(wh, "drop")` at the end of `warehouse_drop_conn`.
  - Call `ncland_reseed_request(wh, "startup")` once the notify SUB is connected in warehouse startup.
  - Makefile: add `ncland_reseed.o` and `-lnfdb` to `$(PBIN)/ncland`.
- [ ] **Step 4: Run** the full suite → PASS. Build `$(PBIN)/ncland`.
- [ ] **Step 5: Commit** `[inc54.1] #8929 ncland: request a re-seed at startup and on failure drops`.

### Task 4: Docs + end-to-end check

**Files:** `cnc/ncland/src/GAPS.md` (new gap entry: dropped-session recovery via re-seed; endpoints are local `ipc://` until the multibox seed-over-ssh launch lands); no code.

- [ ] **Step 1:** Write the GAPS entry.
- [ ] **Step 2:** On r9bld01 run the full `ncland_unit_tests` and build both `ncland` and `nclan-seed`. Expected: 0 failed.
- [ ] **Step 3: Commit** `[inc54.1] #8929 GAPS: dropped-session recovery`.
- [ ] **Step 4 (lab, with Dan's OK):** friendly on linc12vm3.
  1. Install `ncland` and `nclan-seed` together.
  2. Kill the NE 11735 SSH session (`ss -K dst 10.8.0.170 dport = 22`, as root).
  3. Expect `reseed: requesting`, then `nclan-seed: reseed request` and a walk.
  4. Expect `app.ne.seed` for 11735, a login, and the link UP within about 30 s, with no restart.
