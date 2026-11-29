# Conti Ransomware Investigation

## Overview

A digital forensics and incident response (DFIR) investigation of a ransomware incident affecting a Microsoft Exchange server, conducted using Splunk Enterprise within an authorised TryHackMe environment.

The investigation focused on correlating Windows security telemetry, identifying suspicious activity, reconstructing attacker behaviour and evaluating potential detection opportunities.

| Field | Details |
|---|---|
| Platform | TryHackMe |
| Difficulty | Medium |
| Category | Digital Forensics & Incident Response |
| Completion Date | 29 November 2026 |
| Status | Completed — 10/10 |
| SIEM | Splunk Enterprise |
| Dataset | 28,145 indexed events |

## Investigation Objectives

- Investigate ransomware-related activity through security logs.
- Analyse suspicious process execution and parent-child relationships.
- Investigate account manipulation and privilege escalation.
- Examine potential process injection activity.
- Investigate suspicious web server activity.
- Identify detection and mitigation opportunities.

## Tools and Technologies

| Technology | Application |
|---|---|
| Splunk Enterprise | Security event investigation |
| SPL | Searching, filtering and event correlation |
| Sysmon | Process and file activity analysis |
| Windows Security Logs | Account and group membership investigation |
| IIS Logs | Web server activity analysis |
| MITRE ATT&CK | Behavioural classification |

## Investigation Methodology

The investigation followed an evidence-driven approach, progressing from initial log discovery to behavioural analysis and security recommendations.

```mermaid
flowchart TD
    A[Log Source Discovery] --> B[Event Filtering]
    B --> C[Process and File Analysis]
    B --> D[Account Activity Analysis]
    B --> E[Web Server Analysis]
    C --> F[Event Correlation]
    D --> F
    E --> F
    F --> G[Security Assessment]
    G --> H[Detection and Mitigation]

    classDef blue fill:#2563eb,stroke:#60a5fa,color:#ffffff;
    classDef purple fill:#7c3aed,stroke:#a78bfa,color:#ffffff;
    classDef grey fill:#404040,stroke:#737373,color:#ffffff;

    class B,F blue;
    class C,D,E purple;
    class A,G,H grey;
```

### 1. Data Source Discovery

The initial phase involved identifying available event sources and understanding their investigative value.

| Data Source | Investigative Value |
|---|---|
| Sysmon | Process creation, file creation and remote thread activity |
| Windows Security | Account creation and security group modifications |
| IIS | HTTP requests and suspicious web application activity |
| Windows System and Application | Operating system and application context |

SPL aggregation, filtering and field selection were used to organise the available telemetry and reduce irrelevant results.

### 2. Process and File Analysis

Process creation and file creation events were examined to investigate suspicious executable activity.

The analysis considered:

- Executable locations.
- File hashes.
- Process creation timestamps.
- Command-line arguments.
- Parent-child process relationships.
- File creation patterns.

Process identifiers, including `ProcessGuid` and `ParentProcessGuid`, supported correlation between related events.

This approach demonstrated why executable names alone are insufficient for determining whether a process is legitimate or malicious.

**Evidence E01 — Suspicious Executable Creation Analysis**

![Sysmon file creation analysis in Splunk](evidence/E01-conti-sysmon-suspicious-executable-creation.png)

*Sysmon file creation events investigated using SPL to examine executable locations and responsible processes. Solution-specific information has been redacted.*

### 3. Account and Privilege Investigation

Windows Security and Sysmon events were correlated to investigate suspicious account management activity.

The investigation examined the relationship between command execution, account creation and changes to security group membership.

Correlating these sources helped distinguish observed command execution from confirmed changes to Windows security configuration.

**Evidence E06 — Privileged Group Membership Analysis**

![Windows security group membership analysis in Splunk](evidence/E06-conti-windows-security-privileged-group-membership.png)

*Windows Security Event ID 4732 investigation using SPL field extraction and tabular analysis. Laboratory-specific results have been redacted.*

### 4. Process Injection Investigation

Remote thread creation events were examined to identify potentially suspicious interactions between Windows processes.

The analysis considered source processes, destination processes and available execution context.

