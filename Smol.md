# Smol — TryHackMe security case study

**Difficulty:** Medium · **Focus:** WordPress security, Linux access control, vulnerability chaining

This authorized training exercise illustrates how weaknesses at the application, credential and operating-system layers can combine into a complete host compromise.

## Assessment findings

### Web application and plugin security

Service enumeration identified HTTP and SSH. The web application was identified as WordPress through its exposed application paths and WPScan results. Authentication responses also differed for existing and nonexistent accounts, revealing an account-enumeration issue.

The installed JSmol2WP plugin (version 1.07) exposed a local file inclusion weakness. The original exercise notes record disclosure of the WordPress configuration, including database credentials, followed by authenticated access to the application. This showed the importance of treating application configuration as sensitive data and reviewing plugins independently of their update status.

Source inspection also identified an unexpected obfuscated code execution mechanism in a modified Hello Dolly plugin. Controlled validation confirmed command execution in the web service account's context.

### Identity and operating-system controls

The original notes record several additional access-control failures: reused or weak credentials, an SSH private key readable by another user, an overly permissive PAM rule and administrative privileges granted to a later account. The notes report discovery of another password in a backup file, although the surrounding discovery steps are not fully explained in the text.

The final retained terminal screenshot confirms root-level access. This establishes the outcome of the exercise without claiming that every intermediate step has been independently re-tested.

## Defensive analysis

| Finding | Recommended control |
| --- | --- |
| Account enumeration via login responses | Use consistent authentication errors and rate limiting. |
| Vulnerable or modified WordPress plugins | Inventory plugins, remove unnecessary components, patch supported software, and verify file integrity against trusted releases. |
| Application configuration and credential exposure | Restrict configuration access; rotate exposed secrets and separate application/database identities. |
| Insecure SSH key permissions and weak credentials | Enforce private-key permissions, unique credentials and strong authentication. |
| PAM and administrative privilege misconfiguration | Review authentication rules and sudo policy against least-privilege requirements. |
| Sensitive data in backups | Protect backups with access controls and avoid storing plaintext secrets. |

Useful monitoring opportunities include unusual plugin-file access, unexpected changes to PHP files, web service child processes, account transitions and privileged authentication events. These are recommendations, not detections tested during this exercise.

## Evidence and scope

Reconstructed from the original written lab notes and a reviewed final root-access screenshot. The original exercise includes more screenshots, which remain in the private working archive. Flags, passwords, private keys, exact payloads and private addresses are deliberately omitted. The lab was not rerun for this case study.
