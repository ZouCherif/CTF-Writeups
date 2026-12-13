# TryHackMe: CMSpit

!!! info "Authorized educational environment"
    This write-up documents cybersecurity techniques performed exclusively in an authorized TryHackMe training environment. All hosts, accounts, credentials, flags and data shown belong to isolated lab systems and are not production resources. Screenshots are retained as technical evidence of the exercise.

**Difficulty:** Medium  
**Category:** Web Exploitation & Privilege Escalation

## 1. Context & Objectives

The objective of this assessment is to identify and exploit vulnerabilities within a web application environment, specifically targeting a Content Management System (CMS), and to demonstrate privilege escalation techniques using misconfigured system binaries.

## 2. Reconnaissance & Enumeration

The assessment began with an external port scan targeting the application server at `10.10.134.1`.

```bash
nmap -sV --top-ports 1000 10.10.134.1
```

![Alt Text](./assets/CMSpit/nmap.png)
The scan identified an active web service on port 80. Navigating to the application (http://10.10.134.1/auth/login?to=/) revealed a login interface.

![Alt Text](./assets/CMSpit/login_page.png)
![Alt Text](./assets/CMSpit/version.png)

Further fingerprinting confirmed the application is running **_Cockpit CMS version 0.11.1_**.

## 3. Exploitation (Initial Access)

### NoSQL Injection & Remote Code Execution (RCE)

Researching **Cockpit CMS 0.11.1** revealed a known exploit chaining two NoSQL injection vulnerabilities to retrieve user lists and password reset tokens, ultimately leading to a command injection vulnerability (Metasploit module: `exploit/multi/http/cockpit_cms_rce`).

![Alt Text](./assets/CMSpit/4.png)

After configuring the payload (`RHOSTS`, `LHOST`), the exploit successfully enumerated **4** valid users: `admin`, `darkStar7471`, `skidy`, and `ekoparty`.

Targeting the `skidy` account (`skidy@tryhackme.fakemail`) via the `/auth/resetpassword` endpoint bypassed the authentication mechanism, granting an initial `meterpreter` shell on the target system.
![Alt Text](./assets/CMSpit/10.png)
![Alt Text](./assets/CMSpit/11.png)

The original dashboard capture independently confirms access to the Cockpit administrative interface.

![Cockpit administrative dashboard](./assets/CMSpit/8.png)

Directory traversal through the established session allowed the retrieval of the initial web flag.
![Alt Text](./assets/CMSpit/5.png)
![Alt Text](./assets/CMSpit/6.png)
![Alt Text](./assets/CMSpit/7.png)

## 4. Lateral Movement

### Database Enumeration

The filesystem listing provides the local enumeration context for the subsequent review of user directories.

![Original filesystem inventory](./assets/CMSpit/12.png)

Further exploration of the local environment identified a user named `stux`. Enumerating the database files revealed a hidden `.dbshell` command-history file in their home directory.

![Alt Text](./assets/CMSpit/13.png)

The shell history retained plaintext credential material and a database flag, illustrating the risk of leaving sensitive commands in history files.

![Alt Text](./assets/CMSpit/14.png)

Using the recovered password, an interactive shell session was established as the `stux` user to retrieve the standard user flag.

![Alt Text](./assets/CMSpit/15.png)

## 5. Privilege Escalation (PrivEsc)

### Sudo Misconfiguration & Privileged File Handling

A review of local permissions (`sudo -l`) revealed a critical misconfiguration: the `stux` user was permitted to execute the `exiftool` binary with root privileges without requiring a password.

![Alt Text](./assets/CMSpit/16.png)

The retained screenshot documents privileged ExifTool file handling followed by successful reading of the relocated root flag. This establishes access to a protected file through the excessive sudo permission. The screenshot does not establish execution of a CVE-2021-22204 payload or a root shell, so those outcomes are not claimed.

![Alt Text](./assets/CMSpit/17.png)

## 6. Results & Evidence

| Objective | Original evidence | Result |
| --- | --- | --- |
| Web flag | [Web application flag](./assets/CMSpit/7.png) | Recovered |
| Database flag | [Database shell history](./assets/CMSpit/14.png) | Recovered |
| User flag | [User session](./assets/CMSpit/15.png) | Recovered |
| Root flag | [Privileged file handling and flag](./assets/CMSpit/17.png) | Recovered |

The four flag values appear in the original captures. This documents access to the intended artifacts, not independent verification of platform submission.

### Interpreting the four objectives

The web and database artifacts demonstrate two distinct application-layer exposures. The user capture confirms an authenticated local context, while the final ExifTool screenshot establishes access to a protected file through excessive privileged file handling. The last observation must not be interpreted as proof of arbitrary root execution. A remediation review should separately verify database access, shell-history confidentiality and least-privilege restrictions on administrative utilities. [Reference: OWASP Broken Access Control](https://community.owasp.org/Broken_Access_Control).

## 7. The Defender's View (Remediation)

To secure this environment and mitigate the identified attack paths, the following remediations must be applied:

1. **CMS Patching**: Upgrade Cockpit CMS to the latest stable release to patch the NoSQL injection and command injection vulnerabilities.

2. **Secure Configuration Storage**: Never store plain-text passwords or sensitive tokens in configuration or history files (e.g., `.dbshell`). Implement strict file permissions (`600`) for user-specific configuration files.

3. **Principle of Least Privilege (Sudo)**: Revoke the `NOPASSWD` sudo execution rights for the `exiftool` binary. Sudo privileges should only be granted for specific, required operational scripts, not interactive or parse-heavy binaries.

4. **Vulnerability Management**: Maintain ExifTool on a supported, patched release and restrict its privileged file operations. A software update alone does not remove the excessive sudo authorization.
