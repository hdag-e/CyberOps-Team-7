# Incident Response Playbook: PB-03 — Network Availability Disruption & Interface Sabotage

## 1. Metadata & Alignment
* **Playbook ID:** `PB-03`
* **Version:** `v1.0`
* **Author:** Group 3 — Blind Exercise & Infrastructure Test Lead
* **Peer Reviewer:** [Teammate Name] (via GitHub PR)
* **Framework Alignment:** NIST SP 800-61 Rev. 2
* **Event Taxonomy ID & Named Event:**
  * `EVT-01` — Interface State Flap
  * `EVT-05` — Device Reload / Cold Start
* **Triage Priority / Severity:**
  * `EVT-01`: Analytical Severity **Low to Medium** (Operational **Tier 1: Routine** for single scheduled flap $\rightarrow$ **Tier 2: Investigate / Correlate** for $>3$ flaps in 5 minutes or unapproved core link state change; escalates to **Tier 3** when critical transit/SVI availability is severed)
  * `EVT-05`: Analytical Severity **High** (Operational **Tier 3: Escalate / Immediate Action**)
* **Escalation Path:** Tier 1 SOC Intake (`SRV-SYSLOG` triage) $\rightarrow$ Tier 2 Correlation Analyst (change-control & neighbor correlation) $\rightarrow$ **Tier 3 Lead IR Analyst / Network Infrastructure Lead** (immediate containment and service restoration per `SCRUM-43` Escalation Matrix)
* **MITRE ATT&CK Mapping:**
  * **Tactic(s):** Impact (`TA0040`)
  * **Technique(s):**
    * Network Denial of Service (`T1498`) — Supported by observed administrative interface/SVI shutdown telemetry (`%LINK-5-CHANGED: ... administratively down` and `%LINEPROTO-5-UPDOWN`) severing transit routing (`RTR-INT-01` `Gi0/0/0`) or server-segment SVI reachability (`SW-DIST-01` `Vlan30`).
    * System Shutdown/Reboot (`T1529`) — Supported by unexpected core device restart indicators (`%SYS-3-RESTART`, `%SYS-5-RESTART`, `%PMAN-5-EXITACTION`, or post-reload clock reset / routing adjacency drop) on `RTR-INT-01`.
* **Unsupported / Partial Mappings:**
  * **Pre-Boot Reload Syslog Suppression (`EVT-05` / `T1529`):** Cisco Packet Tracer clears console/memory state and tears down IP interfaces before a remote UDP/514 syslog trap can be transmitted when `reload` is issued. Pre-boot reload traps are unlogged in `SRV-SYSLOG`; detection relies on post-boot restart messages, clock-epoch resets, or sudden loss of device telemetry/routing adjacency.
  * **Command-Level Audit Attribution (`EVT-02` / `EVT-01`):** Packet Tracer logs configuration mode exit (`%SYS-5-CONFIG_I: Configured from console by console`) over both physical console and SSH VTY sessions, and lacks TACACS+ command accounting to record exact CLI syntax (`shutdown`, `reload`) in central logs.

---

## 2. Phase 1: Preparation
* **Prerequisites & Monitored Assets:**
  * Perimeter & Internal Routers: `RTR-EDGE-01` (`10.20.250.1`), `RTR-INT-01` (`10.20.99.2` / `10.20.50.1`), `RTR-INT-02`
  * Distribution & Access Switches: `SW-DIST-01` (`10.20.50.1` / `10.20.99.1`), `SW-ACC-01` (`10.20.99.11`), `SW-ACC-02`
  * Centralized Monitoring & Time Infrastructure: `SRV-SYSLOG` / `SRV-NTP` (`10.20.50.10`), protected server segment (`10.20.30.0/24`, `SRV-APP-01` at `10.20.30.11`)
