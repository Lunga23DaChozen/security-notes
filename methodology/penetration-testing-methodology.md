# Penetration Testing Methodology (cheat sheet)

Personal notes from the Cyber Security Online Bootcamp (Stellenbosch University with HyperionDev). A short reference for the standard phases of a penetration test. Not a substitute for a full methodology document (PTES, OSSTMM, NIST SP 800-115).

## 1. Introduction

Penetration testing simulates real attacks to identify vulnerabilities before an adversary does.

Typical phases: **Reconnaissance → Scanning / Enumeration → Exploitation → Maintain Access → Remediation**.

Goal: report weaknesses, what was demonstrated, and clear recommendations.

## 2. Tools of the trade

- **Note-taking:** OneNote, Workflowy, screenshots (Snipping Tool, Flameshot).
- **Virtual machines:** isolated environments for safe testing (for example a Kali Linux VM).
- **Kali Linux:** preloaded with tools such as Nmap, Burp Suite and Metasploit.

## 3. Stage one — information gathering

- **Passive:** public information (company website, LinkedIn, search engines).
- **Active:** direct interaction (port scans, subdomain enumeration).

Techniques worth knowing:

| Technique | Purpose |
|---|---|
| Ping | Check whether a host is reachable |
| NsLookup | Resolve a domain to an IP |
| Email discovery | Find addresses associated with a domain (for example DeHashed) |
| Breach checks | "Have I Been Pwned?" for leaked credentials |
| Subdomain hunting | Sublist3r, Assetfinder |
| Tech profiling | Wappalyzer for frameworks and CMS |
| Search operators | `site:`, `filetype:` |

## 4. Stage two — scanning and enumeration

- **Nmap:** open ports, services, OS detection. TCP SYN (`-sS`), UDP (`-sU`), version detection (`-sV`).
- **Burp Suite:** intercept and modify HTTP requests.
- **DirBuster / similar:** discover hidden directories and files.

Purpose: find exploitable services and misconfigurations.

## 5. Stage three — exploitation

Validate vulnerabilities with controlled exploits.

- Tools: Metasploit, custom scripts.
- Examples: outdated services, weak authentication, injection flaws.

Only against systems you own or have written permission to test.

## 6. Stage four — maintain access

Techniques attackers use to stay after exploitation (backdoors, persistence). Ethical testers **demonstrate** the risk and document it; they do not leave persistence in place.

## 7. Stage five — remediation

Recommendations typically cover:

- Patch outdated software.
- Harden configurations.
- Enforce strong authentication.
- Monitor logs and anomalies.

Report strengths as well as weaknesses, in language stakeholders can act on.

## 8. Key principles

| Principle | Meaning |
|---|---|
| Defence in depth | Multiple layers of security |
| Least privilege | Restrict access rights |
| Fail securely | Systems should fail safely |
| Minimise attack surface | Disable unnecessary services |
