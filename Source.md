# Source — TryHackMe security case study

**Difficulty:** Easy · **Focus:** Vulnerability management and exposed administration services

## Assessment

Service enumeration identified Webmin version 1.890, an administration interface. The original notes linked that version to CVE-2019-15107 and describe controlled validation with Metasploit over HTTPS.

The exercise resulted in privileged access. A retained terminal screenshot shows a root session, confirming the final outcome in the authorized lab. The case demonstrates why administrative interfaces require particularly strict patching and exposure controls.

## Defensive analysis

| Finding | Recommended control |
| --- | --- |
| Vulnerable administrative software | Upgrade to a supported, fixed version; verify the installed package against vendor advisories. |
| Network-accessible administration interface | Restrict access to a dedicated management network or controlled administrative gateway. |
| Potential full host impact | Apply least privilege where supported, monitor administrative processes and maintain tested recovery procedures. |

Recommended verification includes a version inventory, review of network exposure and a regression check that the vulnerable behavior is absent after remediation. No remediation or post-fix test was performed in the original exercise notes.

## Evidence and scope

Based on original Nmap observations, written notes and a reviewed root-access screenshot. The exploit procedure, flags and private addresses are omitted. The CVE reference is taken from the original notes; this is not a new exploit or product-version verification.
