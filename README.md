# CTF Write-ups

Technical case studies documenting my hands-on cybersecurity practice in authorized TryHackMe and retired Hack The Box training environments.

The collection focuses on evidence-based vulnerability analysis, understanding security failures and connecting offensive observations with defensive controls.

## TryHackMe — published write-ups

| Challenge | Main areas |
| --- | --- |
| [Attacktive Directory](attacktive-directory.md) | Active Directory, Kerberos, identity security |
| [Retro](Retro.md) | Windows, WordPress, privilege escalation |
| [CMSpit](CMSpit.md) | Web security, NoSQL injection, privilege management |
| [Jacob the Boss](JacobTheBoss.md) | JBoss, application security, privilege management |
| [Undiscovered](Undiscovered.md) | CMS security, NFS, Linux permissions |
| [Watcher](Watcher.md) | Local file inclusion, FTP, Linux access controls |
| [The Return of the Yeti](The_Return_of_the_Yeti.md) | Network forensics, Wireshark, wireless and RDP traffic analysis |
| [Smol](Smol.md) | WordPress, Linux access controls, vulnerability chaining |
| [Ghizer](Ghizer.md) | Java management interfaces, privileged code execution |
| [Neighbour](Neighbour.md) | Web authorization, IDOR; admin profile verified, full flag truncated in capture |
| [Source](Source.md) | Vulnerability management, administration interfaces |
| [Mr. Robot CTF](Mr_Robot_CTF.md) | WordPress, Linux privilege review, three keys recovered |
| [JPGChat](JPGChat.md) | Python code review, command injection, import trust boundaries |
| [Valenfind](Valenfind.md) | API security, path traversal, sensitive data exposure |
| [The Sticker Shop](The_Sticker_Shop.md) | XSS, browser trust boundaries |

The reconstructed case studies distinguish observed outcomes from unverified steps. Selected original screenshots are included; newly published reports omit flag values and credentials.

## Hack The Box — retired machines

| Challenge | Main areas |
| --- | --- |
| [Cap](Cap.md) | PCAP analysis, web access control, Linux capabilities |

## Selected partial investigations

| Case study | Skills demonstrated | Status |
| --- | --- | --- |
| [Dunkle Materie](Dunkle_Materie.md) | ProcDOT, Wireshark, endpoint/network correlation | Partial; no final flag verified |
| [Dogcat](Dogcat.md) | Web security, Linux privileges, container isolation | Partial; first three flags verified |
| [Internal](Internal.md) | Internal service discovery, Jenkins, CI trust boundaries | Partial; flags not verified |
| [Kobold (HTB)](Kobold.md) | MCP interface security, service discovery | Partial; user flag verified |

## Recommended reading by technical area

- **Infrastructure and identity:** Attacktive Directory, Cap, Dogcat (partial).
- **Application security and code review:** JPGChat, Valenfind, Smol, The Sticker Shop.
- **Detection and forensics:** The Return of the Yeti, Dunkle Materie (partial), Cap.
- **Modern service trust boundaries:** Internal (Jenkins, partial), Kobold (MCP, partial).

## Reading the reports

Each write-up documents an authorized exercise. The reports explain the observations and reasoning supported by available evidence. Where applicable, they include defensive recommendations. Lab-specific results should not be interpreted as findings about real organizations.

## About

Master's student in Information and Systems Security at Université de Lorraine, France.

[GitHub profile](https://github.com/ZouCherif) · [TryHackMe](https://tryhackme.com/p/CherifZou)
