Incident Response Playbook: PB-0X
[Playbook Title]
Playbook ID: PB-0X
Version: v1.0
Author: Hussein Harb
Framework: NIST SP 800-61 Rev. 2
Status: Draft / Pending Validation
Table of Contents
Metadata & Alignment
Phase 1: Preparation
Phase 2: Detection & Analysis
Phase 3: Containment
Phase 4: Eradication
Phase 5: Recovery
Phase 6: Post-Incident Activity
T-13 Desk Check Validation
Peer Review & Revision Log
1. Metadata & Alignment
1.1 Playbook Information
Field	Details
Playbook ID	PB-0X
Version	v1.0
Author	Hussein Harb
Peer Reviewer	[Teammate Name] (via GitHub PR)
Framework Alignment	NIST SP 800-61 Rev. 2
1.2 Event Taxonomy
Field	Details
Event Taxonomy ID	EVT-0X
Named Event	[Exact Event Name from Taxonomy]
1.3 Triage Priority & Escalation
Field	Details
Triage Priority / Severity	[Exact Tier from Triage Procedure]
Escalation Path	[Exact Path from Escalation Matrix]
1.4 MITRE ATT&CK Mapping
Tactic	Technique	ATT&CK ID	Detection Context
[Tactic Name]	[Technique Name]	[TXXXX]	[Observed telemetry supporting this mapping]

Unsupported / Partial Mappings

Document any ATT&CK techniques that cannot be confirmed due to Cisco Packet Tracer logging or simulation limitations.

Examples:

Missing authentication payload visibility.
Unavailable TACACS+/RADIUS accounting.
Missing or truncated source attribution.
Incomplete event correlation.

Use the following classification when evidence is unavailable:

UNAVAILABLE_IN_SIMULATOR

2. Phase 1: Preparation
2.1 Prerequisites & Monitored Assets

Identify all devices and infrastructure components relevant to this playbook.

Asset	Device Type	IP Address
[RTR-EDGE-01]	Router	[IP Address]
[RTR-INT-01]	Router	[IP Address]
[SW-CORE-01]	Core Switch	[IP Address]
[SRV-SYSLOG]	Central Log Collector	[IP Address]
2.2 Required Telemetry & Baseline

Verify the following prerequisites before incident monitoring:

Expected syslog facility and severity configured.
Required logging events enabled on monitored devices.
NTP synchronization verified across network devices and SRV-SYSLOG.
Golden baseline running-config files stored in the repository.
Centralized syslog forwarding verified.
Relevant event taxonomy identifiers documented.

Baseline Configuration Location:

[Repository Path / Configuration Directory]

2.3 Required Tools & Access
Cisco Packet Tracer CLI (console/SSH access).
SRV-SYSLOG log export access.
Manual Correlation Workbook.
SCRUM-42 Triage Procedure.
Escalation Matrix.
Golden baseline configuration files.
3. Phase 2: Detection & Analysis
3.1 Named Taxonomy Events & Triggering Indicators
Field	Details
Event ID	EVT-0X
Named Event	[Exact Named Event from Taxonomy]
Primary Syslog Mnemonic	[Exact Syslog String]
Detection Pattern	[Exact observed event pattern or condition]
Relevant Syslog Indicators
Syslog Mnemonic / Pattern	Description	Investigation Priority
[SYSLOG_EVENT_1]	[Event Description]	[Priority]
[SYSLOG_EVENT_2]	[Event Description]	[Priority]
3.2 Initial Triage & Validation

Follow the SCRUM-42 Triage Procedure.

Step 1 — Timestamp & Telemetry Verification

Verify timestamp alignment across SRV-SYSLOG and local device buffers.

cisco
show clock
show logging

Step 2 — Contextual Evaluation

Determine whether the observed event corresponds to:

An authorized administrative activity.
An approved Change Management ticket.
A scheduled maintenance window.
An anomalous or unauthorized activity.
Step 3 — Event Correlation

