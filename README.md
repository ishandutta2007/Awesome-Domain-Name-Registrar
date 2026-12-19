# Awesome-Domain-Name-Registrar

## Top Domain Name Registrar Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Domain Registration & Lifecycle Management, EPP Registry/Registrar Engines, DNS-as-Code, WHOIS/RDAP Clients & Authoritative DNS Servers*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial registrars** and **open-source projects** for **Domain Name Registrars & Domain Lifecycle Management**. These platforms and tools power domain registration, ICANN/TLD Extensible Provisioning Protocol (EPP) registry-registrar transactions, automated domain renewals, DNSSEC provisioning, WHOIS/RDAP lookups, domain portfolio monitoring, and declarative DNS-as-Code automation.

**Examples** include Cloudflare Registrar, GoDaddy, Namecheap, Porkbun, Gandi, Hover, Amazon Route 53 Domains, Google Domains (Squarespace Domains), Dynadot, and Name.com (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, TLD registry & registrar EPP engines (Nomulus, FRED, CoCCA/EPP libraries), DNS-as-Code automation (DNSControl, OctoDNS), domain expiration & portfolio trackers, RDAP/WHOIS servers, and authoritative DNS servers — ideal for TLD operators, hosting providers, SREs, and infrastructure engineers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier Limit |
| :--- | :--- | :--- | :--- |
| **[Cloudflare Registrar](https://cloudflare.com)** | At-cost wholesale domain registrar offering zero markup renewals, built-in WHOIS privacy, one-click DNSSEC, hardware security key lock protection, and seamless integration with Cloudflare's Anycast DNS. | **$11.17/yr** (`.com` at-cost registration & renewal, incl. $0.20 ICANN fee) | **Free forever DNS & security**: Free WHOIS privacy, DNSSEC, domain locking, Anycast DNS, and SSL; no free domain registration (must pay wholesale registry fee). |
| **[GoDaddy](https://godaddy.com)** | World's largest ICANN-accredited domain name registrar providing domain registration, aftermarket auctions, bulk portfolio management, DNS hosting, and reseller APIs. | **$4.99–$9.99/yr** (`.com` 1st-year promo; renews at ~$21.99–$22.99/yr) | **1-year free domain with annual plan**: Free `.com` for 1st year when bundled with an annual hosting/email/builder plan; free WHOIS privacy & basic DNS forever. |
| **[Namecheap](https://namecheap.com)** | Popular domain registrar and web services provider known for competitive pricing, free lifetime WHOIS privacy protection, straightforward DNS management, and API automation. | **$6.48–$12.08/yr** (`.com` 1st-year promo + $0.20 ICANN fee; renews at ~$19.98/yr) | **Free forever add-ons + 1-month email trial**: Free lifetime WHOIS privacy, BasicDNS, DNSSEC, URL/email forwarding; 1-month free Private Email trial; no free standalone domain. |
| **[Porkbun](https://porkbun.com)** | Developer-favorite ICANN-accredited registrar offering low-cost registrations/renewals across hundreds of TLDs, free WHOIS privacy, SSL certificates, DNSSEC, and a clean REST API. | **$11.81/yr** (`.com` registration & renewal, incl. ICANN fee; `.xyz` from ~$2.04/yr) | **Free forever bundled features**: Free WHOIS privacy, Let's Encrypt SSL certificates, DNS management, URL/email forwarding, and domain locking; no free domain registration. |
| **[Gandi](https://gandi.net)** | Veteran European domain registrar and cloud provider supporting 750+ TLDs, automated DNSSEC, LiveDNS API, and corporate domain portfolio management. | **~$15.00/yr** (`.com` 1st-year Tier A rate; renews at ~$45–$48/yr) | **Free domain with annual hosting**: Free domain included with qualifying annual web hosting plans; free LiveDNS (Anycast + DNSSEC), SSL, and WHOIS privacy; no free standalone domain. |
| **[Hover (Tucows)](https://hover.com)** | Streamlined domain name registrar focused exclusively on clean, no-upsell domain registration, free WHOIS privacy, and simple email/DNS forwarding. | **$19.99/yr** (`.com` registration & renewal) | **Free forever privacy & forwarding**: Free WHOIS privacy, URL forwarding, and email forwarding with every domain; no free domain registration or trial. |
| **[Amazon Route 53 Domains](https://amazon.com)** | AWS-integrated domain registrar allowing teams to register, transfer, and renew domains directly within AWS IAM governance and automatically wire them to Route 53 hosted zones. | **$16.00/yr** (`.com` registration, renewal, & transfer) + **$0.50/mo** per DNS Hosted Zone | **No free domain or hosted zone**: Full annual registration fee + $0.50/mo per hosted zone and $0.40/million DNS queries apply; free WHOIS privacy included. |
| **[Squarespace Domains](https://squarespace.com)** | Managed domain registrar platform integrating the migrated Google Domains portfolio with free WHOIS privacy, DNSSEC, and Cloud DNS forwarding. | **$20.00/yr** (`.com` registration & renewal; other TLDs from $10–$20+/yr) | **1-year free domain with annual site plan**: 1st year free for 1 lowest-tier domain (incl. `.com`) with an annual Squarespace website plan; free WHOIS privacy & SSL forever. |
| **[Dynadot](https://dynadot.com)** | ICANN-accredited domain registrar favored by domain investors and developers for its bulk management tools, domain aftermarket, API access, and transparent pricing. | **$11.62–$11.81/yr** (`.com` regular registration & renewal; promos from $8.99/yr) | **Free forever tools**: Free WHOIS privacy, DNS management, domain locking, and basic website builder with every domain; no free domain registration or trial. |
| **[Name.com](https://name.com)** | ICANN-accredited domain registrar and developer-friendly domain API platform (part of Identity Digital) offering rapid domain search, automated provisioning, and DNS management. | **$14.19/yr** (`.com` standard + $0.20 ICANN fee; promos from ~$12.09/yr; renews at ~$22.19/yr) | **1-year free domain with hosting + free API tier**: Free 1st-year domain with annual web hosting; free developer API tier for availability checks/testing; no free standalone domain. |

## Open-Source GitHub Projects

- **[Nomulus (Google Cloud Registry Engine)](https://github.com)**  
  Flagship open-source, scalable Top-Level Domain (TLD) registry platform developed by Google implementing RFC-compliant EPP (Extensible Provisioning Protocol), RDAP, billing, and DNS queue pipelines.

- **[FRED (Free Registry for ENUM and Domains - CZ.NIC)](https://nic.cz)**  
  Complete, production-grade open-source domain registry system developed by CZ.NIC powering `.cz` and multiple national ccTLDs with EPP server, web WHOIS/RDAP, and registrar billing.

- **[Fury / CIRA Registry Platform & EPP Libraries (`python-epp` / `php-epp`)](https://github.com)**  
  Open-source RFC 5730–5734 Extensible Provisioning Protocol (EPP) client and server libraries enabling accredited registrars to automate domain checks, registrations, transfers, and renewals with TLD registries.

- **[DNSControl (Stack Exchange)](https://github.com)**  
  Opinionated open-source Domain Specific Language (DSL) and CLI for version-controlling DNS records and registrar nameserver configurations across Namecheap, Porkbun, Route 53, Cloudflare, and Gandi.

- **[OctoDNS (GitHub)](https://github.com)**  
  Open-source "DNS as Code" synchronization framework allowing infrastructure teams to manage multi-registrar DNS zones declaratively in Git with automated CI/CD rollouts.

- **[DomainMOD](https://github.com)**  
  Self-hosted open-source application written in PHP and MySQL for tracking large domain name portfolios, registrar accounts, SSL certificates, renewal costs, and expiration alerts.

- **[Domain Locker](https://github.com)**  
  Modern, self-hosted open-source domain portfolio tracker and monitoring dashboard tracking expiration dates, DNS records, SSL status, and registrar metadata.

- **[Domain Watch / Domain Monitor (`domain-monitor`)](https://github.com)**  
  Lightweight self-hosted open-source utilities that poll WHOIS/RDAP and DNS records to alert teams via Slack, Discord, or email before domain registrations or TLS certificates expire.

- **[OpenRDAP (`openrdap/rdap`)](https://github.com)**  
  Open-source Go command-line client and library implementing the Registration Data Access Protocol (RDAP), the modern JSON/HTTP successor to legacy WHOIS.

- **[Whodap & python-whois](https://github.com)**  
  Modern open-source Python client libraries for querying RDAP and WHOIS servers asynchronously to extract registrar, nameserver, and expiration metadata.

- **[PowerDNS Authoritative Server (`PowerDNS/pdns`)](https://github.com)**  
  Leading open-source authoritative DNS server supporting REST API zone provisioning, live DNSSEC signing, and SQL/LMDB backends—widely used by registrars to host customer DNS.

- **[Knot DNS](https://nic.cz)**  
  High-performance, authoritative-only open-source DNS server built by CZ.NIC featuring automated DNSSEC signing, zero-downtime key rollovers, and high query throughput.

- **[NLnet Labs NSD (Name Server Daemon)](https://github.com)**  
  Ultra-fast, security-hardened authoritative-only open-source DNS server trusted by root and TLD registries worldwide for serving signed zones.

- **[BIND 9 (ISC)](https://isc.org)**  
  Pioneering open-source DNS server suite providing authoritative name resolution, dynamic updates (`nsupdate`), RPZ policy zones, and automated `dnssec-policy` signing.

- **[CoreDNS](https://github.com)**  
  CNCF graduated open-source cloud-native DNS server written in Go featuring a modular plugin chain for dynamic service discovery, split-horizon DNS, and etcd/Kubernetes backends.

- **[Technitium DNS Server](https://github.com)**  
  Full-featured open-source authoritative and recursive DNS server with an intuitive web console, clustering, primary/secondary zone transfers, and automated DNSSEC.

- **[ExternalDNS (Kubernetes SIGs)](https://github.com)**  
  CNCF open-source controller that synchronizes exposed Kubernetes Services and Ingresses automatically with external domain registrars and DNS providers.

- **[cert-manager](https://github.com)**  
  CNCF graduated open-source X.509 certificate controller automating ACME `DNS-01` domain validation challenges directly against registrar DNS APIs.

- **[acme.sh & Certbot](https://github.com)**  
  Ubiquitous open-source ACME clients supporting over 150 domain registrar DNS APIs for automated wildcard TLS certificate issuance and renewal.

- **[PowerDNS-Admin](https://github.com)**  
  Feature-rich open-source web control panel for PowerDNS providing multi-user RBAC, domain templates, activity logs, and self-service customer DNS management.

### Additional Strong Open-Source Options

- **[WHMCS / FOSSBilling](https://github.com)** — Free, open-source hosting and domain registrar billing automation platform supporting domain registration modules, invoicing, and client portals.
- **[Ispconfig](https://github.com)** — Open-source hosting control panel including multi-server authoritative DNS management, DNSSEC, and domain administration.
- **[dnstwist](https://github.com)** — Open-source domain name permutation engine for detecting typosquatting, phishing domains, and brand impersonation across newly registered domains.
- **[Subfinder (ProjectDiscovery)](https://github.com)** — Fast, passive open-source subdomain discovery tool for auditing an organization's external domain footprint.
- **[Zonemaster](https://github.com)** — Open-source DNS delegation, nameserver health, and DNSSEC validation testing suite maintained by AFNIC and The Swedish Internet Foundation.
