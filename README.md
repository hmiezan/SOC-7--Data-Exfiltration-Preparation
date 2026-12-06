# SOC-07 - Data Exfiltration Preparation

This investigation continues directly from **SOC-06 - Privilege Escalation Attempt**. During SOC-06, the threat actor maintained access to **WLAB01** through a previously established WinRM session and attempted to identify opportunities for privilege escalation within the Active Directory environment. Authorization controls prevented the retrieval of privileged domain information and no elevated access was obtained.

Following the unsuccessful privilege-escalation attempt, the threat actor shifted objectives from privilege acquisition to data collection. Operating from the existing foothold on **WLAB01**, the threat actor identified potentially sensitive business documents, consolidated the files into a staging location, created a compressed archive, and prepared the archive for transfer from the compromised endpoint.

## Lab Environment

- Kali Linux: 10.161.170.22
- Windows 11 endpoint: WLAB01
- Active Directory domain: dct-ltd.com
- Security Onion SIEM
- Elastic Agent installed

## Incident Summary

This investigation continues directly from **SOC-06 - Privilege Escalation Attempt**. After failing to obtain additional privileges, the threat actor remained active on **WLAB01** and began collecting potentially sensitive files from the endpoint.

Evidence collected through Elastic Security showed the creation of a staging directory, the aggregation of multiple business-related documents, the creation of a compressed archive named **Finance_backup.zip**, and the movement of the archive into a transfer directory. Process telemetry linked the activity to a remote WinRM session through **wsmprovhost.exe**, allowing analysts to reconstruct the attack sequence.

## Attack Timeline

- 2026\12\5 - 10:28 UTC-6 - Sensitive files identified and collected
- 2026\12\5 - 11:44 UTC-6 - Business documents copied into staging location
- 2026\12\5 - 11:46 UTC-6 - Finance_backup.zip archive created
- 2026\12\5 - 11:48 UTC-6 - Archive moved to C:\Users\Public\Transfer

## Investigation Findings

- **Source IP:** 10.161.170.22
- **Compromised account:** victim.user
- **Target host:** WLAB01
- **Domain:** dct-ltd.com
- **Remote-access method:** Evil-WinRM
- **WinRM process:** wsmprovhost.exe
- **Archive created:** Finance_backup.zip
- **Staging directory:** C:\Users\Public\Staging
- **Transfer directory:** C:\Users\Public\Transfer

## Observations

- The threat actor maintained access through a remote WinRM session.
- Multiple files were copied into a centralized staging directory.
- The collected documents included business-related files that may contain sensitive information.
- A ZIP archive named **Finance_backup.zip** was created shortly after file collection activity.
- The archive was subsequently moved into a transfer directory.
- File creation telemetry was associated with **wsmprovhost.exe**, linking the activity to the remote session.
- No direct network evidence confirmed successful transfer outside the environment.
- The observed activity is consistent with preparation for data exfiltration.

## Evidence

### File Collection and Staging
<img width="1050" height="372" alt="Staging and Discovery Folder Creation" src="https://github.com/user-attachments/assets/ae79d29b-1da1-4daa-bece-e61b54ce453c" />

### File Copied to Staging folder
<img width="1248" height="339" alt="File move to Staging Folder" src="https://github.com/user-attachments/assets/3483c750-447c-43ca-8f36-d954e8c13af4" />


### Archive Creation and Relocation
<img width="1257" height="118" alt="Archive and transfer" src="https://github.com/user-attachments/assets/320d7369-6b07-43b1-9136-708df9760312" />


## MITRE ATT&CK Mapping

- **Valid Accounts:** T1078
  - The compromised account was used to maintain access to WLAB01.

- **File and Directory Discovery:** T1083
  - The attacker searched for files of interest on the compromised host.

- **Data from Local System:** T1005
  - Sensitive files were collected from the local endpoint.

- **Data Staged:** T1074
  - Files were centralized in a staging directory before archival.

- **Archive Collected Data:** T1560.001
  - Multiple files were compressed into Finance_backup.zip.

## Mapping Qualification

No direct evidence confirmed that data left the environment.

The evidence supports:

- File discovery
- Data collection
- Data staging
- Archive creation
- Exfiltration preparation

The activity should therefore be documented as **data exfiltration preparation**, rather than confirmed data exfiltration.

## Impact Assessment

The threat actor successfully leveraged an existing WinRM session to collect and organize potentially sensitive business documents on WLAB01.

The investigation identified a complete collection and staging workflow, culminating in the creation of a compressed archive intended for transfer. Although no outbound network transfer was confirmed, the sequence of events demonstrates clear intent to prepare data for removal from the environment.

**Severity: High**

The incident is classified as High severity because unauthorized access, data collection, and exfiltration preparation activities were successfully performed on the compromised endpoint.

## Recommendations

- Monitor for wsmprovhost.exe spawning file-management and archival activities.
- Alert on creation of ZIP archives within user-accessible directories.
- Monitor for staging directories created in public user locations.
- Enable PowerShell Script Block Logging across all managed endpoints.
- Investigate archive creation followed by outbound network connections.
- Implement Data Loss Prevention (DLP) controls where possible.

## Lessons Learned

This investigation demonstrated how a threat actor may pivot from privilege reconnaissance to data collection after unsuccessful escalation attempts.

File creation telemetry provided valuable visibility into the attacker's actions even when individual WinRM commands were not fully captured. By correlating WinRM process activity, staged files, archive creation events, and file movement operations, analysts were able to reconstruct the attacker's objectives and workflow.

The investigation reinforced the importance of distinguishing between:

- Data collection
- Data staging
- Exfiltration preparation
- Confirmed data exfiltration

Although no evidence confirmed successful transfer outside the environment, the observed behavior strongly indicated preparation for data theft.

## Incident Report

The threat actor maintained access to WLAB01 through a previously established Evil-WinRM session and transitioned from privilege reconnaissance to data collection activities. Multiple business documents were gathered into a staging directory, compressed into Finance_backup.zip, and moved to a transfer location. Elastic Security telemetry linked the activity to the WinRM session through wsmprovhost.exe, enabling investigators to reconstruct the attack timeline. While no direct evidence of successful data exfiltration was identified, the observed actions clearly demonstrated preparation for data removal from the environment.
