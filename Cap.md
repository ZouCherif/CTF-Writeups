# Hack The Box: Cap

**Difficulty:** Easy · **OS:** Linux · **Status:** Retired machine  
**Objectives:** User and root flags recovered (2/2) · **Environment:** Authorized HTB lab

## 1. Context & Objectives

Cap is an assessment of a Linux host running a web-based security monitoring dashboard. The report demonstrates service enumeration, broken object-level authorization, packet analysis, credential exposure and Linux file-capability review.

The evidence comes from seven original screenshots in my training archive. Five are reproduced here. The original FTP password is not published.

## 2. Reconnaissance & Enumeration

The original Nmap output identified three exposed services:

| Port | Service | Observed implementation |
| --- | --- | --- |
| 21/tcp | FTP | vsftpd 3.0.3 |
| 22/tcp | SSH | OpenSSH 8.2p1 Ubuntu |
| 80/tcp | HTTP | Gunicorn; Security Dashboard |

![Nmap service enumeration](assets/Cap/service-enumeration.png)

The dashboard offers security snapshots containing short packet captures and traffic statistics. The original captures show that the snapshot identifier was supplied in the URL rather than being an opaque session-bound object.

## 3. Web Assessment — Access Control and PCAP Analysis

### 3.1 Snapshot enumeration

The original enumeration output shows successful HTTP responses for several numeric identifiers, including identifier 0.

![Successful responses for different snapshot identifiers](assets/Cap/snapshot-enumeration.png)

Inspecting the older snapshot revealed 72 packets, including 69 TCP packets, compared with two packets in another observed snapshot.

![Dashboard displaying an earlier capture and its packet statistics](assets/Cap/capture-dashboard.png)

This demonstrates access to a capture containing traffic of interest. A numeric object identifier is not an authorization mechanism. The screenshots do not independently establish the identity of the original capture owner.

### 3.2 Inspecting the captured traffic

Wireshark inspection of the original packet capture revealed a successful FTP authentication exchange. The archived packet-list screenshot shows the following sequence (credential values removed):

| FTP message | Observation |
| --- | --- |
| USER | A named user account |
| 331 | Server requests a password |
| PASS | Password transmitted in clear text |
| 230 | Login successful |

The issue is not that Wireshark broke encryption: FTP exposed its authentication material because the protocol did not encrypt it. Access to sensitive packet captures therefore expanded the impact of the dashboard's access-control weakness.

## 4. Local Access & Privilege Escalation

### 4.1 User access

The retained terminal screenshot confirms access to the Linux account `nathan` and reading of `user.txt`. The available record supports the successful user session but does not contain a separate screenshot of the SSH authentication command. The specific password and unrecorded command are not reconstructed.

![User session and original user flag](assets/Cap/user-flag.png)

### 4.2 Linux capabilities

The subsequent local privilege review used the file-capability inventory. The output shows that `/usr/bin/python3.8` was assigned both `CAP_SETUID` and `CAP_NET_BIND_SERVICE` with effective/permitted/inheritable flags. A general-purpose interpreter should not receive identity-changing privileges unless specifically justified.

The original capture records a transition from the unprivileged user to a root shell followed by reading the root flag. Unlike a conventional SUID executable, the privilege originates from the interpreter's file capabilities.

![Root session and partial flag; cropped original capture](assets/Cap/root-flag.png)

## 5. Results & Evidence

| Objective | Result | Original evidence |
| --- | --- | --- |
| User flag | Recovered | [Terminal screenshot](assets/Cap/user-flag.png) |
| Root flag | Recovered | [Terminal screenshot](assets/Cap/root-flag.png) |

**Both flag values were verified in the original private screenshots; public excerpts retain only the first four characters.** These are historical instance-specific values; HTB rotates flags, and I do not claim independent verification of submission or a fresh run. The captures are retained observations, not a single timestamp-verified session recording.

### Evidence interpretation

The packet capture is evidence of a confidentiality failure: credentials were transmitted without encryption. The screenshots of the user and root flag files confirm two different access levels in the lab. The original capability inventory establishes the excessive privilege assigned to an interpreter; the cropped root screenshot establishes the resulting identity independently. Neither flag capture by itself proves the precise authentication mechanism or that the underlying vulnerability has been remediated.

A defensive validation would check per-object authorization on capture downloads, encrypted authentication and the inventory of privileged executables. Relevant reference: [OWASP Broken Access Control](https://community.owasp.org/Broken_Access_Control).

## 6. The Defender's View (Remediation)

| Finding | Impact | Recommendation |
| --- | --- | --- |
| Inadequate snapshot access controls | Exposure of potentially sensitive traffic | Enforce ownership and role checks on every capture and download; add cross-user regression tests. |
| Unencrypted FTP authentication | Credentials visible to network observers | Migrate to SFTP or another appropriately encrypted transport; rotate exposed passwords. |
| Sensitive capture handling | Secondary disclosure of credentials and session data | Restrict capture access and retention; audit downloads; sanitize exported artifacts. |
| Excessive interpreter capability | Local privilege boundary failure | Remove unnecessary file capabilities and monitor changes to privileged executables. |

These are proposed mitigations, not changes tested against the HTB target.

## 7. Conclusion

Cap demonstrates why a security dashboard itself requires strong security controls. The original evidence connects capture access, plaintext authentication material, a user session and a verified root-level outcome. The report also shows why Linux privilege assessments must consider file capabilities alongside SUID bits and sudo policies.

**References:** [HTB publication guidelines](https://help.hackthebox.com/en/articles/5188925-streaming-writeups-walkthrough-guidelines).
