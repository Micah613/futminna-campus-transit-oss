# Business & Sustainability Model — FUTMINNA Campus Transit OSS

## Overview
**futminna-campus-transit-oss** provides an open-source campus shuttle tracking API and mobile client built for the Federal University of Technology, Minna (FUTMINNA) and peer Nigerian universities. To ensure long-term maintenance without relying solely on volunteer effort, this document evaluates two monetization strategies tailored to the Nigerian higher-education market.

---

## Strategy 1: Open-Core Model
Under the **Apache-2.0** license, the core shuttle tracking API, driver GPS ingestion service, and student mobile client remain free and open-source. Revenue comes from commercially licensed enterprise add-ons:
- **Open-Source Core:** Real-time shuttle map, ETA predictions, route schedules, and basic REST API.
- **Commercial Enterprise Modules:** University SSO/LDAP integration, fleet analytics & audit logs, multi-campus high-availability clustering, and SLA-backed support.

**Fit for Nigerian Universities:**
- Low barrier to adoption: Student groups and IT departments can self-host the core immediately at zero licensing cost.
- Flexible procurement: Institutions only pay for advanced modules once campus-wide deployment proves value.

---

## Strategy 2: Managed SaaS / Hosting & Support
The entire codebase stays open-source, while maintainers monetize convenience and reliability:
- **Managed Cloud Hosting:** Annual/semesterly NGN-billed hosting so university ICT units do not have to manage servers, TLS certificates, or uptime.
- **Local Infrastructure Add-ons:** SMS/USSD fallback gateways for low-bandwidth or intermittent 3G/4G areas, plus custom integrations with university portals and payment systems.
- **Training & SLA Support:** Paid onboarding for drivers and campus transport officers, with guaranteed response times during exam and resumption periods.

**Fit for Nigerian Universities:**
- Directly addresses limited campus IT staffing and intermittent local power/network reliability.
- Predictable recurring revenue aligned with annual university budget cycles.

---

## Recommendation: Hybrid Managed SaaS + Support
**Managed SaaS / Hosting & Support** is the strongest primary model for FUTMINNA and peer federal/state universities. Most campus transport units prefer a turnkey, reliable service over maintaining self-hosted infrastructure, and keeping 100% of the code open-source avoids the friction of managing proprietary forks.

## IP Protection & Community Trust
- **IP Protection:** The **Apache-2.0** license grants explicit patent rights while allowing trademark protection for the official **FUTMINNA Campus Transit** brand and hosted cloud service. Competitors can fork the code, but they cannot imply official endorsement.
- **Community Trust:** By keeping core features and security fixes in the public repository with transparent governance (`CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`), student contributors and partner universities remain confident that the platform will not be locked behind a paywall.