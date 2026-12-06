# Web cookie configuration review (HttpOnly)

A short write-up from a light, automated web scan on a South African retail site the author uses as a customer. The finding is a common cookie-configuration issue (CWE-1004). The site is **not named** here.

## Responsible disclosure

- The scan was a light, automated check (Pentest-Tools), not an intrusive penetration test.
- The site was not owned by the author and there was no written authorisation for active testing. This write-up is limited to a publicly observable cookie attribute and general remediation advice.
- No exploit was developed. No account was accessed. No personal data was collected.
- If you operate a site and receive a similar report, set the HttpOnly (and Secure) flags on session cookies.

## Finding: sensitive cookie without the HttpOnly flag (CWE-1004)

**What it is.** Cookies are sent with each request to a site. If the `HttpOnly` flag is not set, client-side JavaScript can read the cookie (for example `document.cookie`).

**Why it matters.**

- **Confidentiality:** data in the cookie may be exposed to scripts running in the page.
- **Integrity / session risk:** if the cookie is a session identifier, a cross-site scripting (XSS) flaw elsewhere could let an attacker steal it and impersonate the user.

**Illustrative insecure pattern (Java):**

```java
Cookie c = new Cookie("session_id", sessionID);
response.addCookie(c); // HttpOnly not set
```

**Secure pattern:**

```java
Cookie c = new Cookie("session_id", sessionID);
c.setHttpOnly(true);
c.setSecure(true); // only send over HTTPS
response.addCookie(c);
```

## Recommended mitigations

1. Set `HttpOnly` on every cookie that holds a session or other sensitive value.
2. Set the `Secure` flag so the cookie is only sent over HTTPS.
3. Review `SameSite` attributes.
4. Use automated checks (SAST or a cookie scanner) during development.
5. Follow OWASP guidance on secure cookie handling.

## References

- OWASP: HttpOnly
- CWE-1004: Sensitive Cookie Without 'HttpOnly' Flag
- Related public examples of the same class of issue: CVE-2024-47833 (Taipy session cookies without Secure/HttpOnly); CVE-2022-24045 (Desigo building-automation cookies without Secure/HttpOnly/SameSite)

## Skills shown

- Reading an automated scan report and turning it into a clear finding
- Mapping a finding to CWE and OWASP guidance
- Writing remediation that a developer can apply
- Keeping third-party targets anonymous in a public portfolio

## Author

Lunga Dlamini. From bootcamp coursework (server security task).
