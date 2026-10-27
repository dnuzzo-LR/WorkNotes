# #8006 [QA Testing] LW DB Restore not sending CPY-MEM on MultiBox

- **URL:** https://github.com/lightriversoftware/netflex/issues/8006
- **State:** OPEN
- **Milestone:** 5.4.1
- **Labels:** bug rca-cause:edge-cases rca-complete 
- **Assignees:** dnuzzo-LR 

## Body

### Priority

Important

### Customer Affected

LightRiver Internal

### Issue Type

QA Testing (bug)

### Product

netFLEX

### Process Group

Feature QA Testing

### Software Release Detected

5.4.1

### Build Number

29

### Issue Simulated

Yes

### Hostname

holmvm39/41

### Is this related to an existing issue? Enter that ID

_No response_

### Description

holmvm39 is FEP
holmvm41 is BEP
Remote RDB holmvm56/57

Testing to see if commands are sent only since these are xlansims

Lambda Unite NEID 1

Watch placed on BEP and when DB restore is selected I see the ED-STATE command but not the CPY-MEM

```
10/02 15:18:18 [watch] [Particular NE - CONFIG]
[Monitor NE 1 ON]

10/02 15:18:41 [lan 12345 NE 1] [SDI/LAN/X25 - TO NE]
[ED-STATE-EQPT:NOKIA-LAMBDA-UNITE:system:T0003L:::mcond=Y;]

10/02 15:18:41 [lan 12345 NE 1] [SDI/LAN/X25 - FROM NE]
[

   NOKIA-LAMBDA-UNITE 26-10-02 15:18:41
M  T0003L COMPLD
;]
```

*****************************
this is an example of Single Box

```
Beginning RESTORE NE 1]

09/24 13:50:00 [watch on] [Restore Capture - CONFIG]
[Monitor Restore 1 ON]

09/24 13:50:02 [tl1land] [SDI/LAN/X25 - TO NE]
[ED-STATE-EQPT:NOKIA-LAMBDA-UNITE:system:T0003U:::mcond=Y;]

09/24 13:50:02 [tl1land NE 1] [SDI/LAN/X25 - FROM NE]
[

   NOKIA-LAMBDA-UNITE 26-09-24 13:50:02
M  T0003U COMPLD
;]

09/24 13:50:04 [tl1land] [SDI/LAN/X25 - TO NE]
[CPY-MEM:NOKIA-LAMBDA-UNITE::T00041::"sftp","ftp://10.18.0.100//usr/cnc/ne_backups/000001/1.2026_09_23.01_02_16.R1.5.0/","PRI",,restore;]

09/24 13:50:04 [tl1land NE 1] [SDI/LAN/X25 - FROM NE]
[

   NOKIA-LAMBDA-UNITE 26-09-24 13:50:04
M  T00041 COMPLD
;]```


## Comments

### netflex-workflow-bot — 2026-10-02T19:37:46Z

---
### 💡 Create Sub-Issues
To convert checked tasks into separate sub-issues, check the boxes above and then comment the following on this issue after it is created:

> `/create-subissues`

To create a complete list of release specific documents that need to be updated, comment the following on this issue after it is created:

> `/documentation-subissues`

### netflex-workflow-bot — 2026-10-02T19:37:47Z

## ✅ Issue Added to Projects

**Projects:**
- netFLEX_Development

**Fields configured for each project:**
- Status: Customer Issue
- Priority: Important
- Category: Customer Issue
- For what?: netFLEX
- Process Group: Feature QA Testing

**Milestone:** 5.4.1

---

<details>
<summary>🔍 Workflow Execution Log</summary>

