# Incident Response Playbook: PB-04 — Cross-Zone Reconnaissance & Policy Probing


## 1. Metadata & Alignment

- **Playbook ID:** PB-04
- **Version:** v0.1
- **Author:** Eric Lindemulder
- **Framework Alignment:** NIST SP 800-61 Rev. 2
- **Event Taxonomy ID & Named Event:** EVT-04 — ACL Deny / Packet Drop
- **Triage Priority / Severity:**  Low
- **Escalation Path:** Initial analyst → Tier 2 investigation for
  unresolved cross-zone probing or insufficient telemetry. Escalate
  to the Lead IR Analyst / SOC Lead when the matrix's Tier 3 criteria
  are met. Preserve evidence and label unresolved attribution
- **MITRE ATT&CK Mapping:**
  - **Tactic(s):**  Discovery (TA0007)
  - **Technique(s):** Network Service Discovery (T1046)
  - **Mapping Basis:** T1046 is assigned by the task because this playbook
  addresses suspected cross-zone port/service probing. Confirmation
  depends on the evidence available in the applicable staged incident.
  - **Unsupported / Partial Mappings:** Packet Tracer's documented ACL
    logging gap may prevent confirmation of individual connection attempts,
    destination ports, and source attribution. ACL counter increases or
    failed connectivity alone do not confirm T1046.

## 2. Phase 1: Preparation

### Prerequisites & Monitored Assets

- **Management network:** 10.20.99.0/24.
  Contains network-device management addresses.

- **Transit networks:**
  - 10.20.252.0/30 — RTR-EDGE-01 to RTR-INT-01.
  - 10.20.252.4/30 — RTR-EDGE-01 to RTR-INT-02.
  - 10.20.252.8/30 — RTR-INT-01 to SW-DIST-01.
  - 10.20.252.12/30 — RTR-INT-02 to SW-DIST-01.

### Required Telemetry & Baseline

