# Hack The Box: Kobold — MCP interface security case study

> **Partial completion:** User flag verified; no root flag or root access claimed.

## 1. Context & Objectives

**Difficulty:** Easy | **Category:** MCP security, service discovery, application trust boundaries

This retired HTB machine is retained as a partial case study because it illustrates the security implications of an application that can configure local Model Context Protocol (MCP) server processes.

## 2. Reconnaissance & Service Identification

The original Nmap output identified SSH, nginx HTTP/HTTPS and an additional HTTP service identified as a Go HTTP server. Virtual-host enumeration identified two distinct hostnames, including an MCP-related interface.

![Original virtual-host enumeration](assets/Kobold/virtual-hosts.png)

Inspecting the returned HTML identified the application as MCPJam Inspector.

![Client HTML identifying the inspector application](assets/Kobold/inspector-source.png)

## 3. Trust Boundary Analysis

The preserved configuration screenshot shows a server-editing dialog with a STDIO connection type and a command field. The original notes and screenshots document submission of a shell-based command in that configuration and a later terminal session as the `ben` user.

The security issue demonstrated in this lab is the exposure of process-launching functionality through a web-accessible management interface. A tool inspector or MCP client that can launch local subprocesses must treat configuration and access to that interface as privileged operations. The screenshots do not independently establish a particular CVE, the exact application version, or all authentication prerequisites.

![Original terminal evidence confirming the lab user identity](assets/Kobold/user-session.png)

## 4. Results & Evidence

| Objective | Result |
| --- | --- |
| User-level execution | Verified in original screenshot 7 |
| User flag | [Verified in original screenshot 8](assets/Kobold/user-flag.png) |
| Root flag / root access | No retained evidence |

![Original user flag excerpt in the authorized retired machine](assets/Kobold/user-flag.png)

The original user flag was verified; the public excerpt retains only its first four characters. The shell payload and intermediate command encoding are not reproduced. Platform submission was not independently checked.

### Evidence interpretation

The terminal capture establishes a session under the lab user identity and successful reading of the user flag file. This is evidence of impact at that privilege level, not proof of administrative or root access. The security lesson is to treat inspector configuration as a privileged interface and independently authorize each operation that can start a local process. A defensive review should correlate configuration-change events with subprocess ownership and outbound network activity. Relevant reference: [OWASP Broken Access Control](https://community.owasp.org/Broken_Access_Control).

## 5. The Defender's View (Remediation)

- Restrict access to MCP inspectors and server-configuration interfaces to trusted operators.
- Enforce server-side authorization for configuration changes and process launches.
- Avoid exposing development and debugging interfaces to untrusted networks.
- Apply subprocess isolation, least privilege and environment-variable restrictions.
- Log configuration edits, process launches and unexpected outbound connections; review these against approved server definitions.

## 6. Conclusion & Limitations

This partial report demonstrates virtual-host discovery, application identification and analysis of an MCP process-execution trust boundary. It is not a full machine walkthrough, a root compromise claim, or evidence of remediation testing.

Publication scope: retired HTB machine, consistent with the [HTB publication guidelines](https://help.hackthebox.com/en/articles/5188925-streaming-writeups-walkthrough-guidelines).
