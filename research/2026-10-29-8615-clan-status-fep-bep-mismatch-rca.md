# #8615: clan CLI link status differs between FEP and BEP for Cisco 4200 (RCA)

- **Issue:** https://github.com/lightriversoftware/netflex/issues/8615 · Open · Milestone 5.4.1 · Important · AT&T (INC) · reported by efondren-LR, assigned to dnuzzo-LR
- **Worktree / branch:** `~/Git/netflex-8615` · `54.1/bug/8615-clan-status-fep-bep-mismatch` (off `origin/inc54.1` @ `09677c0a7`)
- **Related:** #8607 (same NE 7955, same system; duplicate clan_libssh). RCA: `~/WorkNotes/research/2026-10-29-8607-duplicate-clan-rca.md`
- **Status:** Code analysis only, no code changes. Eric's `clan.7955.1` trace and watch log in `/upload/eric/8615` are **not yet read** (sftp gpg cache was cold). Line numbers are from inc54.1.

## Symptom

NE 7955 (CISCO_4200_ROUTER) on the AT&T MultiBox:

| Box | `nestat` clan slot-1 | `es64_snmp_info` CLI row (type=2) `snmpLinkStat` | `Frmlnk` slot 1 |
|-----|----------------------|---------------------------------------------------|-----------------|
| BEP | UP                   | 1                                                 | `link_cli_1:1 clan1_modified:0 link_pid_1:1012` |
| FEP | **DOWN**             | **0**                                             | `link_cli_1:0 clan1_modified:1 link_pid_1:0` |

The BEP is correct: the clan runs there and is logged in. The FEP holds a stale DOWN in **two separate stores**:

- `Frmlnk[].link_cli_1`: `nestat` reads this. The output format matches `cnc/rcmd/src/dacstat.c:3145`.
- The es64 CLI row's `snmpLinkStat`: the DNO gate reads this. For Cisco 4200, `cnc/dno/src/dno.c:924-933` calls `snmpGetLinkStatus(neid,1,DST_CLI)` and denies with "CLI link is DOWN, please try again later." That is the customer impact seen in #8607.

## How CLI link status reaches the FEP

There are two independent paths:

1. **Event path: link alarm → screen → es64 + Frmlnk.**
   The clan calls `sendLinkAlm(..., DST_CLI, up/down)`. It sends UP once after a successful login (`clan_libssh.c:1739`) and DOWN in `clan_ne_close()` (`clan_libssh.c:846-848`). The dacs_msg goes from BEP md to the FEP. There, `screen`'s `genSnmpCardLinkAlm()` (`cnc/screen/src/snmpalm.c:858`) calls `snmpSetLinkStatusCardType()`, which runs `updateEs64snmpLinkState()` → `upd_es64_snmp_info_change_snmpLinkStat()` (`alcatel_es64_db.c:6959`) → `set_slot_link_status()`. That last call writes **both** the FEP es64 `snmpLinkStat` and `Frmlnk.link_cli_1`.
   - Each event is sent once. It is never re-sent while the link stays up.
2. **Periodic path: BEP frame-writer bulk bitmap → Frmlnk only.**
   About every `BEP_FRM_WTR_NESTAT_FREQ` (default 120s), `bffw_send_dacs_stat()` (`cnc/md/src/l_bep_fep_frm_wtr.cpp:653`, called at `:559`) sends `BULK_CLANn_DOWN` and `BULK_CLANn_UP` bitmaps. The FEP's `fbfr_set_bulk_bits()` (`l_fep_bep_frm_rdr.cpp:947-1005`) uses them to set **only `Frmlnk.link_cli_N`**. Cisco 4200 qualifies for this path: `CISCO_4200_ROUTER` → `SNMP_RTR_SWITCH` → `CLAN_ONLY` → `HAS_CLAN_CARD`.
   - Nothing here touches the FEP es64 `snmpLinkStat`.

## Root Cause

