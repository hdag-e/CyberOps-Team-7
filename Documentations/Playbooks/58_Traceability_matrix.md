# Playbook detection and ATT&CK matrix

SCRUM-212 under SCRUM-58 · To Do · Unassigned in the supplied Jira screenshot.

## Investigative questions and evidence limits

| Playbook / event | Question and required evidence | Limitations and unsupported mappings |
|---|---|---|
| PB-01 / EVT-03 | Do repeated failures and a later success share a source and access method? Compare Incident 1 SSH failures with Incident 2 SRV-SYSLOG device headers, usernames, source addresses, localport and NTP status. | Incident 2 documents initial source IP omission. Port 22 failures followed by port 0 success do not establish the same actor or a physical bypass. |
| PB-02 / EVT-02 | Which change was authorized? Compare console configuration notices in both incidents with a baseline diff and change ticket. | TACACS+ command accounting is unavailable. The notice cannot identify an exact command or operator. |
| PB-03 / EVT-01 | Was the interface disabled administratively? Check Incident 2’s 11:39:34.856 AM GigabitEthernet0/0/0 link and line-protocol messages against the device baseline. | The administrative-down message supports a state change. Network flooding requires independent evidence. |
| PB-03 / EVT-05 | Did the device restart? Compare Incident 1 controller observations, post-boot uptime and NTP state. | Remote pre-boot reload syslog is suppressed. The exact restart time needs independent support. |
| PB-04 / EVT-04 | Which cross-zone traffic did the policy block? Compare Incident 1’s staged probes with ACL counters, endpoint evidence and SRV-SYSLOG. | ACL deny logging was suppressed. The staged intent alone cannot establish service discovery from central logs. |

[EVT01_State_Flap](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Evidence/Sprint_3/Event_Catalogue/EVT01_State_Flap) · [EVT02_global_config](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Evidence/Sprint_3/Event_Catalogue/EVT02_global_config) · [EVT03_Authentication_Failure](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Evidence/Sprint_3/Event_Catalogue/EVT03_Authentication_Failure) · [EVT04_ACL_deny](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Evidence/Sprint_3/Event_Catalogue/EVT04_ACL_deny) · [EVT05_device_reload](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Evidence/Sprint_3/Event_Catalogue/EVT05_device_reload)

[Incident 1 record](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Evidence/Sprint_4/incidents/Scrum_49_incident_1_record.md) · [Incident 2 record](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Evidence/Sprint_4/incidents/Scrum_51_Incident_2_record.md) · [Incident 1 workbook](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Evidence/Sprint_4/incidents/Incident%201%20Reconstruction%20Workbook%20-%20Sheet1.pdf) · [Incident 2 workbook](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Evidence/Sprint_4/incidents/Incident%202%20Reconstruction%20Workbook%20-%20Sheet.pdf)

SCRUM-58, subtask 1 · Provisional mapping for Group 1 peer review

| Playbook and source | Taxonomy and detection decision | ATT&CK mapping and evidence threshold |
|---|---|---|
| PB-01, planned authentication playbook | EVT-03. Correlate repeated failures by source and time. Distinguish the source and port of a later success. | [T1110 Brute Force](https://attack.mitre.org/techniques/T1110/) is a candidate for repeated credential attempts. A single failure or local console session cannot establish brute force or a bypass. |
| PB-02, accompanying draft | EVT-02. Compare the configuration notice with the approved baseline, ticket and actual diff. | [T1059.008 Network Device CLI](https://attack.mitre.org/techniques/T1059/008/) applies when evidence supports adversarial CLI use. The syslog row establishes only that a configuration session occurred. |
| PB-03, repository playbook | EVT-01 interface flap and EVT-05 device reload. Check authorized maintenance, uptime and neighboring device evidence. | PB-03 cites [T1529 System Shutdown/Reboot](https://attack.mitre.org/techniques/T1529/) for reload and [T1498 Network Denial of Service](https://attack.mitre.org/techniques/T1498/) for disruption. Retain T1529 conditionally. Flag T1498 for correction or additional evidence of network flooding. Administrative shutdown alone does not establish that mechanism. |
| PB-04, planned cross-zone playbook | EVT-04. Compare policy, ACL counters and endpoint observations. The expected central ACL deny message is unavailable in the documented simulation. | [T1046 Network Service Discovery](https://attack.mitre.org/techniques/T1046/) is a candidate if evidence shows systematic probing across services. A failed ping or counter increase alone is insufficient. |

Finalization requires all four reviewed playbook revisions and their PR references. Confirm the PB-03 mapping with its author, then submit the matrix to Group 1.

## Sources

[Taxonomy](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Documentations/Taxonomy_Triage/event_taxonomy.md) · [Triage](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Documentations/Taxonomy_Triage/SCRUM-42_security_event_triage_procedure_master_correlation_matrix.md) · [Escalation](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Documentations/Taxonomy_Triage/SCRUM-43_deliverable_d4_security_event_escalation_matrix.md) · [PB-03](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Documentations/Playbooks/PB-03_Network_Availability_Disruption_Interface_Sabotage.md) · [Infrastructure](https://github.com/hdag-e/CyberOps-Team-7/blob/6a26d9a8ec5722c36bcb128218c9a3d6b42f7c2c/Documentations/Final_Report/Infrastructure_Monitoring_Acceptance_Test_Record.md)