```
============================================================
Starting workflow: Add New Feature Issue to Project(s)
============================================================
Issue Number: #8006
Repository: lightriversoftware/netflex
Organization: lightriversoftware

🔐 Verifying authentication and permissions...
✅ Authentication successful

🔍 Step 1a: Listing all available organization projects...
✅ Found 45 organization project(s):
   - #50: "Photon_Development"
     URL: https://github.com/orgs/lightriversoftware/projects/50
     ID: PVT_kwDOCdjFYs4Bkry3
   - #49: "[TEMPLATE] netFLEX_Development"
     URL: https://github.com/orgs/lightriversoftware/projects/49
     ID: PVT_kwDOCdjFYs4BkryU
   - #48: "@tmasse-LR's untitled project"
     URL: https://github.com/orgs/lightriversoftware/projects/48
     ID: PVT_kwDOCdjFYs4Bkrxq
   - #47: "Customer License Data Management"
     URL: https://github.com/orgs/lightriversoftware/projects/47
     ID: PVT_kwDOCdjFYs4Bjsng
   - #46: "VM Management"
     URL: https://github.com/orgs/lightriversoftware/projects/46
     ID: PVT_kwDOCdjFYs4Bjkjb
   - #45: "NPI"
     URL: https://github.com/orgs/lightriversoftware/projects/45
     ID: PVT_kwDOCdjFYs4BgwFO
   - #44: "@gralston-LR's untitled project"
     URL: https://github.com/orgs/lightriversoftware/projects/44
     ID: PVT_kwDOCdjFYs4BfAP9
   - #43: "Build/Patch Groups"
     URL: https://github.com/orgs/lightriversoftware/projects/43
     ID: PVT_kwDOCdjFYs4BbInf
   - #40: "POCs"
     URL: https://github.com/orgs/lightriversoftware/projects/40
     ID: PVT_kwDOCdjFYs4BNzlL
   - #39: "@nickz-LR's untitled project"
     URL: https://github.com/orgs/lightriversoftware/projects/39
     ID: PVT_kwDOCdjFYs4BNzhD
   - #38: "@celo-lrs's untitled project"
     URL: https://github.com/orgs/lightriversoftware/projects/38
     ID: PVT_kwDOCdjFYs4BNuim
   - #37: "@celo-lrs's untitled project"
     URL: https://github.com/orgs/lightriversoftware/projects/37
     ID: PVT_kwDOCdjFYs4BNmP2
   - #36: "Customers"
     URL: https://github.com/orgs/lightriversoftware/projects/36
     ID: PVT_kwDOCdjFYs4BNmK3
   - #35: "NPI"
     URL: https://github.com/orgs/lightriversoftware/projects/35
     ID: PVT_kwDOCdjFYs4BMnMP
   - #34: "Verizon"
     URL: https://github.com/orgs/lightriversoftware/projects/34
     ID: PVT_kwDOCdjFYs4BMnGT
   - #33: "@jgomillion-LR's untitled project"
     URL: https://github.com/orgs/lightriversoftware/projects/33
     ID: PVT_kwDOCdjFYs4BMjq3
   - #32: "Lumen"
     URL: https://github.com/orgs/lightriversoftware/projects/32
     ID: PVT_kwDOCdjFYs4BMjin
   - #31: "Comcast"
     URL: https://github.com/orgs/lightriversoftware/projects/31
     ID: PVT_kwDOCdjFYs4BMjih
   - #30: "Bell Canada"
     URL: https://github.com/orgs/lightriversoftware/projects/30
     ID: PVT_kwDOCdjFYs4BMjiJ
   - #29: "COLT"
     URL: https://github.com/orgs/lightriversoftware/projects/29
     ID: PVT_kwDOCdjFYs4BMjiF
   - #28: "DISA"
     URL: https://github.com/orgs/lightriversoftware/projects/28
     ID: PVT_kwDOCdjFYs4BMjh_
   - #27: "CrownCastleDeployment"
     URL: https://github.com/orgs/lightriversoftware/projects/27
     ID: PVT_kwDOCdjFYs4BMjhq
   - #26: "@kcinque5's untitled project"
     URL: https://github.com/orgs/lightriversoftware/projects/26
     ID: PVT_kwDOCdjFYs4BMMp2
   - #25: "@bcaleb-LR's untitled project"
     URL: https://github.com/orgs/lightriversoftware/projects/25
     ID: PVT_kwDOCdjFYs4BL9U8
   - #24: "@efondren-LR's untitled project"
     URL: https://github.com/orgs/lightriversoftware/projects/24
     ID: PVT_kwDOCdjFYs4BKHpM
   - #22: "nF Workflow Test"
     URL: https://github.com/orgs/lightriversoftware/projects/22
     ID: PVT_kwDOCdjFYs4BJlcS
   - #21: "@celo-lrs's untitled project"
     URL: https://github.com/orgs/lightriversoftware/projects/21
     ID: PVT_kwDOCdjFYs4BIo5c
   - #20: "Customer_Support"
     URL: https://github.com/orgs/lightriversoftware/projects/20
     ID: PVT_kwDOCdjFYs4BICAx
   - #19: "nIO"
     URL: https://github.com/orgs/lightriversoftware/projects/19
     ID: PVT_kwDOCdjFYs4BBzY0
   - #18: "Template"
     URL: https://github.com/orgs/lightriversoftware/projects/18
     ID: PVT_kwDOCdjFYs4BBzYe
   - #17: "nIO"
     URL: https://github.com/orgs/lightriversoftware/projects/17
     ID: PVT_kwDOCdjFYs4BBzX1
   - #16: "netFLEX_Development"
     URL: https://github.com/orgs/lightriversoftware/projects/16
     ID: PVT_kwDOCdjFYs4BAOhZ
   - #15: "Prism Development"
     URL: https://github.com/orgs/lightriversoftware/projects/15
     ID: PVT_kwDOCdjFYs4A_0ZN
   - #14: "Product"
     URL: https://github.com/orgs/lightriversoftware/projects/14
     ID: PVT_kwDOCdjFYs4A_zo0
   - #13: "Prism AI Hackathon"
     URL: https://github.com/orgs/lightriversoftware/projects/13
     ID: PVT_kwDOCdjFYs4A-z33
   - #12: "Prism Frontend - Tech Debt"
     URL: https://github.com/orgs/lightriversoftware/projects/12
     ID: PVT_kwDOCdjFYs4A7RJE
   - #10: "Dev-board"
     URL: https://github.com/orgs/lightriversoftware/projects/10
     ID: PVT_kwDOCdjFYs4AzhHe
   - #9: "netFLEX Demo"
     URL: https://github.com/orgs/lightriversoftware/projects/9
     ID: PVT_kwDOCdjFYs4AtOWf
   - #7: "@celo-lrs's untitled project"
     URL: https://github.com/orgs/lightriversoftware/projects/7
     ID: PVT_kwDOCdjFYs4AqZj_
   - #6: "OptimalOps"
     URL: https://github.com/orgs/lightriversoftware/projects/6
     ID: PVT_kwDOCdjFYs4AqVSs
   - #5: "Backend Kanban"
     URL: https://github.com/orgs/lightriversoftware/projects/5
     ID: PVT_kwDOCdjFYs4AqQXN
   - #4: "@celo-lrs's untitled project"
     URL: https://github.com/orgs/lightriversoftware/projects/4
     ID: PVT_kwDOCdjFYs4Ap1wF
   - #3: "Security"
     URL: https://github.com/orgs/lightriversoftware/projects/3
     ID: PVT_kwDOCdjFYs4An9C4
   - #2: "@nickz-LR's untitled project"
     URL: https://github.com/orgs/lightriversoftware/projects/2
     ID: PVT_kwDOCdjFYs4An9A8
   - #1: "Prism"
     URL: https://github.com/orgs/lightriversoftware/projects/1
     ID: PVT_kwDOCdjFYs4AfSyt

📄 Step 1b: Fetching issue details...
✅ Issue node ID: I_kwDOPaKJOc8AAAABUrL5EA

🎯 Step 1c: Extracting selected products...
   Upgrade label present: false
   Label Type field present: false
   Detected as upgrade issue: false
   Enhancement label present: false
   Priority field present: true
   Detected as feature issue: false
   Selected products from template: netFLEX

🎯 Step 1d: Finding project boards...
   Regular issue - routing to product-specific projects...
✅ Found project for netFLEX: #16 "netFLEX_Development"

🏷️  Step 2: Processing Issue Type and Label...
   Found Issue Type: "QA Testing (bug)"
   Issue Type: QA Testing - setting label to "bug"
✅ Applied label: "bug"

📊 Step 2b: Extracting Priority...
   Found Priority: "Important"

👥 Step 2b2: Extracting Customer Affected...
   Found Customer Affected: "LightRiver Internal"

📊 Step 2c: Extracting Process Group...
   Found Process Group: "Feature QA Testing"

🔍 Step 2d: Checking QA Team Found checkbox...
   QA Team Found: false

🔍 Step 2d2: Checking Issue Type section for Status determination...
   Issue Type Development/Project: false

🔗 Step 2e: Checking for related issue (parent)...
   Customer issue detected, checking for related issue field...
   Found related issue field: "_No response_"
   Related issue field is empty or has default value, skipping parent assignment

🎯 Step 4: Processing Targeted Release / Software Release Detected / Milestone...
   Found Release: "5.4.1"
   Searching for milestone "5.4.1" in 9 available milestones...
✅ Successfully set milestone to: "5.4.1"

📋 Step 5: Processing selected project boards...


============================================================
Processing project: netFLEX_Development (netFLEX)
============================================================
📋 Fetching project data for #16...
✅ Found project: "netFLEX_Development"
   Project ID: PVT_kwDOCdjFYs4BAOhZ

➕ Adding issue to project...
✅ Added issue to project
   Item ID: PVTI_lADOCdjFYs4BAOhZzg-NDK0

📝 Configuring project fields...

   Customer issue detected - setting Status to "Customer Issue"
🔍 Setting Status to: "Customer Issue"...
🔧 Setting "Status" to "Customer Issue"...
   Found field [ID: PVTSSF_lADOCdjFYs4BAOhZzgzGB7Y]
   Found option [ID: 0ddbe6b5]
✅ Successfully set "Status" to "Customer Issue"

🔍 Setting Priority field...
🔧 Setting "Priority" to "Important"...
   Found field [ID: PVTSSF_lADOCdjFYs4BAOhZzgzGCBM]
   Found option [ID: 81a5486e]
✅ Successfully set "Priority" to "Important"

👥 Setting Primary Customer field...
🔧 Setting "Primary Customer" to "LightRiver Internal"...
   Found field [ID: PVTSSF_lADOCdjFYs4BAOhZzg2LE4w]
   Found option [ID: 4f085b91]
✅ Successfully set "Primary Customer" to "LightRiver Internal"

🔍 Setting Category field...
   Customer issue detected, setting Category to "Customer Issue"
🔧 Setting "Category" to "Customer Issue"...
   Found field [ID: PVTSSF_lADOCdjFYs4BAOhZzgz8xsY]
   Found option [ID: 9b5f3844]
✅ Successfully set "Category" to "Customer Issue"

🔧 Setting "For what?" to "netFLEX"...
   Found field [ID: PVTSSF_lADOCdjFYs4BAOhZzgz8ysE]
   Found option [ID: f803684d]
✅ Successfully set "For what?" to "netFLEX"

🔍 Setting Process Group to: "Feature QA Testing"...
🔧 Setting "Process Group" to "Feature QA Testing"...
   Found field [ID: PVTSSF_lADOCdjFYs4BAOhZzgz8zOk]
   Found option [ID: 34648428]
✅ Successfully set "Process Group" to "Feature QA Testing"

🔍 Extracting Support Level from issue...
   No Support Level found in issue body

👤 Setting Created By field...
🔧 Setting "Created By" to "jsloop-LR"...
   Found field [ID: PVTF_lADOCdjFYs4BAOhZzg6gmbs]
✅ Successfully set "Created By" to "jsloop-LR"

✅ Completed processing for netFLEX project

============================================================
✅ Successfully processed 1 project(s)
============================================================

📋 Step 6: Retrieving final issue state...

💬 Step 7: Posting create-subissues instructions...
✅ Posted create-subissues instructions

💬 Step 8: Posting summary comment...
============================================================
Workflow completed successfully!
============================================================
```

