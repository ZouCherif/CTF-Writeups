# TryHackMe: Mr. Robot CTF

## 1. Context & Objectives

**Difficulty:** Medium | **Category:** Web security, Linux privilege management

This authorized exercise examines how information disclosure, weak authentication and an unsafe privileged executable can combine to compromise a Linux host. The objective was to retrieve three challenge keys.

## 2. Reconnaissance & Enumeration

The original Nmap scan identified SSH (22), HTTP (80) and HTTPS (443). Web content enumeration with ffuf identified WordPress-related paths, including the login and administration interfaces.

The `robots.txt` file referenced a dictionary and the first key file. Robots exclusion is an indexing convention, not a security control: files listed there may remain directly accessible.

![Robots file revealing the dictionary and first key filename](assets/Mr-Robot/robots.png)

The first key was retrieved directly from the web server. The original screenshot of its contents was reviewed.

## 3. Initial Access — WordPress authentication

The retained evidence shows account enumeration through different password-recovery responses. The lab dictionary was processed and used in controlled authentication testing. A subsequent screenshot confirms successful access to the WordPress dashboard, which identifies WordPress 4.3.1.

![Authenticated WordPress dashboard](assets/Mr-Robot/dashboard.png)

The evidence also shows access to the plugin editor and a later terminal session under the `daemon` service identity. These observations demonstrate the impact of administrative access to an application whose code can be edited. The two captures show the actual application interface and the resulting service identity, but the original notes do not fully document every step of the transition.

![Original WordPress plugin editor](assets/Mr-Robot/plugin-editor.png)

![Original session identifying the service account](assets/Mr-Robot/service-session.png)

## 4. Local access & Privilege Escalation

The home directory of the `robot` account contained a key file and a readable file with an MD5 password hash. The retained terminal evidence confirms a successful identity transition to `robot` and retrieval of the second key.

The privilege review identified an old Nmap executable with the SUID bit set. The screenshot documents that this configuration allowed the lab user to cross the privilege boundary; the terminal subsequently confirmed the root identity.

![SUID review and confirmed root identity in the lab](assets/Mr-Robot/privilege-review.png)

A separate screenshot confirms the third key was read from the root directory.

## 5. Results & Evidence

| Objective | Evidence reviewed |
| --- | --- |
| Key 1 | [Original screenshot 4: key file, value partially masked](assets/Mr-Robot/key1-evidence.png) |
| Key 2 | [Original screenshot 13: authenticated robot session, key partially masked](assets/Mr-Robot/key2-evidence.png) |
| Key 3 | [Original screenshot 15: root session, key partially masked](assets/Mr-Robot/key3-evidence.png) |

![First key file in the browser; value partially masked](assets/Mr-Robot/key1-evidence.png)

![Second key file read; value partially masked](assets/Mr-Robot/key2-evidence.png)

![Third key file read; value partially masked](assets/Mr-Robot/key3-evidence.png)

**Result: all three key values were recovered in the original exercise.** This does not independently verify their submission to TryHackMe. Exact values and passwords remain in the private notes. Selected original screenshots are included above.

### Interpreting the three objectives

The first key was observed in a browser resource, the second in a terminal context belonging to an ordinary user, and the third in a root context. These are three distinct evidence types: web resource exposure, local account access and administrative access. The original editor and service-identity screenshots establish intermediate observations, but do not independently record every transition between them. A defensive review should verify public resource access, application administration permissions, credential storage and the inventory of privileged programs independently. [Reference: OWASP Broken Access Control](https://community.owasp.org/Broken_Access_Control).

## 6. The Defender's View (Remediation)

| Finding | Recommended measure |
| --- | --- |
| Sensitive files exposed by web server | Remove sensitive content from public roots; enforce authorization on protected files. |
| Account enumeration and weak passwords | Normalize authentication responses, rate-limit attempts and require strong unique credentials and MFA. |
| Editable application code | Restrict administrative roles and file editing; monitor changes to plugins. |
| Readable password hash | Protect credential material and use modern salted password hashing. |
| Unnecessary SUID privilege | Inventory and remove unnecessary SUID permissions, update legacy software and monitor privileged executions. |

## 7. Conclusion

This exercise demonstrates web enumeration, identity-boundary analysis and Linux privilege review. It was reconstructed from original captures and notes; the machine was not rerun and remediation was not tested.
