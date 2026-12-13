# TryHackMe: Valenfind

## 1. Context & Objectives

**Difficulty:** Medium | **Category:** Web application security, path traversal, sensitive data exposure

The objective of this authorized exercise was to examine a profile-themed web application and determine whether an exposed application feature could reveal protected data.

## 2. Application Analysis

The profile offered selectable themes. Reviewing the client-side JavaScript revealed that the browser requested dynamic layouts through a server API. The layout name was supplied as a request parameter.

![Original JavaScript revealing the dynamic layout API](assets/Valenfind/client-source.png)

The security question was whether the backend constrained that parameter to approved template names or accepted paths outside the intended directory.

## 3. Vulnerability Validation — Path Traversal

The retained browser screenshot shows that the layout API returned the contents of the system account file. This is direct evidence of a file disclosure beyond the intended template directory.

![Lab response showing unintended local file disclosure](assets/Valenfind/file-disclosure.png)

The next retained screenshot shows disclosure of the Flask application's source code. That source contained an administrative API key and database configuration. The final screenshot shows a downloaded SQLite database containing application user records and the challenge flag.

The database excerpt shows the SQLite schema, including password, contact and profile fields. This demonstrates the types of information exposed without reproducing individual records or the challenge flag.

![Original SQLite schema excerpt; record data excluded](assets/Valenfind/database-schema.png)

The exact intermediate request used to obtain the database is not fully described in the retained narrative. The report therefore distinguishes the confirmed exposure and final artifact from any inferred authorization-bypass sequence.

## 4. Results & Evidence

| Artifact | Verification |
| --- | --- |
| Local file disclosure | Original screenshot 3 |
| Application source and embedded administrative secret | Original screenshot 4 |
| SQLite database and challenge flag | [Original screenshot 5, flag excerpt](assets/Valenfind/flag-evidence.png) |

**The challenge flag was recovered and visually verified.** The full screenshot contains account records and the flag. The public report includes only the schema and the separately cropped flag excerpt, with the flag body and account records excluded.

![Original flag excerpt from the database artifact; format prefix visible](assets/Valenfind/flag-evidence.png) Submission to the platform was not independently checked.

### Evidence interpretation

The system-file response establishes unintended filesystem access; the SQLite schema establishes the types of data held in the exposed artifact. The recovered flag confirms the challenge outcome in the private evidence, but the precise intermediate database-export request was not retained. These distinctions matter in a professional report: disclosure of application code, exposure of secrets and access to account records should be evaluated as separate impacts. A defensive retest should verify constrained file selection and server-side authorization of exports. [Reference: OWASP Path Traversal Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Path_Traversal_Prevention_Cheat_Sheet.html).

## 5. The Defender's View (Remediation)

| Finding | Recommended measure |
| --- | --- |
| User-controlled template selection | Map approved template identifiers to fixed resources rather than accepting arbitrary paths. |
| Server file disclosure | Restrict file access to the required directory and add traversal regression tests. |
| Hardcoded administrative API key | Store secrets outside source code, rotate exposed keys and enforce server-side authorization. |
| Database exposure | Restrict access to database exports, protect user data and monitor unexpected download activity. |

## 6. Conclusion

This case demonstrates client-side source analysis, API security testing and impact assessment of unintended file disclosure. It was reconstructed from the original captures and notes; no remediation or retest was performed.
