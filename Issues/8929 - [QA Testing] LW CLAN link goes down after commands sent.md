# #8929 — [QA Testing] LW CLAN link goes down after commands sent

author: jsloop-LR · created: 2026-11-05T20:49:53Z · state: OPEN · milestone: 5.4.1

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

33

### Issue Simulated

Yes

### Hostname

linc12vm3

### Is this related to an existing issue? Enter that ID

_No response_

### Description

Its hard to give the specific scenario since logging doesnt show the commands but when making changes while logged directly into the NE, dno successfully runs however at some time during the process the CLI link drops.  Attempts to re-enable this link using NE managemtn fail.  attempting to bring up suing snmpne -n NEID -d 0 -C also fail

To reproduce ssh to NETFLEX@IP_OF_HOST and use INC_ROX_1 as PW.

send a command such as xcvr set xcvr 1/10 400GE or xcvr delete xcvr 1/10

The only way I could re-establish the clan link was to kill -9 m_clan and ncland process themselves.

The ability to disable/enable a NE shoujld be attanable from the NE management form as well as the core side by using current methods of snmpne -n neid -d1/0 -C

Also may be a good time to add a management feature that currently exists for netcland/restcland.

If kill -SIGHUP is done for the process ID of the deamon (netcland/restcland/tl1land) there is a trace file created at /usr/cnc/trace/restcland.1.sessions.md


Here ios a snap shot of the file

<img width="1569" height="500" alt="Image" src="https://github.com/user-attachments/assets/179979a6-396b-44a1-a5c5-e8c1b8550045" />


## Comments

### netflex-workflow-bot 2026-11-05T20:51:52Z

<!-- rca-bot:v1 -->

> ⚠️ **DRAFT / UNVERIFIED** - automated RCA. Do not act on this without engineer review.

@jsloop-LR The automated RCA needs more information before it can root-cause this issue:


### What I found so far
I could not do any analysis because I never got the issue's contents. This run's tool permissions blocked every command that would read them:

- `gh issue view "$ISSUE_NUMBER" ...` was rejected with "A variable in this command can't be checked before it runs".
- `echo "$ISSUE_NUMBER"` and `printenv ISSUE_NUMBER` were also rejected ("requires approval").
- `gh issue list ...` needed approval too, so I could not find the issue another way.

I did list the `./knowledge/` store (README plus about 50 lessons), but without the symptoms I couldn't pick which lessons apply or start tracing netFLEX code. I have not cited any source location, so nothing here is a guess about the cause.

### What I need
- **Workflow fix (maintainers):** let the RCA job run `gh issue view <N> --json title,body,labels,author,comments`, or expand the issue number into the prompt as a literal instead of `$ISSUE_NUMBER`. Allowing `gh` and `printenv`/`echo` of the run variables would also fix it.
- **Or, from the reporter, paste into the issue/comment:**
  - TID and NEID of the affected network element
  - Vendor, device/equipment type, card type, and firmware version
  - The netFLEX build tag / release (e.g. `inc55.0`)
  - The affected subsystem, GUI screen, or API endpoint, with expected and actual behavior
  - Runtime evidence: the full `dumpdno -n <NEID> -o` output, the relevant TL1 `rtrv-*` responses, and/or the `curl` request and response
  - Exact reproduction steps, and whether this used to work (with the last good build, if known)


