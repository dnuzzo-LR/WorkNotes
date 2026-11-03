# #8607: Duplicate clan_libssh procs on Cisco 4200 ROUTER (RCA + proposed fix)

- **Issue:** https://github.com/lightriversoftware/netflex/issues/8607 · Open · Milestone 5.4.1 · Important · AT&T (INC)
- **Issue note:** `~/WorkNotes/Issues/In Progress/8607 - [SUPPORT] Description ATT: Duplicate clan_libssh procs on Cisco 4200 ROUTER.md`
- **Worktree / branch:** `~/Git/netflex-8607` · `54.1/bug/8607-dup-clan-libssh-procs` (off `origin/inc54.1` @ `7fb1c78d7`)
- **Status:** Analysis only, no code changes yet. Line numbers are from inc54.1.

## Symptom

NE 7955 twice had two `clan_libssh -n 7955 -s 1` processes running at once. Both were children of m_clan (PID 21333), both were logged in, and both read mtype 2007955. Because they compete for the same queue, nestat flapped between UP and DOWN.

| Pair          | Started       | Trigger                                              |
|---------------|---------------|------------------------------------------------------|
| 10929 / 11343 | ~12:50        | NE build/edits (assumed)                             |
| 16098 / 19977 | 13:06 / 13:15 | `upload -n 7955 -m INC-C2A-PROD-NGBEP01 -o` at 13:15:33 |

After both were killed, m_clan started one clean clan at 13:23:43 and the link came UP. The FEP still showed CLI slot 1 DOWN, because the killed clans' DOWN messages (sent 13:23:19) were applied after the new clan's UP. DNO was then refused ("CLI link is DOWN") until the clan was bounced once more.

## Root Cause

**The only record of which clan owns an NE/slot is the shared-memory field `frame_link.link_pid_N`.** The clan writes it once at startup (`cnc/sdi/src/clan_libssh.c:1081`) and never again. Several other processes overwrite it without coordinating with the clan, and m_clan starts a new clan whenever the value looks dead (`cnc/sdi/src/m_clan.c:361-366`, `m_clan.c:871-902`).

### 1. m_clan's only liveness test is the stored PID

`get_next_clan()` → `clan_pid_status(frmlnk->link_pid_N, ...)` returns `CLAN_DEAD` when any of these is true:

- the PID is 0 (`m_clan.c:894`);
- `kill(pid, 0)` returns ESRCH (`m_clan.c:877-881`);
- `/proc/<pid>/cmdline` isn't `... -n <neid> -s <slot>` (`make_sure_clan_proc`, `m_clan.c:905-948`). A minor extra problem: if `readinfile()` fails, `cmd` is left uninitialized and the result is also DEAD.

`start_clan_proc()` then does `FORK()` + `execl()` (`m_clan.c:708`, Cisco branch `:731`). It doesn't record the child's PID, doesn't look for an existing clan for that NE/slot, and takes no lock. There is no single-instance guard anywhere.

### 2. The clan never re-registers

`set_clan_pid()` (`clan_libssh.c:8849`) runs once, before the main loop. If anything later overwrites `link_pid_N`, m_clan starts a second clan and the first runs on unsupervised. The first one only exits if a modified flag gets set (`clan_libssh.c:1209`) or its connection fails.

### 3. Three writers can clobber the PID while the clan is alive

1. **`clear_neid_slot_link_status()`** (`cnc/utility/src/alcatel_es64_db.c:11659`) sets `link_pid_N = 0` on every es64 CLI-record delete (`del_es64_snmp_info_neId_slot`, `alcatel_es64_db.c:5944-5983`). It doesn't stop the clan. Callers include:
   - GUI NE edit: `cnc/userproc/src/gui_equip.c:1867`, `:2237`, and others
   - REST NE mgmt: `cnc/restjson/src/ne_mgmt_card_interface.cpp:385`
   - DNO cleanup: `cnc/dno/src/dno_upd_dbs.c:379`, `:525`
   - The `ES64INFO_DLT` that md forwards to the other box: `cnc/md/src/md_cnc.c:1651`

   If a later add/edit turns `start_clan` back on before the old clan has seen its modified flag, m_clan sees PID 0 and starts a second clan. The old clan checks only every 8–15s while idle (`clan_libssh.c:2084`, `wakeUpInterval` at `:427/:440`), and not at all while sleeping in connect backoff, which can be ~650s (`clan_libssh.c:1711`). **This is the widest window, and it fits the "NE build/edits" pair at about 12:50.**

