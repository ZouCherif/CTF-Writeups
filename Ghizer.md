# Ghizer — TryHackMe security case study

**Difficulty:** Medium · **Focus:** Java management interfaces and Linux privilege boundaries

## 1. Context & Objectives

This authorized lab explores the consequences of exposing an unauthenticated management interface and permitting privileged execution of code from an unsafe environment.

## 2. Technical assessment

### Service identification

The original Nmap results identified FTP, HTTP/HTTPS, Java RMI and a JMX registry. The web services included LimeSurvey and WordPress. These observations informed the decision to investigate the Java management plane rather than assume that the web applications were the only relevant attack surface.

### Management interface exposure

The original notes document an unauthenticated JMX management interface and use of its remote management capabilities to obtain an initial session. The key security issue was access to management operations without an appropriate authentication and network boundary.

![Original JMX session evidence](assets/Ghizer/jmx-session.png)

### Privilege management

The notes record a Python script that could be run with elevated privileges and an unsafe module-loading context. The exercise demonstrated how importing an untrusted local module in a privileged process can cross an operating-system privilege boundary.

![Original privileged Python script and sudo policy](assets/Ghizer/privilege-review.png)

A retained terminal screenshot confirms root access following the privileged script execution. This is a lab observation, not an assessment of an external Java service.

## 3. The Defender's View (Remediation)

| Finding | Recommended control |
| --- | --- |
| Exposed management interface | Restrict JMX/RMI to trusted administration networks; require authentication and encrypted transport. |
| Excessive management capabilities | Minimize enabled management functions and restrict remote code-loading facilities. |
| Unsafe privileged Python execution | Avoid granting elevated execution of scripts in user-writable locations; protect the script and import paths. |
| Weak privilege separation | Review sudo policy, ownership and permissions; monitor privileged process launches. |

Recommended detection opportunities include connections to unexpected management ports, abnormal JVM child processes, changes to privileged scripts and unusual elevated Python invocations. These were not validated as detection rules during the original exercise.

## 4. Results & Evidence

| Objective | Original evidence | Result |
| --- | --- | --- |
| User flag | [Terminal capture](assets/Ghizer/user-evidence.png) | Recovered |
| Root flag | [Terminal capture](assets/Ghizer/root-evidence.png) | Recovered |

![User flag read; value partially masked](assets/Ghizer/user-evidence.png)

![Root flag read; value partially masked](assets/Ghizer/root-evidence.png)

Based on original scan output, written notes and reviewed captures. Both user and root flag values were verified (original screenshots 4 and 6). Selected original screenshots are included; exact flag values and credentials remain private. Submission was not independently verified. The lab has not been rerun.

### Evidence interpretation

The user flag capture confirms access to a protected lab artifact. The root flag capture additionally shows a privileged terminal context. Together, they distinguish the initial management-plane exposure from the later local privilege-boundary failure. For defense, these observations motivate separate controls for management-interface authentication and privileged execution of scripts: fixing one does not automatically correct the other. The screenshots do not prove that either control was subsequently implemented. Relevant reference: [MITRE ATT&CK — File Metadata](https://attack.mitre.org/datacomponents/DC0059).