</details>

### netflex-workflow-bot — 2026-10-02T19:42:23Z

<!-- rca-bot:v1 -->

> ⚠️ **DRAFT / UNVERIFIED** - automated RCA. Do not act on this without engineer review.

## Root cause analysis

**Issue facts:** Nokia/Lucent Lambda Unite (`LUC_LUNITE`), NEID 1, TID `NOKIA-LAMBDA-UNITE`, xlansim. Setup is MultiBox: FEP holmvm39, BEP holmvm41, remote RDB holmvm56/57. Release 5.4.1 build 29. On MultiBox, DB Restore sends `ED-STATE-EQPT:...:mcond=Y`, the NE answers `COMPLD`, and then nothing else is sent. No `CPY-MEM` follows, and no `mcond=N` rollback either. The same NE on a single box sends `ED-STATE-EQPT`, then `CPY-MEM ... restore`, and both complete.

**Code path.** `cpymem_dmx_backup_restore` (`cnc/cpymem/src/cpymem_dmx.c`) sends a Lunite restore to `cpymem_dmx_restore_sysctl`:

```c
ret = cpymem_dmx_restore_sysctl(action, neid, tfile);
```

In `cpymem_dmx_restore_sysctl` (`cnc/cpymem/src/cpymem_dmx.c`, ~L601-644) the order is:

