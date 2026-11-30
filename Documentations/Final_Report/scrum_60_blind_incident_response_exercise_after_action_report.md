# SCRUM-60: Blind Incident Response Exercise & After-Action Report (Test T-14)

* **Project:** `CYBEROPS-07` — Alderton Manufacturing SOC & Incident Response Capability
* **Sprint / Jira Reference:** Sprint 5 · `SCRUM-60` (Subtasks `SCRUM-216`, `SCRUM-217`, `SCRUM-218`)
* **Acceptance Test Covered:** `T-14` — Week 8 End-to-End Blind Exercise Validation
* **Exercise Date:** November 30, 2026 (Simulated Topology Clock: `Tue Oct 6 2026`, `13:39`–`13:45 UTC`)
* **Exercise Lead / Stager (`SCRUM-216`):** Hasan (Group 3 — Blind Exercise & Infrastructure Test Lead)
* **Responding Analyst (`SCRUM-217`):** Eric Lindemulder (Analyst — did not stage scenario or view ground truth)
* **Peer Reviewer (`SCRUM-218`):** Hussein Harb / Eduardo Ulloa Acosta
* **Target Environment:** `CYBEROPS07_Configuration_v3_5.pkt` (Cisco Packet Tracer 8.2.1 / 9.0.1)

---

## Executive Summary

To validate whether an analyst who did not stage an incident can investigate, correlate, and respond using only `CYBEROPS-07`'s operational documentation, Group 3 conducted a controlled blind incident response exercise (`SCRUM-60` / `T-14`). Hasan staged a multi-stage SSH brute-force and unauthorized router configuration tampering scenario against `RTR-INT-01` (`10.20.99.2`) in `CYBEROPS07_Configuration_v3_5.pkt`, sealed the expected ground truth separately, and provided the raw `SRV-SYSLOG` (`10.20.50.10`) export and team reference documentation (`SCRUM-41` Event Taxonomy, `SCRUM-42` Triage Procedure, `SCRUM-43` Escalation Matrix, Manual Correlation Workbook, and Playbooks `PB-01` through `PB-04`).

The investigation successfully isolated pre-exercise administrative baseline logins (`13:39:15`–`13:39:41 UTC`) from the attack sequence starting at `01:40:33.686 PM` (`13:40:33 UTC`), identified three rapid SSH authentication failures from User VLAN workstation `10.20.10.11` (`localport: 22`) followed by a successful `admin` login (`01:40:40.005 PM`), and traced the subsequent unauthorized `Vlan30` configuration change (`01:41:23.420 PM`–`01:41:29.672 PM`). Crucially, the analyst followed the team's strict evidence-integrity rules—documenting Packet Tracer's `[Source: 0.0.0.0] [localport: 0]` reporting anomaly on `LOGIN_SUCCESS`, lack of TACACS+ command accounting, and `Vlan30` operational state behavior without fabricating attribution.

---

## Part 1 (`SCRUM-216`): Sealed Scenario & Expected Ground Truth

> **Control Integrity Note:** This section was authored and sealed by **Hasan** prior to releasing any logs to the responding analyst. Neither the scenario narrative nor the expected playbook mappings were shared before the investigation notes were locked.

### 1.1 Scenario Overview & Attack Chain

* **Scenario Title:** User-VLAN SSH Brute Force & Router Interface (`Vlan30`) Configuration Tampering
* **Threat Actor Profile:** Unauthorized operator on User VLAN 10 host `10.20.10.11` targeting internal routing gateway `RTR-INT-01` (`10.20.99.2`).
* **Staged Sequence (Executed in `CYBEROPS07_Configuration_v3_5.pkt`):**
  1. **Pre-Exercise Baseline Admin Noise (`01:39:15.393 PM` – `01:39:41.364 PM`):** Legitimate console logins (`[Source: 0.0.0.0] [localport: 0]`, `user: admin`) on `RTR-INT-01` (`10.20.99.2`) and `SW-DIST-01` (`10.20.50.1`) during exercise setup—retained in the raw log export to verify that the analyst separates baseline administrative activity from the attack chain.
  2. **Phase A — SSH Brute Force (`01:40:33.686 PM` – `01:40:35.528 PM`):** From `10.20.10.11`, the actor executes three rapid failed SSH login attempts against `RTR-INT-01` (`10.20.99.2`) targeting `user: admin` over `localport: 22`.
  3. **Phase B — Valid Account Compromise (`01:40:40.005 PM`):** On the fourth attempt, the actor successfully authenticates as `admin` on `RTR-INT-01` (`10.20.99.2`). *(Note: Packet Tracer logs `[Source: 0.0.0.0] [localport: 0]` in the syslog string even though the session was established over VTY/SSH, which is verified via `show users` showing `vty 0` active alongside `con 0`.)*
  4. **Phase C — Unauthorized Global Configuration & Interface Sabotage (`01:41:23.420 PM` – `01:41:29.672 PM`):** Inside global configuration mode on `RTR-INT-01` (`10.20.99.2`), the actor creates/brings up `interface Vlan30` (`01:41:23.420 PM`), immediately sets `shutdown` (`01:41:26.324 PM`, `administratively down`), and exits configuration mode (`01:41:29.672 PM`, `%SYS-5-CONFIG_I`).

