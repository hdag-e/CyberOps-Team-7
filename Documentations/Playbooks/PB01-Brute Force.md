
Incident Response Playbook: PB-01
Authentication Brute Force & Console Bypass
Playbook ID: PB-01
Version: v1.0
Framework: NIST SP 800-61 Rev. 2
Status: Validated — T-13 Desk Check Passed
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
Playbook ID	PB-01
Version	v1.0
Author	Hussein Harb
Peer Reviewer	[Teammate Name] (via GitHub PR)
Framework Alignment	NIST SP 800-61 Rev. 2
1.2 Event Taxonomy
Event ID	Named Event	Affected Asset
EVT-03	Console/VTY Authentication Failure	RTR-EDGE-01 / RTR-INT-01
EVT-08	Console Authentication Failure	SW-DIST-01 Management Plane
1.3 Triage Priority & Severity
Classification	Severity / Description
Technical Syslog Severity	Severity 5 (Notice)
Analytical Severity — Medium	Isolated authentication failure
Analytical Severity — High	Repeated failures within a 15-minute sliding window or unauthorized console bypass
Impacted CIA Properties	Confidentiality / Integrity

Escalation Path:

Tier 1 Analyst → Level 2 Analyst / SOC Lead

Tier 1: Correlate and monitor authentication failures across a 15-minute sliding window.
Immediate escalation: Required upon threshold breach, successful post-failure authentication, or suspected physical console bypass (localport: 0).
1.4 MITRE ATT&CK Mapping
Tactic	Technique	ID	Detection Context
Credential Access	Brute Force	T1110	Repeated %SEC_LOGIN-5-LOGIN_FAILED events targeting VTY/SSH (localport: 22) or console (localport: 0).
Initial Access	Valid Accounts	T1078	Successful authentication (%SEC_LOGIN-5-LOGIN_SUCCESS) following failed attempts or occurring outside an approved maintenance window.
Defense Evasion	—	TA0005	Relevant investigative context; no specific technique asserted.

Unsupported / Partial Mappings

Password Spraying (T1110.003) and Credential Stuffing (T1110.004) cannot be reliably differentiated because Cisco Packet Tracer does not expose TACACS+/RADIUS authentication payloads.

Missing telemetry must be documented as:

UNAVAILABLE_IN_SIMULATOR

2. Phase 1: Preparation
2.1 Prerequisites & Monitored Assets
Network Infrastructure
Asset	Device Type	IP Address
RTR-EDGE-01	Router	10.20.99.2
RTR-INT-01	Router	10.20.50.1
SW-DIST-01	Distribution Switch	10.20.50.1
SW-ACC-01	Access Switch	10.20.99.11
SRV-SYSLOG	Central Log Collector	10.20.50.10
Target Environment
Component	Version / Details
Simulation Environment	CYBEROPS07_Configuration_v3_4.pkt
Cisco Packet Tracer	8.2.1 / 9.0.1
Centralized Logging	SRV-SYSLOG (10.20.50.10)
2.2 Required Telemetry & Baseline

Verify the following prerequisites before incident monitoring:

login on-failure log enabled on all managed routers and switches.
login on-success log enabled on all managed routers and switches.
NTP synchronization verified across network devices and SRV-SYSLOG.
Golden baseline running-config files stored in the repository.
Centralized syslog forwarding verified.
2.3 Required Tools & Access
Cisco Packet Tracer CLI (console/SSH access).
SRV-SYSLOG (10.20.50.10) log export access.
Manual Correlation Workbook.
SCRUM-42 Triage Procedure.
3. Phase 2: Detection & Analysis
3.1 Named Taxonomy Events
Event	Description
EVT-03	Console/VTY Authentication Failure
EVT-08	Switch Console Authentication Failure
Primary Syslog Mnemonics
Syslog Event	Description	Investigation Priority
%SEC_LOGIN-5-LOGIN_FAILED	Failed authentication attempt	Primary detection indicator
%SEC_LOGIN-5-LOGIN_SUCCESS	Successful authentication	Critical pivot indicator following failures

