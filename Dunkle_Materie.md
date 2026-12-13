# TryHackMe: Dunkle Materie — Forensic analysis case study

> **Partial investigation:** Selected original artifacts were reviewed. No final flag or room completion is claimed.

## 1. Context & Objectives

**Category:** Digital forensics, endpoint/network correlation, suspicious process analysis

This case differs from the penetration-testing exercises: the objective is to analyze provided Windows process-monitoring and network-capture data. The original notes label the exercise as BlackMatter ransomware analysis, but the retained screenshots alone do not independently establish a malware-family attribution.

## 2. Evidence & Tooling

The ProcDOT screenshots show a Process Monitor CSV file and a network PCAP loaded into the analysis tool. ProcDOT renders relationships between process, thread, file, registry and network events. Wireshark was also used to inspect individual packets.

The source CSV and PCAP were not retained in the available repository; the analysis below is limited to visible screenshot evidence.

## 3. Process & File Analysis

The process list contains two instances of the look-alike executable, with observed PIDs 8644 and 7128. The process names and identifiers provide a basis for selecting the relevant graph rather than treating all similarly named processes as a single event.

![Original ProcDOT process selection](assets/Dunkle-Materie/process-selection.png)

The process selection includes multiple instances of a similarly named executable. A file relationship points to an executable named `exploreer.exe` under a user's temporary directory.

![Original ProcDOT graph showing a suspicious executable in a temporary directory](assets/Dunkle-Materie/temp-executable.png)

A look-alike process name and execution from a temporary location are useful triage signals. They are not sufficient, independently, to prove malicious execution or identify a malware family.

## 4. Network Correlation

The graph selected around PID 7128 shows connections associated with the suspicious process. Observed destination labels include `mojobiden[.]com` and `paymenthacks[.]com`.

![ProcDOT process-to-network graph](assets/Dunkle-Materie/process-network.png)

A separate Wireshark screenshot records an HTTP 403 response identifying Cisco Umbrella as the server. This supports a blocked HTTP request in the captured traffic, not a confirmed successful command-and-control connection.

![Wireshark showing a blocked HTTP request](assets/Dunkle-Materie/http-block.png)

## 5. Registry Activity

A ProcDOT graph links a bitmap in ProgramData to the Windows desktop Wallpaper registry value.

![Registry and file relationship observed in ProcDOT](assets/Dunkle-Materie/registry.png)

The wider graph also shows the WallpaperStyle value and other registry relationships. This is a useful starting point for investigating the scope of configuration changes, but a graph edge alone does not establish malicious intent or successful modification.

![Wider registry activity in the original ProcDOT graph](assets/Dunkle-Materie/registry-overview.png)

A wallpaper change can be relevant in ransomware triage, but the screenshot alone does not establish that files were encrypted or that the bitmap was a ransom note.

## 6. Findings & Next Investigative Steps

| Observation | Confidence and follow-up |
| --- | --- |
| Suspicious look-alike executable under Temp | Confirm path, parent, command line, signature and file hash. |
| Process-linked network destinations | Correlate timestamps, DNS, HTTP metadata and endpoint logs. |
| HTTP 403 response | Establish whether other requests succeeded; do not infer successful C2. |
| Wallpaper registry activity | Correlate with file creation and other host activity; inspect the bitmap safely. |

Potential defensive monitoring includes unusual process locations, look-alike process names, process-linked outbound traffic and unexpected desktop configuration changes. These are investigative recommendations, not implemented detection rules.

### Evidence interpretation

This case uses forensic observations rather than flag recovery as its primary evidence. The two process identifiers should remain separate until parent-child relationships, timestamps and executable hashes establish a connection. A network edge in ProcDOT identifies a relationship worth investigating, but is not sufficient to prove a successful command-and-control session. Likewise, a wallpaper registry observation is not proof of encryption. A defensible investigation distinguishes process execution, file changes, registry changes and network outcomes, preserving the original event sources for correlation. [Reference: Microsoft Process Monitor](https://learn.microsoft.com/en-us/sysinternals/downloads/procmon).

## 7. Conclusion & Limitations

This partial case demonstrates ProcDOT graph interpretation, Wireshark packet review and correlation of endpoint and network evidence. The original full artifacts, final answers and completion flag are unavailable in the retained notes. Findings are deliberately separated from hypotheses.
