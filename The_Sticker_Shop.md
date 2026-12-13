# TryHackMe: The Sticker Shop

## 1. Context & Objectives

**Difficulty:** Easy | **Category:** Web security, cross-site scripting, browser trust boundaries

The challenge description states that customer feedback is reviewed by staff on the same machine hosting the application. The objective was to obtain a flag from a resource not directly available to the external user.

## 2. Application Analysis

The feedback form accepts user-controlled content, which is subsequently evaluated by a staff-side browser. The original screenshot documents submission of crafted HTML with JavaScript in an event handler.

The retained network capture records a request originating from a headless Chrome browser, with an origin on the local application. This is evidence that submitted content was executed in the reviewing browser's context. The callback included a Base64-encoded value.

## 3. Result Validation

The original decoding screenshot shows the returned value resolving to the challenge flag. Base64 is an encoding, not encryption; decoding the value verified that the observed browser callback carried the expected challenge artifact. The complete encoded and decoded values remain in the private evidence. The cropped decoding result below retains only the format prefix.

![Original Base64 decoding result; flag body masked](assets/Sticker-Shop/decoded-evidence.png) The retained TryHackMe task screenshot additionally shows the task marked complete.

![Original challenge task with completion indicator](assets/Sticker-Shop/challenge-completed.png)

**Result: the flag was recovered and the visible task completion indicator was verified.** The original payload and encoded flag are omitted from this public report.

### Evidence interpretation

The browser callback and the completed-task indicator answer two different questions: whether the application exposed a browser trust boundary and whether the training objective was reached. Base64 decoding only establishes the contents of the returned artifact; it does not imply encryption was broken. A remediation test should verify contextual encoding of untrusted feedback and isolation of staff-side review browsers from sensitive resources. [Reference: OWASP Cross Site Scripting Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html).

## 4. The Defender's View (Remediation)

- Treat all submitted feedback as untrusted text; use contextual output encoding and avoid inserting raw HTML.
- If HTML is a genuine requirement, use a maintained allowlist sanitizer.
- Apply a restrictive Content Security Policy as defense in depth.
- Isolate review browsers from sensitive services and enforce network egress restrictions.
- Add regression tests that submit harmless markup and verify it is rendered as text rather than executed.

## 5. Conclusion

This short case illustrates that an XSS issue can cross a meaningful browser trust boundary, even where an external user cannot access the internal resource directly. The observed result is limited to the authorized training challenge.