Remote thread activity was treated as an indicator requiring further investigation rather than definitive proof of successful code injection or credential theft.

**Evidence E09 — Remote Thread Activity Analysis**

![Sysmon remote thread activity analysis in Splunk](evidence/E09-conti-sysmon-remote-thread-activity.png)

*Investigation of Sysmon Event ID 8 using SPL to examine remote thread creation and relationships between Windows processes. Solution-specific results have been redacted.*

### 5. Web Server Investigation

IIS logs and process creation events were correlated to investigate suspicious activity affecting Microsoft Exchange.

The investigation examined HTTP requests, unusual web resources and processes launched from the IIS worker process.

Particular attention was given to distinguishing web shell indicators, command execution and file attribute modifications.

## Security Analysis

The following areas represent relevant behavioural detection opportunities identified through the investigation.

| Behaviour | Security Relevance |
|---|---|
| Unusual executable locations | Potential masquerading or malware execution |
| Unexpected process relationships | Suspicious execution chains |
| Unauthorised account modifications | Potential persistence or privilege escalation |
| Remote thread creation | Potential process injection |
| Unexpected IIS child processes | Potential web shell activity |
| Repeated file creation | Potential ransomware-related behaviour |

These behaviours require contextual investigation and should not be treated as conclusive evidence of compromise in isolation.

## Detection and Mitigation

Recommended security controls include:

- Centralised collection of Windows Security, Sysmon and IIS logs.
- Monitoring unexpected process relationships and executable locations.
- Alerting on unauthorised changes to privileged security groups.
- Investigating suspicious remote thread creation.
- Monitoring unexpected command interpreter execution from web server processes.
- Applying security updates to internet-facing services.
- Enforcing least privilege and administrative account controls.
- Maintaining isolated and regularly tested backups.

## Investigation Results

- Completed all 10 laboratory questions.
- Investigated a dataset containing 28,145 indexed events.
- Correlated Sysmon, Windows Security and IIS telemetry.
- Investigated ransomware-related behaviour and suspicious process activity.
- Identified relevant detection and mitigation opportunities.
- Documented ten technical evidence records for private study.
- Included three selected and sanitised screenshots to demonstrate practical Splunk investigation.

## Connection to Detection Engineering

This investigation also provided practical context for my independent Windows Threat Detection Engineering project.

Two behavioural detection areas were subsequently implemented and tested within a separate Wazuh laboratory:

- Suspicious IIS worker processes spawning command interpreters.
- Account additions to sensitive Windows security groups.

The independent project uses Sigma rules, Wazuh XML rules, synthetic Windows telemetry and automated validation.

This progression connects incident investigation with the practical development and testing of security detections.

## Limitations

- The investigation relied on the telemetry provided by the training environment.
- No direct binary analysis of the ransomware was performed.
- Remote thread creation alone does not establish successful credential theft.
- The available web server logs did not establish the contents of every HTTP request.
- Individual vulnerability exploitation could not be independently confirmed.
- No live containment or remediation actions were performed.
- Public evidence has been sanitised and does not include complete investigation results.

## Lessons Learned

- Correlating multiple log sources provides stronger investigative context than examining individual events.
- Process relationships and execution context are essential when investigating suspicious activity.
- Security events must be interpreted according to what they actually demonstrate.
- SPL supports systematic investigation through filtering, aggregation and field selection.
- Detection engineering benefits from understanding observed attacker behaviour.
- Confirmed findings, hypotheses and external intelligence must remain clearly separated.

## Responsible Disclosure

This case study documents the investigation methodology, technical competencies and learning outcomes.

Three selected and sanitised screenshots are included to demonstrate practical investigation using Splunk Enterprise.

Challenge answers, credentials and solution-specific information have been intentionally omitted to respect the training platform's content and disclosure policies.

The original evidence and detailed investigation records are retained in private documentation.

## References

- [TryHackMe — Conti](https://tryhackme.com/room/contiransomwarehgh)
- [Splunk Documentation](https://help.splunk.com/)
- [Microsoft Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [Microsoft Windows Security Auditing](https://learn.microsoft.com/en-us/windows/security/)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [NIST National Vulnerability Database](https://nvd.nist.gov/)
