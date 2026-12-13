# TryHackMe: Internal — Internal service and CI security case study

> **Partial investigation:** Access to the internal Jenkins administration interface and a Jenkins service session are evidenced. No final flag or host-root access is verified.

## 1. Context & Objectives

**Difficulty:** Hard | **Category:** Network segmentation, credential exposure, CI administration security

This authorized lab illustrates why a service reachable only from an internal network still requires independent authentication, authorization and secret-management controls.

## 2. Reconnaissance & Initial Access

The original Nmap capture shows SSH and HTTP exposed. The retained screenshots subsequently show WordPress theme access and a terminal session running as the web service account. Configuration and database investigation revealed credential material in the application's environment and content.

![Original external service inventory](assets/Internal/service-enumeration.png)

![Original session identifying the web service account](assets/Internal/web-service-identity.png)

The complete initial-access narrative was not retained, so this report does not reconstruct unsupported authentication or execution steps.

## 3. Internal Service Discovery

The captured socket listing shows a service bound to localhost on port 8080, as well as a local database listener. Other retained evidence identifies Jenkins on a container-network address.

![Original socket listing highlighting an internal service](assets/Internal/internal-services.png)

The written notes and connection screenshots document attempts to reach the internal service through the authorized lab foothold and an authenticated SSH connection. This demonstrates that network-local binding alone does not provide authorization against a compromised host.

## 4. CI Administration & Impact

The retained evidence shows a successful administrative Jenkins login, after an earlier failed login. The administrator dashboard exposes the script-console capability; a later terminal screenshot confirms a session running as the Jenkins service account.

![Authenticated Jenkins administrator dashboard](assets/Internal/jenkins-admin.png)

![Original terminal output identifying the Jenkins service account](assets/Internal/jenkins-identity.png)

The final screenshot shows a plaintext note containing purported host-root credentials within the Jenkins environment. Those credentials were not copied into this report. The evidence does not show successful use of them or host-root execution.

## 5. Evidence & Scope

| Milestone | Status |
| --- | --- |
| Web service account session | Verified in original screenshot 11 |
| Internal service discovery | Verified in screenshots 16 and 20 |
| Jenkins administrative interface | Verified in screenshot 24 |
| Jenkins service account session | Verified in screenshot 26 |
| Root credential exposure | Visible in screenshot 27, credential validity not tested in retained evidence |
| User/root flag recovery | Not verified in reviewed captures |

The original notes and selected screenshots are the basis of this case study. Passwords, secrets, and encoded payloads are not published.

### Evidence interpretation

The evidence distinguishes the web-service identity from the Jenkins identity. The administrative interface and the service-account output establish different trust boundaries, not equivalent host privileges. The plaintext note is evidence of poor secret management, but its contents were not validated against the final objective. A defensive review should correlate application and CI authentication records, administrative configuration changes and service-process ownership. No flag recovery or root access is inferred. [Reference: MITRE ATT&CK — Valid Accounts](https://attack.mitre.org/techniques/T1078/).

## 6. The Defender's View (Remediation)

- Isolate CI administration interfaces from application workloads and enforce independent access controls.
- Require strong unique credentials and restrict access to privileged Jenkins features.
- Separate service identities and protect CI secrets with a dedicated secret-management mechanism.
- Avoid plaintext credential notes and rotate exposed credentials.
- Monitor unusual internal connections, administrative CI logins and unexpected processes spawned by CI services.

## 7. Conclusion

The case is retained for its evidence of internal service discovery, cross-service access and CI trust-boundary analysis. It is not presented as a completed machine or a host compromise.