```c
if (frm_dtype(neid) == LUC_LUNITE) {
    // need to put LUNITE into MCOND
    sprintf(cmd, "ED-STATE-EQPT:%s:system:%s:::mcond=Y;", "%s", "%s");
    if (SUCCESS != (ret = cpymem_sndrcv(action, neid, cmd, 0)))
        return ret;                                   // (A)
}

if (MultiBoxEMS) {
    cpymem_system(neid, "mkdir -p /usr/cnc/ne_backups/%06d >/dev/null 2>&1", neid);
    // Only Copy in MultiBoxEms otherwise use the file in-place
    if (FAILURE == cpymem_copy_to_tmp(neid, File, File))
        return FAILURE;                               // (B)
}
...
ret = cpymem_sndrcv(action, neid, cmd, 0);            // CPY-MEM
```

Once `ED-STATE-EQPT` has gone out, only two `return` statements can stop the code before `CPY-MEM` is sent. The rest of the code between them is `sprintf`/`strcpy` and cannot fail. Both returns skip the `mcond=N` rollback, which only exists in the failure branch after `CPY-MEM`. The reporter's trace matches that: no `CPY-MEM` and no `mcond=N`.

**Prime suspect: (B), the FEP→BEP copy of the backup that only runs on MultiBox.** This step runs only when `MultiBoxEMS` is set (FEP/BEP topology), which is why single box works. `cpymem_copy_to_tmp` (`cnc/cpymem/src/cpymem.c`) does this when `MultiBoxEMS` is set:

```c
ret =
    cpymemSystem("scp -o BatchMode=yes -r -q %s %s:%s 2>/dev/null", File, bephost,
    tmpfile);
```

- It copies the backup directory from the FEP to the same path on the BEP, e.g. `scp -r -q /usr/cnc/ne_backups/000001/1.<ts>.R1.5.0/ <bep>:/usr/cnc/ne_backups/000001/1.<ts>.R1.5.0/`. `make_file_string` adds a trailing `/` to both paths for `LUC_LUNITE`: `// target for unite is a directory` / `strcat(File, "/");`.
- If the copy fails, the function returns FAILURE and the restore stops at (B). Possible reasons: no non-interactive ssh key from FEP to BEP for the cpymemd user (`BatchMode=yes`), `cpymem_bephost` cannot resolve the BEP from the config file, the backup directory is not on the FEP, or `scp` (SFTP-mode in newer OpenSSH) rejects a trailing-slash remote target that doesn't exist yet.
- `-q` and `2>/dev/null` throw away the real `scp` error. The only output is `cpymemErr(Optr, "FAILED [%s]", cmd)` in `cpymemSystem`, so the GUI/restore output says nothing more specific than "FAILED [scp …]".

**Secondary suspect: (A), the `ED-STATE-EQPT` reply never reaches the FEP's cpymem.** `cpymem_sndrcv_wk` (`cnc/cpymem/src/cpymem_msg.c`) does not expect an event for this command (`if ((frm_dtype(neid) == LUC_LUNITE) && strstr(cmd, "ED-STATE-EQPT")) got_evt = TRUE;`), but it still waits for the COMPLD. The watch on the BEP shows the COMPLD arriving from the NE. If that reply is not routed back from the BEP to the FEP's cpymemd, the wait ends after `Restore_lu_timeout` and the restore stops at (A). This would show as a long pause (the Lunite restore timeout) followed by a failure. Path (B) fails within seconds of the ED-STATE.

