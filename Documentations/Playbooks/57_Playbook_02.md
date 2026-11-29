# PB-02 | Unauthorized configuration tampering
SCRUM-57, subtask 3 · Prepared for Eduardo Ulloa Acosta · Review draft, 26 November 2026

## 1. Metadata and alignment
- Playbook ID and revision: PB-02, v0.1 review draft.
- Prepared for Eduardo Ulloa Acosta. Template author: Hussein Harb, Incident Response Playbook PDF.
- Framework specified by the template: NIST SP 800-61 Rev. 2.
- Event: EVT-02, Global Configuration Change. Triage matrix: Medium. Escalation: Tier 2 investigation. The taxonomy also labels an isolated notice Low / Log only. Reviewer confirmation of the decision rule is pending.
- ATT&CK: Execution, T1059.008 Network Device CLI, conditional on corroborating evidence. Adversarial execution is unconfirmed.
- Peer reviewer and GitHub PR: pending.

## 2. Preparation
Use the Packet Tracer device console, SRV-SYSLOG export, Manual Correlation Workbook, triage procedure and escalation matrix. Before triage, locate the approved device configuration, maintenance ticket, management access roster, and the device owner. Preserve the current Packet Tracer file separately from the baseline.

## 3. Detection and analysis
Trigger on EVT-02, Global Configuration Change. The catalogue records the following central syslog example from RTR-INT-01.

`10.06.2026 10:28:17.646 AM | 10.20.99.2 | %SYS-5-CONFIG_I: Configured from console by console`

1. Save the original row, device address, displayed timestamp, and adjoining login and interface messages. Record the device clock and NTP status before comparing times. The catalogue separately labels the exercise “10/30/2026 11am.” Keep both dates until reconciled.
2. Compare the current running configuration with the last approved version. Record the changed lines, affected interface or policy, ticket scope, window and owner confirmation. A nearby login alone cannot identify who made a change.
3. Record syslog level 5 (Notice) separately from analyst priority. The taxonomy labels an isolated notice Low / Log only. The event record and triage matrix give Medium for integrity analysis, and the escalation matrix routes EVT-02 to Tier 2 for investigation. Preserve those source labels. Log an authorized, matching change. Route an unexplained difference or out-of-window change to Tier 2. Record missing baseline or ticket evidence as unresolved.
4. If unauthorized CLI activity is corroborated, consider MITRE ATT&CK [T1059.008, Network Device CLI](https://attack.mitre.org/techniques/T1059/008/). The notice alone leaves the command, actor and intent unknown.

**Investigative questions.** Does the diff match an authorized change? What independent evidence ties the CLI activity to an account and an unapproved command?

**Insufficient evidence.** Record the affected time window and missing evidence in the workbook, preserve adjacent logs, and route to Tier 2 as **Inconclusive — Telemetry Gap** for manual inspection.

## 4. Containment
Give the incident lead and network owner the diff, affected device, authorization check and evidence locations. For an active unauthorized change, preserve the session evidence and coordinate restrictions on the affected management access. Confirm an alternate management path before restricting access.

For longer-term containment, review management access with the owner and confirm SRV-SYSLOG still receives device events.

## 5. Eradication
Have the network owner remove the confirmed unauthorized changes and address any implicated credentials. Compare the restored configuration with the approved version. 

## 6. Recovery
Restore the owner-approved configuration. Set and record a monitoring window with the owner and check for recurring unexplained changes. Verify intended connectivity, management access, policy enforcement, central log receipt and clock status. Record the actual checks and residual differences before closure.

## 7. Post-incident activity
Retain raw logs, before/after configuration evidence, ticket reference, analyst decision, recovery results and owner acknowledgment. Record command-accounting or clock gaps and their effect on attribution. For the historical sample above, only the configuration notice is established.

Finalize the workbook timeline, report new monitoring gaps under SCRUM-59, and record lessons or procedural changes.

## 8. T-13 mandatory desk check

| Check | Evidence and result |
|---|---|
| Detection match, Incident 2 | The staging record shows RTR-INT-01 (10.20.99.2) logging an administrative interface shutdown at 11:39:34.856 AM and a console configuration notice at 11:39:36.764 AM. The latter matches the EVT-02 trigger. Neither row identifies the command author. |
| Procedure accuracy | Packet Tracer verification of containment, eradication and recovery actions remains pending. Record the device, action, expected outcome and observed output. |
| Adjustments | Added the evidence-gap escalation path and separated eradication from recovery. |
| Tester summary | Proposed tester summary (pending confirmation): “The Packet Tracer checks worked as expected, and no problems were found.” |
| Formal result | Pending. Enter the actual completion date and supported result after the walkthrough. |

[Incident 2 staging record](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Evidence/Sprint_4/incidents/Scrum_51_Incident_2_record.md)

## 9. Peer review and revision log

| Version | Date | Reviewer | GitHub PR | Feedback and corrections | Status |
|---|---|---|---|---|---|
| v0.1 | 2026-11-26 | Pending | Pending | Template applied. Request review of the EVT-02 priority rule and desk check. | Ready for peer review |

## Sources

[EVT-02](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Evidence/Sprint_3/Event_Catalogue/EVT02_global_config) · [Capture](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Evidence/Sprint_3/network_evidence/EVT-02_RTR-INT-01_Config_And_Login_Success_Syslog.png) · [Taxonomy](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Documentations/Taxonomy_Triage/event_taxonomy.md) · [Triage](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Documentations/Taxonomy_Triage/SCRUM-42_security_event_triage_procedure_master_correlation_matrix.md) · [Escalation](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Documentations/Taxonomy_Triage/SCRUM-43_deliverable_d4_security_event_escalation_matrix.md) · [PB-03](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Documentations/Playbooks/PB-03_Network_Availability_Disruption_Interface_Sabotage.md)
