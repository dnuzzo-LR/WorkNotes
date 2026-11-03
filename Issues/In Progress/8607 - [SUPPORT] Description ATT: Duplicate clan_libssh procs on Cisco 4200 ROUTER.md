# #8607 [SUPPORT] Description ATT: Duplicate clan_libssh procs on Cisco 4200 ROUTER

https://github.com/lightriversoftware/netflex/issues/8607 · OPEN · Milestone 5.4.1 · Labels: bug, rca-cause:concurrency, rca-complete · Created 2026-10-27 by efondren-LR

### Priority

Important

### Customer Affected

AT&T (INC)

### Issue Type

Support (bug)

### Product

netFLEX

### Process Group

Other

### Software Release Detected

5.4.1

### Build Number

28

### Issue Simulated

No

### Hostname

_No response_

### Is this related to an existing issue? Enter that ID

_No response_

### Description

NE 7955 twice had two clan_libssh -n 7955 -s 1 processes, both children of m_clan (PID 21333), both logged in and both reading mtype[2007955]. CLI status in nestat flipped UP/DOWN between runs.
Pair
Started
Trigger
10929 / 11343
~12:50
NE build/edits (assumed)
16098 / 19977
13:06 / 13:15
upload -n 7955 -m INC-C2A-PROD-NGBEP01 -o at 13:15:33
Stale state after cleanup: killing both made m_clan start one clean clan (13:23:43, Successful Connection, link UP). The FEP still showed clan slot-1 DOWN and DNO stopped at rtrvCoiOpticalControllerTable with "Communication to the Node is not UP", then later "DNO/ADP denied. [CLI link is DOWN, please try again later.]". The BEP's nestat showed UP the whole time. The killed clans' link-DOWN messages (13:23:19) appear to have reached the FEP after the new clan's UP. One more clan bounce fixed it, and DNO on 7955 completed.
• m_clan should stop the existing clan for an NE before starting a new one (on upload, NE edit, or rebuild).
• A clan's exit should not overwrite a link UP reported by a newer clan for the same NE/slot, or the FEP should order these updates.
=====COMMENTS=====
--- netflex-workflow-bot @ 2026-10-27T19:39:13Z
---
### 💡 Create Sub-Issues
To convert checked tasks into separate sub-issues, check the boxes above and then comment the following on this issue after it is created:

> `/create-subissues`

To create a complete list of release specific documents that need to be updated, comment the following on this issue after it is created:

> `/documentation-subissues`

--- netflex-workflow-bot @ 2026-10-27T19:39:13Z
## ✅ Issue Added to Projects

**Projects:**
- netFLEX_Development

**Fields configured for each project:**
- Status: Customer Issue
- Priority: Important
- Category: Customer Issue
- For what?: netFLEX
- Process Group: Other

**Milestone:** 5.4.1

---

<details>

--- efondren-LR @ 2026-10-27T19:39:49Z
m_clan trace file is in /upload/eric/8607

--- netflex-workflow-bot @ 2026-10-27T19:45:29Z
<!-- rca-bot:v1 -->

> ⚠️ **DRAFT / UNVERIFIED** - automated RCA. Do not act on this without engineer review.

## Root cause analysis

**Reported:** NE 7955 (Cisco 4200 router, `IS_CISCO_ROUTER`). Twice, two `clan_libssh -n 7955 -s 1` processes ran at once, both children of `m_clan` and both logged in. The second pair appeared right after `upload -n 7955 -m INC-C2A-PROD-NGBEP01 -o`. When the extra clans were killed, their link-DOWN reached the FEP *after* the surviving clan's link-UP. The FEP then showed CLI slot 1 DOWN while the BEP showed UP, so DNO/ADP was refused.

There are two separate defects. Both come from the same design gap: **nothing gives a clan (NE, slot) a single owner.** Ownership is inferred from a shared-memory field (`frame_link.link_pid_N`) that is written without locking and can be overwritten by other processes.

### Defect 1: m_clan decides "clan is dead" from an unlocked, overwritable PID field

`cnc/sdi/src/m_clan.c` + `get_next_clan()` starts a clan only when the stored PID looks dead:

```c
else if (clan_pid_status
	(frmlnk->link_pid_1, loop,
	 frmlnk->link_slot_1) == CLAN_DEAD) {
	slot[slots] = frmlnk->link_slot_1;
```

