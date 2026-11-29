# Analytical acceptance test record

SCRUM-222 under SCRUM-62 · To Do · Unassigned in the supplied Jira screenshot.

## Manual correlation and reconstruction tests

**29 November 2026 · Both documentary checks completed. Result for each workbook: partial.** Expected each row to preserve event type, reporting device, original time, and the distinction between observed activity and inferred cause. Compared all six Incident 1 rows and all five Incident 2 rows to the corresponding exports. Times below use the collector display for 10.06.2026.

| Incident / workbook rows | Match to raw evidence | Finding and correction |
|---|---|---|
| 1 · 1–2 · EVT-03 | RTR-INT-01 (10.20.99.2) recorded three secadmin failures from 01:36:38.717 to 01:36:48.334 PM and two admin failures at 01:36:57.494 and .779 PM. All five show 10.20.10.11 and port 22. | Counts, usernames and remote address match. Preserve the full grouped time range. Repeated attempts support suspicion of brute force. Automation and individual identity remain unknown. |
| 1 · 3 · login success | At 01:37:00.238 PM the router logged admin success, source 0.0.0.0, localport 0. | Local access is consistent with the staged scenario. Separate it from the remote failures. The export cannot identify the individual or establish a physical bypass. |
| 1 · 4–6 · EVT-01 / EVT-02 | Gi0/0/0 went administratively down at 01:37:38.833 PM and up at 01:37:49.028 PM. The configuration notice followed at 01:38:10.488 PM. | Sequence matches. Replace direct causation and exact command claims with the observed state transitions. The last notice ends this export. The staged probes and reload lack central log entries. |
| 2 · 1–2 · EVT-03 | Three secadmin failures on 10.20.50.1 at 11:36:58.661, 11:36:59.760 and 11:37:00.657 AM. Only the last two include 10.20.10.11. The 11:37:44.417 AM admin failure on 10.20.99.2 also omits the client IP. | Counts and devices match. Mark the first switch source and the router failure source as unknown. A single actor moving between devices is an inference. |
| 2 · 3 · admin success | At 11:37:46.643 AM the router logged admin success with localport 0, 2.226 seconds after the port 22 failure. | The workbook calls this a successful SSH login caused by the failure. The staging record describes console access. Record the port and order as observed, cite staging separately, and distinguish the success from the EVT-03 failure classification. |
| 2 · 4–5 · EVT-01 / EVT-02 | At 11:39:34.856 AM the router logged Gi0/0/0 administratively down and its line protocol down. At 11:39:36.764 AM it logged a console configuration notice. | Sequence matches. The export ends without a recovery row. Actual service impact, outage duration and the exact command require separate evidence. |

**Clock and evidence handling.** Both workbooks report synchronization to 10.20.50.10 with zero offset. The exports contain timestamps but do not independently measure that offset. Retain the workbook clock claim with its provenance. Use the device header for the reporting device and the message’s Source field for the originating client.

**Follow-up.** Have the workbook owners qualify the interpretations above or record them as known limitations. Link the revised rows or review comments before final sign-off.

[Incident 1 raw export](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Evidence/Sprint_4/incident_logs/Incident_01_Syslog_Export.md) · [Incident 2 raw export](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Evidence/Sprint_4/incident_logs/Incident%202%20syslogs.md)

[Incident 1 record](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Evidence/Sprint_4/incidents/Scrum_49_incident_1_record.md) · [Incident 2 record](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Evidence/Sprint_4/incidents/Scrum_51_Incident_2_record.md) · [Incident 1 workbook](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Evidence/Sprint_4/incidents/Incident%201%20Reconstruction%20Workbook%20-%20Sheet1.pdf) · [Incident 2 workbook](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Evidence/Sprint_4/incidents/Incident%202%20Reconstruction%20Workbook%20-%20Sheet.pdf)

Record expected and observed decisions, evidence links, failures or partial results, known causes and corrective actions. The supplied subtask screenshot cuts off the lower checklist. The parent issue also requires playbook and blind-exercise validation, teammate review and repository evidence.

SCRUM-62, subtask 2 · Repository checks performed 26 November 2026

| Check performed | Expected | Observed and disposition |
|---|---|---|
| Trace EVT-02 from record to source capture and triage rule. | Identifiable host, timestamp, evidence and escalation rule. | Record identifies RTR-INT-01, 10.20.99.2 and the raw notice. Referenced capture exists. Low vs Medium differs across sources. Traceability supported with classification discrepancy. |
| Walk through PB-02 against the historical notice. | Analyst can determine what to preserve, what to compare and where to escalate. | Draft provides these decisions. Example supports collection and investigation. No ticket or configuration diff accompanies the sample to establish tampering. Document walkthrough only. |
| Compare published playbooks against AC-14 through AC-16. | Four reviewed playbooks with taxonomy and supported technique mappings. | PB-03 found on main. PB-02 supplied as a draft. Four-playbook suite cannot pass this check yet. PB-03 T1498 needs supporting traffic evidence or revision. |
| Inspect blind-exercise acceptance inputs. | Analyst decision record, independent run, separate ground truth and comparison findings. | Sprint 5 blind-run and evaluation records were not located on main. Test pending. |

## PB-02 template and T-13
The supplied team template requires a Sprint 4 desk check. PB-02 section 8 traces the trigger to the Incident 2 record. Packet Tracer procedure verification and a formal result are pending. Record the completed desk-check date, result, adjustments and peer-review PR before treating PB-02 as validated.

Proposed tester summary (pending confirmation): “The Packet Tracer checks worked as expected, and no problems were found.” This entry concerns the PB-02 procedure check only. Record the actual run date and evidence with T-13.

## Remaining execution

After the four approved playbooks are available, use each approved test case, record its source revision and expected classification, response and evidence boundary, and have the tester write down actual decisions. Compare expected and actual results, cite the run evidence, and give each case a disposition. For the blind exercise, use the completed analyst record before opening the controller comparison. Check timestamps, evidence links, unsupported conclusions and discrepancies against the ground truth. Provide the signed execution record and open corrective actions to Group 4 for consolidation.

Group 3’s infrastructure results are separately reported under SCRUM-221. They are not execution results for these analytical tests.

## Sources

[EVT-02](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Evidence/Sprint_3/Event_Catalogue/EVT02_global_config) · [Capture](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Evidence/Sprint_3/network_evidence/EVT-02_RTR-INT-01_Config_And_Login_Success_Syslog.png) · [Triage](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Documentations/Taxonomy_Triage/SCRUM-42_security_event_triage_procedure_master_correlation_matrix.md) · [Escalation](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Documentations/Taxonomy_Triage/SCRUM-43_deliverable_d4_security_event_escalation_matrix.md) · [PB-03](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Documentations/Playbooks/PB-03_Network_Availability_Disruption_Interface_Sabotage.md) · [Infrastructure](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Documentations/Final_Report/Infrastructure_Monitoring_Acceptance_Test_Record.md) · [Criteria](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Documentations/Requirements/Project_Acceptance_Criteria.md)
