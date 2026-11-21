# Incident #2 — Independent Reconstruction Review

- Reviewer: Eric Lindemulder
- Primary reconstruction author: Hussein Harb
- Review date: 11/19/2026
- Jira issue: [SCRUM-200](https://njit-team-lbmxd47l.atlassian.net/jira/browse/SCRUM-200)
- Sealed syslog evidence: [syslog evidence](https://github.com/hdag-e/CyberOps-Team-7/blob/main/Evidence/Sprint_4/incident_logs/Incident%202%20syslogs.md)
- Finalized workbook / version:[Incident 2 reconstruction work sheet](https://github.com/hdag-e/CyberOps-Team-7/blob/main/Documentations/Playbooks/Incident%202%20Reconstruction%20Workbook.xlsx%20-%20Sheet1%20(1).pdf)
- Event catalogue:[Event Taxonomy](https://github.com/hdag-e/CyberOps-Team-7/blob/main/Documentations/Taxonomy_Triage/event_taxonomy.md)

## 1. Event Traceability

| Time | Observed evidence | Catalogue match | Workbook reference / reviewer finding |
|---|---|---|---|
| 11:36:58.661 | `10.20.50.1`: Failed SSH login for `secadmin`; client source address omitted. | EVT-03 as mapped by workbook; confirm catalogue scope. | Chronological order 1 — Failure supported, but this entry does not identify the client as `10.20.10.11`. |
| 11:36:59.760 | `10.20.50.1`: Failed SSH login for `secadmin` from `10.20.10.11`. | EVT-03 as mapped by workbook; confirm catalogue scope. | Chronological order 1 — Failed login and client address supported |
| 11:37:00.657 | `10.20.50.1`: Failed SSH login for `secadmin` from `10.20.10.11`. | EVT-03 as mapped by workbook; confirm catalogue scope. | Chronological order 1 — Third failure supported |
| 11:37:44.417 | `10.20.99.2`: Failed SSH login for `admin`; client source address omitted. | EVT-03 — Authentication failure. | Chronological order 2 — Failure supported |
| 11:37:46.643 | `10.20.99.2`: Successful `admin` login with `localport: 0`; client source address omitted. | N/A — no matching successful-login catalogue entry identified. | Chronological order 3 — Success supported.  |
| 11:39:34.856 | `10.20.99.2`: `Gi0/0/0` changed to administratively down. | EVT-01 — Interface state change/flap. | Chronological order 4 — Shutdown supported. does not show who changed it or why |
| 11:39:34.856 | `10.20.99.2`: Line protocol on `Gi0/0/0` changed to down. | EVT-01 — Interface state change/flap. | Chronological order 4 — shows down with the same timestamp as the previous shutdown |
| 11:39:36.764 | `10.20.99.2`: `%SYS-5-CONFIG_I` reports configuration activity from the console. | EVT-02 — Global configuration change. | Chronological order 5 — Notification supported. does not show operator or intent |


## 2. Timestamp and Clock-Skew Review

- **Timestamp field used to order events:**
 [Incident 2 reconstruction work sheet](https://github.com/hdag-e/CyberOps-Team-7/blob/main/Documentations/Playbooks/Incident%202%20Reconstruction%20Workbook.xlsx%20-%20Sheet1%20(1).pdf), chronological order, normalized timestamp. The work sheet orders the events in a chronological order using UTC time with miliseconds.

- **How the author checked for or handled clock skew:**
  How the author checked for or handled clock skew: the clock status / offset columns reports it was verified with a sync to 10.20.50.10 and reported offset of 0s
  
- **Ordering limitations:**
  Ordering limitation: Link and line-protocol messages with identical displayed timestamps cannot be placed in a finer order from this excerpt.
  
## 3. Major Conclusions and Supporting Evidence

| Workbook conclusion | Sealed Syslog evidence | Independent assessment |
| ------------------- | ---------------------- | ---------------------- |
| Order 1: An attacker from 10.20.10.11 attempted SSH brute force against SW-DIST-01. | Three failed secadmin logins reported by 10.20.50.1 between 11:36:58.661 and 11:37:00.657. Two entries identify client 10.20.10.11; the first does not. | **Partially supported.** Two of the attempts do verify the source as 10.20.10.11 but these logs do not establish malicious intent. It is not impossible for this to be a brute force attack |
| Order 2: The attacker pivoted from the distribution switch to RTR-INT-01. | A failed admin SSH login reported by 10.20.99.2 at 11:37:44.417. Does not show a client source address | **Not established by the reviewed evidence.** The failed login is verified from the evidence but as it does not show a client device with the login it is difficult to make the connection with the previous brute force attempt. |
| Order 3: The attacker successfully compromised the router after the failed login. | Successful admin login reported by 10.20.99.2 at 11:37:46.643, approximately 2.2 seconds after the failure. The message shows localport 0 and no client source address. | **Partially supported.** this does show a successful login was completed on the device but because there is no verified client device in the message it is difficult to connect to the previous messages |
| Order 4: The attacker shut down Gi0/0/0, severing upstream connectivity, and the interface remained down. | LINK and LINEPROTO messages at 11:39:34.856 report Gi0/0/0 administratively down and its line protocol down. No restoration of the ports is shown in the syslog | **Partially supported.** The evidence does show that the interface does go down and was not restored this does not prove intent but it does deserve to be investigated as it could cause impact to the network |
| Order 5: The actor exited configuration mode after shutting down the interface. | SYS-5-CONFIG_I at 11:39:36.764 reports “Configured from console by console,” approximately 1.9 seconds after the shutdown. | **Partially supported.** Console configuration is verified but  because of the lack of information in the log it does not show what configurations were changed or who made those changes. |

Assessment options:
- Supported
- Partially supported
- Not supported by the evidence reviewed


## 4. Limitations and Follow-up

- **Limitations already documented by the author:**
order 5 author note "Packet Tracer lacks TACACS+ command accounting to record exact CLI syntax"

- **New gaps identified during review:**
 Order 2-3 these logins do not show client devices making it difficult to link them to previous actions and 100% confirm that they were from the same person or part of one attack

- **Follow-up:**
Gap in order 2-3 could be packet tracer limitation more evidence and testing is needed to confirm this

## 5. Review Outcome and Handoff

- **Outcome:** Validated with issues
- **Summary:**
 while the evidence does give some credibility to the brute force attack it is hard to confirm this with missing client details in some of the login messages without those the syslog messages cannot be directly connected to previous actions and could be unrelated. It stands if this is a configuration issue or a packet tracer limitation, more testing is needed.
- **Documentation Lead:**
- **Handoff date:** 11/21/2026
- **Completed review record:** 