Use the Manual Correlation Workbook to correlate:

Source IP (if available).
Destination device.
Event timestamp.
Syslog mnemonic.
Related or adjacent taxonomy events.
Cross-device activity.
3.3 Evidence to Examine
Evidence Source	Investigation Purpose
Raw SRV-SYSLOG export	Review the relevant incident time window
show logging	Inspect local device log buffers
show running-config	Identify configuration changes
show users	Identify active administrative sessions
show login failures	Review authentication failures, if applicable
[Additional Artifact]	[Investigation Purpose]

Additional Evidence / Artifacts:

[Artifact 1]
[Artifact 2]
[Artifact 3]
3.4 Key Analytical Questions
[MITRE ATT&CK Technique ID] — [Technique Name]

Question 1: [Analytical question based on the observed telemetry.]

Question 2: [Additional analytical question based on the event sequence.]

[MITRE ATT&CK Technique ID] — [Technique Name]

Question 3: [Analytical question supporting or challenging the technique mapping.]

Only map techniques directly supported by observed evidence.

3.5 Insufficient Evidence & Escalation Handling
[!WARNING]
Evidence integrity requirement: If telemetry is missing, truncated, or inconclusive, do not guess or fabricate attacker attribution.
Trigger Conditions

Examples of telemetry limitations include:

Packet Tracer ACL log omission.
Pre-boot reload suppression.
Missing TACACS+ accounting.
Intermittent Source IP omission.
Incomplete or truncated syslog records.
Required Handling Procedure
Document the exact telemetry gap and affected timestamp window in the Manual Correlation Workbook.
Preserve all available adjacent logs, including interface state changes and neighboring device logs.
Correlate available telemetry across affected devices.
Do not infer unsupported attacker attribution.
Escalate according to the Escalation Matrix.
Recommend manual device inspection where appropriate.

Required Incident Status:

Inconclusive — Telemetry Gap

Missing Telemetry Classification:

UNAVAILABLE_IN_SIMULATOR

4. Phase 3: Containment
4.1 Short-Term Containment (Immediate)

Perform immediate containment actions based on the confirmed event and its operational impact.

Action 1 — [Containment Action Name]

Objective: [Describe the intended security outcome.]

Procedure:

cisco
[Insert validated Cisco IOS command(s)]


Expected Outcome: [Describe the expected result.]

Action 2 — [Containment Action Name]

Objective: [Describe the intended security outcome.]

Procedure:

cisco
[Insert validated Cisco IOS command(s)]


Expected Outcome: [Describe the expected result.]

4.2 Long-Term Containment

Document the longer-term controls required to prevent recurrence.

Action 1 — [Long-Term Control]

Objective: [Describe the security control.]

Implementation:

cisco
[Insert validated configuration command(s)]


Expected Outcome: [Describe the expected result.]

4.3 Operational Impact Check

After containment, verify:

SRV-SYSLOG reporting remains operational.
Legitimate administrative access remains available.
Required network connectivity is preserved.
No unintended interface or service disruption occurred.
Containment actions were successfully applied.
5. Phase 4: Eradication
5.1 Remove Unauthorized Changes

Identify and remove any confirmed:

Unauthorized user accounts.
Rogue ACL entries.
Unauthorized configuration modifications.
Unapproved network settings.
Other indicators associated with the incident.
5.2 Credential & Configuration Remediation
Rotate compromised local credentials.
Rotate affected enable secrets.
Remove unauthorized accounts.
Remove rogue ACLs or configuration entries.
Verify affected devices against the approved golden baseline.
5.3 Baseline Verification

Compare the current running-config against the approved golden baseline.

Expected Outcome: All unauthorized modifications are removed and the approved security configuration is restored.

6. Phase 5: Recovery
6.1 Configuration Restoration

Restore validated configurations from the approved golden baseline.

If applicable, re-enable isolated interfaces after confirming they are safe to restore:

cisco
interface [INTERFACE_ID]
 no shutdown


Save validated configurations:

cisco
copy running-config startup-config

6.2 Connectivity & Telemetry Verification

Confirm the following:

End-to-end network connectivity restored.
NTP synchronization verified.
Active syslog forwarding to SRV-SYSLOG confirmed.
Authorized administrative access verified.
Required network interfaces operational.
Device configurations match the approved baseline.
6.3 Post-Recovery Monitoring

Monitor SRV-SYSLOG for recurrence of the identified taxonomy event.

Monitoring Parameter	Details
Event ID	EVT-0X
Monitoring Source	SRV-SYSLOG
Observation Window	[Define Duration]
Recurrence Criteria	[Define Detection Conditions]
Closure Criteria	[Define Incident Closure Conditions]

Close the incident only after the observation window is complete and recovery criteria have been satisfied.

7. Phase 6: Post-Incident Activity

Complete the following activities before closing the incident:

Finalize the incident timeline in the Manual Correlation Workbook.
Archive all raw SRV-SYSLOG exports.
Archive relevant CLI outputs and configuration evidence.
Document newly identified monitoring gaps.
Update the Monitoring Coverage Gap Assessment (SCRUM-59).
Record actionable lessons learned.
Identify procedural friction or operational limitations.
Update this playbook if procedural improvements are required.
8. T-13 Desk Check Validation (Mandatory)
[!IMPORTANT]
Every playbook must undergo a T-13 desk check against applicable Sprint 4 incidents before being considered validated.
8.1 Validation Information
Field	Details
Validation Sprint	Sprint 4
Validated Against	[Incident #1 / Incident #2 / Incident #3]
Desk Check Date	[YYYY-MM-DD]
Validation Result	[Pass / Pass with Revisions]
Environment	CYBEROPS07_Configuration_v3_4.pkt
Packet Tracer Version	[8.2.1 / 9.0.1]
8.2 Detection Match

Validation Question:

Did the playbook's detection triggers match the actual syslog events and evidence observed during the Sprint 4 incident walkthrough?

Walkthrough Notes:

[Document the observed event sequence, timestamps, affected devices, and matching detection indicators.]

8.3 Procedure Accuracy

Validation Question:

Were all containment, eradication, and recovery commands executable in Cisco Packet Tracer?

Walkthrough Notes:

[Document tested commands, configuration changes, and expected operational outcomes.]

8.4 Gaps & Adjustments Made

Validation Question:

Were any procedural, telemetry, or detection gaps identified during the Sprint 4 walkthrough?

Adjustments:

[Adjustment 1]
[Adjustment 2]
[Adjustment 3]
8.5 Final Validation Result
Validation Criteria	Result
Detection Accuracy	[Pass / Fail / N/A]
Evidence Collection	[Pass / Fail / N/A]
Containment Procedure	[Pass / Fail / N/A]
Eradication Procedure	[Pass / Fail / N/A]
Recovery Procedure	[Pass / Fail / N/A]
Telemetry Gap Handling	[Pass / Fail / N/A]

Overall Result: [PASS / PASS WITH REVISIONS]

9. Peer Review & Revision Log

All playbook changes must be documented through GitHub Pull Requests.

Version	Date	Reviewer	GitHub PR #	Summary of Feedback & Corrections Addressed	Status
v0.1	YYYY-MM-DD	[Teammate]	#XX	Initial playbook draft.	Draft
v1.0	YYYY-MM-DD	[Teammate]	#XX	[Document review feedback and corrections.]	[Approved / Validated]
Document Control
Attribute	Value
Document ID	PB-0X
Document Version	v1.0
Author	Hussein Harb
Framework	NIST SP 800-61 Rev. 2
Last Validation	[YYYY-MM-DD]
Validation Status	[Draft / Pending Validation / PASS]
Repository	GitHub

End of Playbook — PB-0X