**Code defect either way.** `cpymem_dmx_restore_sysctl` puts the NE into maintenance (`mcond=Y`) *before* it does the local staging that can fail (copying the file to the BEP). A failure then leaves the NE in `mcond=Y` with no rollback. The sibling `cpymem_10g_restore` (`cnc/cpymem/src/cpymem_10g.c`) uses the safe order: it stages first and only then sends `ED-STATE-EQPT`.

```c
if (MultiBoxEMS) {
    // Only Copy in MultiBoxEms otherwise use the file in-place
    if (FAILURE == cpymem_copy_to_tmp(neid,File,File))
    return FAILURE;
}

// need to put LUNITE into MCOND
sprintf (cmd, "ED-STATE-EQPT:%s:system:%s:::mcond=Y;", "%s", "%s");
```

`git log` shows no recent change to these blocks; the last edits were the #6607 Semgrep cleanup and #6992. This looks like a long-standing MultiBox-only gap, not a 5.4.1 regression.

## Recommended fix

1. **Diagnostics first (minimal, do this first).** In `cpymem_copy_to_tmp`'s `MultiBoxEMS` branch, drop `-q` and the `2>/dev/null`, or capture stderr into `Errbuf`/`Optr`. In `cpymem_dmx_restore_sysctl`, write a clear message before each early return, e.g. `"Unable to stage backup %s on BEP %s"`. The operator then sees why the restore stopped instead of a silent stop after ED-STATE.
2. **Reorder and roll back in `cpymem_dmx_restore_sysctl`** to match `cpymem_10g_restore`:
   ```diff
   +	if (MultiBoxEMS) {
   +		cpymem_system(neid, "mkdir -p /usr/cnc/ne_backups/%06d >/dev/null 2>&1", neid);
   +		if (FAILURE == cpymem_copy_to_tmp(neid, File, File)) {
   +			fputs("Unable to copy backup to BEP; restore aborted, NE not placed in MCOND\n", Optr);
   +			return FAILURE;
   +		}
   +	}
   +
    	if (frm_dtype(neid) == LUC_LUNITE) {
    		sprintf(cmd, "ED-STATE-EQPT:%s:system:%s:::mcond=Y;", "%s", "%s");
   -		if (SUCCESS != (ret = cpymem_sndrcv(action, neid, cmd, 0)))
   -			return ret;
   +		if (SUCCESS != (ret = cpymem_sndrcv(action, neid, cmd, 0))) {
   +			if (MultiBoxEMS) cpymem_rm_tmp(neid, File);
   +			return ret;
   +		}
    	}
   -
   -	if (MultiBoxEMS) {
   -		cpymem_system(neid, "mkdir -p /usr/cnc/ne_backups/%06d >/dev/null 2>&1", neid);
   -		if (FAILURE == cpymem_copy_to_tmp(neid, File, File))
   -			return FAILURE;
   -	}
   ```
3. **If (B) is confirmed and the cause is the path or trailing slash:** in the `MultiBoxEMS` branch, copy to the parent directory instead (`scp -r <File without trailing /> <bep>:/usr/cnc/ne_backups/%06d/`). That copy works whether or not the target exists. Today, if the BEP already has the directory left over from an earlier run, `scp` nests it and the NE gets the wrong path. Also use the `file` argument instead of the global `File` in `cpymem_copy_to_tmp`. Today the function ignores its own `file` parameter, which is harmless here but a latent bug for other callers.
4. **If (A) is confirmed:** the defect is in how the FEP/BEP response is routed back to cpymemd for `CPYMEM_CMD` responses, not in `cpymem_dmx.c`. Follow up in the screen/lan response path.

