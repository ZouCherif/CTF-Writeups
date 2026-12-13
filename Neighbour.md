# Neighbour — TryHackMe security case study

**Difficulty:** Easy · **Focus:** Broken access control / insecure direct object reference (IDOR)

## Assessment

The exercise began with a web login page. Reviewing the HTTP response with Burp Suite revealed a development comment containing guest login information and a reference to an administrative account.

After authenticating as a guest, the original notes describe an account identifier controlled by the client in a profile request. The application returned administrative profile content when the requested identity was changed, without enforcing the authenticated user's authorization.

A retained screenshot confirms that the administrative profile was displayed. The exercise demonstrates broken object-level authorization, rather than a failure to guess the administrator's password.

## Findings and remediation

| Finding | Recommended control |
| --- | --- |
| Development credentials disclosed in client-side HTML | Remove sensitive development comments and disable shared/default credentials. |
| Profile access based on a client-supplied identity | Resolve the current user from the server-side session and enforce object-level authorization for every request. |
| Missing authorization regression coverage | Test access across users and roles, including direct requests to other users' resources. |

A useful regression test would verify that an authenticated low-privilege user cannot read another user's protected profile. The expected behavior is a denied response with no protected data. This is a proposed test, not one executed after a fix.

## Evidence and scope

Reconstructed from the original authorized lab notes and a reviewed screenshot of the administrative profile. The challenge flag, guest password and private address are not reproduced.