`cnc/sdi/src/m_clan.c` + `clan_pid_status()` treats PID 0 as dead. It also treats any live PID whose `/proc/<pid>/cmdline` is not `... -n <neid> -s <slot>` as dead:

```c
} else if (!pid) {
	TRACE(D3, "Neid:%d Slot:%d Pid:%d DEAD.\n", neid, slot, pid);
	return (CLAN_DEAD);
```
and in `make_sure_clan_proc()`: `TRACE(D0, "NOT CLAN PROCESS. NEID:%d PROC:[%s]\n", neid, cmd); return (FAILURE);`

m_clan never looks for an existing `clan_libssh -n <neid> -s <slot>` process. It never stops one before starting another, and it never takes `lock_neid()`. `start_clan_proc()` just does `child = FORK();` and `execl(ClanPath, ClanName, "-n", neid_buf, "-s", slot_buf, ...)` (the Cisco router branch is `else if (IS_CISCO_ROUTER(dcs_type) && ssh)`).

The new clan then claims the slot without checking whether a live owner already holds it. In `cnc/sdi/src/clan_libssh.c` + `main()`: `set_clan_pid(frm, C.si.slot);`. In `set_clan_pid()`:

```c
if (frm->link_slot_1 == slot)
	set_frmlnk_link_pid_1(neid, getpid());
```

`cnc/utility/src/set_frmlnk.c` + `set_frmlnk_link_pid_1()` is a plain store: `Frmlnk[neid].link_pid_1 = value;`.

**How `link_pid_N` gets clobbered on an upload or NE edit.** `upload` (`cnc/rcmd/src/upload.c` + `uploadForMach` loop) copies the FEP's entire `frame_link`, including the FEP's own `link_pid_*` values, into the message: `memcpy( &mdMsg.u.frame, f_ptr, sizeof( struct frame_link ));` with `mdMsg.type = UPLOAD_FRAME;`. md_cnc turns this into `FRAME_MSG_ADD` (`cnc/md/src/md_cnc.c`: `mptr->type = FRAME_MSG_ADD;`). On the receiving box, `proc_cnfg()` overwrites the live shared-memory entry, and only afterwards restores the local runtime fields:

```c
memcpy( fptr, &mptr->u.frame, sizeof( struct frame_link ));   // link_pid_* now = sender's value
...
if( GET_FRMNUM( &save_frmlnk ) > 0 )
{
	...
	fptr->link_pid_1 = save_frmlnk.link_pid_1;                // restored later
```

`cnc/md/src/l_bep_fep_msg_rdr.cpp` contains the same pattern (`memcpy( fptr, &mptr->u.frame, ...)` then `fptr->link_pid_1 = save_frmlnk.link_pid_1;`). `cnc/md/src/l_bep_fep_frm_rdr.cpp` + `bffr_save_frm()` is worse:

```c
memcpy(sptr, toptr, sizeof(struct frame_link));   // snapshot taken BEFORE the lock
lock_neid(neid, 0);
...
memcpy(toptr, frmptr, sizeof(struct frame_link)); // link_pid_* = FEP's value
...
toptr->link_pid_1 = sptr->link_pid_1;             // restore = possibly stale snapshot
```

These writers take `lock_neid()`, but m_clan and clan_libssh never do, so the lock does not protect `link_pid_N` from them. This allows two races, and either one produces a duplicate clan:

1. **Torn read.** m_clan's `get_next_clan()` reads `link_pid_1` between the full-frame `memcpy` and the restore. It sees the sender's value (0, or a PID that is not a clan on this box), returns `CLAN_DEAD`, and forks a second clan while the original is still alive.
2. **Lost update.** A clan starts (`set_clan_pid`) after `bffr_save_frm` has taken its snapshot `sptr` but before the restore. The restore writes back the old PID, so the new clan's PID is lost. On a later pass m_clan sees a PID that is dead, or belongs to a different clan, and starts yet another clan while the untracked one keeps running. Neither clan is ever told to exit.

When the old clan *is* meant to exit (NE edit sets `clanN_modified` via `set_clan_modified(...)`), it only checks that at the top of its main loop (`clan_libssh.c` `main()`: `if (clan_clan_modified(neid, slot, &C.si) || frm_clan_modified(frm, slot)) { ... goto end_it_all; }`). A clan blocked in connection setup or `scanInput` can therefore outlive the new one. This matches the "NE build/edits" pair at about 12:50.

### Defect 2: a dying clan unconditionally reports link DOWN, even if it no longer owns the slot

`cnc/sdi/src/clan_libssh.c` + `clan_ne_close()`. This runs on SIGTERM via `sigcatch()` (`clan_ne_close(&C, TRUE, 0, CAUGHT_HUP);`) and on every error exit:

```c
clan_SetLinkStatus(c->si.neId, c->si.slot, DST_CLI, 0);
sendLinkAlm(c->si.neId, c->si.slot, DST_CLI, 0, 0, reason, NULL, &Frmlnk[c->si.neId]);
multiSlotLinkDown(c->si.neId, reason, NULL, &Frmlnk[c->si.neId]);
```

`clan_SetLinkStatus()` simply calls `snmpSetLinkStatus(neid, slot, slot_type, linkUp)`. Nothing checks whether `Frmlnk[neid].link_pid_N == getpid()` before sending DOWN to the FEP. With two clans on one slot, every exit of the non-owner writes DOWN over the owner's UP. That explains the nestat UP/DOWN flapping. It also explains the final stale state: the clans killed at 13:23:19 sent DOWN, which the FEP applied after the replacement clan's UP from 13:23:43. On the BEP, the live clan's later writes kept nestat UP, but the FEP had already applied the stale DOWN and no newer UP followed until "one more clan bounce". DNO then failed in `rtrvCoiOpticalControllerTable` with "Communication to the Node is not UP" / "CLI link is DOWN".

(The older `cnc/sdi/src/clan.c` contains the same `set_clan_pid` / `set_frm_clan_modified` startup sequence and should get the same fix.)

## Recommended fix

1. **Make clan the single owner per (NE, slot), enforced by the clan itself** (primary fix; it closes both races regardless of shared-memory timing). At the top of `clan_libssh.c` `main()`, before `set_clan_pid()`, take an exclusive non-blocking lock on a per-slot lock file. Hold the fd for the life of the process. Also stop m_clan from inheriting it: m_clan uses `FORK()`/`execl`, so the clan opens the lock after exec, which is fine.
   ```c
   char lk[PATH_MAX];
   snprintf(lk, sizeof(lk), "/usr/cnc/tmp/clan.%05d.%d.lock", neid, slot);
   int lfd = open(lk, O_RDWR | O_CREAT, 0666);
   if (lfd == -1 || flock(lfd, LOCK_EX | LOCK_NB) == -1) {
       TRACE(0, "#ERROR: another clan owns NE %d slot %d; exiting\n", neid, slot);
       exit(0);               /* do NOT touch link status or link_pid */
   }
   fcntl(lfd, F_SETFD, FD_CLOEXEC);
   ```
   The early exit must come *before* `set_clan_pid()`, `set_clan_modified(neid, slot, 0)` and `clan_SetLinkStatus(..., 0)`, so a losing duplicate cannot disturb the owner's state. Put the same guard in `clan.c`.
2. **Ownership check before reporting DOWN.** In `clan_ne_close()` (and at the `clan_SetLinkStatus(C.si.neId, C.si.slot, DST_CLI, 0);` at the top of `main()`), call `clan_SetLinkStatus(..., 0)`, `sendLinkAlm(...)` and `multiSlotLinkDown(...)` only if this process still owns the slot. Add a helper `get_clan_pid(frm, slot)` that mirrors `set_clan_pid()` and compare it with `getpid()`, or rely on holding the flock from step 1. After a clean exit, clear the slot's `link_pid_N` only if it still equals `getpid()`.
3. **m_clan hardening (belt and braces).** In `get_next_clan()`, before marking a slot `CLAN_DEAD` because the PID is 0 or not a clan, probe the lock file from step 1 with `flock(LOCK_EX|LOCK_NB)`. If the probe fails, a clan is alive, so skip the slot. On an NE edit or upload, m_clan should signal the old owner (SIGTERM, which already runs `clan_ne_close`) and not start a new clan until that owner has released the lock.
4. **md writers.** In `l_bep_fep_frm_rdr.cpp` `bffr_save_frm()`, move `memcpy(sptr, toptr, ...)` to *after* `lock_neid(neid, 0)`. In `proc_cnfg()` / `l_bep_fep_msg_rdr.cpp`, never let the incoming frame overwrite `link_pid_*`, even briefly: copy the save-fields into `mptr->u.frame` before the bulk `memcpy`, or skip those fields entirely. This shrinks the race window, but on its own it does not fix the bug. Steps 1 and 2 are the real fix.
5. Optional, separate from this fix (FEP ordering): stamp link-status messages with the sending clan PID or a start time, and have the FEP ignore a DOWN from a PID that is not the current owner. Step 2 makes this mostly unnecessary.