### 1.2 Expected Ground Truth Outcomes

* **Earliest Confirmable Attack Evidence:** `10.06.2026 01:40:33.686 PM` (`13:40:33 UTC`) — First `%SEC_LOGIN-5-LOGIN_FAILED` on `RTR-INT-01` (`10.20.99.2`) from `10.20.10.11` (`localport: 22`).
* **Expected Taxonomy Classifications:**
  * `EVT-03` — Console/VTY Authentication Failure (`%SEC_LOGIN-5-LOGIN_FAILED` + follow-on `%SEC_LOGIN-5-LOGIN_SUCCESS`)
  * `EVT-01` — Interface State Flap (`%LINK-5-CHANGED: Interface Vlan30, changed state to up` $\rightarrow$ `administratively down`)
  * `EVT-02` — Global Configuration Change (`%SYS-5-CONFIG_I: Configured from console by console`)
* **Expected Triage & Escalation Tier (`SCRUM-42` / `SCRUM-43`):**
  * Escalate from **Tier 1** (initial SSH failures) $\rightarrow$ **Tier 2** (repeated failures within 15-minute window + post-failure `LOGIN_SUCCESS` + unexplained `EVT-02` config change) $\rightarrow$ **Tier 3 / Lead IR Analyst** if critical routing/SVI availability is impacted.
* **Expected Playbooks Triggered:**
  * Primary Entry Playbook: **`PB-01`** (Authentication Brute Force & Console Bypass)
  * Pivot / Disruption Playbooks: **`PB-02`** (Unauthorized Configuration Tampering) and **`PB-03`** (Network Availability Disruption & Interface Sabotage)
* **Expected Simulator Limitations / Undetermined Facts:**
  * `RTR-INT-01` logs `[Source: 0.0.0.0] [localport: 0]` on `LOGIN_SUCCESS` despite an active `vty 0` SSH session (`show users`), a known Packet Tracer telemetry quirk.
  * `%SYS-5-CONFIG_I` does not log exact CLI commands or operator identity (`TACACS+` unavailable); configuration changes must be confirmed via `show ip interface brief` and `show running-config`.

### 1.3 Raw `SRV-SYSLOG` (`10.20.50.10`) Evidence Export

Below is the unedited raw syslog export captured on `SRV-SYSLOG` (`10.20.50.10`) during the exercise (displayed in newest-first collector order as exported):

```text
10.06.2026 01:41:29.672 PM 10.20.99.2  %SYS-5-CONFIG_I: Configured from console by console
10.06.2026 01:41:26.324 PM 10.20.99.2 %LINK-5-CHANGED: Interface Vlan30, changed state to administratively down
10.06.2026 01:41:23.420 PM 10.20.99.2 %LINK-5-CHANGED: Interface Vlan30, changed state to up
10.06.2026 01:40:40.005 PM  10.20.99.2 %SEC_LOGIN-5-LOGIN_SUCCESS: Login Success [user: admin] [Source: 0.0.0.0] [localport: 0] at 13:40:40 UTC Tue Oct 6 2026
10.06.2026 01:40:35.528 PM  10.20.99.2 %SEC_LOGIN-5-LOGIN_FAILED: Login failed [user: admin] [Source: 10.20.10.11] [localport: 22] [Reason: Login Authentication Failed] at 13:40:35 UTC Tue Oct 6 2026
10.06.2026 01:40:34.059 PM  10.20.99.2 %SEC_LOGIN-5-LOGIN_FAILED: Login failed [user: admin] [Source: 10.20.10.11] [localport: 22] [Reason: Login Authentication Failed] at 13:40:34 UTC Tue Oct 6 2026
10.06.2026 01:40:33.686 PM 10.20.99.2 %SEC_LOGIN-5-LOGIN_FAILED: Login failed [user: admin] [Source: 10.20.10.11] [localport: 22] [Reason: Login Authentication Failed] at 13:40:33 UTC Tue Oct 6 2026
10.06.2026 01:39:41.364 PM 10.20.50.1 %SEC_LOGIN-5-LOGIN_SUCCESS: Login Success [user: admin] [Source: 0.0.0.0] [localport: 0] at 13:39:15 UTC Tue Oct 6 2026
10.06.2026 01:39:15.393 PM 10.20.99.2 %SEC_LOGIN-5-LOGIN_SUCCESS: Login Success [user: admin] [Source: 0.0.0.0] [localport: 0] at 13:39:15 UTC Tue Oct 6 2026
```