**The FEP's es64 CLI `snmpLinkStat` is updated only by one-shot link-alarm events. Nothing resyncs it periodically from the BEP. Once one UP event is lost or applied out of order, the FEP stays DOWN indefinitely**, and DNO is denied. Path 2 only repairs `Frmlnk.link_cli_N`, never es64 (`l_fep_bep_frm_rdr.cpp:947-1005` versus `alcatel_es64_db.c:6959`).

The known way to lose an UP is the one #8607 already documented. When clans are replaced (duplicates killed, or a restart), the outgoing clan's `clan_ne_close()` DOWN can reach FEP `screen` **after** the replacement clan's single UP. The new clan never sends another UP, so the FEP keeps DOWN.

### Aggravating defect: the FEP pushes its stale value back onto the BEP

`fbfw_sync_es64()` (`cnc/md/src/l_fep_bep_frm_wtr.cpp:922-1008`) runs on the FEP. It sends the FEP's **whole** es64 record, including `snmpLinkStat`, to the BEP as `ES64INFO_CSLS`. It runs on:

- every NE upload with the upload bit set, for example after an NE edit or `upload -n 7955 -o` (`:647`);
- the inactive-socket periodic upload (`:715`);
- frame-writer start or reconnect (`:408`, `:434`);
- a manual-sync signal (`:838`).

On the BEP, `bffr_proc_es64info()` (`l_bep_fep_frm_rdr.cpp:868`) calls `upd_es64_snmp_info_neId_slot()` (`alcatel_es64_db.c:6871`). That function rewrites the whole record and then sets `Frmlnk.link_cli_1` from it (`:6919-6934`), so the **BEP's live UP is overwritten with the FEP's stale 0**. The running clan then hits `if (!isLinkUp()) "#ERROR: my Link Status is DOWN"` → `end_it_all` (`clan_libssh.c:1746-1748`), drops the session, sends DOWN and exits. m_clan then restarts it. That is another clan replacement and another chance to reorder the DOWN and the UP, which feeds both #8615 and #8607.

The message name says the opposite of what the code does: `ES64INFO_CSLS` is "Change (**Save** Link Status)" (`include/md.h:263`), yet the handler doesn't keep the receiver's link status. `ES64INFO_CHG` → `upd_es64_snmp_info_save_snmpLinkStat()` does keep it.

### Not yet explained: why the FEP `Frmlnk.link_cli_1` is still 0

The periodic bulk (path 2) should put the FEP's `link_cli_1` back to 1 within about 120s, because the BEP has `link_cli_1=1 start_clan_1=1 link_enable_1=1`. The fact that it is still 0 means one of these:

- **H1:** The FEP's `fep_bep_frm_rdr` isn't applying bulks. It may be hitting `NOT ACTIVE. SKIPPING` (`l_fep_bep_frm_rdr.cpp:444-446`, `test_socket_protect_shm`), or the frm channel is down or cross-paired in ZMQ mode (see the md restart-storm memory).
- **H2:** Something on the FEP writes 0 again after each bulk. Example: repeated CLI DOWN link alarms processed by screen, or an `ES64INFO_CSLS` / `proc_es64info` (`md_cnc.c:1665`) applying the FEP's own es64 0 through `set_slot_link_status`.

The `fep_bep_frm_rdr` trace at D1/D2 (`BULK CLAN 1 UP COMPLETE` / `NeId:7955 CLAN1 UP.`) and a 30s loop of `fixequip report 7955 | grep link_cli_1` on the FEP will tell these apart.

### Incidental bugs found (same area, not the cause)

- `l_bep_fep_frm_wtr.cpp:993` and `:1034` send slot 4's bitmap as `BULK_CLAN3_DOWN`/`BULK_CLAN3_UP`, so FEP slot 4 is never synced and slot 3 gets clobbered.
- `l_bep_fep_frm_wtr.cpp:812`: slot 6 DOWN tests `link_enable_5`.
- `cnc/md/src/md_nethost.c:264-299`: every slot copies `clan1_modified`.
- `cnc/rcmd/src/dacstat.c:3165`: slot 3 DOWN filter tests `link_enable_4`.

