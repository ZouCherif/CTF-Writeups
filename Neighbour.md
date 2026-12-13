# Neighbour — TryHackMe security case study

**Difficulty:** Easy · **Focus:** Broken access control / insecure direct object reference (IDOR)

## 1. Context & Objectives

Assess whether an authenticated low-privilege user can access another user's protected profile.

## 2. Assessment

The exercise began with a web login page. Reviewing the HTTP response with Burp Suite revealed a development comment containing guest login information and a reference to an administrative account.

After authenticating as a guest, the original notes describe an account identifier controlled by the client in a profile request. The application returned administrative profile content when the requested identity was changed, without enforcing the authenticated user's authorization.

![Guest profile and client-controlled identity parameter](assets/Neighbour/guest-profile.png)

The original browser capture confirms that the administrative profile was displayed, including a flag field. The excerpt below masks the truncated value.

![Administrative profile returned to the low-privilege session; flag body masked](assets/Neighbour/admin-evidence.png)

A retained screenshot confirms that the administrative profile was displayed. The exercise demonstrates broken object-level authorization, rather than a failure to guess the administrator's password.

### Evidence interpretation

The guest and administrative profile screenshots establish a discrepancy between the authenticated identity and the content returned by the application. This is the meaningful security finding, even though the complete flag value cannot be verified from the truncated original. A correct authorization test checks access to the same protected object from different authenticated identities and verifies that the response contains no unauthorized information. [Reference: OWASP Insecure Direct Object Reference](https://community.owasp.org/attacks/insecure_direct_object_reference).

## 3. The Defender's View (Remediation)

| Finding | Recommended control |
| --- | --- |
| Development credentials disclosed in client-side HTML | Remove sensitive development comments and disable shared/default credentials. |
| Profile access based on a client-supplied identity | Resolve the current user from the server-side session and enforce object-level authorization for every request. |
| Missing authorization regression coverage | Test access across users and roles, including direct requests to other users' resources. |

A useful regression test would verify that an authenticated low-privilege user cannot read another user's protected profile. The expected behavior is a denied response with no protected data. This is a proposed test, not one executed after a fix.

## 4. Results & Evidence

Reconstructed from the original authorized lab notes and reviewed screenshots. The administrative profile displayed a flag in the original admin.png capture, although the right edge truncates the value; full value and submission are not independently verified. Selected screenshot is included; the guest password is omitted.