2. **`bffr_save_frm()`** (`cnc/md/src/l_bep_fep_frm_rdr.cpp:646-701`) is the BEP reader for frames coming from the FEP. It snapshots the live frame *before* `lock_neid()` (line 652) and writes the snapshot's `link_pid_1..6` back after the bulk copy (lines 696-701). A clan that runs `set_clan_pid()` between the snapshot and the restore loses its PID, and m_clan later starts another one.

3. **`proc_cnfg()`** (`cnc/md/src/md_cnc.c:1798` → `:1819`) and `cnc/md/src/l_bep_fep_msg_rdr.cpp:1274` copy in the sender's whole frame, then put the saved local fields back. m_clan doesn't take `lock_neid()`, so it can read the sender's value in between. That window is a few microseconds, so this is **unlikely** to explain two hits close together.

### 4. Exiting clans always report DOWN

`clan_ne_close()` (`clan_libssh.c:846-848`) unconditionally calls `clan_SetLinkStatus(..., 0)`, `sendLinkAlm(...)` and `multiSlotLinkDown(...)`. It runs on SIGTERM (`:488`) and on every error exit. Nothing checks whether this clan still owns the slot. With two clans on one slot, every exit or reconnect of one overwrites the other's UP. That caused the nestat flapping and the stale DOWN on the FEP.

### Differences from the bot's draft RCA

- Its **Defect 2** (unconditional DOWN on exit) holds up.
- On **Defect 1**, it leans on the `proc_cnfg` torn read, which I consider the least likely path.
- It missed `clear_neid_slot_link_status()` zeroing a live clan's PID, which has a seconds-to-minutes window.

### Not proven: which writer caused each pair

The m_clan trace is in `/upload/eric/8607`, which isn't on this machine. Lines to look for for NE 7955 around 12:50, 13:06 and 13:15:

| Trace line                          | Level | Meaning                                                   |
|-------------------------------------|-------|-----------------------------------------------------------|
| `Neid:7955 Slot:1 Pid:N DEAD.`      | D1    | A stale PID was written back (writers 2 or 3)             |
| `Neid:7955 Slot:1 Pid:0 DEAD.`      | **D3**| The PID was zeroed (writer 1). May not be in the trace at all |
| `NOT CLAN PROCESS ... NEID:7955`    | D0    | The PID pointed at some other process                     |
| `STARTING: ... 7955 1 ...`          | D2    | m_clan forked a clan                                      |

Also find out what trace level m_clan was running at when this happened.

## Proposed Fix

**Approach:** make each clan the enforced single owner of its (NE, slot) through a file lock, and stop trusting the shared-memory field alone.

1. **Single-instance lock in the clan (main fix).** In `clan_libssh.c` `main()`, before `set_clan_pid()` (line 1081), take a non-blocking exclusive `flock` on a per-(NE, slot) lock file and hold it for the life of the process. If it's already held, exit quietly. The duplicate must not touch link status, `link_pid_N` or the modified flags. Do the same in `cnc/sdi/src/clan.c`, which has the same startup sequence (`set_clan_pid` at `:8787`).
2. **Self-healing PID.** At the top of the clan's main loop (`clan_libssh.c:1184`, which runs every 8–15s), rewrite `link_pid_N` if it isn't `getpid()`. This undoes all three writers above without touching md. It needs a small `get_clan_pid(frm, slot)` that mirrors `set_clan_pid()`.
3. **m_clan check (optional).** In `get_next_clan()`, before acting on a `CLAN_DEAD` result, try the same lock with `LOCK_EX|LOCK_NB`. If the lock is held, a clan is still running, so skip the slot and release the probe right away.
4. **md fix (optional, separate change).** In `bffr_save_frm()`, move `memcpy(sptr, toptr, ...)` after `lock_neid(neid, 0)`. This narrows writer 2 but doesn't replace 1 and 2.

### Files

| File | Change |
|------|--------|
| `cnc/sdi/src/clan_libssh.c:1081` | Take the lock before `set_clan_pid()` |
| `cnc/sdi/src/clan_libssh.c:1184` | Re-assert `link_pid_N` each loop pass |
| `cnc/sdi/src/clan_libssh.c:8849` | Add `get_clan_pid()` next to `set_clan_pid()` |
| `cnc/sdi/src/clan.c` | Same lock and re-assert |
| `cnc/sdi/src/m_clan.c:361-531` | (Optional) Try the lock before declaring a slot dead |
| `cnc/md/src/l_bep_fep_frm_rdr.cpp:650` | (Optional) Take the snapshot under the lock |