---

## Part 2 (`SCRUM-217`): Responding Analyst Investigation & CLI Verification Record

* **Responding Analyst:** Eric Lindemulder
* **Reference Documents Used:** `event_taxonomy.md` (`SCRUM-41`), `SCRUM-42` Triage Procedure, `SCRUM-43` Escalation Matrix, Manual Correlation Workbook, `PB-01`, `PB-02`, `PB-03`.

### 2.1 Chronological Event Classification (`SCRUM-41`)

Reordering the raw `SRV-SYSLOG` export chronologically (`01:39:15 PM` $\rightarrow$ `01:41:29 PM`) and verifying device clock alignment (`Oct 6 2026 UTC`) yielded the following classification:

| Seq | Timestamp (Collector) | Device IP (Host) | Syslog Mnemonic | Taxonomy ID & Event Name | Analyst Assessment |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `01:39:15.393 PM` | `10.20.99.2` (`RTR-INT-01`) | `%SEC_LOGIN-5-LOGIN_SUCCESS` | **`EVT-03` (Follow-on)** — Console Auth Success | **Baseline Noise** (Isolated console login with no prior failures or config changes) |
| 2 | `01:39:41.364 PM` | `10.20.50.1` (`SW-DIST-01`) | `%SEC_LOGIN-5-LOGIN_SUCCESS` | **`EVT-08` (Follow-on)** — Switch Console Auth Success | **Baseline Noise** (Isolated console login on distribution switch; no follow-on anomalies) |
| 3–5 | `01:40:33.686 PM` – `01:40:35.528 PM` | `10.20.99.2` (`RTR-INT-01`) | `%SEC_LOGIN-5-LOGIN_FAILED` | **`EVT-03`** — VTY Auth Failure (`localport: 22`) | **Brute Force Burst** (3 rapid failures in 1.84 seconds for `user: admin` from `10.20.10.11`) |
| 6 | `01:40:40.005 PM` | `10.20.99.2` (`RTR-INT-01`) | `%SEC_LOGIN-5-LOGIN_SUCCESS` | **`EVT-03` (Follow-on)** — Auth Success | **Compromise Pivot** (`user: admin` authenticated 4.48s after 3rd SSH failure; logs `Source: 0.0.0.0 / localport: 0`) |
| 7–8 | `01:41:23.420 PM` – `01:41:26.324 PM` | `10.20.99.2` (`RTR-INT-01`) | `%LINK-5-CHANGED` (`Vlan30`) | **`EVT-01`** — Interface State Flap (`up` $\rightarrow$ `admin down`) | **Unauthorized Interface Change** (`Vlan30` brought up then administratively shut down 2.9s later) |
| 9 | `01:41:29.672 PM` | `10.20.99.2` (`RTR-INT-01`) | `%SYS-5-CONFIG_I` | **`EVT-02`** — Global Configuration Change | **Configuration Tampering** (`Configured from console by console` 3.35s after `Vlan30` shutdown) |

### 2.2 Triage, Escalation & Correlation Decisions (`SCRUM-42` / `SCRUM-43`)

1. **Triage & Escalation:**
   * Three `%SEC_LOGIN-5-LOGIN_FAILED` messages within 2 seconds from User VLAN workstation `10.20.10.11` followed immediately by `%SEC_LOGIN-5-LOGIN_SUCCESS` (`01:40:40.005 PM`) triggered **`PB-01`** escalation from Tier 1 to **Tier 2 / Incident Lead**.
   * Subsequent `EVT-01` (`Vlan30` `administratively down` at `01:41:26.324 PM`) and `EVT-02` (`%SYS-5-CONFIG_I` at `01:41:29.672 PM`) with no active maintenance ticket triggered **`PB-02`** and **`PB-03`** integrity and availability verification.
