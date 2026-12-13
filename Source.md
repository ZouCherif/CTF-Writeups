# Source — TryHackMe security case study

**Difficulty:** Easy · **Focus:** Vulnerability management and exposed administration services

## 1. Context & Objectives

Assess the impact of vulnerable administration software exposed on a training host.

## 2. Assessment

Service enumeration identified Webmin version 1.890, an administration interface. The original notes linked that version to CVE-2019-15107 and describe controlled validation with Metasploit over HTTPS.

![Original Nmap scan showing MiniServ 1.890](assets/Source/service-enumeration.png)

The exercise resulted in privileged access. A retained terminal screenshot shows a root session, confirming the final outcome in the authorized lab. The case demonstrates why administrative interfaces require particularly strict patching and exposure controls.

### Interpreting the two objectives

The service inventory identifies the product and version observed in the lab. The terminal screenshots show that both the user and administrator artifacts were accessible from an already privileged context. They do not establish two separate privilege escalations or a remediation retest. A defensive assessment should verify the authenticity and patch status of installed packages, restrict access to management interfaces and monitor the privileges of their service processes. The version alone is not proof of vulnerability on every installation. [Reference: MITRE ATT&CK — File Metadata](https://attack.mitre.org/datacomponents/DC0059).

## 3. The Defender's View (Remediation)

| Finding | Recommended control |
| --- | --- |
| Vulnerable administrative software | Upgrade to a supported, fixed version; verify the installed package against vendor advisories. |
| Network-accessible administration interface | Restrict access to a dedicated management network or controlled administrative gateway. |
| Potential full host impact | Apply least privilege where supported, monitor administrative processes and maintain tested recovery procedures. |

Recommended verification includes a version inventory, review of network exposure and a regression check that the vulnerable behavior is absent after remediation. No remediation or post-fix test was performed in the original exercise notes.

## 4. Results & Evidence

| Objective | Original evidence | Result |
| --- | --- | --- |
| User flag | [Original terminal excerpt](assets/Source/user-evidence.png) | Recovered |
| Root flag | [Original terminal excerpt](assets/Source/root-evidence.png) | Recovered |

![User flag file read; value partially masked](assets/Source/user-evidence.png)

![Root flag file read; value partially masked](assets/Source/root-evidence.png)

Based on original Nmap observations, notes and reviewed screenshots. User and root flags were both visually verified in exploit.png and root.png. Selected original screenshots are included; exact flag values are omitted and platform submission is not independently checked. The CVE reference is taken from the original notes; this is not a new exploit or product-version verification.
