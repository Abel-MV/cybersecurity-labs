
# Sysinternals — Endpoint Forensics Investigation

## Overview

| Field | Details |
|---|---|
| Platform | CyberDefenders |
| Lab | Sysinternals |
| Category | Endpoint Forensics / Malware Analysis |
| Difficulty | Medium |
| Publication Date | 16 December 2026 |
| Status | Completed — 8/8 |
| Environment | Windows 11 VM — VMware Workstation Pro |
| Tools | Autopsy 4.23.1, PowerShell, VirusTotal |

## Objective

Investigate a Windows forensic disk image to identify a suspicious executable, examine its origin, analyse system modifications and investigate its reported behaviour and persistence mechanisms.

The investigation was conducted within an isolated virtual machine using evidence provided by CyberDefenders. No intentional execution of the malware was performed.

## Scenario

A user attempted to download the Sysinternals utilities but was unable to launch the downloaded software. The system subsequently became increasingly slow and unresponsive.

The investigation focused on identifying the suspicious download and examining evidence associated with the potential malware infection.

## Environment & Evidence

| Component | Details |
|---|---|
| Host Operating System | Windows 11 |
| Virtualisation | VMware Workstation Pro |
| Analysis Environment | Windows 11 VM |
| Evidence Format | E01 forensic disk image |
| Forensic Tool | Autopsy 4.23.1 |
| Hashing Tool | PowerShell |
| Threat Intelligence | VirusTotal |

The forensic image was imported into Autopsy using:

`Add Data Source → Disk Image or VM File`

Ingest modules were configured to examine file system artefacts, browser activity and other relevant digital evidence.

## Investigation Methodology

1. Import and examine the forensic disk image.
2. Investigate browser history and download artefacts.
3. Identify suspicious executable files.
4. Examine deleted file entries and associated metadata.
5. Recover and calculate the hash of the suspicious executable.
6. Correlate findings with external threat intelligence.
7. Examine system configuration modifications.
8. Investigate reported malware behaviour and persistence.
9. Reconstruct the observed sequence of events.

## Investigation

### 1. Suspicious Executable Identification

Browser history was examined through the Data Artifacts section in Autopsy to identify suspicious download activity.

A filename search revealed several related executable entries, including:

- A cached executable associated with Microsoft Edge.
- A deleted executable within the public Downloads directory.
- A temporary partial download file.

File metadata was examined to establish the original location, file size, allocation status and relevant timestamps.

The presence of browser cache artefacts, temporary download files and deleted file metadata supported the reconstruction of the download activity.

#### Evidence E01 — Suspicious Executable Metadata

![Suspicious executable metadata](evidence/E01-sysinternals-malicious-executable-metadata.png)

### 2. Malware Hash Identification

The cached executable was recovered using Autopsy and examined within the analysis virtual machine.

PowerShell was used to calculate its SHA-1 hash.

```powershell
Get-FileHash -LiteralPath "<recovered-file-path>" -Algorithm SHA1
```

The resulting hash provided an identifier for threat intelligence research without requiring intentional execution of the suspicious file.

Microsoft Defender also flagged the recovered sample as potentially malicious.

#### Evidence E02 — SHA-1 Verification

![SHA-1 hash calculation](evidence/E02-sysinternals-malware-sha1.png)

### 3. Malware Classification

The calculated hash was investigated using VirusTotal.

Multiple security vendors classified the executable as malicious, with detections associated with Trojan and downloader behaviour.

Individual vendors reported different malware family names, demonstrating the importance of distinguishing vendor-specific classifications from independently verified findings.

The detection results represent the information available at the time of the investigation and may change over time.

#### Evidence E03 — VirusTotal Malware Identification

![VirusTotal malware identification](evidence/E03-sysinternals-virustotal-malware-identification.png)

### 4. Windows Hosts File Analysis

The Windows hosts file was examined using Autopsy:

```text
Windows/System32/drivers/etc/hosts
```

Additional domain-to-IP address mappings were identified within the file.

These entries associated external domain names with a private IP address, potentially overriding normal DNS resolution.

Such modifications could facilitate the impersonation of legitimate websites and redirect users towards unauthorised destinations.

File modification timestamps were examined to establish the relationship between the configuration changes and the suspicious download activity.

#### Evidence E04 — Hosts File Modification

![Windows hosts file analysis](evidence/E04-sysinternals-hosts-file-domain-mapping.png)

### 5. Malware Behaviour & Persistence

VirusTotal Code Insights reported behaviour consistent with a multi-stage malware infection.

The reported characteristics included:

- Downloader functionality.
- Retrieval of an additional executable.
- Masquerading as legitimate virtualisation software.
- Placement of files within Windows system directories.
- Establishment of persistence through a Windows service.

The use of legitimate-looking software names could make malicious activity less immediately recognisable.

These findings originated from external automated malware analysis. They were not independently reproduced through dynamic execution or confirmed through local service artefacts during this investigation.

#### Evidence E05 — Reported Malware Behaviour & Persistence

![VirusTotal malware behaviour and persistence](evidence/E05-sysinternals-malware-execution-persistence.png)