- **Event reference:** EVT-04 — Access Control List (ACL) Deny /
  Packet Filtering Violation. [Link](https://github.com/hdag-e/CyberOps-Team-7/blob/main/Evidence/Sprint_3/Event_Catalogue/EVT04_ACL_deny)
  
- **Existing evidence:** EVT-04 is analysed only. The catalogue reports
  that Packet Tracer limitations prevented completion of the test.
  No supporting evidence was collected.

- **Unverified capabilities:** ACL enforcement, denial-message generation,
  centralized receipt, and technical Syslog severity have not been verified.

- **Baseline configuration:** The baseline of the network does not include an ACL configuration.
The configuration to generate the event was a test ACL made for that instance

- **Evidence handling:** If relevant telemetry is unavailable, document
  the gap and follow the Insufficient Evidence / Escalation Handling
  procedure in Phase 2. Do not infer that traffic was blocked or that
  an attack occurred solely from missing logs.

### Required Tools & Access
 **Cisco Packet Tracer:** Access to the project version used for the
  selected Sprint 4 incident.

- **Device access:** Console or authorized SSH access to relevant
  routers and switches for read-only inspection. Configuration changes
  require coordination through the team's shared-file lock procedure.

- **Centralized logging:** Access to SRV-SYSLOG (10.20.50.10) and any
  preserved logs for the incident window. EVT-04 denial logs are not
  available in the existing catalogue evidence.

- **Incident materials:** Access to the sealed evidence package,
  finalized reconstruction workbook, and incident report where available.

- **Reference documentation:**
  - EVT-04 catalogue entry.
  - Event taxonomy and triage procedure.
  - Escalation matrix.
  - Approved addressing and segmentation plan.
  - Available baseline and incident-time device configurations.

- **Evidence and review storage:** Shared GitHub repository access to
  retain findings, link supporting records, and submit the playbook
  through a pull request for teammate review.

## 3. Phase 2: Detection & Analysis

### Named Taxonomy Event(s) & Triggering Indicators

- **Event:** EVT-04 — Access Control List (ACL) Deny /
  Packet Filtering Violation.
- **Catalogue status:** Analysed only. No supporting evidence was
  collected for the catalogue test.
- **Syslog pattern:** No observed pattern available. Technical Syslog
  severity is unverified.
- **Trigger:** A report or preserved evidence of suspected unauthorized
  ICMP or port probing toward restricted Management or Transit networks.
- **Initial response:** Correlate using the triage procedure.
  Missing telemetry does not independently establish malicious activity.

### Initial Triage & Validation Steps

### Initial Triage & Validation Steps

1. Record the report, affected time window, available source address,
   targeted destinations, and reported protocol or ports.
   Mark any unavailable information as unknown.

2. Identify the reporting device and distinguish it from the client
   address contained within a message, where possible.

3. Check whether the traffic was authorized monitoring, maintenance,
   or troubleshooting using available change records and access policy.

4. Review the incident-time configuration to establish if an applicable ACL existed, If the  
entries permitted or denied the traffic, and in which direction the ACL was applied.
  

5. Review preserved timestamp and synchronization evidence.
   If inspecting the current environment, record current results separately:

       show clock
       show ntp status
       show logging

   Current synchronization does not prove synchronization at the time of the incident.

6. Inspect available ACL configuration and counters using supported commands:

       show access-lists
       show ip interface
       show running-config

   Record the device and collection time. Current counters may include
   traffic outside the incident window and are not historical proof.

7. Correlate available endpoint output, logs, configuration records,
   and workbook entries. Assess whether the evidence supports:
   - A reported probing attempt.
   - Traffic matching a deny rule.
   - Repeated host or service discovery activity.
   - Any successful access or service impact.

8. Record the assessment as supported, partially supported, or inconclusive.
   Apply the project's analytical severity and escalation rules.
   Do not infer compromise from a denied connection.

### Evidence to Examine

- Sealed Sprint 4 incident evidence and finalized correlation workbook.
- Relevant endpoint command output or preserved test records, if available.
- Incident-time ACL entries and their interface/direction of application.
- Available ACL counter snapshots with collection times.
- Adjacent authentication, configuration, and interface events.
- Addressing plan, approved access policy, and maintenance records.
- Documented Packet Tracer limitations.

### Key Analytical Questions — MITRE ATT&CK Alignment

1. Does the evidence support repeated probing of ports or services towards restricted destinations consistent with t1046? 
Or only isolated connectivity attempts?

2. Can this activity be attributed to a specific souse and was this source auithorized?

3. Does the evidence only show ICMP host discovery rather that service discovery?
If so record the t1046 mapping as partial or unverified and note the distinction from t1018 remote system discovery.

4. Was nay traffic actually blocked? Is there evidence of successful access or operational impact?

### Insufficient Evidence / Escalation Handling

**Trigger condition:**  Required information is unavailable or inconclusive including the documente4d EVT-04 ACL logging gap.

1. Record the missing evidence, affected devices, and time window in the manual correlation workbook.

2. Preserve incident evidence without altering any of the sealed originals.
separate and label newly collected evidence separate from the original.

3. Mark unavailable source addresses, destinations, ports, timestamps, and packet information as unknown.
These should not be reconstructed from assumptions.

4. Missing syslog messages are not proof no probing occured.
Failed pings are not proof of ACL blocking.
ACL counter increases alone are not proof of scanning or malicious intent.

5. Route unresolved activity to tier 2 investigation according the the escalation matrix.
  
   **Inconclusive — Telemetry Gap**

6. Escalate to the designate incident-response lead if separate evidence meets tier 3 criteria, such as significant disruption confirmed unauthorized access.
Telemetry gap alone is not a tier 3 trigger.

7. Record the additional evidence needed, reviewer responsible, and next action.
leave unsupported conclusions unresolved.

## 4. Phase 3: Containment

### Short-Term Containment

1. Preserve all available logs, configurations, ACL counters, and endpoint evidence before making any changes to the environment.
Record timestamps and the reason for each action.

2. If the source and unauthorized activity are confirmed request authorization from the designate incident response lead,
stop the probing on the identified endpoint where authorized, isolate the verified endpoint using its dedicated access port or an approved targeted restriction,
lastly record the affected device, interface, owner, and rollback steps.

3. Do not disable shared trunks, routed transit links, or management interfaces because they appear
in the suspected traffic path.

4. If the source, activity, or enforcement point remains uncertain:
  - retain the status "inconclusive - telemetry gap"
  - continue tier 2 investigation and manual inspeciont
  - do not apply broad containment solely because ACL logs are missing
  - escalate if separate evidence meets the team's tier 3 criteria

### Long-Term Containment

1. Where evidence establishes an access-policy gap propose a narrowly scoped restriction
between the affected source zone and protected destinations.

2. Have the network owner and incident-response lead review the proposed change, including
legitimate traffic requirements and rollback steps.

3. Test approved changes in a controlled packet tracer copy before applying them to the shared project.

### Operational Impact Check

Before and after containment verify and record that:

- Authorized administrative access remains available
- Devices can still reach SRV-SYSLOG at 10.20.50.10
- NTP synchronization remains available with the assigned NTP server
- Required connectivity is preserved
- The targeted activity is restricted where testing can demonstrate it


## 5. Phase 4: Eradication

1. **Identify the confirmed cause.**
   Review the analysis findings to determine whether the activity
   resulted from unauthorized testing, a misconfigured monitoring tool,
   an unauthorized configuration change, or another supported cause.

2. **Remove or correct the cause where established.**
- Stop unauthorized probing and remove any confirmed recurring task or configuration responsible for it
- Correct misconfigured monitoring or diagnostic activity
- Restore confirmed unauthorized network configuration changes back to the approved baseline
- Record the evidence, responsible person, and actions performed.

3. **Address credentials only when justified.**
Disable unauthorized accounts or rotate credentials where evidence support either misuse or compromise
following the approved escalation process.

4. **Verify the corrected state.**
Compare configurations with approved baseline.
Preserve before and after evidence and document any remaining differences.

5. **Handle insufficient evidence explicitly.**
If the cause cannot be established because of the ECT-04 telemetry gap record that the eradication is not verified and the cause remains unresolved.
continue investigation through the assigned owner. Do not claim eradication only because there are no logs or
because probing is no longer visible.

6. **Retain containment until recovery is authorized.**
Confirm that the identified cause has been addresses, or document the unresolved risk and
the lead's decision before removing any restrictions.

## 6. Phase 5: Recovery

1. obtain the incident lead's approval before removing temporary containment. record and unresolved risks

2. Restore approve configurations and endpoint connectivity while preserving legitimate access restrictions.

3. Verify authorized management and service access. Test prohibited cross-zone traffic against intended restrictions.
record those results, a failed ping alone does not prove ACL enforcement.

4. Confirm NTP synchronization and centralized receipt of a known supported event.

5. Observer available evidence for recurrence over the team's 15 minute correlation window.

6. Record recovery as verified, partially verified, or not verified, with evidence and outstanding follow-up actions.

## 7. Phase 6: Post-Incident Activity

1. Finalize the incident timeline and record the response actions, recovery results, and unresolved uncertainties in the manual correlation workbook.

2. Preserve available logs, configurations, test results, and evidence links in the share repository.

3. Update the monitoring coverage gap easement with relevant findings, including EVT-04 ACL logging gap and its effect on detection, attribution, and recurrence monitoring.

4. Record lessons learned and corrective actions assigning an owner to each item.


## 8. T-13 Desk Check Validation

- **Validated Against Sprint 4 Incident(s):** Incident #1 - Unauthorized Cross-Zone Probing & Router Control-Plane Compromise
- **Incident Evidence / Workbook:** [Incidnet #1](https://github.com/hdag-e/CyberOps-Team-7/blob/main/Evidence/Sprint_4/incidents/Scrum_49_incident_1_record.md)
- **Desk Check Participant(s):** Eric Lindemulder
- **Desk Check Date:** 2026-11-29
- **Validation Result:** Pass

### Detection Match

Incident #1 matched the playbook by describing cross zone ICMP probing toward management and transit destinations.
However no direct probing evidence or ACL deny logs were able to be preserved.

The available evidence of authentication failures, log success, and interface state changes provide surrounding context but do not directly confirm ACL enforcement or probing

### Procedure Accuracy

The incident report and sealed syslog evidence support desk review of evidence preservation, correlation, and escalation.
however because of missing probing telemetry the full detection sequence cannot be verified.

Response/recovery commands have not been executed so they are not fully verified

### Insufficient-Evidence Handling

In the case of missing ACL logs the playbook provides instructions about
evidence preservation, device correlation, time window logging, and to refer the finding for investigation through the escalation matrix


### Gaps & Adjustments Made

| Finding | Required Change | Owner | Correction / Evidence Link | Status |
|---|---|---|---|---|
| No probing evidence or ACL denies were preserved | Retain surrounding evidence and keep EVT-04 as analyzed only |Eric Lindemulder |[EVT-04](https://github.com/hdag-e/CyberOps-Team-7/blob/main/Evidence/Sprint_3/Event_Catalogue/EVT04_ACL_deny) playbook section #3 phase 2 |Confirmed |
|Response/recovery commands were not executed during this review | For now record them as unverified or untested and update accordingly if they are executed/verified | Eric Lindemulder |playbook section #6 phase 5 | Execution unverified|

### Remaining Limitations

Packet tracer log limitation remains making it so that ACL denies are not logged and probing cannot be accurately verified.

## 9. Peer Review & Revision Log

| Version | Date | Reviewer | GitHub PR | Feedback & Corrections | Status |
|---|---|---|---|---|---|
| v0.1 | YYYY-MM-DD | [Teammate] | [PR link] | | Pending |

### Final Review Outcome

- **Reviewer:**
- **Review Date:**
- **Version / Commit Reviewed:**
- **Outcome:** [Pending / Approved / Changes Required]
- **Unresolved Findings:**
