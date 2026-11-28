# SSH password spraying (authorised lab test)

## Summary
I performed a password-spraying test on my Kali Linux VM. I tried one wrong password against each of five test accounts over SSH. The logs showed 1 failed login against each user. No successful login attempts were observed.

## Verdict and severity
- Verdict: True positive, benign (authorised test)
- Severity: Informational, because no successful attempts were observed and it was an authorised test from a local host
- Escalate if a login succeeds after failures, suspicious activity is observed after the login, a privileged account is targeted, or the source is unexpected.

## 5W
- Who: Source 127.0.0.1 (me); Targets: Alice, Bob, Carol, David, Emma
- What: Failed SSH logins across several accounts
- When: 2026-11-28T08:21:26Z (UTC) to 2026-11-28T08:23:45Z (UTC)
- Where: Kali VM [kali], SSH service
- Why: Authorised test of SSH logging and spray detection

## P2FUST
| Area | Finding |
|---|---|
| Protocols/Network | SSH, Source port including 52080, 49614, Destination Port 22, source and destination 127.0.0.1 |
| Processes | sshd-session |
| Files | system journal (log source) |
| Users | Alice, bob, carol, David, Emma (reported as invalid) ||
| Systems | Kali Linux ARM64 VM on UTM |
| Times | 2026-11-28T08:21:26Z to 2026-11-28T08:23:45Z |

## Timeline
| Time (UTC) | Event |
|---|---|
| 2026-11-28T07:58:21Z | SSH service started |
| 2026-11-28T08:21:26Z | First failed login |
| 2026-11-28T08:23:45Z | Last failed login |

## Evidence
![Failed SSH logins](../screenshots/ssh-failures.png)
Filter failed logins:
```bash
sudo journalctl -u ssh --since today -o short-iso | grep "Failed password"
```

Check for successful logins:
```bash
sudo journalctl -u ssh --since today -o short-iso | grep -E "Failed password|Accepted"
```

## Why the rule fires
Proposed rule: 5 or more distinct users fail from one source on one host within 5 minutes. This test meets it because multiple failed login attempts were observed to 5 distinct accounts.
The rule is not yet automated.

## TTPs vs IOCs
- TTP: Password Spraying (T1110.003): few password attempts across many accounts
- Observables: source 127.0.0.1 and the targeted usernames. These are test
  values, not indicators of a real compromise.

## False positives and blind spots
- False positive: the rule wrongly identifies the behaviour, such as several people mistyping passwords through one shared jump host.
- Blind spot: An attacker could stay under the threshold by attempting to login from different sources, or at a different time frame 

## Recommendations
1. Review the login attempts from the Source to check if any successful attempt was observed after failures.
2. Use SSH key authentication, disable password logins after confirming that key access works, and limit repeated failures
3. Suppress only approved scanner activity, limited by source, target and time window, with an expiry date. Do not suppress successful logins.

## Limitations
Single VM, local traffic, manual log review and a small number of events.