Access Vector Identification:

Local Port	Access Method
localport: 22	Remote SSH
localport: 0	Physical console
3.2 Initial Triage & Validation

Follow the SCRUM-42 triage procedure.

Step 1 — Intake & Metadata Ingestion

Extract the following fields from SRV-SYSLOG (10.20.50.10):

Event ID
Timestamp
Source Device IP
localport value
Source IP (if available)

Verify clock alignment using:

cisco
show clock
show logging

Step 2 — Contextual Evaluation

Determine whether the authentication attempt corresponds to:

An active, approved Change Management ticket.
A scheduled maintenance window.
An authorized administrative activity.
Step 3 — Sliding-Window Correlation

Track %SEC_LOGIN-5-LOGIN_FAILED frequency across a 15-minute sliding window using the Manual Correlation Workbook.

Correlate events across all monitored devices rather than evaluating individual failures in isolation.

Step 4 — Pivot & Adjacent Event Check

Inspect SRV-SYSLOG immediately before and after authentication events.

Look for the following related taxonomy events:

Event	Indicator	Significance
EVT-01 / EVT-06	Interface state changes	Potential network disruption
EVT-02	%SYS-5-CONFIG_I	Configuration modification
EVT-05	Device reload	Potential recovery or disruption
EVT-09	Port-security events	Potential supporting evidence
3.3 Evidence to Examine
Evidence Source	Investigation Purpose
SRV-SYSLOG raw log export	Review the 15-minute window before and after the alert
Local device log buffer (show logging)	Supplement centralized telemetry, especially EVT-08 on SW-DIST-01
Active session and login tables	Identify active sessions and authentication activity
show running-config	Identify unauthorized configuration changes
Golden baseline configuration	Compare current and approved configurations
Relevant CLI Commands
cisco
show logging
show users
show login
show login failures
show running-config

3.4 Key Analytical Questions
T1110 — Brute Force

Is this an isolated administrative typo, or are multiple %SEC_LOGIN-5-LOGIN_FAILED events occurring within the 15-minute sliding window?

T1078 — Valid Accounts

Was a burst of failed logins followed by:

%SEC_LOGIN-5-LOGIN_SUCCESS
Subsequent configuration mode entry (EVT-02)
Unexpected configuration modifications?
Access Vector Distinction

Did the authentication attempt originate through:

Remote SSH (localport: 22)?
Direct physical console (localport: 0)?

A physical console authentication event requires additional physical security investigation.

3.5 Insufficient Evidence & Escalation Handling
[!WARNING]
Telemetry limitation: Cisco Packet Tracer intermittently omits the offending Source IP from initial %SEC_LOGIN-5-LOGIN_FAILED messages. TACACS+ command accounting and packet-level payload captures are also unavailable.
Trigger Condition

When required attribution fields are missing:

Do not guess or fabricate attacker attribution.
Explicitly tag missing fields as UNAVAILABLE_IN_SIMULATOR in the Manual Correlation Workbook, following SCRUM-42.
Preserve all available adjacent telemetry, including:
localport value.
Subsequent EVT-02 configuration changes.
Switch port-security logs (EVT-09).
Correlate authentication activity across affected devices.
Escalate immediately to Level 2 / SOC Lead.

Required Incident Status:

Inconclusive — Telemetry Gap

Initiate manual device inspection, including:

cisco
show users
show logging


Perform a physical console security check where applicable.

4. Phase 3: Containment
4.1 Short-Term Containment

Take immediate action when unauthorized access is confirmed or strongly suspected.

A. Terminate Unauthorized VTY Sessions

Identify active sessions:

cisco
show users


Terminate unauthorized VTY sessions:

cisco
clear line vty 0 4


Use the specific active line identified through show users where appropriate.

B. Restrict Remote SSH Access

For remote SSH brute-force activity (localport: 22), apply an inbound management ACL to the VTY lines.

cisco
line vty 0 4
 access-class <ACL_NAME> in


The ACL must permit only authorized management hosts.

C. Physical Console Bypass