## Proposed Fix

**Approach:** make the BEP authoritative for CLI link state on both stores, and stop the FEP from writing link state back.

1. **Don't let the FEP es64 sync overwrite BEP link state (main fix).**
   In `bffr_proc_es64info()` `ES64INFO_CSLS` (`l_bep_fep_frm_rdr.cpp:868`), use `upd_es64_snmp_info_save_snmpLinkStat()` for an existing record, falling back to add. That keeps the BEP's `snmpLinkStat`/`card_type` and stops `set_slot_link_status()` from clearing `link_cli_N` under a live clan.
   - The same change belongs in `md_cnc.c:1665` (`proc_es64info`, the MultiBox md path) when the receiver is the BEP.
   - **Need to confirm** that `upd_es64_snmp_info_save_snmpLinkStat()` (`alcatel_es64_db.c:~7041`) still calls `set_slot_link_status` with `link_enable`, so that GUI enable/disable still takes effect.
2. **Resync the FEP es64 CLI `snmpLinkStat` periodically from the BEP.**
   In `fbfr_set_bulk_bits()` `BULK_CLANn_UP/DOWN` (`l_fep_bep_frm_rdr.cpp:947-1005`): when the incoming state differs from the FEP es64 CLI row for (neid, `link_slot_N`), call `updateEs64snmpLinkState(neid, slot, DST_CLI, card_type, up)`. Only write on a change, so a 120s cycle doesn't hit ISAM for every NE.
   - This self-heals any lost or reordered UP or DOWN within one `NESTAT_FREQ`. It also covers the DNO gate.