### Sketch

```c
/* clan_libssh.c main(), before set_clan_pid() */
char lk[PATH_MAX];
snprintf(lk, sizeof(lk), "%s/clan.%d.%d.lock", <local tmp dir>, neid, slot);
int lfd = open(lk, O_RDWR | O_CREAT, 0644);
if (lfd < 0 || flock(lfd, LOCK_EX | LOCK_NB) < 0) {
    TRACE(0, "#ERROR: NE %d slot %d already owned by another clan; exiting\n",
          neid, slot);
    exit(0);    /* do NOT touch link status / link_pid / clan_modified */
}
fcntl(lfd, F_SETFD, FD_CLOEXEC);   /* ssh/telnet/clansim children must not inherit it */

set_clan_pid(frm, C.si.slot);
...

/* top of while(1) */
if (get_clan_pid(frm, slot) != getpid()) {
    TRACE(D0, "link_pid for NE %d slot %d was overwritten (%d); re-asserting\n",
          neid, slot, get_clan_pid(frm, slot));
    set_clan_pid(frm, slot);
}
```

```c
/**
 * @brief Return the clan PID recorded in Frmlnk for the given slot.
 *
 * @param frm   Frame-link entry for the NE.
 * @param slot  Equipment slot of the CLI link.
 * @return Recorded PID, or 0 if the slot is not one of link_slot_1..6.
 */
int get_clan_pid(struct frame_link *frm, int slot)
{
    if (frm->link_slot_1 == slot) return frm->link_pid_1;
    if (frm->link_slot_2 == slot) return frm->link_pid_2;
    /* ... 3..6 ... */
    return 0;
}
```

### Why this also stops the stale DOWN

With the lock, a duplicate clan exits before it ever reports link status. A replacement can't get the lock until the old clan's process ends, which is after its `clan_ne_close()` DOWN has been sent, so its UP always follows that DOWN. This assumes the FEP applies link-status messages in the order they were sent. **Still to check:** whether the link-status path to the FEP keeps that order. If it doesn't, the follow-up is the bot's idea of tagging each link-status update with the sending clan's PID or start time.

## Risk / Blast Radius

- **FD_CLOEXEC is required.** clan forks ssh/telnet (`setupTSS5Connection`) and clansim (`inc_subproc`). If a child inherits the lock fd and outlives the clan, it keeps the lock and blocks every replacement.
- **Lock location:** it must be a local filesystem, never NFS, and it must exist on every box that runs m_clan. That's fine because each box runs its own clans. A lock left behind after a crash isn't a problem: `flock` is released when the process ends.
- **Platforms:** `flock`, `O_CREAT` and `FD_CLOEXEC` are all fine on gcc 4.8.5 / RHEL 7 and later.
- **Re-asserting the PID** stops a clan from being "forgotten." The only change is that m_clan can no longer lose track of a running clan.
- **m_clan change (optional)** affects every NE type clan handles, which is why it's optional.
- **Patchbuild (to confirm with the user/makefiles):** clan_libssh, clan and m_clan from `cnc/sdi/src`. md products only if step 4 is included.

## Test Plan

1. **Manual duplicate:** while m_clan's clan is running, start `clan_libssh -n <ne> -s 1 -r <n> <ssh>` by hand. Expected: it exits immediately with the "already owned" trace, and nestat and `link_pid_1` (`fixequip`) don't change.
2. **Clobbered PID:** zero `link_pid_1` while the clan is running. Expected: m_clan's attempted duplicate exits on the lock, and the owner rewrites the PID within about 15s.
3. **Repeat the triggers:** in a loop on a lab MultiBox, delete and re-add the NE's CLI link (GUI/REST) and run `upload -n <ne> -m <BEP> -o`, with m_clan at D3. Poll `ps -ef | grep "clan_libssh -n <ne> -s 1"`. Expected: never more than one.
4. **FEP state:** kill the owning clan. Expected: m_clan starts one clan and the FEP ends with slot 1 UP without another bounce. Then run DNO: no "CLI link is DOWN" denial.
5. **Confirm against the field trace:** check the `/upload/eric/8607` m_clan trace for the lines in the table above, to match each observed pair to a writer.

## Open Questions

- Which writer caused each pair? Needs the m_clan trace and the trace level it was running at.
- Does the FEP apply link-status updates in the order they were sent?
- Where should the lock file live: an existing netFLEX tmp/run dir or a new one?