## Patchbuild notes
- Rebuild `clan_libssh` (and `clan`) and `m_clan` from `cnc/sdi/src` (`sdisrc.mk`; m_clan's compile-command is `nmake -f sdisrc.mk ../../../3b2/bin/m_clan`). If step 4 is included, also rebuild the md products containing `md_cnc.c`, `l_bep_fep_msg_rdr.cpp` and `l_bep_fep_frm_rdr.cpp`.
- If a `get_clan_pid()` helper is added to `cnc/utility/src/set_frmlnk.c` or `clan_util.c`, rebuild the utility library and relink everything that uses it. Unverified: which shared library holds `set_frmlnk.c` on this branch; check the utility makefile.
- Deploy on the BEP(s) that run m_clan (INC-C2A-PROD-NGBEP01), plus the FEP if md is changed. Restart `m_clan`, then kill the running `clan_libssh` processes so m_clan respawns them under the new binary. Restart the md readers/md_cnc if they were rebuilt. A full INC application restart should not be needed.

## Validation plan
1. On a lab BEP with a Cisco 4200 (or simulator) NE, start a second `clan_libssh -n <neid> -s 1 -r 100 /usr/bin/ssh` by hand while m_clan's clan is running. Expected: the second clan exits at once with the "another clan owns" trace, and the link status and `link_pid_1` (check with `dumpfrm`/nestat) are unchanged.
2. Repeat the reporter's trigger in a loop: `upload -n <neid> -m <BEP> -o` every few seconds for about 30 minutes, with NE edits mixed in. Set the m_clan trace to D1 and run `ps -ef | grep "clan_libssh -n <neid> -s 1"` every few seconds. Expected: never more than one process. Before the fix, check the m_clan trace for `Neid:<neid> Slot:1 Pid:... DEAD` / `NOT CLAN PROCESS` lines that line up with uploads.
3. Kill the owning clan and confirm m_clan respawns one clean clan, and that the FEP ends with slot 1 UP with no further bounce needed. Also kill a (forced) non-owner clan and confirm the FEP stays UP.
4. Run DNO on the NE right after step 3. Expected: no "CLI link is DOWN" denial.
5. Check the reporter's m_clan trace (`/upload/eric/8607`) for `DEAD`/`NOT CLAN PROCESS` entries for NE 7955 at about 12:50, 13:06 and 13:15. This confirms which branch of `clan_pid_status()` caused each duplicate spawn.

## Related issues
- Knowledge lesson #8271 (trace flag writers, not just readers): the bad decision here is made by a reader (m_clan reading `link_pid_N`), but the cause is found by listing every writer of that field (`set_clan_pid`, `proc_cnfg`, `l_bep_fep_msg_rdr`, `bffr_save_frm`, plus `shmjson_frm.cpp`/`load_shm.c` loaders).
- Knowledge lesson #4835 (stuck state after a reply): same shape on the FEP side. A late terminal message (DOWN from a dead clan) left stale state behind.
- Issue #8233 (enumerate all frmlnk disable writers): same class of bug, a shared `frame_link` field with several unsynchronized writers.

## Confidence
MEDIUM. Both defects are confirmed in the source: there is no single-instance guard, m_clan's liveness test relies on an unlocked `link_pid_N` that md overwrites, and `clan_ne_close()` reports DOWN without checking ownership. Which race caused each of the two observed pairs (torn read during the upload, versus a slow-exiting clan after the NE edit) is not proven without the m_clan trace in `/upload/eric/8607`.

<!-- RCA-CATEGORY: rca-cause:concurrency -->