## Patchbuild notes

- Changes to `cpymem_dmx.c` / `cpymem.c` rebuild the `cpymem` objects in `cnc/cpymem/src`, i.e. the `cpymemd` daemon binary, plus `cpymem` if built separately.
- Install on the **FEP**, where cpymemd runs the restore, and restart cpymemd there. No BEP binary change unless (A) turns out to be the cause.
- A full INC application restart is not expected. Restarting cpymemd should be enough.
- For the ssh-key or BEP-resolution causes of (B), fix the environment: set up passwordless ssh FEP→BEP for the cpymemd user, check the BEP entry in the machine config. No rebuild needed for that, but item 1 should still go in so it is visible next time.

## Validation plan

1. Before any change, collect the evidence that tells (A) from (B):
   - the restore job output/error text for this run (look for `FAILED [scp -o BatchMode=yes -r -q ...]`)
   - the cpymemd trace on the FEP at D1+ (`cpymem_copy_to_tmp return(...)` and `Running [scp ...]`)
   - the time from the ED-STATE COMPLD to the restore being reported failed: seconds points to (B), roughly `Restore_lu_timeout` points to (A)
   - run by hand on holmvm39, as the cpymemd user, the same `scp -o BatchMode=yes -r /usr/cnc/ne_backups/000001/<backup>/ holmvm41:/usr/cnc/ne_backups/000001/<backup>/`
2. After the fix, repeat the reporter's steps: watch on BEP holmvm41 for NE 1 and run DB Restore from FEP holmvm39. The watch should show `ED-STATE-EQPT ... mcond=Y` → COMPLD → `CPY-MEM:...,"PRI",,restore;` → COMPLD, matching the single-box trace.
3. Negative test: break FEP→BEP ssh on purpose (e.g. move the key aside) and run the restore again. Expect no `ED-STATE-EQPT` to be sent, a clear "unable to copy backup to BEP" error, and the NE never left in MCOND.
4. Regression check: run the single-box Lunite restore and a MultiBox restore for a TSS5 (`ALC_1850_TSS5`). Both share `cpymem_dmx_restore_sysctl`.

## Related issues

- `knowledge/issue-4927-rank-reachable-defects-name-prime-suspect.md`: only the two early returns can be reached with these inputs; (B) is named as the prime suspect.
- `knowledge/issue-5117-diagnostics-over-selfheal-fix.md`: the recommendation starts with surfacing the `scp` error.
- `knowledge/issue-7564-verify-sibling-reference-implementation.md`: the sibling `cpymem_10g_restore` was checked. It has the correct stage-before-MCOND order, so it is not part of the fix.
- `knowledge/issue-4835-clear-inflight-state-on-any-reply.md`: same shape. A failure part-way through leaves device state (MCOND) set; roll it back on every terminal path.

## Confidence

MEDIUM. The code proves the restore stopped at one of two early returns between `ED-STATE-EQPT` and `CPY-MEM`, and only the MultiBoxEMS copy step explains "single box works, MultiBox doesn't". The issue does not include the restore error text or cpymemd trace needed to rule out the reply-routing timeout (A).

<!-- RCA-CATEGORY: rca-cause:edge-cases -->


### jsloop-LR — 2026-10-02T19:46:26Z

Nokia 1665 DMX

<img width="460" height="173" alt="Image" src="https://github.com/user-attachments/assets/274a5952-be46-4e85-a6d8-0d6728bf1e8d" />

No cpy mem command
```
10/02 15:40:03 [watch] [Particular NE - CONFIG]
[Monitor NE 4 ON]

10/02 15:40:17 [lan 12345 NE 4] [SDI/LAN/X25 - TO NE]
[RTRV-ULS:NOKIA-DMX-1::T000BA;]

10/02 15:40:17 [lan 12345 NE 4] [SDI/LAN/X25 - FROM NE]
[

   NOKIA-DMX-1 26-10-02 15:40:17
M  T000BA COMPLD
   "$aid:TCPIP=disabled"
;]
```

