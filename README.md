# Phishing-Email-Forensics-Lab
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
