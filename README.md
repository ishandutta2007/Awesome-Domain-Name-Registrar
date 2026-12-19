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

- **[Cloudflare Registrar](https://cloudflare.com)**  
  At-cost wholesale domain registrar offering zero markup renewals, built-in WHOIS privacy, one-click DNSSEC, hardware security key lock protection, and seamless integration with Cloudflare's Anycast DNS.

- **[GoDaddy](https://godaddy.com)**  
  World's largest ICANN-accredited domain name registrar providing domain registration, aftermarket auctions, bulk portfolio management, DNS hosting, and reseller APIs.

- **[Namecheap](https://namecheap.com)**  
  Popular domain registrar and web services provider known for competitive pricing, free lifetime WHOIS privacy protection, straightforward DNS management, and API automation.

- **[Porkbun](https://porkbun.com)**  
  Developer-favorite ICANN-accredited registrar offering low-cost registrations/renewals across hundreds of TLDs, free WHOIS privacy, SSL certificates, DNSSEC, and a clean REST API.

- **[Gandi](https://gandi.net)**  
  Veteran European domain registrar and cloud provider supporting 750+ TLDs, automated DNSSEC, LiveDNS API, and corporate domain portfolio management.

- **[Hover (Tucows)](https://hover.com)**  
  Streamlined domain name registrar focused exclusively on clean, no-upsell domain registration, free WHOIS privacy, and simple email/DNS forwarding.

- **[Amazon Route 53 Domains](https://amazon.com)**  
  AWS-integrated domain registrar allowing teams to register, transfer, and renew domains directly within AWS IAM governance and automatically wire them to Route 53 hosted zones.

- **[Squarespace Domains (formerly Google Domains)](https://squarespace.com)**  
  Managed domain registrar platform integrating the migrated Google Domains portfolio with free WHOIS privacy, DNSSEC, and Cloud DNS forwarding.

- **[Dynadot](https://dynadot.com)**  
  ICANN-accredited domain registrar favored by domain investors and developers for its bulk management tools, domain aftermarket, API access, and transparent pricing.

- **[Name.com](https://name.com)**  
  ICANN-accredited domain registrar and developer-friendly domain API platform (part of Identity Digital) offering rapid domain search, automated provisioning, and DNS management.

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