* **Required Telemetry & Baseline:**
  * Centralized syslog forwarding (`logging host 10.20.50.10`, `logging trap informational` / `notifications`) enabled across all routing and switching nodes.
  * NTP synchronization verified across all devices (`Stratum 2` synced to `10.20.50.10`) to prevent clock-skew distortion during timeline correlation.
  * Approved golden baseline running configurations (`CYBEROPS07_Configuration_v3_5.pkt` / GitHub `Evidence/` baseline records) and active Change Management maintenance schedule.
* **Required Tools & Access:**
  * Cisco Packet Tracer privileged EXEC (`enable`) console/SSH access to core routers and switches.
  * `SRV-SYSLOG` (`10.20.50.10`) raw syslog export interface.
  * `SCRUM-41` Event Taxonomy, `SCRUM-42` Triage Procedure, `SCRUM-43` Escalation Matrix, and the Manual Correlation Workbook.

---

## 3. Phase 2: Detection & Analysis
* **Named Taxonomy Event(s) & Triggering Indicators:**
  * **Event 1:** `EVT-01` — Interface State Flap
    * **Syslog Mnemonic(s) / Pattern:**
      * `%LINK-5-CHANGED: Interface <interface>, changed state to administratively down`
      * `%LINK-3-UPDOWN: Interface <interface>, changed state to down`
      * `%LINEPROTO-5-UPDOWN: Line protocol on Interface <interface>, changed state to down`
  * **Event 2:** `EVT-05` — Device Reload / Cold Start
    * **Syslog Mnemonic(s) / Pattern:**
      * `%SYS-3-RESTART: System restarted --` / `%SYS-5-RESTART`
      * `%PMAN-5-EXITACTION`
      * *Behavioral Indicator:* Sudden cessation of syslogs from a core gateway followed by simultaneous post-boot interface state-up bursts or NTP clock-epoch reset.
* **Initial Triage & Validation Steps:**
  1. Verify timestamp alignment and NTP synchronization across `SRV-SYSLOG` (`10.20.50.10`) and affected devices (`show clock`, `show ntp status`, `show logging`) before sequencing events.
  2. Distinguish deliberate administrative shutdowns (`%LINK-5-CHANGED: ... administratively down`) from physical link loss or hardware `err-disable` (`%PM-4-ERR_DISABLE`).
  3. Check the Change Management schedule to determine whether the interface shutdown (`EVT-01`) or device reload (`EVT-05`) occurred during an approved maintenance window.
  4. Correlate adjacent events within a $\pm 5$-minute window in the Manual Correlation Workbook—specifically looking for preceding authentication bursts (`EVT-03`: `%SEC_LOGIN-5-LOGIN_FAILED` / `%SEC_LOGIN-5-LOGIN_SUCCESS`) and configuration mode entries (`EVT-02`: `%SYS-5-CONFIG_I`).
* **Evidence to Examine:**
  * Raw `SRV-SYSLOG` (`10.20.50.10`) chronological export covering the outage window.
  * Local device interface state and operational counters: `show ip interface brief`, `show interfaces <interface>`, `show interfaces status`.
  * Active configuration and baseline diff: `show running-config` (confirming `shutdown` directives on transit interfaces such as `GigabitEthernet0/0/0` or SVIs such as `Vlan30`).
  * Session and uptime verification: `show users`, `show version` (to verify system uptime and reload reason), and `show logging` local buffer.
* **Key Analytical Questions (Mapped to MITRE ATT&CK):**
  1. **(`T1498` — Network Denial of Service):** Does `show ip interface brief` confirm an `administratively down` state on a critical transit uplink (`RTR-INT-01` `Gi0/0/0`) or server-segment gateway (`SW-DIST-01` `Vlan30`), and was it preceded by unapproved configuration changes (`%SYS-5-CONFIG_I`) or brute-force/console logins (`EVT-03`)?
  2. **(`T1529` — System Shutdown/Reboot):** Does `show version` uptime, routing adjacency loss, or post-boot syslog activity indicate an unscheduled `reload` on a core routing device outside of an authorized outage window?
  3. **Lateral / Physical Pivot Check:** Did the preceding login originate over remote SSH (`[localport: 22]`) or direct physical console access (`[localport: 0]`), indicating local physical sabotage?