For suspected physical console bypass (localport: 0):

Escalate immediately to Level 2 / SOC Lead.
Initiate physical site verification.
Investigate unauthorized console access.
Restrict unauthorized physical access to network infrastructure.
4.2 Long-Term Containment
A. Enable Login Quiet-Mode Throttling

Implement Cisco IOS login blocking:

cisco
login block-for 120 attempts 3 within 60

B. Enforce Secure Remote Management

Restrict remote management to SSHv2 and disable Telnet across VTY lines:

cisco
line vty 0 4
 transport input ssh

4.3 Operational Impact Check

After containment, verify:

UDP 514 syslog forwarding to SRV-SYSLOG (10.20.50.10) remains operational.
Legitimate administrative access remains available.
Management ACLs do not block authorized hosts.
Clearing VTY sessions has not disrupted approved administrative activity.
5. Phase 4: Eradication
5.1 Configuration Audit

Inspect show running-config for:

Unauthorized local usernames, particularly accounts with privilege 15.
Modified enable secret hashes.
Rogue VTY configuration entries.
Unauthorized ACL modifications.
5.2 Remove Unauthorized Accounts

Remove confirmed unauthorized accounts:

cisco
no username <rogue_user>

5.3 Credential Rotation
Rotate compromised local credentials.
Rotate affected enable secrets.
Update credentials across all affected devices.
Verify that unauthorized accounts have been removed.
5.4 Baseline Verification

Compare the current device configuration against the approved golden baseline.

Confirm that unauthorized modifications have been removed and the approved security configuration has been restored.

6. Phase 5: Recovery
6.1 Configuration Restoration

Restore validated configurations from the approved golden baseline.

Save the validated running configuration:

cisco
copy running-config startup-config

6.2 Administrative Access Verification

Confirm that:

Authorized administrative SSH authentication succeeds.
Successful authentication generates %SEC_LOGIN-5-LOGIN_SUCCESS.
The event is received by SRV-SYSLOG (10.20.50.10).
Unauthorized accounts and configuration changes remain absent.
6.3 Post-Recovery Monitoring

Monitor SRV-SYSLOG for recurrence of:

EVT-03 — Console/VTY Authentication Failure.
EVT-08 — Switch Console Authentication Failure.

Observation Window: 30 minutes.

Close the incident only after the observation window is complete and no further suspicious authentication activity is identified.

7. Phase 6: Post-Incident Activity

Complete the following activities before closing the incident:

Finalize the incident timeline in the Manual Correlation Workbook.
Archive all raw SRV-SYSLOG exports.
Archive relevant CLI outputs.
Document observed telemetry gaps, including intermittent Source IP omission.
Update the Monitoring Coverage Gap Assessment (SCRUM-59).
Record lessons learned.
Update PB-01 if containment commands, detection criteria, or escalation thresholds require adjustment.
8. T-13 Desk Check Validation

<details>
<summary><strong>Validation Summary — Click to expand</strong></summary>

Field	Details
Validation Sprint	Sprint 4
Desk Check Date	2026-11-26
Validation Result	PASS
Playbook	PB-01
Environment	CYBEROPS07_Configuration_v3_4.pkt
Packet Tracer Versions	8.2.1 / 9.0.1

Validated Against:

Incident #1 — SCRUM-49: Remote SSH Brute Force & Control-Plane Compromise.
Incident #2 — SCRUM-51: Insider Sabotage — Failed Breach & Physical Console Pivot.

</details>

8.1 Detection Match — Incident #1 (SCRUM-49)

Confirmed that %SEC_LOGIN-5-LOGIN_FAILED detection triggers matched five rapid SSH authentication failures targeting RTR-INT-01.

Field	Observed Value
Target Device	RTR-INT-01
Device IP	10.20.99.2
Source IP	10.20.10.11
Source Users	secadmin, admin
Access Method	SSH (localport: 22)
Failed Attempts	5
Timestamp Range	01:36:38.717 PM – 01:36:57.779 PM
Date	October 6, 2026

**Follow-on Indicators:





