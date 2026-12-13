# Hack The Box: Cap

## 1. Context & Objectives

**Difficulty:** Easy | **Category:** Network forensics, web access control, Linux capabilities

This retired HTB machine illustrates how a security monitoring application can expose sensitive captured traffic, and how excessive Linux capabilities can lead to privilege escalation.

## 2. Reconnaissance & Enumeration

The original Nmap scan identified FTP (21, vsftpd 3.0.3), SSH (22) and HTTP (80, Gunicorn), with the web service presenting a security dashboard.

![Original service enumeration](assets/Cap/service-enumeration.png)

## 3. Application Access Control & Packet Analysis

The dashboard provided security snapshots indexed by numeric identifiers. Retained enumeration results show multiple identifiers returning successful HTTP responses. The screenshot of an earlier capture shows a snapshot with 72 packets, compared with two packets in another observed snapshot.

![Earlier security snapshot accessible through the dashboard](assets/Cap/capture-dashboard.png)

The original Wireshark screenshot shows a successful FTP authentication exchange in clear text, including both username and password. The combination of accessible capture artifacts and an unencrypted authentication protocol exposed credentials to a user who could retrieve the snapshot.

The exact credential values and the raw packet capture are not published.

## 4. Local Access & Privilege Review

The retained terminal screenshot confirms an authenticated Linux session and retrieval of the user flag. A subsequent capability review identified a Python interpreter with `CAP_SETUID` among its permitted capabilities. This was an excessive privilege for a general-purpose interpreter.

The final screenshot confirms root identity and retrieval of the root flag. This demonstrates that capability configuration, not just SUID bits and sudo policy, must be included in Linux privilege audits.

## 5. Results & Evidence

| Objective | Retained evidence |
| --- | --- |
| User flag | Original screenshot 6; value visually verified |
| Root flag | Original screenshot 7; value visually verified |

Both flags were recovered in the original exercise. Submission to HTB was not independently checked. Selected non-secret screenshots are included; the original flag values, credentials and executable escalation details are omitted.

## 6. The Defender's View (Remediation)

- Enforce per-object authorization on capture records and downloads. Numeric identifiers must not act as access controls.
- Treat PCAPs as sensitive artifacts, restrict access and retention, and audit their retrieval.
- Replace plaintext FTP authentication with an encrypted alternative such as SFTP.
- Review file capabilities and remove unnecessary elevated capabilities from general-purpose interpreters.
- Monitor unusual privileged process execution and access to sensitive capture archives.

## 7. Conclusion

This case combines web access-control analysis, packet inspection and Linux capability review. The report is reconstructed from seven original screenshots, without rerunning the retired lab or claiming a remediation retest.

Publication scope: retired HTB machine, consistent with the [HTB publication guidelines](https://help.hackthebox.com/en/articles/5188925-streaming-writeups-walkthrough-guidelines).
