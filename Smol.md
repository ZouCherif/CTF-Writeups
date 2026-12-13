# Smol — TryHackMe security case study

**Difficulty:** Medium · **Focus:** WordPress security, Linux access control, vulnerability chaining

This authorized training exercise illustrates how weaknesses at the application, credential and operating-system layers can combine into a complete host compromise.

## 1. Context & Objectives

The goal was to identify weaknesses across a WordPress application and its Linux host and establish the impact through controlled validation.

## 2. Assessment findings

### Web application and plugin security

Service enumeration identified HTTP and SSH. The web application was identified as WordPress through its exposed application paths and WPScan results. Authentication responses also differed for existing and nonexistent accounts, revealing an account-enumeration issue.

![Original service enumeration](assets/Smol/service-enumeration.png)

The installed JSmol2WP plugin (version 1.07) exposed a local file inclusion weakness. The original exercise notes record disclosure of the WordPress configuration, including database credentials, followed by authenticated access to the application. This showed the importance of treating application configuration as sensitive data and reviewing plugins independently of their update status.

![Authenticated WordPress dashboard](assets/Smol/dashboard.png)

Source inspection also identified an unexpected obfuscated code execution mechanism in a modified Hello Dolly plugin. Controlled validation confirmed command execution in the web service account's context.

### Identity and operating-system controls

The original notes record several additional access-control failures: reused or weak credentials, an SSH private key readable by another user, an overly permissive PAM rule and administrative privileges granted to a later account. The notes report discovery of another password in a backup file, although the surrounding discovery steps are not fully explained in the text.

The permission listing in the original evidence shows that the private SSH key was readable by identities other than its owner. The listing is reproduced without the key material. A separate terminal capture confirms the subsequent user session.

![SSH file ownership and permissions](assets/Smol/ssh-permissions.png)

![Subsequent user identity](assets/Smol/second-user-session.png)

![Original administrative privilege review](assets/Smol/sudo-review.png)

The final retained terminal screenshot confirms root-level access. This establishes the outcome of the exercise without claiming that every intermediate step has been independently re-tested.

## 3. The Defender's View (Remediation)

| Finding | Recommended control |
| --- | --- |
| Account enumeration via login responses | Use consistent authentication errors and rate limiting. |
| Vulnerable or modified WordPress plugins | Inventory plugins, remove unnecessary components, patch supported software, and verify file integrity against trusted releases. |
| Application configuration and credential exposure | Restrict configuration access; rotate exposed secrets and separate application/database identities. |
| Insecure SSH key permissions and weak credentials | Enforce private-key permissions, unique credentials and strong authentication. |
| PAM and administrative privilege misconfiguration | Review authentication rules and sudo policy against least-privilege requirements. |
| Sensitive data in backups | Protect backups with access controls and avoid storing plaintext secrets. |

Useful monitoring opportunities include unusual plugin-file access, unexpected changes to PHP files, web service child processes, account transitions and privileged authentication events. These are recommendations, not detections tested during this exercise.

## 4. Results & Evidence

| Objective | Original evidence | Result |
| --- | --- | --- |
| User flag | [Terminal capture, value partially masked](assets/Smol/user-evidence.png) | Recovered |
| Root flag | [Terminal capture, value partially masked](assets/Smol/root-evidence.png) | Recovered |

![User flag file read; value partially masked](assets/Smol/user-evidence.png)

![Root flag file read; value partially masked](assets/Smol/root-evidence.png)

Reconstructed from original written notes and reviewed captures. The user flag (original screenshot 24) and root flag (38) were both visually verified. Selected original screenshots are included; flag values, passwords and private keys remain private. Submission to TryHackMe was not independently checked. The lab was not rerun for this case study.

### Evidence interpretation

The flag excerpts show two distinct authorization contexts: a regular user reading a user artifact and a root identity reading a protected administrative artifact. The SSH permission listing documents an independent confidentiality weakness; the original key material is intentionally excluded. The evidence supports reviewing application authentication, secret storage, filesystem permissions and privileged account policy as separate control layers. It does not establish that the proposed controls were implemented or tested. Relevant reference: [MITRE ATT&CK — Valid Accounts](https://attack.mitre.org/techniques/T1078/).
