# TryHackMe: Dogcat — Container security case study

> **Partial completion:** Three flag values verified; no evidence confirming the fourth flag or host-level compromise.

## 1. Context & Objectives

**Category:** Web application security, Linux privilege boundaries, container isolation

The exercise concerns an intentionally vulnerable PHP image gallery. The retained evidence supports a progression from unintended local file disclosure to execution as the web service account and root access inside a container. The final host-level objective remains unverified.

## 2. Reconnaissance & Application Analysis

The gallery selected content through a request parameter. The original browser captures show application source disclosure and the contents of the system account file returned through the gallery. These results establish that the resource selection was not appropriately constrained.

![Unintended system file disclosure in the gallery](assets/Dogcat/file-disclosure.png)

## 3. Application Security Findings

Subsequent screenshots show the Apache access log being included in an application response. The response contained command output identifying the web service account. A later terminal capture confirms an interactive session under that identity.

The first two flag values were recorded in the retained screenshots. These observations demonstrate the risk of treating attacker-influenced log content as executable application code.

## 4. Container Privilege Boundaries

The original sudo policy allowed the web service identity to run a general-purpose executable as root without a password.

![Original sudo policy](assets/Dogcat/sudo-policy.png)

A subsequent screenshot confirms root identity, while the filesystem listing includes a container marker. The third flag was retrieved from the root directory. Root inside a container must not be equated with root on the host.

![Third flag file read inside the container; value partially masked](assets/Dogcat/flag3-evidence.png)

The final captures show investigation of a backup script referencing a host-like directory structure and modification of that script during the lab. They do not establish that the modified script ran outside the container, that a host session was obtained, or that the fourth flag was retrieved.

![Original backup script under investigation](assets/Dogcat/backup-review.png)

## 5. Results & Evidence

| Objective | Retained evidence |
| --- | --- |
| Flag 1 | [Original screenshot 11, format prefix visible](assets/Dogcat/flag1-evidence.png) |
| Flag 2 | [Original screenshot 13, format prefix visible](assets/Dogcat/flag2-evidence.png) |
| Flag 3 | [Original screenshot 20, value partially masked](assets/Dogcat/flag3-evidence.png) |
| Flag 4 / host compromise | Not verified |

![First flag response; cropped original, format prefix only](assets/Dogcat/flag1-evidence.png)

![Second flag response; cropped original, format prefix only](assets/Dogcat/flag2-evidence.png)

The report includes selected original screenshots with only the non-submittable flag-format prefix retained. The machine was not rerun and platform submission was not independently checked.

### Evidence interpretation

The first two artifacts demonstrate application-layer exposure, whereas the third is associated with a privileged context inside the container. The filesystem evidence includes a container marker: this is why the third flag must not be interpreted as proof of host compromise. The remaining objective would require separate evidence of host identity, namespace context and access to a host-owned artifact. Defensive validation should review the application's file access boundaries, container user configuration and host/container filesystem separation. [Reference: Docker Engine security](https://docs.docker.com/engine/security/).

## 6. The Defender's View (Remediation)

- Map gallery selections to approved resources; never evaluate user-controlled paths or log content as code.
- Separate writable logging directories from executable application content.
- Remove unnecessary sudo privileges from service identities.
- Run workloads without root where possible; enforce container isolation and minimal host mounts.
- Ensure host-side jobs do not execute scripts writable from less-trusted containers.
- Monitor unusual web-service child processes, privileged execution and changes to backup scripts.

## 7. Conclusion

This partial report is retained because it demonstrates analysis of distinct application, operating-system and container trust boundaries. It does not claim a completed container escape.