3. **Fix the slot-4/6 bitmap copy-paste bugs** in `l_bep_fep_frm_wtr.cpp:812/993/1034`. They're cheap and in the same file.
4. *(Covered by #8607)* A per-(NE, slot) clan single-instance lock, which removes the duplicate-clan DOWN-after-UP source.

### Files

| File | Change |
|------|--------|
| `cnc/md/src/l_bep_fep_frm_rdr.cpp:868` | CSLS keeps the receiver's `snmpLinkStat` |
| `cnc/md/src/md_cnc.c:1665` | Same, for the md path (confirm which box receives it) |
| `cnc/md/src/l_fep_bep_frm_rdr.cpp:947-1005` | On CLAN bulk, reconcile FEP es64 CLI `snmpLinkStat` |
| `cnc/md/src/l_bep_fep_frm_wtr.cpp:812,993,1034` | Slot 4/6 copy-paste fixes |

### Sketch

```cpp
/* l_bep_fep_frm_rdr.cpp bffr_proc_es64info(), ES64INFO_CSLS */
case ES64INFO_CSLS:
	/* BEP owns link state (clan/snmp run here); keep ours, take FEP config. */
	if (upd_es64_snmp_info_save_snmpLinkStat(rptr) == FAILURE) {
		TRACE(D2, "UPDATE FAILED (neid=%d,slot=%d) TRYING ADD\n", neid, slot);
		if (add_es64_snmp_info(rptr) == FAILURE) ...
	}
```

```cpp
/* l_fep_bep_frm_rdr.cpp fbfr_set_bulk_bits() */
case BULK_CLAN1_UP:
	f->link_cli_1 = 1;
	fbfr_sync_cli_es64(neid, f->link_slot_1, 1);
	break;
...
case BULK_CLAN1_DOWN:
	f->link_cli_1 = 0;
	fbfr_sync_cli_es64(neid, f->link_slot_1, 0);
	break;

/**
 * @brief Bring the FEP es64 CLI row's snmpLinkStat in line with the BEP.
 *
 * Link-alarm events are one-shot; a lost/reordered UP leaves the FEP es64
 * DOWN forever (DNO gate reads it).  The periodic CLAN bulk is the BEP's
 * authoritative state, so reconcile on mismatch only.
 *
 * @param neid  NE id.
 * @param slot  CLI slot (Frmlnk link_slot_N).
 * @param up    BEP link state (1 = UP).
 */
static void fbfr_sync_cli_es64(int neid, int slot, int up)
{
	int cur = 0;
	if (slot <= 0 || snmpGetLinkStatus(neid, slot, DST_CLI, &cur) != SUCCESS)
		return;
	if (!cur != !up) {
		TRACE(D1, "NE:%d slot %d es64 CLI %d -> %d (BEP bulk)\n", neid, slot, cur, up);
		updateEs64snmpLinkState(neid, slot, DST_CLI, 0, up);
	}
}
```

Before relying on `updateEs64snmpLinkState`, check that `card_type` 0 is safe: it only overwrites `card_type` when the link is up (`alcatel_es64_db.c:6991`). Reading `card_type` first, as `snmpSetLinkStatus` does, would be safer.

## Risk / Blast Radius

- **Change 1** affects every NE type with es64 records (`HAS_ES64_REC`) on MultiBox. If any flow relies on the FEP pushing link status to the BEP on purpose (for example a GUI "clear link" or `clearalmslot`), it would stop working. Those tools run `snmpSetLinkStatus` locally and alarm-forward, so this is probably fine, but check `clearalmslot.c:285` and the `gui_equip.c` CSLS senders.
- **Change 2** adds ISAM writes on the FEP md reader, only on a mismatch. With many CLAN NEs after an outage, expect a burst of writes once, then none. The FEP reader must have `open_es64_snmp_info()` / `ct_init` available. It already links es64 (`bffr_*` uses it on the BEP side).
- **Change 2** doesn't raise or clear the CLI link **alarm**. The AAL could still show a stale COMLINK alarm. Decide whether to also clear it, or leave that to the next event.
- **gcc 4.8.5:** nothing new beyond C++98/C99.
- **Patchbuild (ask Dan):** md readers and writers from `cnc/md/src` (`bep_fep_frm_rdr`, `fep_bep_frm_rdr`, `bep_fep_frm_wtr`, maybe md). Restart md on both boxes.

## Test Plan

1. On a lab MultiBox (r9dev03 FEP / r9dev04 BEP) with a Cisco 4200 or a sim: once the clan is UP, use `fixequip` and `inc_db` on the FEP to set the FEP es64 CLI `snmpLinkStat=0` and `link_cli_1=0`. Expected: both return to 1 within about 120s. Today: es64 stays 0.
2. Same starting state, then run `upload -n <ne> -m <BEP> -o` from the FEP. Expected: the BEP clan stays logged in (no "my Link Status is DOWN"), and the BEP es64 and `link_cli_1` stay 1. Today: the BEP drops to 0 and the clan restarts.
3. Kill the clan repeatedly (`kill` the BEP clan_libssh in a loop with jitter). Expected: the FEP converges to the BEP's state within one NESTAT_FREQ every time.
4. DNO on the FEP succeeds after test 1 heals.
5. Slot-4 bulk fix: add an NE with a CLI on slot 4 and check that FEP `link_cli_4` tracks the BEP.

## Open Questions / Next Steps

- Read `/upload/eric/8615` (the `clan.7955.1` trace and the watch log). Look for "my Link Status is DOWN", the ordering of DOWN and UP `sendLinkAlm`, and the times the FEP es64 was pushed. That will confirm the CSLS overwrite loop.
- Get the FEP `fep_bep_frm_rdr` trace to settle H1 versus H2, which decides why FEP `Frmlnk` isn't healed by the bulk.
- Does `md_cnc.c proc_es64info` run on the BEP, the FEP or both in 5.4.1 ZMQ mode?
- Fold this into #8607's fix or ship it separately? They share the trigger but are independent defects.
