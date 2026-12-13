# TryHackMe: JPGChat

## 1. Context & Objectives

**Difficulty:** Easy | **Category:** Python code review, command injection, Linux privilege escalation

The lab focuses on identifying unsafe interactions between a network service, an operating-system shell and Python's import system.

## 2. Reconnaissance & Source Code Analysis

The JPChat service on TCP port 3000 advertised two functions: messaging and reporting. Its banner also pointed to the administrator's source code.

The reviewed Python source shows the reporting function accepting user-controlled name and report fields, interpolating both into shell commands executed through `os.system`. This is a command-injection risk: untrusted input is passed to a shell instead of a file-writing API.

![Original source code showing unsafe shell invocation](assets/JPGChat/source-review.png)

## 3. Initial Access — Command Injection

The original terminal capture demonstrates that the report functionality allowed unintended operating-system commands to run. The same capture shows retrieval of the user flag from the lab user's home directory.

A second original capture establishes the session under the `wes` account, rather than relying solely on the output of the vulnerable application.

![Original session under the lab user identity](assets/JPGChat/user-session.png)

This confirms that the problem was exploitable within the exercise rather than merely a theoretical code-review finding.

## 4. Privilege Escalation — Python Import Trust Boundary

The local privilege review showed that the user could run a specific Python script as root without a password, with environment-setting permission. The sudo configuration preserved PYTHONPATH, and the script imported a local module.

![Original sudo policy and Python import observed during privilege review](assets/JPGChat/sudo-review.png)

The preserved evidence shows that the import environment was not an appropriate trust boundary for privileged execution. A later screenshot confirms the root identity.

![Confirmed root identity](assets/JPGChat/root-session.png)

The final screenshot shows the root flag being read.

![Original root flag file read; value partially masked](assets/JPGChat/root-evidence.png)

## 5. Results & Evidence

| Objective | Result |
| --- | --- |
| User flag | Recovered; [original screenshot 1, sensitive content and flag body masked](assets/JPGChat/user-evidence.png) |
| Root flag | Recovered; [original screenshot 7, value partially masked](assets/JPGChat/root-evidence.png) |

![Original user flag response; command delimiters and flag value partially masked](assets/JPGChat/user-evidence.png)

Both flag values were visually verified in the original private captures. Exact values are omitted here, and platform submission is not independently verified.

### Interpreting the two objectives

The source capture identifies an unsafe boundary between user data and operating-system command interpretation. The user artifact confirms that this was more than a theoretical source-code issue. The root artifact demonstrates a separate failure of the local privilege boundary. These two observations justify separate remediation checks: handling report content strictly as data, and ensuring privileged Python execution cannot depend on user-controlled modules or configuration. [Reference: OWASP OS Command Injection Defense](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html).

## 6. The Defender's View (Remediation)

- Write reports with Python file operations rather than constructing shell commands.
- Validate and constrain input; run the network service with minimal privileges.
- Avoid privileged Python entry points with user-influenced imports or environment variables.
- Protect script and module ownership, review sudo SETENV rules and remove unnecessary environment preservation.
- Monitor unusual shell processes launched from a network service, and unexpected privileged Python invocations.

## 7. Conclusion

The exercise demonstrates source-code review, identification of command injection and analysis of a privileged Python import boundary. It was not rerun during this documentation revision.