## Timeline Reconstruction

The following timeline summarises relevant file system timestamps observed during the investigation.

All timestamps are presented in GMT as displayed by Autopsy.

| Date & Time (GMT) | Observed Event | Evidence |
|---|---|---|
| 2022-11-15 21:17:03 | Windows hosts file modified | E04 |
| 2022-11-15 21:18:11 | Recorded access to the hosts file | E04 |
| 2022-11-15 21:18:40 | Browser cache and partial download file timestamps | E01 |
| 2022-11-15 21:18:51 | Creation and modification timestamps of the suspicious executable | E01 |
| 2022-11-15 21:19:00 | Recorded access and metadata change timestamps of the executable | E01 |

The sequence suggests that the hosts file modification preceded the suspicious download activity.

However, file system timestamps alone do not establish causation, successful malware execution or the precise actions performed by the user.

## Indicators of Compromise

The investigation identified several categories of potential indicators.

| Indicator Type | Description | Source |
|---|---|---|
| File hash | SHA-1 identifier of the recovered executable | PowerShell |
| File hash | SHA-256 identifier associated with the VirusTotal report | VirusTotal |
| File system | Suspicious executable and deleted file entries | Autopsy |
| Browser artefacts | Cached executable and partial download file | Autopsy |
| Network configuration | Additional domain-to-IP mappings | Autopsy |
| Secondary payload | Additional executable reported by Code Insights | VirusTotal |
| Persistence | Reported Windows service installation | VirusTotal |

Specific challenge answers and indicator values are intentionally omitted from the written report.

## Security Analysis

| Finding | Security Relevance | Source |
|---|---|---|
| Suspicious executable | Potential malicious software delivery | Local forensic evidence |
| Browser download artefacts | Reconstruction of download activity | Local forensic evidence |
| Hosts file manipulation | Potential redirection of domain resolution | Local forensic evidence |
| Masquerading | Impersonation of legitimate software | Forensic context and external intelligence |
| Downloader behaviour | Potential retrieval of additional payloads | External intelligence |
| Windows service persistence | Potential continued execution after infection | External intelligence |

The correlation of disk image artefacts and external threat intelligence provided insight into the suspected infection chain.

Local forensic observations were distinguished from externally reported malware capabilities throughout the investigation.

## Results

| Metric | Result |
|---|---|
| Lab Completion | 100% |
| Questions Completed | 8/8 |
| Difficulty | Medium |
| Forensic Evidence | Examined |
| Suspicious Executable | Identified |
| Malware Hash | Calculated |
| Hosts File Modifications | Identified |
| Reported Persistence | Investigated |
| Supporting Screenshots | 5 |

## Skills Demonstrated

- Windows endpoint forensics.
- Forensic disk image analysis.
- Autopsy case management.
- File system artefact examination.
- Browser artefact analysis.
- Deleted file investigation.
- File metadata interpretation.
- Cryptographic hash calculation.
- Threat intelligence correlation.
- Malware behaviour interpretation.
- Persistence mechanism identification.
- Timeline reconstruction.
- Technical investigation reporting.

## Lessons Learned

- Browser artefacts can help reconstruct suspicious download activity.
- Deleted files may retain useful metadata even when their complete content is unavailable.
- Cryptographic hashes provide identifiers for malware research.
- Hosts file modifications can reveal suspicious changes to local domain resolution.
- Antivirus classifications require interpretation and corroboration.
- External malware analysis must be distinguished from independently verified forensic evidence.
- Multiple artefacts should be correlated before drawing conclusions about an incident.

## Limitations

- The investigation was limited to the evidence provided within the forensic disk image.
- Verification of the original disk image hash was not documented.
- Deleted file entries may not retain their complete original content.
- File system timestamps do not independently prove malware execution.
- Antivirus detection names vary between security vendors.
- Reported secondary payloads and persistence mechanisms were investigated through external intelligence rather than independently reproduced.
- No intentional dynamic execution of the malware was performed.

## Conclusion

The investigation successfully identified a suspicious executable, examined relevant browser and file system artefacts, calculated its hash and identified potentially significant modifications to the Windows hosts file.

External threat intelligence provided additional context regarding downloader behaviour, masquerading and potential persistence through Windows services.

This laboratory strengthened practical skills in Windows endpoint forensics, forensic disk image examination, malware identification and evidence correlation using Autopsy, PowerShell and VirusTotal.

## Ethical Considerations

This investigation was conducted exclusively within an authorised cybersecurity training environment using evidence provided by CyberDefenders.

No live malware samples or original forensic disk images are distributed through this repository.

The documentation focuses on investigative methodology, technical findings and lessons learned rather than providing a direct list of challenge answers.

## References

- [CyberDefenders — Sysinternals](https://cyberdefenders.org/blueteam-ctf-challenges/sysinternals/)
- [Autopsy](https://www.autopsy.com/)
- [The Sleuth Kit](https://www.sleuthkit.org/)
- [VirusTotal](https://www.virustotal.com/)
- [Microsoft — Get-FileHash](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash)