---

## Engineer RCA (2026-10-27, inc54.1 @ ea21075aa, verified on holmvm39/41)

### Facts gathered from the boxes
- `MULTI_BOX_EMS=1` and `SSH_BACKUP=1` on both boxes, and the EMS feature is present, so **MultiBoxEMS=1**. The FEP→BEP staging copy runs.
- FEP trace `/usr/cnc/trace/cpymem.1` and `cpymem.4` show the whole restore lasted **~3.5 s (NE 1, 15:18:39→15:18:42.5)** and **~4.6 s (NE 4, 15:40:13.7→15:40:18.3)**. Both runs ended ~1 s after the last NE command. **No timeout.**
- The restore's return value (`ret` printed in the restore-off TRACE, cpymem.c:1284) is **-1 = FAILURE**, not B_DTMO_ERR (121). This rules out the "reply not routed back" theory (A).
- On the BEP, `/usr/cnc/ne_backups/000001` (mtime Sep 29 17:05) and `000004` (mtime **Oct 2 15:40**) are mode 700 and owned by cmm, nlink=3. Each holds a child directory created at restore time, so the `ssh mkdir` and at least the start of the `scp` ran.
- The FEP backup dirs/files are cmm-owned 775/664, 25-byte sim files, readable.
- Reproducing `scp -o BatchMode=yes -r -q SRC/ bep:DST/` (OpenSSH 8.7 FEP → 9.9 BEP) as dan works when DST is missing, and **nests** (`DST/x/x`) when DST already exists.

### Root cause
The Lambda Unite and DMX failures are the same thing. `cpymem_dmx_restore_sysctl` returns FAILURE from the MultiBoxEMS staging step `cpymem_copy_to_tmp` (cpymem_dmx.c:609-614 → cpymem.c:1944-1947). It returns after ED-STATE mcond=Y / RTRV-ULS and before CPY-MEM. The early return also skips `cpymem_rm_tmp`, which is why the BEP dirs are left behind. The DMX 6-minute RTRV-ULS stall theory is WRONG: NE 4 finished within 1 s of RTRV-ULS.

Why `scp` reports failure: the files arrive on the BEP, so the leading hypothesis is that **`system()` returns -1/ECHILD because SIGCHLD is SIG_IGN in the cpymem process**:
- `gui_restapi()` (cnc/userproc/src/gui_restapi.c:188) sets `signal(SIGCHLD, SIG_IGN)` in the USER process and never restores it.
- gui.c:17591 then runs `system("/usr/cnc/bin/cpymem restore ...")`. SIG_IGN survives exec.
- cpymem `main()` never resets SIGCHLD. `cpymem_10g.c:91` already applies a one-off `signal(SIGCHLD,SIG_DFL)` for the same class of problem.
- Single box isn't affected because no `system()` result is checked between ED-STATE and CPY-MEM there.
- NOT yet confirmed live: the USER processes checked today do not have SIGCHLD ignored, but none had gone through gui_restapi.

### To confirm (needs cmm or root on holmvm41)
`ls -laR /usr/cnc/ne_backups/000001 /usr/cnc/ne_backups/000004`. If the `backup` file is present (and nested `1.x/1.x/` for NE 1), scp succeeded and system() lied.

### Fix
1. `cpymem.c main()`: `signal(SIGCHLD, SIG_DFL)` at startup. cpymem depends on system() exit codes everywhere.
2. `cpymem_dmx_restore_sysctl`: stage before mcond=Y; send mcond=N on any failure after mcond=Y; call rm_tmp on every exit.
3. `cpymem_copy_to_tmp`: copy into the parent dir (no nesting on retry), use the `file` arg instead of the global `File`, and stop discarding scp stderr.
4. (separate) `gui_restapi`: restore the previous SIGCHLD disposition after fork, or reap with waitpid.
