<p align="center">
  <img src="assets/banner.svg" alt="Awesome Domain Name Registrar — Curated Ecosystem of Domain Registrars, EPP Engines & DNS-as-Code" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <img src="https://img.shields.io/badge/Updated-December%202026-blue.svg?style=flat-square" alt="Last Updated" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🌐 Awesome Domain Name Registrar

## 🚀 Top Domain Name Registrar Ecosystem

**Curated List of SaaS/Commercial Domain Registrars & Open-Source GitHub Projects**  
*Focused on Domain Registration & Lifecycle Management, EPP Registry/Registrar Engines, DNS-as-Code, WHOIS/RDAP Clients & Authoritative DNS Servers*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial domain registrars** and **open-source projects** for **Domain Name Registrars, DNS Management & Domain Lifecycle Automation**. These platforms and tools power domain registration, ICANN/TLD Extensible Provisioning Protocol (EPP) registry-registrar transactions, automated domain renewals, DNSSEC provisioning, WHOIS/RDAP lookups, domain portfolio monitoring, and declarative DNS-as-Code automation.

**Keywords:** `domain name registrar`, `cheap domain registration`, `at-cost domain registrar`, `DNS-as-Code`, `EPP registry engine`, `WHOIS RDAP client`, `authoritative DNS server`, `domain portfolio tracker`, `ICANN accredited registrar`.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [☕ Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global **Domain Name Registrar** market is valued at approximately **$2.56B–$2.67B in 2025–2026** (with over **411 million** registered domains worldwide across all TLDs). Structurally, the sector is **concentrated at the top yet fragmented at the long tail**: a handful of giants (led by GoDaddy with ~10.5%–11% global share, alongside Namecheap, Tucows, and Squarespace) command a disproportionate share of retail registrations, while **3,000+ ICANN-accredited registrars** and thousands of regional/ccTLD specialists compete on wholesale pricing, developer APIs, and bundled cloud services.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Company Size (Revenue / Valuation) | Starting Price | Free Tier Limit |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon Route 53 Domains](https://amazon.com)** | AWS-integrated domain registrar allowing teams to register, transfer, and renew domains directly within AWS IAM governance and automatically wire them to Route 53 hosted zones. | **~$100B+** AWS annual rev / **~$2T+** Amazon mkt cap | **$16.00/yr** (`.com` reg/renewal/transfer) + **$0.50/mo** per DNS Hosted Zone | **No free domain or hosted zone**: Full annual registration fee + $0.50/mo per hosted zone and $0.40/million DNS queries apply; free WHOIS privacy included. |
| **[Cloudflare Registrar](https://cloudflare.com)** | At-cost wholesale domain registrar offering zero markup renewals, built-in WHOIS privacy, one-click DNSSEC, hardware security key lock protection, and seamless integration with Cloudflare's Anycast DNS. | **~$2.17B–$2.73B** annual rev / **~$115B–$125B** mkt cap | **$11.17/yr** (`.com` at-cost registration & renewal, incl. $0.20 ICANN fee) | **Free forever DNS & security**: Free WHOIS privacy, DNSSEC, domain locking, Anycast DNS, and SSL; no free domain registration (must pay wholesale registry fee). |
| **[GoDaddy](https://godaddy.com)** | World's largest ICANN-accredited domain name registrar providing domain registration, aftermarket auctions, bulk portfolio management, DNS hosting, and reseller APIs. | **~$4.95B–$5.18B** annual rev / **~$14B–$16B** mkt cap | **$4.99–$9.99/yr** (`.com` 1st-year promo; renews at ~$21.99–$22.99/yr) | **1-year free domain with annual plan**: Free `.com` for 1st year when bundled with an annual hosting/email/builder plan; free WHOIS privacy & basic DNS forever. |
| **[Squarespace Domains](https://squarespace.com)** | Managed domain registrar platform integrating the migrated Google Domains portfolio with free WHOIS privacy, DNSSEC, and Cloud DNS forwarding. | **~$1.0B+** annual rev / **~$6.9B** buyout valuation | **$20.00/yr** (`.com` registration & renewal; other TLDs from $10–$20+/yr) | **1-year free domain with annual site plan**: 1st year free for 1 lowest-tier domain (incl. `.com`) with an annual Squarespace website plan; free WHOIS privacy & SSL forever. |
| **[Namecheap](https://namecheap.com)** | Popular domain registrar and web services provider known for competitive pricing, free lifetime WHOIS privacy protection, straightforward DNS management, and API automation. | **~$398M** annual rev / **~$1.5B** valuation | **$6.48–$12.08/yr** (`.com` 1st-year promo + $0.20 ICANN fee; renews at ~$19.98/yr) | **Free forever add-ons + 1-month email trial**: Free lifetime WHOIS privacy, BasicDNS, DNSSEC, URL/email forwarding; 1-month free Private Email trial; no free standalone domain. |
| **[Hover (Tucows)](https://hover.com)** | Streamlined domain name registrar focused exclusively on clean, no-upsell domain registration, free WHOIS privacy, and simple email/DNS forwarding. | **~$390M** Tucows annual rev / **~$180M–$200M** mkt cap | **$19.99/yr** (`.com` registration & renewal) | **Free forever privacy & forwarding**: Free WHOIS privacy, URL forwarding, and email forwarding with every domain; no free domain registration or trial. |
| **[Name.com](https://name.com)** | ICANN-accredited domain registrar and developer-friendly domain API platform (part of Identity Digital) offering rapid domain search, automated provisioning, and DNS management. | **~$100M–$250M** est. parent annual rev (Identity Digital) | **$14.19/yr** (`.com` standard + $0.20 ICANN fee; promos from ~$12.09/yr; renews at ~$22.19/yr) | **1-year free domain with hosting + free API tier**: Free 1st-year domain with annual web hosting; free developer API tier for availability checks/testing; no free standalone domain. |
| **[Gandi](https://gandi.net)** | Veteran European domain registrar and cloud provider supporting 750+ TLDs, automated DNSSEC, LiveDNS API, and corporate domain portfolio management. | **~$50M–$100M+** est. group scale (Lifetime.Domains) | **~$15.00/yr** (`.com` 1st-year Tier A rate; renews at ~$45–$48/yr) | **Free domain with annual hosting**: Free domain included with qualifying annual web hosting plans; free LiveDNS (Anycast + DNSSEC), SSL, and WHOIS privacy; no free standalone domain. |
| **[Dynadot](https://dynadot.com)** | ICANN-accredited domain registrar favored by domain investors and developers for its bulk management tools, domain aftermarket, API access, and transparent pricing. | **~$15M–$50M** est. annual rev (Privately held) | **$11.62–$11.81/yr** (`.com` regular registration & renewal; promos from $8.99/yr) | **Free forever tools**: Free WHOIS privacy, DNS management, domain locking, and basic website builder with every domain; no free domain registration or trial. |
| **[Porkbun](https://porkbun.com)** | Developer-favorite ICANN-accredited registrar offering low-cost registrations/renewals across hundreds of TLDs, free WHOIS privacy, SSL certificates, DNSSEC, and a clean REST API. | **4M+ domains** under management (Bootstrapped / Private) | **$11.81/yr** (`.com` registration & renewal, incl. ICANN fee; `.xyz` from ~$2.04/yr) | **Free forever bundled features**: Free WHOIS privacy, Let's Encrypt SSL certificates, DNS management, URL/email forwarding, and domain locking; no free domain registration. |

## 🛠️ Open-Source GitHub Projects

- **[Pi-hole](https://github.com/pi-hole/pi-hole)** [![GitHub_Stars](https://img.shields.io/github/stars/pi-hole/pi-hole?style=social&color=white)](https://github.com/pi-hole/pi-hole/stargazers)  
  Network-wide DNS sinkhole and local recursive/forwarding DNS management platform protecting networks from unwanted domains and trackers.

- **[acme.sh](https://github.com/acmesh-official/acme.sh)** [![GitHub_Stars](https://img.shields.io/github/stars/acmesh-official/acme.sh?style=social&color=white)](https://github.com/acmesh-official/acme.sh/stargazers)  
  Pure Unix shell ACME client supporting 150+ domain registrar DNS APIs for automated `DNS-01` wildcard TLS certificate issuance and renewal.

- **[AdGuard Home](https://github.com/AdguardTeam/AdGuardHome)** [![GitHub_Stars](https://img.shields.io/github/stars/AdguardTeam/AdGuardHome?style=social&color=white)](https://github.com/AdguardTeam/AdGuardHome/stargazers)  
  Network-wide open-source DNS server with DNS-over-HTTPS, DNS-over-TLS, custom filtering rules, and local domain rewrites.

- **[Certbot](https://github.com/certbot/certbot)** [![GitHub_Stars](https://img.shields.io/github/stars/certbot/certbot?style=social&color=white)](https://github.com/certbot/certbot/stargazers)  
  EFF's flagship open-source ACME client with official DNS plugins for automating domain-validated TLS certificates across major registrars.

- **[Subfinder (ProjectDiscovery)](https://github.com/projectdiscovery/subfinder)** [![GitHub_Stars](https://img.shields.io/github/stars/projectdiscovery/subfinder?style=social&color=white)](https://github.com/projectdiscovery/subfinder/stargazers)  
  Fast, passive open-source subdomain discovery tool for auditing an organization's external domain footprint.

- **[CoreDNS](https://github.com/coredns/coredns)** [![GitHub_Stars](https://img.shields.io/github/stars/coredns/coredns?style=social&color=white)](https://github.com/coredns/coredns/stargazers)  
  CNCF graduated open-source cloud-native DNS server written in Go featuring a modular plugin chain for dynamic service discovery, split-horizon DNS, and etcd/Kubernetes backends.

- **[cert-manager](https://github.com/cert-manager/cert-manager)** [![GitHub_Stars](https://img.shields.io/github/stars/cert-manager/cert-manager?style=social&color=white)](https://github.com/cert-manager/cert-manager/stargazers)  
  CNCF graduated open-source X.509 certificate controller automating ACME `DNS-01` domain validation challenges directly against registrar DNS APIs.

- **[Technitium DNS Server](https://github.com/TechnitiumSoftware/DnsServer)** [![GitHub_Stars](https://img.shields.io/github/stars/TechnitiumSoftware/DnsServer?style=social&color=white)](https://github.com/TechnitiumSoftware/DnsServer/stargazers)  
  Full-featured open-source authoritative and recursive DNS server with an intuitive web console, clustering, primary/secondary zone transfers, and automated DNSSEC.

- **[ExternalDNS (Kubernetes SIGs)](https://github.com/kubernetes-sigs/external-dns)** [![GitHub_Stars](https://img.shields.io/github/stars/kubernetes-sigs/external-dns?style=social&color=white)](https://github.com/kubernetes-sigs/external-dns/stargazers)  
  CNCF open-source controller that synchronizes exposed Kubernetes Services and Ingresses automatically with external domain registrars and DNS providers.

- **[dnstwist](https://github.com/elceef/dnstwist)** [![GitHub_Stars](https://img.shields.io/github/stars/elceef/dnstwist?style=social&color=white)](https://github.com/elceef/dnstwist/stargazers)  
  Open-source domain name permutation engine for detecting typosquatting, phishing domains, and brand impersonation across newly registered domains.

- **[PowerDNS Authoritative Server (`PowerDNS/pdns`)](https://github.com/PowerDNS/pdns)** [![GitHub_Stars](https://img.shields.io/github/stars/PowerDNS/pdns?style=social&color=white)](https://github.com/PowerDNS/pdns/stargazers)  
  Leading open-source authoritative DNS server supporting REST API zone provisioning, live DNSSEC signing, and SQL/LMDB backends—widely used by registrars to host customer DNS.

- **[DNSControl (Stack Exchange)](https://github.com/StackExchange/dnscontrol)** [![GitHub_Stars](https://img.shields.io/github/stars/StackExchange/dnscontrol?style=social&color=white)](https://github.com/StackExchange/dnscontrol/stargazers)  
  Opinionated open-source Domain Specific Language (DSL) and CLI for version-controlling DNS records and registrar nameserver configurations across Namecheap, Porkbun, Route 53, Cloudflare, and Gandi.

- **[OctoDNS (GitHub)](https://github.com/octodns/octodns)** [![GitHub_Stars](https://img.shields.io/github/stars/octodns/octodns?style=social&color=white)](https://github.com/octodns/octodns/stargazers)  
  Open-source "DNS as Code" synchronization framework allowing infrastructure teams to manage multi-registrar DNS zones declaratively in Git with automated CI/CD rollouts.

- **[PowerDNS-Admin](https://github.com/PowerDNS-Admin/PowerDNS-Admin)** [![GitHub_Stars](https://img.shields.io/github/stars/PowerDNS-Admin/PowerDNS-Admin?style=social&color=white)](https://github.com/PowerDNS-Admin/PowerDNS-Admin/stargazers)  
  Feature-rich open-source web control panel for PowerDNS providing multi-user RBAC, domain templates, activity logs, and self-service customer DNS management.

- **[Nomulus (Google Cloud Registry Engine)](https://github.com/google/nomulus)** [![GitHub_Stars](https://img.shields.io/github/stars/google/nomulus?style=social&color=white)](https://github.com/google/nomulus/stargazers)  
  Flagship open-source, scalable Top-Level Domain (TLD) registry platform developed by Google implementing RFC-compliant EPP (Extensible Provisioning Protocol), RDAP, billing, and DNS queue pipelines.

- **[FOSSBilling](https://github.com/FOSSBilling/FOSSBilling)** [![GitHub_Stars](https://img.shields.io/github/stars/FOSSBilling/FOSSBilling?style=social&color=white)](https://github.com/FOSSBilling/FOSSBilling/stargazers)  
  Free, open-source hosting and domain registrar billing automation platform supporting domain registration modules, invoicing, and client portals.

- **[Domain Locker](https://github.com/Lissy93/domain-locker)** [![GitHub_Stars](https://img.shields.io/github/stars/Lissy93/domain-locker?style=social&color=white)](https://github.com/Lissy93/domain-locker/stargazers)  
  Modern, self-hosted open-source domain portfolio tracker and monitoring dashboard tracking expiration dates, DNS records, SSL status, and registrar metadata.

- **[BIND 9 (ISC)](https://github.com/isc-projects/bind9)** [![GitHub_Stars](https://img.shields.io/github/stars/isc-projects/bind9?style=social&color=white)](https://github.com/isc-projects/bind9/stargazers)  
  Pioneering open-source DNS server suite providing authoritative name resolution, dynamic updates (`nsupdate`), RPZ policy zones, and automated `dnssec-policy` signing.

- **[DomainMOD](https://github.com/domainmod/domainmod)** [![GitHub_Stars](https://img.shields.io/github/stars/domainmod/domainmod?style=social&color=white)](https://github.com/domainmod/domainmod/stargazers)  
  Self-hosted open-source application written in PHP and MySQL for tracking large domain name portfolios, registrar accounts, SSL certificates, renewal costs, and expiration alerts.

- **[NLnet Labs NSD (Name Server Daemon)](https://github.com/NLnetLabs/nsd)** [![GitHub_Stars](https://img.shields.io/github/stars/NLnetLabs/nsd?style=social&color=white)](https://github.com/NLnetLabs/nsd/stargazers)  
  Ultra-fast, security-hardened authoritative-only open-source DNS server trusted by root and TLD registries worldwide for serving signed zones.

- **[Zonemaster](https://github.com/zonemaster/zonemaster)** [![GitHub_Stars](https://img.shields.io/github/stars/zonemaster/zonemaster?style=social&color=white)](https://github.com/zonemaster/zonemaster/stargazers)  
  Open-source DNS delegation, nameserver health, and DNSSEC validation testing suite maintained by AFNIC and The Swedish Internet Foundation.

- **[OpenRDAP (`openrdap/rdap`)](https://github.com/openrdap/rdap)** [![GitHub_Stars](https://img.shields.io/github/stars/openrdap/rdap?style=social&color=white)](https://github.com/openrdap/rdap/stargazers)  
  Open-source Go command-line client and library implementing the Registration Data Access Protocol (RDAP), the modern JSON/HTTP successor to legacy WHOIS.

- **[Knot DNS](https://github.com/CZ-NIC/knot)** [![GitHub_Stars](https://img.shields.io/github/stars/CZ-NIC/knot?style=social&color=white)](https://github.com/CZ-NIC/knot/stargazers)  
  High-performance, authoritative-only open-source DNS server built by CZ.NIC featuring automated DNSSEC signing, zero-downtime key rollovers, and high query throughput.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Domain-Name-Registrar&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Domain-Name-Registrar&type=date&legend=top-left)

## ☕ Support

Thank you for exploring **Awesome Domain Name Registrar**! 🙏 If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to contribute or customize your own list
- 📢 **Share** it with your team, SREs, and developer community

If you'd like to support my open-source work, you can buy me a coffee via my **[GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)**! ☕
