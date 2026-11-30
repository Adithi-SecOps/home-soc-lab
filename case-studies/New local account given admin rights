# New local account given admin rights (authorised lab test)

## Summary
I performed a test for the usecase "New local account given admin rights" on my Kali Linux VM. I created a new local account named "labtest" and added it to sudo group. 

## Verdict and severity
- Verdict: True positive, benign (authorised test)
- Severity: Informational, since it was an authorised test from a local host
- Escalate if the change is unapproved, the actor is unexpected, the new account logs in or runs privileged commands, or logs are tampered with.

## 5W
- Who: Actor: kali using sudo; Target: labtest
- What: Local account created and added to sudo group
- When: 2026-11-29T14:02:05Z (UTC) to 2026-11-29T14:02:27Z (UTC)
- Where: Kali VM [kali]
- Why: Authorised test of creation of a local account and adding it to sudo group

## P2FUST
| Area | Finding |
|---|---|
| Protocols/Network | No network activity found in the reviewed logs|
| Processes | sudo, useradd, usermod |
| Files | systemd journal (log source), account and group changes |
| Users | Actor: kali using sudo; target: labtest |
| Systems | Kali Linux ARM64 VM on UTM |
| Review Window | 2026-11-29T14:00:05Z to 2026-11-29T14:05:24Z |

## Timeline
| Time (UTC) | Event |
|---|---|
| 2026-11-29T14:02:05Z | New local account (labtest) created |
| 2026-11-29T14:02:27Z | labtest added to sudo group |

## Evidence
![Account creation and sudo group change](../screenshots/new-admin.png)
Creating a local account:
```bash
sudo useradd -m labtest
```

Adding the user to sudo group:
```bash
sudo usermod -aG sudo labtest
```

Check for user's ID and groups
```bash
id labtest
```

## Why the rule fires
Proposed rule: A new local account (labtest) was added to a sudo group within 10 minutes of creation on a local host. Here the gap was 22 seconds. The rule is not yet automated.

## TTPs vs IOCs
- T1136.001: Create Account: Local Account
- T1098.007: Additional Local or Domain Groups
- Observables: host "kali", account "labtest" (test values, not IOCs of a real compromise)

## False positives and blind spots
- False positive: a loosely written rule matches the word "sudo" in the command and mistakes it for a sudo group change.
- Benign positive: approved administrative activity 
- Blind spot: older accounts being added to sudo, accounts created in more than 10 minutes and added to sudo.

## Recommendations
1. Verify the change against an approved request.
2. If unauthorised, disable the account, remove its sudo access, preserve logs and review its activity.
3. Suppress only approved changes, limited by actor, account, host and time window.

## Limitations
Single VM, manual log review. Rule not automated