2. **Noise Separation:**
   * The two `01:39:15 PM` and `01:39:41 PM` console logins (`localport: 0`) preceded the `10.20.10.11` SSH brute-force burst by over 52 seconds and produced zero configuration or interface events; separated as normal baseline admin activity.
3. **Evidence-Boundary Discipline:**
   * In Log #6 (`01:40:40.005 PM`), Packet Tracer emitted `[Source: 0.0.0.0] [localport: 0]` upon `LOGIN_SUCCESS`. Rather than guessing from syslog alone, I inspected `RTR-INT-01` directly via `show users`, confirming an active remote VTY session (`4 vty 0 admin idle 00:02:43`) alongside local console `con 0`.

### 2.3 Live CLI Verification & Playbook Execution (`RTR-INT-01`)

Following `PB-01`, `PB-02`, and `PB-03` Phases 2–5, I inspected `RTR-INT-01`, verified the unauthorized `Vlan30` state and active VTY session, restored `Vlan30` (`no shutdown`), and saved the configuration:

```ios
RTR-INT-01#show ip int brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0/0   10.20.250.2     YES manual up                    up
GigabitEthernet0/0/1   10.20.99.2      YES manual up                    up
GigabitEthernet0/0/2   unassigned      YES unset  down                  down
Vlan1                  unassigned      YES unset  administratively down down
Vlan30                 unassigned      YES unset  administratively down down

RTR-INT-01#show users
    Line       User       Host(s)              Idle       Location
*  0 con 0     admin      idle                 00:00:00
   4 vty 0     admin      idle                 00:02:43

RTR-INT-01#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
RTR-INT-01(config)#int vlan30
RTR-INT-01(config-if)#no shutdown
RTR-INT-01(config-if)#
*Oct 06, 13:44:27.4444: %LINK-3-UPDOWN: Interface Vlan30, changed state to down
RTR-INT-01(config-if)#end
RTR-INT-01#
*Oct 06, 13:44:43.4444: SYS-5-CONFIG_I: Configured from console by console
RTR-INT-01#copy running-config startup-config
Destination filename [startup-config]?
Building configuration...
[OK]
```

* **Post-Recovery Technical Observation:** Issuing `no shutdown` removed the `administratively down` state on `Vlan30` (`%LINK-3-UPDOWN: Interface Vlan30, changed state to down` at `13:44:27.4444 UTC`). Because `RTR-INT-01` is a routed gateway without Layer-2 switchports assigned to VLAN 30 (VLAN 30 SVI resides on `SW-DIST-01`), `Vlan30` remaining `down/down` rather than `up/up` is expected router behavior. Per `PB-01` and `PB-02` Phase 4, compromised `admin` credentials and VTY access restrictions (`10.20.20.0/24` management-only ACL) were noted for full baseline restoration.

---

## Part 3 (`SCRUM-218`): Ground Truth Comparison, Gaps & Lessons Learned

### 3.1 Expected vs. Observed Comparison

| Evaluation Dimension | Sealed Ground Truth (`SCRUM-216`) | Analyst Observed Result (`SCRUM-217`) | Status |
| :--- | :--- | :--- | :--- |
| **Earliest Attack Evidence** | `10.06.2026 01:40:33.686 PM` (`RTR-INT-01` first SSH failure from `10.20.10.11`) | `10.06.2026 01:40:33.686 PM` (`RTR-INT-01` first SSH failure from `10.20.10.11`) | **Exact Match** |
| **Attack Source & Target** | `10.20.10.11` (User VLAN 10) $\rightarrow$ `10.20.99.2` (`RTR-INT-01`) via SSH (`localport: 22`) | `10.20.10.11` $\rightarrow$ `10.20.99.2` (`RTR-INT-01`) via SSH; active `vty 0` verified via `show users` | **Exact Match** |
| **Unauthorized Config Action** | `interface Vlan30` brought `up` (`01:41:23`) then `shutdown` (`01:41:26`), followed by `%SYS-5-CONFIG_I` (`01:41:29`) | Confirmed `Vlan30` `administratively down` via `show ip int brief` and restored via `no shutdown` | **Exact Match** |
| **Baseline Noise Separation** | `01:39:15 PM` & `01:39:41 PM` console logins (`localport: 0`) are benign baseline noise | Properly separated from the `01:40:33 PM` SSH attack chain | **Exact Match** |
| **Taxonomy & Playbooks** | `EVT-03`, `EVT-01`, `EVT-02` $\rightarrow$ `PB-01`, `PB-02`, `PB-03` | Mapped `EVT-03`, `EVT-01`, `EVT-02` $\rightarrow$ executed `PB-01`, `PB-02`, `PB-03` | **Exact Match** |
| **Simulator Telemetry Quirks** | `LOGIN_SUCCESS` emits `[Source: 0.0.0.0] [localport: 0]` despite SSH VTY login; no TACACS+ CLI audit | Verified active `vty 0` session via `show users` instead of relying solely on syslog fields | **Handled Properly** |

