# Phishing Email Forensics & IOC Report

## Executive Summary
End-to-end forensics lab analyzing an active phishing domain (`nortonbilling[.]com`) impersonating **Norton** (PhishTank `#9580577`). The report covers sample acquisition, simulated email header analysis, multi-engine URL intelligence, IOC compilation, WHOIS/IP infrastructure tracing, and remediation guidance.

## Attack Metadata
* **PhishTank Sample:** `#9580577` (`ONLINE`)
* **Target Brand:** Norton
* **Observed Date:** December 24, 2026
* **Simulated Header Note:** Because PhishTank supplies URLs rather than raw `.eml` files, a mock header matching `nortonbilling[.]com` (`"Norton Billing Support" <no-reply@norton.com>`, `Return-Path: bounce-alert@nortonbilling[.]com`, `Reply-To: support@nortonbilling[.]com`, originating IP `185.199.108.153`) was used to test SPF, DKIM, and DMARC failures in MXToolbox.

## Indicators of Compromise (IOCs)
| Type | Indicator | Context |
| :--- | :--- | :--- |
| **Domain** | `nortonbilling[.]com` | Impersonation domain; registered `2026-12-22` via Dynadot Inc |
| **URL** | `hxxps://nortonbilling[.]com/` | Phishing landing page (`#9580577`, HTTP `200`, no redirect chain) |
| **IP Address** | `104.21.61.126` | Serving IP on VirusTotal (`AS 13335` Cloudflare, Inc.) |
| **IP Address** | `172.67.210.132` | Hosting IP on URLVoid (`AS 13335` Cloudflare, Inc.) |
| **IP Address** | `185.199.108.153` | Simulated originating mail server IP from MXToolbox |
| **Email Address** | `bounce-alert@nortonbilling[.]com` | Simulated `Return-Path` (mismatched from `From:`) |
| **Email Address** | `support@nortonbilling[.]com` | Simulated `Reply-To` address |
| **Mail Server** | `mail.nortonbilling[.]com` | Simulated relay hop hostname |
| **File Hash** | `N/A` | URL-only sample; no attachment present |

## Infrastructure & Attack Chain

```text
[ Simulated Phishing Email ] -> [ hxxps://nortonbilling[.]com/ ]
                                          |
                                          v
[ Cloudflare CDN/Proxy (AS 13335) ] -> [ Fake Billing Page (HTTP 200) ]
```

## Step-by-Step Findings & Evidence

### Step 1 — Sample Acquisition
Confirmed `nortonbilling[.]com` as an active Norton billing phish on PhishTank (`#9580577`).
![PhishTank Submission](assets/Cybersecurity%20project%202.1.png)

### Step 2 — Email Header Analysis
MXToolbox showed `SPF`, `DKIM`, and `DMARC` alignment/authentication failures, a `From:` vs. `Return-Path` mismatch, and relay hop `mail.nortonbilling[.]com` (`185.199.108.153`) to `mx.google.com`. `norton.com`'s published DMARC policy (`p=quarantine`) aligns with expected quarantine behavior.
![MXToolbox Analysis](assets/Cybersecurity%20project%202.3.png)

### Step 3 — URL Intelligence
* **VirusTotal:** `2 / 93` vendors flagged as Phishing (Forcepoint ThreatSeeker, SOCRadar); HTTP `200`, Cloudflare server.
* **URLVoid:** `2 / 36` detections; registration `2026-12-22`; `172.67.210.132` (`AS 13335`).
* **Google Safe Browsing:** `No unsafe content found` (underscoring why newly registered domains require multi-source checks).
![VirusTotal Detection](assets/Cybersecurity%20project%202.4.png)
![VirusTotal Details](assets/Cybersecurity%20project%202.5.png)
![URLVoid Summary](assets/Cybersecurity%20project%202.6.png)
![Google Safe Browsing](assets/Cybersecurity%20project%202.7.png)

### Step 4 — IOC Compilation
Consolidated all defanged domains, URLs, IPs, mail artifacts, and `N/A` hash status into the table above.

### Step 5 — Infrastructure Tracing
* **WHOIS:** Registered `2026-12-22` (expires `2027-12-22`) via `Dynadot Inc` with privacy protection; name servers `ara.ns.cloudflare.com` and `zahir.ns.cloudflare.com`.
* **IP Reputation:** `104.21.61.126` (`AS 13335`) scored `0 / 92` with 8 communicating files—consistent with shared Cloudflare proxy infrastructure masking the origin server.
![WHOIS Lookup](assets/Cybersecurity%20project%202.8.png)
![VirusTotal IP Lookup](assets/Cybersecurity%20project%202.9.png)

### Step 6 — Remediation & Recommendations
* Block `nortonbilling[.]com`, `hxxps://nortonbilling[.]com/`, and associated mail indicators at gateways, DNS, and firewalls.
* Enforce strict SPF, DKIM, and DMARC (`quarantine`/`reject`) validation.
* Train users to verify billing notices directly in the official Norton portal rather than email links.