* **Insufficient Evidence / Escalation Handling:**
  * **Trigger Condition:** If telemetry is missing, truncated, or inconclusive—specifically Packet Tracer pre-boot syslog suppression during `EVT-05` (`reload`), missing `%SEC_LOGIN` syslogs on Layer-2 Catalyst 2960 switches (`SW-ACC-01`), intermittent source IP omission on initial SSH failures, or lack of TACACS+ CLI command logs—do **not** guess or fabricate attribution.
  * Document the exact telemetry gap and affected timestamp window in the Manual Correlation Workbook using the tag `[STATUS: UNVERIFIED - SIMULATOR LIMITATION]`.
  * Preserve all available adjacent logs (preceding `%SYS-5-CONFIG_I` entries, neighboring router/switch link-down events, and local `show version` / `show running-config` outputs).
  * Escalate per the `SCRUM-43` Escalation Matrix to **Tier 3 (Lead IR Analyst)** with status marked as `Inconclusive — Telemetry Gap` and perform immediate CLI verification on the affected device.

---

## 4. Phase 3: Containment
* **Short-Term Containment (Immediate):**
  1. **Terminate Unauthorized Management Sessions:** Inspect active VTY/console sessions (`show users`) on the affected router/switch and clear unauthorized lines (`clear line vty <number>`) to cut off active attacker access.
  2. **Restrict Management Plane Access:** Apply or tighten VTY access-class ACLs (`access-class <ACL> in`) on `RTR-INT-01` and `SW-DIST-01` to permit SSH exclusively from authorized administrative management hosts (`10.20.20.0/24`) and block user/guest segments (`10.20.10.0/24`, `192.168.50.0/24`).
  3. **Physical Port / Console Lockdown (If Local Pivot Suspected):** If `[localport: 0]` console access or rogue endpoint insertion (`EVT-09` / `EVT-01`) is identified, disconnect unauthorized physical cables and enforce `switchport port-security` on exposed access ports (`SW-ACC-01`).
* **Long-Term Containment:**
  * Enforce transport input SSH-only (`transport input ssh`), login failure rate-limiting (`login block-for 120 attempts 3 within 60`), and configuration save discipline (`copy running-config startup-config`) after verified remediation so unsaved malicious changes cannot persist across reboots.
* **Operational Impact Check:**
  * Verify that VTY ACL restrictions and interface isolation rules do **not** block UDP/514 syslog delivery to `SRV-SYSLOG` (`10.20.50.10`), NTP polling (`10.20.50.10`), or legitimate administrator SSH access from `PC-ADMIN-01` (`10.20.20.11`).

---

## 5. Phase 4: Eradication
1. **Remove Unauthorized Configuration Directives:** Enter global configuration mode (`configure terminal`) on the impacted device and remove any unauthorized `shutdown` statements, rogue static routes, unauthorized VLANs, or tampered security policies introduced during the compromise.
2. **Revoke Rogue Accounts & Rotate Credentials:** Remove any unauthorized local user accounts (`no username <rogue_user>`) and rotate compromised local `admin` / `secadmin` passwords and `enable secret` credentials across `RTR-INT-01`, `SW-DIST-01`, and `SW-ACC-01`.
3. **Validate Against Golden Baseline:** Execute `show running-config` and compare line-by-line against the approved Sprint 3/4 golden baseline configuration (`CYBEROPS07_Configuration_v3_5.pkt`) to ensure no residual persistence or defense impairment (such as disabled Port Security) remains.

---

## 6. Phase 5: Recovery
1. **Restore Disabled Interfaces & SVIs:** Re-enable administratively shut down transit interfaces and SVIs (`interface GigabitEthernet0/0/0` $\rightarrow$ `no shutdown`; `interface Vlan30` $\rightarrow$ `no shutdown`) and confirm `%LINK-3-UPDOWN` / `%LINEPROTO-5-UPDOWN` state transitions to `up`.
2. **Verify Routing, NTP & Syslog Telemetry:**
   * Confirm end-to-end reachability across transit and server segments (`ping 10.20.30.11` from authorized hosts; `show ip route`).
   * Verify NTP clock synchronization (`show ntp status` confirming `Clock is synchronized, stratum 2, reference is 10.20.50.10`)—especially critical following an `EVT-05` reload where Packet Tracer clocks may reset to default epoch.
   * Confirm active syslog receipt on `SRV-SYSLOG` (`10.20.50.10`) and save clean configs (`copy running-config startup-config`).
3. **Post-Recovery Observation Window:** Monitor `SRV-SYSLOG` continuously over a defined 15-minute observation window for recurring `%LINK-5-CHANGED`, `%SYS-5-CONFIG_I`, or `%SEC_LOGIN-5-LOGIN_FAILED` anomalies.

---

## 7. Phase 6: Post-Incident Activity
1. Finalize the reconstructed incident timeline in the Manual Correlation Workbook and archive all raw `SRV-SYSLOG` exports, CLI outputs, and `.pkt` snapshots in the repository.
2. Document any newly observed telemetry blind spots (e.g., `EVT-05` pre-boot syslog suppression or Layer-2 switch SSH log omissions) in the Monitoring Coverage Gap Assessment (`SCRUM-59`).
3. Record actionable lessons learned and update `PB-03` if any procedural friction or threshold ambiguity occurred during response execution.

---

## 8. T-13 Desk Check Validation (Mandatory)
* **Validated Against Sprint 4 Incident(s):** Incident #1 (`SCRUM-49`), Incident #2 (`SCRUM-51`), and Incident #3 (`SCRUM-53`)
* **Desk Check Date:** `2026-11-26`
* **Validation Result:** **Pass**
* **Walkthrough Notes:**
  * **Detection Match:** Yes. `PB-03` detection patterns (`%LINK-5-CHANGED: ... administratively down`, `%LINEPROTO-5-UPDOWN`, and `%SYS-5-CONFIG_I`) matched the exact syslog entries recorded in `Incident_01_Syslog_Export.txt` (`RTR-INT-01` `Gi0/0/0` shutdown at `01:37:38.833 PM`), `Incident_02_Syslog_Export.txt` (`RTR-INT-01` `Gi0/0/0` console sabotage at `11:39:34.856 AM`), and `Incident_03_Syslog_Export.txt` (`SW-DIST-01` `Vlan30` shutdown at `01:46:18.308 PM`). `EVT-05` pre-boot reload suppression observed in Incident #1 (`01:39:10.488 UTC`) is explicitly accounted for in Sections 1 and 3.
  * **Procedure Accuracy:** Yes. All verification (`show ip interface brief`, `show version`, `show ntp status`, `show users`), containment (`clear line vty`, `access-class`), eradication (`no username`, credential rotation), and recovery (`no shutdown`, `copy running-config startup-config`) commands are fully supported and executable in Cisco Packet Tracer IOS.
  * **Gaps / Adjustments Made:** Added explicit post-reload NTP clock-epoch re-verification (`show ntp status`) in Phase 5 after Incident #1 (`SCRUM-49`) demonstrated that Packet Tracer router reloads reset system clocks prior to NTP re-polling, and explicitly linked `[localport: 0]` physical console sabotage indicators from Incident #2 (`SCRUM-51`).

---

## 9. Peer Review & Revision Log

| Version | Date | Reviewer | GitHub PR # | Summary of Feedback & Corrections Addressed | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `v0.1` | `2026-11-26` | [Teammate Name] | `#XX` | Initial draft authored by Group 3 and validated against Sprint 4 Incidents #1, #2, and #3 (`T-13`). | Ready for Peer Review |