### 3.2 Honest Documentation & Workflow Gaps Discovered

1. **Syslog `LOGIN_SUCCESS` Source/Port Reporting Quirk (`PB-01`):**
   * *Observation:* During the exercise, `RTR-INT-01` logged `[Source: 0.0.0.0] [localport: 0]` on `%SEC_LOGIN-5-LOGIN_SUCCESS` (`01:40:40.005 PM`) immediately after three `localport: 22` failures from `10.20.10.11`, while `show users` confirmed `vty 0` was active.
   * *Gap in Playbook:* `PB-01` documented intermittent Source IP omission on `LOGIN_FAILED`, but did not explicitly warn analysts that Packet Tracer IOS can also emit `[Source: 0.0.0.0] [localport: 0]` on `LOGIN_SUCCESS` for SSH sessions—which could mislead an analyst into thinking a physical console bypass occurred if they do not check `show users`.
2. **Router vs. Switch SVI Recovery State (`PB-03`):**
   * *Observation:* In `PB-03` Phase 5, recovery assumes re-enabling an interface transitions it to `up/up`. When `Vlan30` was re-enabled (`no shutdown`) on `RTR-INT-01`, it transitioned from `administratively down` to `down/down` because `RTR-INT-01` has no active Layer-2 switchports in VLAN 30.
   * *Gap in Playbook:* `PB-03` should note that clearing `administratively down` (`%LINK-3-UPDOWN: ... changed state to down`) confirms administrative recovery on unassigned/routed SVIs without L2 member ports.

### 3.3 Lessons Learned & Corrective Actions

| ID | Lesson Learned / Gap | Corrective Action | Owner | Status |
| :--- | :--- | :--- | :--- | :--- |
| **LL-01** | Packet Tracer can emit `[Source: 0.0.0.0] [localport: 0]` on `%SEC_LOGIN-5-LOGIN_SUCCESS` even for SSH VTY logins. | Add a note in `PB-01` Section 3 instructing analysts to always cross-check `show users` (`vty` vs. `con 0`) before concluding physical console access (`localport: 0`). | Hussein / Hasan | Documented |
| **LL-02** | Re-enabling a previously unused SVI (`Vlan30`) on a router transitions it from `administratively down` to `down/down` rather than `up/up`. | Clarify in `PB-03` Phase 5 that verifying removal of `administratively down` via `show ip interface brief` satisfies recovery when no L2 ports belong to that VLAN. | Hasan | Documented |
| **LL-03** | `SRV-SYSLOG` exports events in reverse chronological order (newest on top), which can confuse manual timeline reconstruction if not inverted first. | Add an explicit "Sort ascending (oldest-to-newest) before correlation" reminder in `SCRUM-42` / Manual Correlation Workbook. | Eric / Hasan | Documented |

---

## Part 4: Teammate Review & Repository Sign-Off (`SCRUM-218`)

| Role | Team Member | Verification Scope | Sign-Off Status | Date |
| :--- | :--- | :--- | :--- | :--- |
| **Exercise Lead / Stager** | Hasan | Staged scenario (`SCRUM-216`), captured raw logs & CLI outputs, and graded `SCRUM-218` comparison | **Approved** | 2026-11-30 |
| **Responding Analyst** | Eric Lindemulder | Executed blind investigation (`SCRUM-217`) using team documentation only | **Completed** | 2026-11-30 |
| **Peer Reviewer** | Hussein Harb | Reviewed `SCRUM-60` report alignment with `PB-01`–`PB-04` and Appendix F (`T-14`) | **Approved** | 2026-11-30 |