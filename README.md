<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Awesome Cybersecurity Tools: a curated catalog for testers, defenders and builders" src="assets/banner-dark.svg" width="100%">
</picture>

<p>
  <a href="https://github.com/eudk/awesome-cybersecurity-tools"><img alt="GitHub stars" src="https://img.shields.io/github/stars/eudk/awesome-cybersecurity-tools?style=flat&logo=github&label=stars&labelColor=0d1117&color=3fb950"></a>
  <a href="LICENSE"><img alt="License: CC0-1.0" src="https://img.shields.io/badge/license-CC0--1.0-bc8cff?style=flat&labelColor=0d1117"></a>
  <a href="#contributing"><img alt="Contributions welcome" src="https://img.shields.io/badge/PRs-read%20the%20bar%20first-f0883e?style=flat&labelColor=0d1117"></a>
</p>

<p>
  <a href="#assess"><b>Assess</b></a> ·
  <a href="#defend"><b>Defend</b></a> ·
  <a href="#build"><b>Build</b></a> ·
  <a href="#specialist"><b>Specialist</b></a> ·
  <a href="#workbench"><b>Workbench</b></a> ·
  <a href="#learn"><b>Learn</b></a>
</p>

</div>

A practical catalog of security tools for students, testers, defenders and people who build things. The bar is simple: an entry has to be something practitioners actually reach for, which means maintained, documented and useful in real work. Dead, archived and superseded projects get removed instead of piling up.

**Scope.** Assessment (recon, scanning, web and API testing), defense, secure engineering and learning. Exploitation frameworks, credential attack tooling, phishing kits, command-and-control, and wireless or hardware attack tools are deliberately left out.

> [!WARNING]
> **Authorized use only.** Some of these tools are dual-use. Run them only against systems you own or have explicit written permission to test.

---

## Contents

| | Section | What's in it |
|---|---|---|
| **[Start](#start)** | [Core / Must-Know](#core--must-know) | The baseline toolkit every practitioner should know |
| **[Assess](#assess)** | [Recon & Asset Discovery](#recon--asset-discovery) | Subdomains, DNS, crawling, screenshots, internet search engines |
| | [Port Scanning & Enumeration](#port-scanning--enumeration) | Fast scanners, service probing, TLS and SSH audits |
| | [Web App Testing](#web-app-testing) | Proxies, content discovery, vulnerability-class testers, references |
| | [API Security](#api-security) | REST, GraphQL and gRPC testing, schema fuzzers, practice APIs |
| | [CMS & Framework Scanners](#cms--framework-scanners) | WordPress, Drupal, Joomla and friends |
| | [Bug Bounty & Disclosure](#bug-bounty--disclosure) | Platforms, scope data, sending and receiving vulnerability reports |
| **[Defend](#defend)** | [Network & Traffic Analysis](#network--traffic-analysis) | NSM, IDS, packet capture and analysis |
| | [Detection, SIEM & SOC](#detection-siem--soc) | SIEMs, log pipelines, detection rules, telemetry, emulation, honeypots |
| | [DFIR & Forensics](#dfir--forensics) | Triage, disk, memory, mobile, cloud, timelines |
| | [Malware Analysis](#malware-analysis) | Sandboxes, static and dynamic triage, sample sources |
| | [OSINT & Threat Intel](#osint--threat-intel) | Investigation frameworks, internet data, TI platforms, feeds, vuln intel |
| | [Vuln Scanning & Management](#vuln-scanning--management) | Scanners, prioritization, findings management |
| | [Hardening & Resilience](#hardening--resilience) | Host and directory hardening, firewalls, backups, baselines |
| **[Build](#build)** | [AppSec & Code Scanning](#appsec--code-scanning) | SAST, DAST, threat modeling, WAFs, standards |
| | [Secrets Detection](#secrets-detection) | Finding leaked secrets and storing them properly |
| | [Identity & Access](#identity--access) | Identity providers, authorization, zero-trust access, standards |
| | [Cryptography & PKI](#cryptography--pki) | Libraries, certificates, TLS testing, learning material |
| | [IaC, SBOM & Supply Chain](#iac-sbom--supply-chain) | IaC scanning, SCA, SBOMs, signing, CI/CD hardening |
| | [Cloud Security](#cloud-security) | AWS, Azure and GCP posture, IAM analysis, Microsoft 365, labs |
| | [Containers & Kubernetes](#containers--kubernetes) | Image scanning, cluster posture, runtime detection |
| | [AI & LLM Security](#ai--llm-security) | Red teaming models, guardrails, agents and MCP, AI for security work |
| **[Specialist](#specialist)** | [Mobile Security](#mobile-security) | Android and iOS reversing, instrumentation, practice apps |
| | [Reverse Engineering & Binary](#reverse-engineering--binary) | Disassemblers, debuggers, emulation, diffing, firmware |
| | [Fuzzing](#fuzzing) | Coverage-guided, protocol, kernel and language fuzzers |
| **[Workbench](#workbench)** | [Helper Utilities](#helper-utilities) | CLI helpers that save time every day |
| | [Labs, Distros & Reporting](#labs-distros--reporting) | Distros, vulnerable-by-design labs, report tooling |
| | [Personal Security & Privacy](#personal-security--privacy) | Password managers, 2FA, firewalls, file encryption, guides |
| **[Learn](#learn)** | [Books](#books) | A reading path from beginner to specialist |
| | [Certifications](#certifications) | By level and intent, hands-on first |
| | [Hands-On Training Platforms](#hands-on-training-platforms) | Labs, ranges, wargames and CTFs |
| | [Courses & Structured Programs](#courses--structured-programs) | Free university courses and vendor tracks |
| | [Stay Current](#stay-current) | Newsletters, research blogs, annual reports, podcasts, talks |
| | [Compliance](#compliance) | Frameworks, a learning track, GRC and policy-as-code |
| | [Related Lists](#related-lists) | Deeper lists for individual domains |

## Conventions

- Everything is free or open source unless it carries a tag.
- `freemium` means a free tier or community edition with a paid upgrade. `paid` means a commercial product.
- Books, certifications and courses carry no tag; most of them cost money.
- One line per entry. If you need deep docs, click through.

---

<a id="start"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/group-start-dark.svg">
  <img alt="Start Here. The baseline toolkit. Learn these before anything else." src="assets/group-start-light.svg" width="100%">
</picture>

## Core / Must-Know

Learn these first. Each one is the default answer in its area, and each appears again further down with its alternatives.

| Tool | Area | What it's for |
|---|---|---|
| [Nmap](https://nmap.org) | Networks | Network scanner with service and version detection and a scripting engine. |
| [Wireshark](https://www.wireshark.org) | Networks | Packet capture and protocol analysis. |
| [Burp Suite](https://portswigger.net/burp) `freemium` | Web | The standard web proxy: repeater, intruder, scanner, extensions. |
| [ZAP](https://www.zaproxy.org) | Web | Open-source web proxy and DAST scanner. |
| [ffuf](https://github.com/ffuf/ffuf) | Web | Fast web fuzzer for directories, parameters and virtual hosts. |
| [Nuclei](https://github.com/projectdiscovery/nuclei) | Scanning | Template-driven vulnerability scanner with a huge community template set. |
| [Zeek](https://zeek.org) | Monitoring | Turns network traffic into rich, queryable logs. |
| [Suricata](https://github.com/OISF/suricata) | Monitoring | IDS/IPS and network security monitoring engine. |
| [Wazuh](https://github.com/wazuh/wazuh) | Detection | Open-source SIEM and XDR: agents, rules, file integrity, compliance. |
| [Sigma](https://github.com/SigmaHQ/sigma) | Detection | Vendor-neutral detection rule format, with thousands of community rules. |
| [osquery](https://github.com/osquery/osquery) | Endpoints | Ask questions of your fleet in SQL. |
| [Velociraptor](https://github.com/Velocidex/velociraptor) | DFIR | Endpoint collection, hunting and triage at scale. |
| [Volatility 3](https://github.com/volatilityfoundation/volatility3) | DFIR | Memory forensics framework. |
| [YARA-X](https://github.com/VirusTotal/yara-x) | Malware | Pattern matching for malware research; the Rust rewrite of YARA. |
| [Ghidra](https://github.com/NationalSecurityAgency/ghidra) | Reversing | Full reverse engineering suite with a decompiler. |
| [Semgrep](https://github.com/semgrep/semgrep) `freemium` | Code | Fast static analysis with rules that look like the code they match. |
| [Gitleaks](https://github.com/gitleaks/gitleaks) | Code | Find secrets in git history and CI. |
| [Trivy](https://github.com/aquasecurity/trivy) | Supply chain | Scanner for containers, filesystems, IaC and SBOMs. |
| [Prowler](https://github.com/prowler-cloud/prowler) `freemium` | Cloud | Security and compliance checks for AWS, Azure, GCP and Kubernetes. |
| [CyberChef](https://github.com/gchq/CyberChef) | Data | Encode, decode, decrypt and transform data in the browser. |
| [MITRE ATT&CK](https://attack.mitre.org) | Reference | The shared vocabulary for adversary behavior. |
| [Kali Linux](https://www.kali.org) | Workbench | The default security testing distro; much of this list is one `apt install` away. |

<p align="right"><a href="#contents">↑ contents</a></p>

---

<a id="assess"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/group-assess-dark.svg">
  <img alt="Assess. Map it, scan it, test it. Recon through web and API testing." src="assets/group-assess-light.svg" width="100%">
</picture>

[Recon & Asset Discovery](#recon--asset-discovery) · [Port Scanning & Enumeration](#port-scanning--enumeration) · [Web App Testing](#web-app-testing) · [API Security](#api-security) · [CMS & Framework Scanners](#cms--framework-scanners) · [Bug Bounty & Disclosure](#bug-bounty--disclosure)

## Recon & Asset Discovery

### Subdomains & DNS

- [Subfinder](https://github.com/projectdiscovery/subfinder) — Passive subdomain discovery from dozens of sources.
- [Amass](https://github.com/owasp-amass/amass) — Attack-surface mapping and asset discovery with graphing.
- [BBOT](https://github.com/blacklanternsecurity/bbot) — Recursive, module-based internet scanner; subdomains, ports, screenshots and more in one run.
- [Findomain](https://github.com/Findomain/Findomain) — Fast cross-platform subdomain enumerator.
- [Assetfinder](https://github.com/tomnomnom/assetfinder) — Small, quick subdomain finder for pipelines.
- [dnsx](https://github.com/projectdiscovery/dnsx) — DNS toolkit for resolving, brute forcing and wildcard filtering.
- [puredns](https://github.com/d3mondev/puredns) — Mass resolving and brute forcing with accurate wildcard handling.
- [massdns](https://github.com/blechschmidt/massdns) — High-performance stub resolver behind most bulk DNS tooling.
- [shuffledns](https://github.com/projectdiscovery/shuffledns) — massdns wrapper for active brute forcing.
- [alterx](https://github.com/projectdiscovery/alterx) — Pattern-based subdomain permutation generator.
- [dnsrecon](https://github.com/darkoperator/dnsrecon) — Classic DNS enumeration (zone transfers, SRV, brute force).
- [crt.sh](https://crt.sh) — Certificate Transparency search.

### Probing, crawling & URLs

- [httpx](https://github.com/projectdiscovery/httpx) — Fast HTTP probing with titles, tech, status and TLS data.
- [katana](https://github.com/projectdiscovery/katana) — Crawler with headless mode and JavaScript parsing.
- [gau](https://github.com/lc/gau) — Known URLs from Wayback, Common Crawl, OTX and urlscan.
- [waybackurls](https://github.com/tomnomnom/waybackurls) — Pull every archived URL for a domain.
- [hakrawler](https://github.com/hakluke/hakrawler) — Simple, quick crawler for endpoint discovery.
- [jsluice](https://github.com/BishopFox/jsluice) — Extract URLs, paths and secrets from JavaScript.
- [tlsx](https://github.com/projectdiscovery/tlsx) — TLS grabber for SANs, versions and misconfigurations.
- [asnmap](https://github.com/projectdiscovery/asnmap) — Map organizations to ASNs and CIDR ranges.

### Screenshots & fingerprinting

- [gowitness](https://github.com/sensepost/gowitness) — Headless-Chrome screenshots with a report viewer.
- [EyeWitness](https://github.com/RedSiege/EyeWitness) — Screenshots plus default-credential hints.
- [WhatWeb](https://github.com/urbanadventurer/WhatWeb) — Web technology fingerprinting.
- [webanalyze](https://github.com/rverton/webanalyze) — Wappalyzer-style tech detection for bulk scanning.

### Frameworks

- [reconFTW](https://github.com/six2dez/reconftw) — Chains the best recon tools into one automated pipeline.
- [reNgine](https://github.com/yogeshojha/rengine) — Recon framework with a web UI, scheduling and continuous monitoring.
- [theHarvester](https://github.com/laramies/theHarvester) — Emails, names, subdomains and IPs from public sources.

### Internet search engines

- [Shodan](https://www.shodan.io) `freemium` — Search engine for internet-exposed devices and services.
- [Censys](https://search.censys.io) `freemium` — Internet-wide host and certificate search.
- [uncover](https://github.com/projectdiscovery/uncover) — One CLI over Shodan, Censys, FOFA, Hunter, ZoomEye and others.
- [urlscan.io](https://urlscan.io) `freemium` — Scan and search website behavior, requests and screenshots.
- [SecurityTrails](https://securitytrails.com) `freemium` — Historical DNS and domain intelligence.
- [DNSDumpster](https://dnsdumpster.com) `freemium` — Quick DNS recon and mapping.

<p align="right"><a href="#contents">↑ contents</a></p>

## Port Scanning & Enumeration

- [masscan](https://github.com/robertdavidgraham/masscan) — Internet-scale asynchronous port scanner.
- [RustScan](https://github.com/bee-san/RustScan) — Finds open ports in seconds, then hands them to Nmap.
- [naabu](https://github.com/projectdiscovery/naabu) — Fast SYN/CONNECT scanner that slots into pipelines.
- [ZMap](https://github.com/zmap/zmap) — Single-packet internet-wide scanner.
- [ZGrab2](https://github.com/zmap/zgrab2) — Application-layer banner grabber for ZMap output.
- [Ncat](https://nmap.org/ncat/) — Modern netcat for reading, writing and relaying TCP/UDP.
- [AutoRecon](https://github.com/AutoRecon/AutoRecon) — Multi-threaded service enumeration; an OSCP staple.
- [testssl.sh](https://github.com/testssl/testssl.sh) — TLS/SSL configuration and vulnerability checks from the shell.
- [sslscan](https://github.com/rbsec/sslscan) — Quick cipher and protocol enumeration.
- [SSLyze](https://github.com/nabla-c0d3/sslyze) — Scriptable TLS scanner.
- [ssh-audit](https://github.com/jtesta/ssh-audit) — SSH server and client configuration auditing.
- [nmap-vulners](https://github.com/vulnersCom/nmap-vulners) — NSE script that maps detected versions to known CVEs.

<p align="right"><a href="#contents">↑ contents</a></p>

## Web App Testing

### Proxies

- [Burp Suite](https://portswigger.net/burp) `freemium` — Intercept, modify, replay, extend via the BApp Store.
- [Caido](https://www.caido.io) `freemium` — Lightweight Rust-based proxy with workflows and a clean UI.
- [ZAP](https://www.zaproxy.org) — Strong automation framework and API; good for CI.
- [mitmproxy](https://www.mitmproxy.org) — Scriptable interactive TLS-intercepting proxy.

### Content & parameter discovery

- [feroxbuster](https://github.com/epi052/feroxbuster) — Recursive content discovery in Rust.
- [gobuster](https://github.com/OJ/gobuster) — Directory, DNS, vhost and S3 brute forcing.
- [dirsearch](https://github.com/maurosoria/dirsearch) — Classic web path scanner.
- [Arjun](https://github.com/s0md3v/Arjun) — Hidden HTTP parameter discovery.
- [x8](https://github.com/Sh1Yo/x8) — Hidden parameter discovery in Rust.
- [ParamSpider](https://github.com/devanshbatham/ParamSpider) — Mine parameters from web archives.
- [Param Miner](https://github.com/PortSwigger/param-miner) — Burp extension for hidden parameters and cache poisoning.

### Injection & vulnerability classes

- [sqlmap](https://github.com/sqlmapproject/sqlmap) — The standard tool for finding and confirming SQL injection.
- [ghauri](https://github.com/r0oth3x49/ghauri) — SQL injection testing; useful where sqlmap struggles.
- [NoSQLMap](https://github.com/codingo/NoSQLMap) — NoSQL injection and database enumeration.
- [dalfox](https://github.com/hahwul/dalfox) — XSS scanner with parameter analysis and DOM verification.
- [XSStrike](https://github.com/s0md3v/XSStrike) — XSS detection with context analysis and payload generation.
- [SSTImap](https://github.com/vladko312/SSTImap) — Server-side template injection; the maintained successor to tplmap.
- [jwt_tool](https://github.com/ticarpi/jwt_tool) — Test how an application validates JSON Web Tokens.
- [HTTP Request Smuggler](https://github.com/PortSwigger/http-request-smuggler) — Burp extension for finding request smuggling (desync) flaws.
- [smuggler](https://github.com/defparam/smuggler) — Standalone HTTP request smuggling tester.
- [Turbo Intruder](https://github.com/PortSwigger/turbo-intruder) — Burp extension for very high-rate requests and race conditions.
- [interactsh](https://github.com/projectdiscovery/interactsh) — Out-of-band interaction server for blind bugs.
- [wafw00f](https://github.com/EnableSecurity/wafw00f) — Identify the WAF in front of a target.

### Scanners

- [Nikto](https://github.com/sullo/nikto) — Old but reliable web server scanner for quick wins.
- [Wapiti](https://github.com/wapiti-scanner/wapiti) — Black-box web vulnerability scanner.
- [wfuzz](https://github.com/xmendez/wfuzz) — Flexible web fuzzer; largely superseded by ffuf but still scriptable.

### References

- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — The best free web security course, with labs for every bug class.
- [OWASP Web Security Testing Guide](https://owasp.org/projects/web-security-testing-guide) — End-to-end web testing methodology.
- [OWASP Top 10:2025](https://top10.owasp.org) — The current awareness baseline for web application risk.

<p align="right"><a href="#contents">↑ contents</a></p>

## API Security

### Testing & fuzzing

- [Schemathesis](https://github.com/schemathesis/schemathesis) — Property-based API testing generated from OpenAPI and GraphQL schemas.
- [RESTler](https://github.com/microsoft/restler-fuzzer) — Stateful REST API fuzzer driven by OpenAPI specs.
- [CATS](https://github.com/Endava/cats) — Negative and boundary testing for REST APIs from OpenAPI.
- [OFFAT](https://github.com/OWASP/OFFAT) — Auto-generates security tests from an OpenAPI document.
- [Akto](https://github.com/akto-api-security/akto) `freemium` — API discovery and security testing platform with a large test library.
- [kiterunner](https://github.com/assetnote/kiterunner) — API route discovery using real-world route datasets.
- [mitmproxy2swagger](https://github.com/alufers/mitmproxy2swagger) — Reverse-engineer an OpenAPI spec from captured traffic.
- [sj](https://github.com/BishopFox/sj) — Swagger Jacker: audit endpoints described by exposed OpenAPI files.

### GraphQL & gRPC

- [InQL](https://github.com/doyensec/inql) — Burp extension for GraphQL introspection, analysis and attacks.
- [graphw00f](https://github.com/dolevf/graphw00f) — Fingerprint the GraphQL engine behind an endpoint.
- [graphql-cop](https://github.com/dolevf/graphql-cop) — Quick GraphQL misconfiguration audit.
- [Clairvoyance](https://github.com/nikitastupin/clairvoyance) — Recover a GraphQL schema when introspection is disabled.
- [grpcurl](https://github.com/fullstorydev/grpcurl) — curl for gRPC services.
- [grpcui](https://github.com/fullstorydev/grpcui) — Interactive web UI for gRPC.

### Clients

- [Bruno](https://github.com/usebruno/bruno) `freemium` — Offline-first API client that stores collections as files in git.
- [Hoppscotch](https://github.com/hoppscotch/hoppscotch) `freemium` — Open-source API development environment.
- [Postman](https://www.postman.com) `freemium` — Ubiquitous API client; collections are often leaked recon gold.

### References & practice

- [OWASP API Security Top 10](https://api-security.owasp.org) — The reference risk list for APIs (2023 edition).
- [crAPI](https://github.com/OWASP/crAPI) — Completely Ridiculous API: a realistic vulnerable microservice app.
- [vAPI](https://github.com/roottusk/vapi) — Vulnerable API exercises mapped to the OWASP API Top 10.
- [VAmPI](https://github.com/erev0s/VAmPI) — Small vulnerable REST API for scanner evaluation.
- [DVGA](https://github.com/dolevf/Damn-Vulnerable-GraphQL-Application) — Damn Vulnerable GraphQL Application.

<p align="right"><a href="#contents">↑ contents</a></p>

## CMS & Framework Scanners

- [WPScan](https://github.com/wpscanteam/wpscan) `freemium` — WordPress enumeration and vulnerability checks.
- [WPProbe](https://github.com/Chocapikk/wpprobe) — Stealthy WordPress plugin detection through the REST API.
- [CMSeeK](https://github.com/Tuhinshubhra/CMSeeK) — Detects 180+ CMSs and runs per-CMS checks.
- [nuclei-templates](https://github.com/projectdiscovery/nuclei-templates) — Thousands of CMS and plugin CVE checks for Nuclei.
- [droopescan](https://github.com/SamJoan/droopescan) — Drupal and SilverStripe scanner (unmaintained, still useful on old installs).
- [JoomScan](https://github.com/OWASP/joomscan) — Joomla scanner (unmaintained, legacy targets only).

<p align="right"><a href="#contents">↑ contents</a></p>

## Bug Bounty & Disclosure

### Platforms

- [HackerOne](https://www.hackerone.com) — The largest bug bounty and vulnerability disclosure platform.
- [Bugcrowd](https://www.bugcrowd.com) — Bounty programs, disclosure programs and crowdsourced testing.
- [Intigriti](https://www.intigriti.com) — European platform with an active community.
- [YesWeHack](https://www.yeswehack.com) — European platform with public and private programs.
- [huntr](https://huntr.com) — Bounties for vulnerabilities in open-source AI and ML software.
- [Google Bug Hunters](https://bughunters.google.com) — Google's own program, with good learning material.
- [Zero Day Initiative](https://www.zerodayinitiative.com) — Vendor-agnostic program that buys reports and coordinates the fix.
- [bounty-targets-data](https://github.com/arkadiyt/bounty-targets-data) — Regularly refreshed dumps of in-scope assets from the major platforms.

### Sending and receiving reports

- [security.txt](https://securitytxt.org) — The standard file (RFC 9116) that tells researchers where to send a report.
- [disclose.io](https://disclose.io) — Safe-harbor language and a directory of disclosure policies.
- [GitHub private vulnerability reporting](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/configure-vulnerability-reporting/configure-for-a-repository) — Let researchers report privately to a repository.
- [OWASP Vulnerability Disclosure Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Vulnerability_Disclosure_Cheat_Sheet.html) — Guidance for researchers and for the organizations receiving reports.
- [CERT Guide to Coordinated Vulnerability Disclosure](https://certcc.github.io/CERT-Guide-to-CVD/) — How coordination works once it gets complicated.
- [NCSC Vulnerability Disclosure Toolkit](https://www.ncsc.gov.uk/information/vulnerability-disclosure-toolkit) — What an organization needs in place to start accepting reports.
- [OpenSSF CVD guide](https://github.com/ossf/oss-vulnerability-guide) — Coordinated disclosure for open-source maintainers.
- [FIRST multi-party coordination guidelines](https://www.first.org/global/sigs/vulnerability-coordination/multiparty/guidelines-v1.1) — For bugs that affect many vendors at once.

<p align="right"><a href="#contents">↑ contents</a></p>

---

<a id="defend"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/group-defend-dark.svg">
  <img alt="Defend. See it, catch it, investigate it. Monitoring through incident response." src="assets/group-defend-light.svg" width="100%">
</picture>

[Network & Traffic Analysis](#network--traffic-analysis) · [Detection, SIEM & SOC](#detection-siem--soc) · [DFIR & Forensics](#dfir--forensics) · [Malware Analysis](#malware-analysis) · [OSINT & Threat Intel](#osint--threat-intel) · [Vuln Scanning & Management](#vuln-scanning--management) · [Hardening & Resilience](#hardening--resilience)

## Network & Traffic Analysis

### Monitoring & IDS

- [Zeek](https://zeek.org) — Network security monitoring that turns traffic into rich, queryable logs.
- [Suricata](https://github.com/OISF/suricata) — IDS/IPS and NSM engine with rulesets and protocol logging.
- [Snort 3](https://www.snort.org) — Long-running IDS/IPS engine.
- [Security Onion](https://github.com/Security-Onion-Solutions/securityonion) — Full NSM and log management distro (Zeek, Suricata, Elastic).
- [Malcolm](https://github.com/cisagov/Malcolm) — Packaged traffic analysis suite built on Zeek, Suricata and Arkime, with OT protocol support.
- [Arkime](https://github.com/arkime/arkime) — Full-packet capture, indexing and search at scale.
- [RITA](https://github.com/activecm/rita) — Finds beaconing and long connections in Zeek logs.
- [Maltrail](https://github.com/stamparm/maltrail) — Malicious traffic detection from public blocklists and heuristics.
- [ntopng](https://github.com/ntop/ntopng) `freemium` — Flow-based traffic visibility with a web UI.
- [JA4+](https://github.com/FoxIO-LLC/ja4) — Network fingerprinting suite for TLS, HTTP, SSH and more; the successor to JA3.

### Packets

- [Wireshark / TShark](https://www.wireshark.org) — Capture and dissect almost any protocol.
- [tcpdump](https://www.tcpdump.org) — The CLI packet capture everything else builds on.
- [Zui](https://github.com/superdb/zui) — Desktop app for exploring pcaps and Zeek logs (formerly Brim).
- [NetworkMiner](https://www.netresec.com/?page=NetworkMiner) `freemium` — Extract files, hosts and sessions from pcaps.
- [Scapy](https://github.com/secdev/scapy) — Craft, send, sniff and dissect packets from Python.

<p align="right"><a href="#contents">↑ contents</a></p>

## Detection, SIEM & SOC

### SIEM & XDR platforms

- [Wazuh](https://github.com/wazuh/wazuh) — Open-source SIEM/XDR: agents, FIM, vulnerability detection, compliance rules.
- [Elastic Security](https://www.elastic.co/security) `freemium` — SIEM and endpoint protection on the Elastic stack.
- [Graylog](https://github.com/Graylog2/graylog2-server) `freemium` — Central log management with alerting.
- [OpenSearch Security Analytics](https://github.com/opensearch-project/security-analytics) — Sigma-based detection on OpenSearch.
- [Microsoft Sentinel](https://learn.microsoft.com/azure/sentinel/) `paid` — Cloud-native SIEM; community content lives in [Azure-Sentinel](https://github.com/Azure/Azure-Sentinel).
- [Wazuh Alert Manager](https://github.com/xrisbarney/Wazuh-alert-manager) — Dashboard plugin that adds alert triage, cases and automation rules to Wazuh.

### Log pipelines & storage

- [Vector](https://github.com/vectordotdev/vector) — High-performance pipeline for collecting, transforming and routing logs and metrics.
- [Fluent Bit](https://github.com/fluent/fluent-bit) — Lightweight log and telemetry forwarder.
- [OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector) — Vendor-neutral receiver, processor and exporter for telemetry.
- [Tenzir](https://github.com/tenzir/tenzir) `freemium` — Data pipelines built for security teams: parse, normalize and route telemetry between tools.
- [Grafana Loki](https://github.com/grafana/loki) — Label-indexed log aggregation that is cheap to run.
- [OpenObserve](https://github.com/openobserve/openobserve) `freemium` — Logs, metrics and traces in one binary, with object storage behind it.
- [VictoriaLogs](https://github.com/VictoriaMetrics/VictoriaLogs) — Fast, resource-light log database.
- [OCSF](https://github.com/ocsf/ocsf-schema) — Open Cybersecurity Schema Framework: a shared event schema so tools agree on field names.

### Detection content

- [Sigma](https://github.com/SigmaHQ/sigma) — Vendor-neutral detection rule format with thousands of community rules.
- [sigma-cli](https://github.com/SigmaHQ/sigma-cli) — Convert Sigma rules to your SIEM's query language (pySigma).
- [Elastic detection-rules](https://github.com/elastic/detection-rules) — Elastic's production rule set, useful as a reference on any stack.
- [Splunk Security Content](https://github.com/splunk/security_content) — Analytic stories and detections, mapped to ATT&CK.
- [Google SecOps detection-rules](https://github.com/chronicle/detection-rules) — YARA-L rules and dashboards.
- [signature-base](https://github.com/Neo23x0/signature-base) — YARA and IOC signatures maintained by Florian Roth.
- [YARA Forge](https://github.com/YARAHQ/yara-forge) — Curated, quality-checked YARA rule packages from many sources.
- [Hunting-Queries-Detection-Rules](https://github.com/Bert-JanP/Hunting-Queries-Detection-Rules) — KQL hunting queries for Defender XDR and Sentinel.
- [LOLBAS](https://github.com/LOLBAS-Project/LOLBAS) — Windows binaries and scripts that attackers abuse; a detection checklist.
- [LOLDrivers](https://github.com/magicsword-io/LOLDrivers) — Vulnerable and malicious drivers, with detection rules.
- [Elastic protections-artifacts](https://github.com/elastic/protections-artifacts) — The behavior rules and YARA signatures behind Elastic Defend.

### Endpoint telemetry

- [Sysmon](https://learn.microsoft.com/sysinternals/downloads/sysmon) — Detailed Windows process, network and file telemetry.
- [sysmon-modular](https://github.com/olafhartong/sysmon-modular) — Maintained, modular Sysmon configuration mapped to ATT&CK.
- [sysmon-config](https://github.com/SwiftOnSecurity/sysmon-config) — The classic starter Sysmon config.
- [Sysmon for Linux](https://github.com/microsoft/Sysmon-Linux) — Sysmon-style telemetry on Linux via eBPF.
- [osquery](https://github.com/osquery/osquery) — Query endpoint state with SQL.
- [Fleet](https://github.com/fleetdm/fleet) `freemium` — Manage osquery across thousands of hosts.
- [Santa](https://github.com/northpolesec/santa) — Binary and file-access authorization for macOS.
- [auditd rules](https://github.com/Neo23x0/auditd) — Best-practice Linux auditd configuration.

### Log triage & hunting

- [Hayabusa](https://github.com/Yamato-Security/hayabusa) — Fast Windows event log timeline generator and Sigma-based hunting tool.
- [Chainsaw](https://github.com/WithSecureOpenSource/chainsaw) — Search and hunt through Windows forensic artifacts with Sigma rules.
- [Zircolite](https://github.com/wagga40/Zircolite) — Run Sigma rules directly against EVTX, auditd and Sysmon for Linux logs.
- [APT-Hunter](https://github.com/ahmedkhlief/APT-Hunter) — Threat hunting over Windows event logs.
- [DeepBlueCLI](https://github.com/sans-blue-team/DeepBlueCLI) — PowerShell event log triage; old but still taught everywhere.
- [SiemTool](https://github.com/sr00t3d/siemtool) — Browser extension that translates an indicator into copy-ready queries for seven SIEMs (Wazuh, Splunk, Sentinel, QRadar, Elastic, Chronicle, LogScale) and checks IP, domain and hash reputation from the side panel.

### Emulation & validation

- [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) — Small, portable tests mapped to ATT&CK techniques for validating detections.
- [Caldera](https://github.com/apache/caldera) — Automated adversary emulation platform (MITRE-born; the repo now lives under `apache/`).
- [Stratus Red Team](https://github.com/DataDog/stratus-red-team) — Atomic-style technique emulation for AWS, Azure, GCP and Kubernetes.
- [Adversary Emulation Library](https://github.com/center-for-threat-informed-defense/adversary_emulation_library) — Full emulation plans for named threat groups.
- [Splunk Attack Range](https://github.com/splunk/attack_range) — Spin up an instrumented lab, run simulations, build detections.
- [ATT&CK Navigator](https://github.com/mitre-attack/attack-navigator) — Annotate and visualize ATT&CK coverage.
- [DeTT&CT](https://github.com/rabobank-cdc/DeTTECT) — Score data source and detection coverage against ATT&CK.
- [Attack Flow](https://github.com/center-for-threat-informed-defense/attack-flow) — Model sequences of adversary behavior.
- [Security Datasets](https://github.com/OTRF/Security-Datasets) — Recorded attack telemetry for building detections without a lab.

### Case management & SOAR

- [DFIR-IRIS](https://github.com/dfir-iris/iris-web) — Collaborative incident response case management.
- [Shuffle](https://github.com/Shuffle/Shuffle) `freemium` — Open-source SOAR with a large app library.
- [Tracecat](https://github.com/TracecatHQ/tracecat) `freemium` — Workflow automation and case management for security teams.
- [Cortex](https://github.com/TheHive-Project/Cortex) — Observable analysis and active response engine.
- [FIR](https://github.com/certsocietegenerale/FIR) — Fast Incident Response: lightweight incident tracking.

### Honeypots & deception

- [T-Pot](https://github.com/telekom-security/tpotce) — All-in-one multi-honeypot platform with dashboards.
- [Cowrie](https://github.com/cowrie/cowrie) — SSH and Telnet honeypot that records attacker sessions.
- [OpenCanary](https://github.com/thinkst/opencanary) — Low-interaction honeypot daemon for internal networks.
- [Canarytokens](https://canarytokens.org) — Free tripwires: documents, URLs, credentials and more that alert when touched.
- [DShield Sensor](https://github.com/DShield-ISC/dshield) — Raspberry Pi honeypot that feeds the SANS Internet Storm Center.
- [Conpot](https://github.com/mushorg/conpot) — Low-interaction industrial control system honeypot.

### Frameworks

- [MITRE ATT&CK](https://attack.mitre.org) — The shared vocabulary for adversary behavior.
- [MITRE D3FEND](https://d3fend.mitre.org) — Knowledge graph of defensive countermeasures.
- [Awesome Detection Engineering](https://github.com/infosecB/awesome-detection-engineering) — Curated reading and tooling for detection engineers.
- [awesome-soc](https://github.com/cyb3rxp/awesome-soc) — Processes, tooling and references for building and running a SOC.

<p align="right"><a href="#contents">↑ contents</a></p>

## DFIR & Forensics

### Collection & triage

- [Velociraptor](https://github.com/Velocidex/velociraptor) — Endpoint visibility, hunting and collection at scale with VQL.
- [KAPE](https://ericzimmerman.github.io/KapeDocs/) — Fast targeted Windows triage collection and parsing.
- [UAC](https://github.com/tclahr/uac) — Live response artifact collection for Linux, macOS and other Unix-likes.
- [Dissect](https://github.com/fox-it/dissect) — Framework for analyzing disk images and triage collections at scale.
- [GRR Rapid Response](https://github.com/google/grr) — Remote live forensics for large fleets.
- [DFIR ORC](https://github.com/DFIR-ORC/dfir-orc) — ANSSI's Windows artifact collection framework.
- [FTK Imager](https://www.exterro.com/digital-forensics-software/ftk-imager) — The usual tool for imaging disks and capturing memory on Windows.
- [Arsenal Image Mounter](https://arsenalrecon.com/products/arsenal-image-mounter) `freemium` — Mount forensic images as real disks in Windows.

### Disk & file system

- [Autopsy](https://www.autopsy.com) — GUI forensic platform built on The Sleuth Kit.
- [The Sleuth Kit](https://github.com/sleuthkit/sleuthkit) — Command-line file system forensics.
- [bulk_extractor](https://github.com/simsong/bulk_extractor) — Carve emails, URLs, card numbers and other features from raw data.
- [TestDisk / PhotoRec](https://www.cgsecurity.org) — Recover lost partitions and files.

### Memory

- [Volatility 3](https://github.com/volatilityfoundation/volatility3) — The standard memory forensics framework.
- [MemProcFS](https://github.com/ufrisk/MemProcFS) — Browse a memory image as a virtual file system; very fast triage.
- [MemProcFS-Analyzer](https://github.com/LETHAL-FORENSICS/MemProcFS-Analyzer) — Automated memory analysis workflow on top of MemProcFS.
- [WinPmem](https://github.com/Velocidex/WinPmem) — Windows memory acquisition.
- [AVML](https://github.com/microsoft/avml) — Linux memory acquisition with no kernel module to build.
- [LiME](https://github.com/jtsylve/LiME) — Loadable kernel module for Linux and Android memory capture.

### Windows artifacts

- [Eric Zimmerman's Tools](https://ericzimmerman.github.io) — Parsers for the registry, event logs, prefetch, shellbags, MFT and more, plus Timeline Explorer.
- [RegRipper](https://github.com/keydet89/RegRipper3.0) — Plugin-driven registry analysis.
- [Hindsight](https://github.com/RyanDFIR/hindsight) — Chrome and Chromium browser forensics.
- [LogonTracer](https://github.com/JPCERTCC/LogonTracer) — Visualize Windows logon events to spot lateral movement.
- [Windows Forensic Artifacts](https://github.com/Psmths/windows-forensic-artifacts) — What each artifact is, where it lives and what it proves.

### Timelines

- [Plaso / log2timeline](https://github.com/log2timeline/plaso) — Extract timestamps from everything into one super timeline.
- [Timesketch](https://github.com/google/timesketch) — Collaborative timeline analysis.
- [dfTimewolf](https://github.com/log2timeline/dftimewolf) — Orchestrate collection, processing and export across forensic tools.
- [Turbinia](https://github.com/google/turbinia) — Distributed forensic processing for large evidence sets.

### Mobile

- [MVT](https://github.com/mvt-project/mvt) — Mobile Verification Toolkit: check Android and iOS backups for signs of compromise.
- [ALEAPP](https://github.com/abrignoni/ALEAPP) — Android logs, events and protobuf parser.
- [iLEAPP](https://github.com/abrignoni/iLEAPP) — iOS logs, events and plists parser.
- [UFADE](https://github.com/prosch88/UFADE) — Acquire data from Apple devices for analysis.
- [pymobiledevice3](https://github.com/doronz88/pymobiledevice3) — Pure-Python tooling for talking to iOS devices.
- [libimobiledevice](https://github.com/libimobiledevice/libimobiledevice) — Cross-platform library and tools for iOS device communication.

### macOS & Linux

- [mac_apt](https://github.com/ydkhatri/mac_apt) — macOS and iOS artifact parsing framework.
- [Aftermath](https://github.com/jamf/aftermath) — macOS incident response collection and analysis.
- [macos-UnifiedLogs](https://github.com/mandiant/macos-UnifiedLogs) — Parse Apple unified logs off-box.

### Cloud & SaaS

- [Microsoft-Extractor-Suite](https://github.com/invictus-ir/Microsoft-Extractor-Suite) — Collect Microsoft 365 and Entra ID logs for investigations.
- [Microsoft-Analyzer-Suite](https://github.com/LETHAL-FORENSICS/Microsoft-Analyzer-Suite) — Analyze that output for signs of compromise.
- [Hawk](https://github.com/T0pCyber/hawk) — PowerShell collection for Microsoft 365 compromise investigations.
- [Cloud Forensics Utils](https://github.com/google/cloud-forensics-utils) — Snapshot disks and build analysis VMs across AWS, Azure and GCP.
- [AWS Customer Playbook Framework](https://github.com/aws-samples/aws-customer-playbook-framework) — Response playbooks for common AWS incidents.

### References

- [The DFIR Report](https://thedfirreport.com) — Detailed public write-ups of real intrusions.
- [SANS DFIR posters & cheat sheets](https://www.sans.org/posters/) — Hunt Evil, Windows Forensics, memory analysis and more.
- [IRM](https://github.com/certsocietegenerale/IRM) — CERT Société Générale's incident response methodologies.
- [ForensicArtifacts](https://github.com/ForensicArtifacts/artifacts) — Machine-readable knowledge base of forensic artifacts.
- [awesome-incident-response](https://github.com/meirwah/awesome-incident-response) — Curated IR tooling.
- [awesome-forensics](https://github.com/cugu/awesome-forensics) — Curated forensic tooling.

<p align="right"><a href="#contents">↑ contents</a></p>

## Malware Analysis

### Sandboxes

- [CAPE](https://github.com/kevoreilly/CAPEv2) — Malware sandbox with config and payload extraction.
- [DRAKVUF Sandbox](https://github.com/CERT-Polska/drakvuf-sandbox) — Agentless, hypervisor-level sandbox.
- [Assemblyline](https://github.com/CybercentreCanada/assemblyline) — Scalable file triage and analysis pipeline.
- [Strelka](https://github.com/target/strelka) — Real-time file scanning for hunting and detection at scale.
- [ANY.RUN](https://any.run) `freemium` — Interactive online sandbox.
- [Hybrid Analysis](https://hybrid-analysis.com) — Free online sandbox and report search.
- [VirusTotal](https://www.virustotal.com) `freemium` — Multi-engine scanning, relationships and retro-hunting.

### Static triage

- [YARA](https://github.com/VirusTotal/yara) — Pattern matching for identifying and classifying malware.
- [YARA-X](https://github.com/VirusTotal/yara-x) — The Rust rewrite of YARA: faster, safer, better errors.
- [capa](https://github.com/mandiant/capa) — Identify what a program can do, mapped to ATT&CK and MBC.
- [FLOSS](https://github.com/mandiant/flare-floss) — Extract obfuscated and stack strings.
- [Detect It Easy](https://github.com/horsicq/Detect-It-Easy) — Identify packers, compilers and file types.
- [PE-bear](https://github.com/hasherezade/pe-bear) — PE file viewer and editor.
- [oletools](https://github.com/decalage2/oletools) — Analyze Office documents and macros.
- [Didier Stevens Suite](https://github.com/DidierStevens/DidierStevensSuite) — pdfid, oledump and dozens more file-analysis tools.
- [Binary Refinery](https://github.com/binref/refinery) — Command-line CyberChef for malware triage pipelines.
- [yarGen](https://github.com/Neo23x0/yarGen) — Generate YARA rules from samples while filtering goodware strings.
- [pyinstxtractor](https://github.com/extremecoders-re/pyinstxtractor) — Unpack PyInstaller executables back to their Python bytecode.

### Dynamic & behavioral

- [Sysinternals Suite](https://learn.microsoft.com/sysinternals/) — Process Monitor, Process Explorer, Autoruns, TCPView.
- [System Informer](https://github.com/winsiderss/systeminformer) — Deep process and system inspection (formerly Process Hacker).
- [PE-sieve](https://github.com/hasherezade/pe-sieve) — Detect and dump in-memory implants and hollowed processes.
- [FakeNet-NG](https://github.com/mandiant/flare-fakenet-ng) — Simulate network services for a detonating sample.
- [Speakeasy](https://github.com/mandiant/speakeasy) — Emulate Windows user and kernel mode malware.
- [HollowsHunter](https://github.com/hasherezade/hollows_hunter) — Scan every running process for implanted code, hooks and in-memory patches.

### Environments

- [FLARE-VM](https://github.com/mandiant/flare-vm) — Scripted Windows malware analysis workstation.
- [REMnux](https://remnux.org) — Linux distro for reverse engineering and malware analysis.

### Sample sources & references

- [MalwareBazaar](https://bazaar.abuse.ch) — Sample sharing for the research community.
- [Malpedia](https://malpedia.caad.fkie.fraunhofer.de) — Curated malware family encyclopedia with YARA rules.
- [MalAPI.io](https://malapi.io) — Windows APIs mapped to the malware techniques that use them.
- [awesome-malware-analysis](https://github.com/rshipp/awesome-malware-analysis) — Curated tools and resources.

<p align="right"><a href="#contents">↑ contents</a></p>

## OSINT & Threat Intel

### OSINT frameworks

- [SpiderFoot](https://github.com/smicallef/spiderfoot) — Automated OSINT collection across 200+ modules.
- [Maltego](https://www.maltego.com) `freemium` — Link analysis with transforms for hundreds of data sources.
- [Recon-ng](https://github.com/lanmaster53/recon-ng) — Modular web reconnaissance framework.
- [Photon](https://github.com/s0md3v/Photon) — Fast crawler built for OSINT extraction.
- [web-check](https://github.com/Lissy93/web-check) — All-in-one website OSINT dashboard.
- [ExifTool](https://github.com/exiftool/exiftool) — Read and write metadata in almost any file.
- [OSINT Framework](https://osintframework.com) — Tree of OSINT resources by goal.
- [Bellingcat Toolkit](https://bellingcat.gitbook.io/toolkit) — Investigators' tools with honest notes on limits.

### Internet data

- [GreyNoise](https://www.greynoise.io) `freemium` — Tells you which IPs are just background scanning noise.
- [VirusTotal](https://www.virustotal.com) `freemium` — File, URL, domain and IP reputation and relationships.
- [urlscan.io](https://urlscan.io) `freemium` — What a URL does when a browser visits it.
- [AbuseIPDB](https://www.abuseipdb.com) `freemium` — Community IP abuse reports.
- [Have I Been Pwned](https://haveibeenpwned.com) `freemium` — Breach exposure lookup for emails and domains.
- [Wayback Machine](https://web.archive.org) — Historical snapshots of the web.

### Threat intel platforms

- [MISP](https://github.com/MISP/MISP) — Threat intelligence sharing platform.
- [OpenCTI](https://github.com/OpenCTI-Platform/opencti) `freemium` — Structured threat intel knowledge base on STIX 2.
- [IntelOwl](https://github.com/intelowlproject/IntelOwl) — Enrich observables against 100+ analyzers from one API.
- [Yeti](https://github.com/yeti-platform/yeti) — Organize observables, TTPs and investigations.
- [AIL Framework](https://github.com/ail-project/ail-framework) — Analyze information leaks from pastes, forums and dark web sources.
- [Taranis AI](https://github.com/taranis-ai/taranis-ai) — OSINT gathering and situational reporting for CERT teams.
- [Mitaka](https://github.com/ninoseki/mitaka) — Browser extension that looks up a selected IP, domain, hash or URL across intel services.

### Feeds

- [abuse.ch](https://abuse.ch) — URLhaus, ThreatFox, MalwareBazaar and Feodo Tracker.
- [AlienVault OTX](https://otx.alienvault.com) — Community threat pulses.
- [Pulsedive](https://pulsedive.com) `freemium` — Community threat intelligence with enrichment.
- [FireHOL IP Lists](https://github.com/firehol/blocklist-ipsets) — Aggregated, analyzed IP blocklists.
- [IPsum](https://github.com/stamparm/ipsum) — Daily feed of bad IPs scored by how many lists they appear on.

### Vulnerability intelligence

- [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — Vulnerabilities confirmed as exploited in the wild.
- [EPSS](https://www.first.org/epss/) — Probability that a CVE will be exploited in the next 30 days.
- [NVD](https://nvd.nist.gov) — NIST's CVE database with CVSS and CPE data.
- [CVE.org](https://www.cve.org) — The authoritative CVE record.
- [OSV.dev](https://osv.dev) — Open-source vulnerability database with precise affected versions.
- [vulnx](https://github.com/projectdiscovery/vulnx) — Search CVEs by KEV, EPSS, product, age and more from the CLI (formerly cvemap).
- [OpenCVE](https://github.com/opencve/opencve) `freemium` — Subscribe to vendors and products and get alerted on new CVEs.
- [cve-search](https://github.com/cve-search/cve-search) — Local CVE database for fast offline lookups.
- [Vulnrichment](https://github.com/cisagov/vulnrichment) — CISA's SSVC, CWE and CVSS enrichment of CVE records.
- [cvelistV5](https://github.com/CVEProject/cvelistV5) — The official CVE records as JSON, updated continuously.

<p align="right"><a href="#contents">↑ contents</a></p>

## Vuln Scanning & Management

### Scanners

- [Greenbone / OpenVAS](https://www.greenbone.net) `freemium` — Open-source infrastructure vulnerability scanning.
- [Nessus](https://www.tenable.com/products/nessus) `freemium` — Widely used network scanner; Essentials is free for small ranges.
- [Nuclei](https://github.com/projectdiscovery/nuclei) — Template-based checks at scale.
- [Vuls](https://github.com/future-architect/vuls) — Agentless vulnerability scanner for Linux, FreeBSD and containers.
- [Tsunami](https://github.com/google/tsunami-security-scanner) — Google's plugin-based scanner for high-severity issues.
- [Nettacker](https://github.com/OWASP/Nettacker) — OWASP automated information gathering and vulnerability scanning.
- [Trivy / Grype](#containers--kubernetes) — Container, filesystem and dependency scanning (see Containers).

### Prioritization

- [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — Patch these first.
- [EPSS](https://www.first.org/epss/) — Exploit likelihood to rank the rest.
- [SSVC](https://www.cisa.gov/ssvc) — Decision-tree approach to vulnerability prioritization.
- [CVSS v4.0](https://www.first.org/cvss/v4.0/) — Current severity scoring specification and calculator.

### Findings management

- [DefectDojo](https://github.com/DefectDojo/django-DefectDojo) `freemium` — Aggregate, deduplicate and track findings from 200+ tools.
- [Faraday](https://github.com/infobyte/faraday) `freemium` — Collaborative vulnerability management.
- [Dependency-Track](https://github.com/DependencyTrack/dependency-track) — Continuous SBOM analysis and component risk tracking.
- [secureCodeBox](https://github.com/secureCodeBox/secureCodeBox) — Kubernetes-native orchestration of security scanners.

<p align="right"><a href="#contents">↑ contents</a></p>

## Hardening & Resilience

### Linux & servers

- [Lynis](https://github.com/CISOfy/lynis) — Unix and Linux host auditing and hardening advice.
- [DevSec Hardening](https://github.com/dev-sec/ansible-collection-hardening) — Ansible roles for OS, SSH, nginx and MySQL hardening.
- [CrowdSec](https://github.com/crowdsecurity/crowdsec) `freemium` — Collaborative intrusion prevention with shared blocklists.
- [Fail2Ban](https://github.com/fail2ban/fail2ban) — Ban hosts that produce repeated authentication failures.
- [OSSEC](https://github.com/ossec/ossec-hids) — Host intrusion detection: log analysis, file integrity and rootkit checks.
- [ClamAV](https://github.com/Cisco-Talos/clamav) — Open-source antivirus engine, most useful on mail gateways and file servers.
- [How To Secure A Linux Server](https://github.com/imthenachoman/How-To-Secure-A-Linux-Server) — A practical, evolving hardening guide.

### Windows & Active Directory

- [HardeningKitty](https://github.com/scipag/HardeningKitty) — Audit and apply Windows hardening baselines.
- [PingCastle](https://github.com/netwrix/pingcastle) `freemium` — Active Directory health check that scores risk and lists what to fix first.
- [Locksmith](https://github.com/jakehildreth/Locksmith) — Find and fix common misconfigurations in Active Directory Certificate Services.
- [Attack Surface Analyzer](https://github.com/microsoft/AttackSurfaceAnalyzer) — Diff a system before and after an install to see what security-relevant state changed.

### Firewalls

- [OPNsense](https://github.com/opnsense/core) — Open-source firewall and routing platform with IDS/IPS plugins.
- [pfSense CE](https://github.com/pfsense/pfsense) `freemium` — Long-running FreeBSD-based firewall distribution.

### Backup & recovery

- [restic](https://github.com/restic/restic) — Fast, encrypted, deduplicated backups to almost any storage.
- [BorgBackup](https://github.com/borgbackup/borg) — Deduplicating archiver with authenticated encryption.
- [Kopia](https://github.com/kopia/kopia) — Encrypted snapshots with a GUI and policy-based retention.
- [rclone](https://github.com/rclone/rclone) — Sync to dozens of storage providers, with optional client-side encryption.
- [Velero](https://github.com/velero-io/velero) — Back up and restore Kubernetes resources and volumes.

### Baselines & guidance

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Consensus configuration baselines for almost everything.
- [CISA #StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide) — Prevention best practices and a response checklist.
- [No More Ransom](https://www.nomoreransom.org) — Free decryptors and advice from law enforcement and security vendors.
- [awesome-security-hardening](https://github.com/decalage2/awesome-security-hardening) — Hardening guides, checklists and tools by platform.

<p align="right"><a href="#contents">↑ contents</a></p>

---

<a id="build"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/group-build-dark.svg">
  <img alt="Build. Ship it secure. Code, identity, pipelines, cloud, containers and AI systems." src="assets/group-build-light.svg" width="100%">
</picture>

[AppSec & Code Scanning](#appsec--code-scanning) · [Secrets Detection](#secrets-detection) · [Identity & Access](#identity--access) · [Cryptography & PKI](#cryptography--pki) · [IaC, SBOM & Supply Chain](#iac-sbom--supply-chain) · [Cloud Security](#cloud-security) · [Containers & Kubernetes](#containers--kubernetes) · [AI & LLM Security](#ai--llm-security)

## AppSec & Code Scanning

### Static analysis (SAST)

- [Semgrep](https://github.com/semgrep/semgrep) `freemium` — Fast pattern-based code scanning with rules that look like the code they match.
- [Opengrep](https://github.com/opengrep/opengrep) — Community fork of the Semgrep engine under LGPL.
- [CodeQL](https://github.com/github/codeql) `freemium` — Query code as data; free for open source and research.
- [SonarQube Community](https://github.com/SonarSource/sonarqube) `freemium` — Code quality and security analysis for 20+ languages.
- [Joern](https://github.com/joernio/joern) — Code property graphs for deep vulnerability research.
- [Bearer](https://github.com/Bearer/bearer) — SAST focused on data flows and sensitive data exposure.
- [Bandit](https://github.com/PyCQA/bandit) — Python security linter.
- [gosec](https://github.com/securego/gosec) — Go security checker.
- [Brakeman](https://github.com/presidentbeef/brakeman) — Rails static analysis.
- [Find Security Bugs](https://github.com/find-sec-bugs/find-sec-bugs) — SpotBugs plugin for Java and Kotlin security audits.
- [eslint-plugin-security](https://github.com/eslint-community/eslint-plugin-security) — Security rules for Node.js code.
- [DevSkim](https://github.com/microsoft/DevSkim) — IDE-first security linting from Microsoft.
- [weggli](https://github.com/weggli-rs/weggli) — Semantic search for C and C++ bug patterns.
- [PMD](https://github.com/pmd/pmd) — Source code analyzer for Java, Apex and a dozen other languages.

### Dynamic testing (DAST)

- [ZAP](https://www.zaproxy.org) — Baseline and full scans in CI through the automation framework.
- [Nuclei](https://github.com/projectdiscovery/nuclei) — Write a template once, run it against every build.
- [Schemathesis](https://github.com/schemathesis/schemathesis) — Schema-driven API testing that fits in a pipeline.

### Threat modeling

- [OWASP Threat Dragon](https://github.com/OWASP/threat-dragon) — Diagram-based threat modeling with rule-driven threat suggestions.
- [pytm](https://github.com/OWASP/pytm) — Threat models as Python code.
- [Threagile](https://github.com/Threagile/threagile) — Agile threat modeling from a YAML description of the architecture.
- [Microsoft Threat Modeling Tool](https://learn.microsoft.com/azure/security/develop/threat-modeling-tool) — STRIDE-based modeling for data flow diagrams.
- [Threat Modeling Manifesto](https://www.threatmodelingmanifesto.org) — Values and principles; read it before picking a tool.

### WAF & runtime protection

- [OWASP CRS](https://github.com/coreruleset/coreruleset) — The standard generic attack detection rule set.
- [Coraza](https://github.com/corazawaf/coraza) — Modern Go WAF engine compatible with CRS.
- [ModSecurity](https://github.com/owasp-modsecurity/ModSecurity) — The original open WAF engine, now an OWASP project.
- [BunkerWeb](https://github.com/bunkerity/bunkerweb) `freemium` — NGINX-based WAF that is secure by default.

### Standards & guidance

- [OWASP Top 10:2025](https://top10.owasp.org) — Awareness baseline for web application risk.
- [OWASP ASVS 5.0](https://github.com/OWASP/ASVS) — Verification requirements you can actually test against.
- [OWASP SAMM](https://owaspsamm.org) — Maturity model for building a software security program.
- [OWASP Cheat Sheet Series](https://github.com/OWASP/CheatSheetSeries) — Short, practical guidance per topic.
- [CWE Top 25](https://cwe.mitre.org/top25/) — The most dangerous software weaknesses, ranked by real-world data.
- [NIST SSDF (SP 800-218)](https://csrc.nist.gov/pubs/sp/800/218/final) — Secure software development framework.
- [MDN HTTP Observatory](https://developer.mozilla.org/en-US/observatory) — Score a site's security headers and get fixes.
- [CSP Evaluator](https://csp-evaluator.withgoogle.com) — Check whether a Content Security Policy can be bypassed.
- [CISA Secure by Design](https://www.cisa.gov/resources-tools/resources/secure-by-design) — What vendors are being asked to build in by default, with concrete pledges.

<p align="right"><a href="#contents">↑ contents</a></p>

## Secrets Detection

### Scanners

- [TruffleHog](https://github.com/trufflesecurity/trufflehog) `freemium` — Finds secrets in git, filesystems, buckets and chat, and verifies them live.
- [Gitleaks](https://github.com/gitleaks/gitleaks) — Fast regex and entropy scanning for git repos and pipelines.
- [Betterleaks](https://github.com/betterleaks/betterleaks) — Newer Gitleaks-style scanner built for speed and broader sources.
- [Kingfisher](https://github.com/mongodb/kingfisher) — MongoDB's Rust secret scanner with live validation.
- [Titus](https://github.com/praetorian-inc/titus) — High-performance scanner with credential validation; replaces the archived Nosey Parker.
- [detect-secrets](https://github.com/Yelp/detect-secrets) — Baseline-driven scanner designed for pre-commit in large codebases.
- [git-secrets](https://github.com/awslabs/git-secrets) — Blocks commits that contain AWS credentials and custom patterns.
- [ggshield](https://github.com/GitGuardian/ggshield) `freemium` — GitGuardian's CLI with 500+ detectors.
- [secretlint](https://github.com/secretlint/secretlint) — Pluggable linter for secrets in files.
- [Talisman](https://github.com/thoughtworks/talisman) — Pre-commit and pre-push hook that stops secrets leaving a laptop.
- [GitHub secret scanning](https://docs.github.com/en/code-security/concepts/secret-security/secret-scanning) `freemium` — Push protection and partner alerts; free on public repos.

### Storing them properly

- [OpenBao](https://github.com/openbao/openbao) — Community fork of Vault under the Linux Foundation.
- [HashiCorp Vault](https://github.com/hashicorp/vault) `freemium` — Secrets management, dynamic credentials and encryption as a service.
- [SOPS](https://github.com/getsops/sops) — Encrypt values inside YAML, JSON and env files with KMS, age or PGP.
- [Infisical](https://github.com/Infisical/infisical) `freemium` — Open-source secrets platform with rotation and syncing.

<p align="right"><a href="#contents">↑ contents</a></p>

## Identity & Access

### Identity providers & SSO

- [Keycloak](https://github.com/keycloak/keycloak) — Open-source identity and access management: SSO, OIDC, SAML and federation.
- [authentik](https://github.com/goauthentik/authentik) `freemium` — Identity provider with flexible login flows; popular for self-hosting.
- [Authelia](https://github.com/authelia/authelia) — Lightweight SSO and MFA portal that sits in front of a reverse proxy.
- [ZITADEL](https://github.com/zitadel/zitadel) `freemium` — Multi-tenant identity platform with passkeys and an audit trail built in.
- [Ory Kratos](https://github.com/ory/kratos) — Headless identity and user management API.
- [Ory Hydra](https://github.com/ory/hydra) — OAuth 2.0 and OpenID Connect server.
- [Dex](https://github.com/dexidp/dex) — OIDC provider that federates to LDAP, SAML and upstream identity providers.
- [privacyIDEA](https://github.com/privacyidea/privacyidea) — Multi-factor authentication server for TOTP, WebAuthn, hardware tokens and more.

### Authorization

- [Open Policy Agent](https://github.com/open-policy-agent/opa) — General-purpose policy engine; decisions as code, decoupled from services.
- [OpenFGA](https://github.com/openfga/openfga) — Relationship-based access control modeled on Google Zanzibar.
- [SpiceDB](https://github.com/authzed/spicedb) — Zanzibar-style permissions database.
- [Cedar](https://github.com/cedar-policy/cedar) — Policy language and engine for fine-grained authorization.
- [Casbin](https://github.com/apache/casbin) — Authorization library supporting ACL, RBAC and ABAC models in many languages.

### Zero-trust access

- [Teleport](https://github.com/gravitational/teleport) `freemium` — Certificate-based access to servers, Kubernetes, databases and apps, with session recording.
- [Pomerium](https://github.com/pomerium/pomerium) `freemium` — Identity-aware access proxy.
- [oauth2-proxy](https://github.com/oauth2-proxy/oauth2-proxy) — Put an OIDC login in front of any internal app.
- [Tailscale](https://github.com/tailscale/tailscale) `freemium` — WireGuard-based mesh VPN with identity-based access rules.
- [Headscale](https://github.com/juanfont/headscale) — Self-hosted implementation of the Tailscale control server.
- [NetBird](https://github.com/netbirdio/netbird) `freemium` — WireGuard overlay network with SSO, MFA and access policies.
- [Nebula](https://github.com/slackhq/nebula) — Certificate-based overlay network.
- [OpenZiti](https://github.com/openziti/ziti) — Zero-trust networking you can embed in applications.
- [WireGuard](https://www.wireguard.com) — The small, modern VPN protocol most of the above build on.
- [SPIRE](https://github.com/spiffe/spire) — SPIFFE workload identity: short-lived cryptographic identities for services.

### Standards & guidance

- [NIST SP 800-63-4](https://pages.nist.gov/800-63-4/) — Digital identity guidelines: proofing, authentication and federation.
- [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final) — Zero Trust Architecture.
- [CISA Zero Trust Maturity Model](https://www.cisa.gov/zero-trust-maturity-model) — A staged path across identity, devices, networks, applications and data.
- [RFC 9700](https://datatracker.ietf.org/doc/html/rfc9700) — OAuth 2.0 security best current practice: what to do and what to stop doing.
- [passkeys.dev](https://passkeys.dev) — Implementation guidance for passkeys and WebAuthn.
- [Passkeys Directory](https://passkeys.directory) — Which sites and apps support passkeys.

<p align="right"><a href="#contents">↑ contents</a></p>

## Cryptography & PKI

### Libraries & tools

- [OpenSSL](https://github.com/openssl/openssl) — The TLS and crypto toolkit installed almost everywhere; learn `s_client` and `x509`.
- [libsodium](https://github.com/jedisct1/libsodium) — Modern, hard-to-misuse cryptography library.
- [pyca/cryptography](https://github.com/pyca/cryptography) — The standard Python cryptography package.
- [age](https://github.com/FiloSottile/age) — Simple, modern file encryption with small explicit keys.
- [minisign](https://github.com/jedisct1/minisign) — Dead-simple signing and verification of files.
- [GnuPG](https://gnupg.org) — The OpenPGP implementation behind package signing and encrypted mail.
- [liboqs](https://github.com/open-quantum-safe/liboqs) — C library of post-quantum algorithms from Open Quantum Safe.

### Certificates & PKI

- [Let's Encrypt](https://letsencrypt.org) — Free, automated certificate authority.
- [Certbot](https://github.com/certbot/certbot) — The EFF's ACME client.
- [acme.sh](https://github.com/acmesh-official/acme.sh) — ACME client in pure shell.
- [cert-manager](https://github.com/cert-manager/cert-manager) — Issue and renew certificates automatically in Kubernetes.
- [step-ca](https://github.com/smallstep/certificates) — Private online CA with ACME, for internal TLS and SSH certificates.
- [step CLI](https://github.com/smallstep/cli) — Swiss-army knife for certificates, keys and tokens.
- [CFSSL](https://github.com/cloudflare/cfssl) — Cloudflare's PKI toolkit.

### Testing TLS

- [testssl.sh](https://github.com/testssl/testssl.sh) — TLS configuration and vulnerability checks from the shell.
- [SSL Labs Server Test](https://www.ssllabs.com/ssltest/) — Grade the TLS configuration of a public server.
- [badssl.com](https://badssl.com) — Deliberately broken TLS endpoints for testing how clients react.
- [Ciphersuite Info](https://ciphersuite.info) — Look up any TLS cipher suite and whether it is still safe.
- [Wycheproof](https://github.com/C2SP/wycheproof) — Test vectors that catch known cryptographic implementation bugs.

### Learning

- [The Illustrated TLS 1.3 Connection](https://tls13.xargs.org) — Every byte of a handshake, explained.
- [Crypto 101](https://www.crypto101.io) — Free introductory book for programmers.
- [A Graduate Course in Applied Cryptography](https://toc.cryptobook.us) — Boneh and Shoup's free textbook.
- [NIST Post-Quantum Cryptography](https://csrc.nist.gov/projects/post-quantum-cryptography) — The standardization project behind ML-KEM, ML-DSA and SLH-DSA.

<p align="right"><a href="#contents">↑ contents</a></p>

## IaC, SBOM & Supply Chain

### IaC scanning

- [Checkov](https://github.com/bridgecrewio/checkov) — Misconfiguration scanning for Terraform, CloudFormation, Kubernetes, Helm and more.
- [Trivy](https://github.com/aquasecurity/trivy) — Also scans IaC; it absorbed tfsec, so use this instead.
- [KICS](https://github.com/Checkmarx/kics) — Checkmarx's IaC scanner with a very wide platform list.
- [TFLint](https://github.com/terraform-linters/tflint) — Pluggable Terraform linter.
- [CloudFormation Guard](https://github.com/aws-cloudformation/cloudformation-guard) — Policy-as-code validation for CloudFormation and other JSON/YAML.

### Dependency scanning (SCA)

- [OSV-Scanner](https://github.com/google/osv-scanner) — Google's scanner backed by the OSV database.
- [Dependency-Check](https://github.com/dependency-check/DependencyCheck) — OWASP's long-standing SCA tool for Java, .NET and others.
- [Grype](https://github.com/anchore/grype) — Vulnerability scanner for images, filesystems and SBOMs.
- [Renovate](https://github.com/renovatebot/renovate) — Automated dependency update PRs across every ecosystem.
- [Dependabot](https://docs.github.com/en/code-security/tutorials/secure-your-dependencies/dependabot-quickstart) — GitHub-native dependency alerts and updates.
- [pip-audit](https://github.com/pypa/pip-audit) — Audit Python environments.
- [govulncheck](https://github.com/golang/vuln) — Go vulnerability checks that only report reachable code.
- [cargo-audit](https://github.com/rustsec/rustsec) — Audit Rust crates against the RustSec database.
- [Retire.js](https://github.com/RetireJS/retire.js) — Detect JavaScript libraries with known vulnerabilities.
- [Snyk CLI](https://github.com/snyk/cli) `freemium` — SCA, container and IaC testing with a free tier.

### Malicious packages

- [GuardDog](https://github.com/DataDog/guarddog) — Heuristics for spotting malicious PyPI, npm and Go packages.
- [Supply-Chain Firewall](https://github.com/DataDog/supply-chain-firewall) — Blocks installs of known-malicious packages at the CLI.
- [Safe Chain](https://github.com/AikidoSec/safe-chain) — Wraps npm, yarn and pnpm to stop malware before install.
- [vet](https://github.com/safedep/vet) — Policy-driven vetting of open-source dependencies.
- [npq](https://github.com/lirantal/npq) — Audit npm packages before you install them.
- [malcontent](https://github.com/chainguard-dev/malcontent) — Detect supply-chain compromises by diffing program capabilities.
- [OpenSSF Package Analysis](https://github.com/ossf/package-analysis) — Behavioral analysis of packages in open-source registries.

### SBOM

- [Syft](https://github.com/anchore/syft) — Generate SBOMs from images and filesystems (SPDX, CycloneDX).
- [cdxgen](https://github.com/cdxgen/cdxgen) — CycloneDX SBOM generator covering most languages.
- [CycloneDX CLI](https://github.com/CycloneDX/cyclonedx-cli) — Convert, merge, diff and validate SBOMs.
- [sbom-tool](https://github.com/microsoft/sbom-tool) — Microsoft's SPDX SBOM generator.
- [GUAC](https://github.com/guacsec/guac) — Aggregate SBOMs, attestations and vulnerability data into a queryable graph.
- [ScanCode Toolkit](https://github.com/aboutcode-org/scancode-toolkit) — Detect licenses, copyrights and package metadata for compliance and SBOM work.

### Signing & provenance

- [Cosign](https://github.com/sigstore/cosign) — Sign and verify container images and artifacts, keyless by default.
- [SLSA](https://slsa.dev) — Supply-chain Levels for Software Artifacts: the provenance framework.
- [in-toto](https://github.com/in-toto/in-toto) — Attest and verify every step of a software supply chain.
- [OpenSSF Scorecard](https://github.com/ossf/scorecard) — Automated security health checks for open-source projects.

### CI/CD hardening

- [zizmor](https://github.com/zizmorcore/zizmor) — Static analysis for GitHub Actions workflows.
- [poutine](https://github.com/boostsecurityio/poutine) — Finds misconfigurations in build pipelines across CI systems.
- [actionlint](https://github.com/rhysd/actionlint) — Linter for GitHub Actions workflow files.
- [Harden-Runner](https://github.com/step-security/harden-runner) `freemium` — Egress control and runtime monitoring for CI runners.
- [Legitify](https://github.com/Legit-Labs/legitify) — Detect insecure GitHub and GitLab organization settings.
- [OWASP Top 10 CI/CD Security Risks](https://owasp.org/projects/top-10-cicd-security-risks) — The reference list of pipeline risks.

<p align="right"><a href="#contents">↑ contents</a></p>

## Cloud Security

### Posture & inventory

- [Prowler](https://github.com/prowler-cloud/prowler) `freemium` — Security and compliance checks for AWS, Azure, GCP, Kubernetes and Microsoft 365.
- [Steampipe](https://github.com/turbot/steampipe) — Query cloud APIs with SQL.
- [Powerpipe](https://github.com/turbot/powerpipe) — Compliance benchmarks and dashboards on top of Steampipe.
- [Cartography](https://github.com/cartography-cncf/cartography) — Graph your cloud assets and the relationships between them.
- [Cloud Custodian](https://github.com/cloud-custodian/cloud-custodian) — Rules engine for cloud governance and automated remediation.
- [CloudSploit](https://github.com/aquasecurity/cloudsploit) — Cloud configuration checks from Aqua.
- [CloudQuery](https://github.com/cloudquery/cloudquery) `freemium` — Sync cloud inventory into a database for querying.
- [ScoutSuite](https://github.com/nccgroup/ScoutSuite) — Multi-cloud point-in-time audit (development has slowed).

### IAM analysis

- [Cloudsplaining](https://github.com/salesforce/cloudsplaining) — Report least-privilege violations in AWS IAM.
- [Parliament](https://github.com/duo-labs/parliament) — AWS IAM policy linter.
- [Policy Sentry](https://github.com/salesforce/policy_sentry) — Generate least-privilege IAM policies.
- [PMapper](https://github.com/nccgroup/PMapper) — Model AWS IAM as a graph to see which principals can escalate their own privileges.

### Microsoft 365 & Entra ID

- [Maester](https://github.com/maester365/maester) — Test automation framework for Microsoft 365 and Entra security configuration.
- [ScubaGear](https://github.com/cisagov/ScubaGear) — CISA's M365 baseline conformance assessment.
- [Monkey365](https://github.com/silverhack/monkey365) — Security configuration reviews for Microsoft 365, Azure and Entra ID.

### Practice labs

- [CloudGoat](https://github.com/RhinoSecurityLabs/cloudgoat) — Vulnerable-by-design AWS scenarios.
- [IAM Vulnerable](https://github.com/BishopFox/iam-vulnerable) — Terraform lab of AWS IAM privilege escalation paths.
- [EntraGoat](https://github.com/semperis/EntraGoat) — Deliberately vulnerable Entra ID environment.
- [TerraGoat](https://github.com/bridgecrewio/terragoat) — Vulnerable Terraform for testing IaC scanners.
- [flAWS](http://flaws.cloud) — The classic AWS misconfiguration challenge, with a second round at [flaws2.cloud](http://flaws2.cloud).
- [Pwned Labs](https://pwnedlabs.io) `freemium` — Hands-on cloud security labs for AWS, Azure and GCP.

### References

- [Cloud Threat Landscape](https://threats.wiz.io) — Wiz's database of cloud incidents, actors and techniques.
- [CloudSecDocs](https://cloudsecdocs.com) — Practitioner notes on cloud and container security.
- [my-arsenal-of-aws-security-tools](https://github.com/toniblyx/my-arsenal-of-aws-security-tools) — Long-running list of AWS security tooling.

<p align="right"><a href="#contents">↑ contents</a></p>

## Containers & Kubernetes

### Images & manifests

- [Trivy](https://github.com/aquasecurity/trivy) — Scans images, filesystems, repos, IaC and clusters for vulnerabilities, misconfigurations and secrets.
- [Grype](https://github.com/anchore/grype) — Vulnerability scanning for images and SBOMs.
- [Syft](https://github.com/anchore/syft) — SBOM generation for images.
- [Clair](https://github.com/quay/clair) — Static vulnerability analysis for container registries.
- [Dockle](https://github.com/goodwithtech/dockle) — Container image linter for best practices.
- [Hadolint](https://github.com/hadolint/hadolint) — Dockerfile linter.
- [Dive](https://github.com/wagoodman/dive) — Inspect image layers and find what leaked into them.
- [Docker Bench for Security](https://github.com/docker/docker-bench-security) — CIS Docker Benchmark checks.
- [KubeLinter](https://github.com/stackrox/kube-linter) — Static analysis for Kubernetes YAML and Helm charts.
- [kubesec](https://github.com/controlplaneio/kubesec) — Risk scoring for Kubernetes resources.

### Cluster posture

- [kube-bench](https://github.com/aquasecurity/kube-bench) — CIS Kubernetes Benchmark checks.
- [Kubescape](https://github.com/kubescape/kubescape) — Posture, compliance and vulnerability scanning for clusters.
- [Trivy Operator](https://github.com/aquasecurity/trivy-operator) — Continuous in-cluster scanning with results as CRDs.
- [Polaris](https://github.com/FairwindsOps/polaris) — Validates workloads against configuration best practices.
- [Popeye](https://github.com/derailed/popeye) — Cluster sanitizer that reports misconfigured resources.
- [KubeHound](https://github.com/DataDog/KubeHound) — Attack-path graphing for Kubernetes clusters.
- [rbac-tool](https://github.com/alcideio/rbac-tool) — Visualize and analyze Kubernetes RBAC.

### Runtime

- [Falco](https://github.com/falcosecurity/falco) — Runtime threat detection from kernel events.
- [Tetragon](https://github.com/cilium/tetragon) — eBPF-based observability and runtime enforcement.
- [Tracee](https://github.com/aquasecurity/tracee) — eBPF runtime security and forensics.
- [KubeArmor](https://github.com/kubearmor/KubeArmor) — Runtime enforcement using LSMs.
- [NeuVector](https://github.com/neuvector/neuvector) — Full-lifecycle container security platform.
- [StackRox](https://github.com/stackrox/stackrox) — Kubernetes security platform (upstream of Red Hat ACS).
- [gVisor](https://github.com/gvisor/gvisor) — Application kernel that sandboxes containers.

### Policy & admission

- [Kyverno](https://github.com/kyverno/kyverno) — Kubernetes-native policy engine.
- [OPA Gatekeeper](https://github.com/open-policy-agent/gatekeeper) — Admission control with Rego policies.

### Practice & references

- [Kubernetes Goat](https://github.com/madhuakula/kubernetes-goat) — Vulnerable-by-design cluster for learning.
- [OWASP Kubernetes Top 10](https://kubernetes-top10.owasp.org) — The main risk categories for clusters.
- [awesome-k8s-security](https://github.com/magnologan/awesome-k8s-security) — Curated Kubernetes security resources.

<p align="right"><a href="#contents">↑ contents</a></p>

## AI & LLM Security

### Frameworks & standards

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) — The reference risk list for applications built on LLMs.
- [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) — Risks specific to autonomous, tool-using agents (2026).
- [OWASP AI Testing Guide](https://github.com/OWASP/www-project-ai-testing-guide) — Methodology for testing AI systems.
- [OWASP AI Exchange](https://owaspai.org) — Broad reference on AI threats and controls.
- [MITRE ATLAS](https://atlas.mitre.org) — ATT&CK-style knowledge base of adversary tactics against AI systems.
- [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) — Risk management framework with a generative AI profile.
- [Google SAIF](https://saif.google) — Secure AI Framework with a risk map and controls.

### Red teaming & evaluation

- [garak](https://github.com/NVIDIA/garak) — LLM vulnerability scanner with probes for jailbreaks, injection, leakage and more.
- [PyRIT](https://github.com/microsoft/PyRIT) — Microsoft's framework for automating AI red teaming.
- [promptfoo](https://github.com/promptfoo/promptfoo) `freemium` — Test and red-team prompts, agents and RAG pipelines in CI.
- [Giskard](https://github.com/Giskard-AI/giskard-oss) `freemium` — Evaluation and vulnerability scanning for LLM agents.
- [DeepTeam](https://github.com/confident-ai/deepteam) — Red-teaming framework with 40+ vulnerability types.
- [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai) — UK AI Security Institute's framework for model evaluations.
- [Agentic Security](https://github.com/msoedov/agentic_security) — Vulnerability scanner for agent workflows and LLMs.
- [Agentic Radar](https://github.com/splx-ai/agentic-radar) — Maps agentic workflows and flags known weaknesses.
- [AgentDojo](https://github.com/ethz-spylab/agentdojo) — Benchmark for prompt injection attacks and defenses in agents.
- [Purple Llama](https://github.com/meta-llama/PurpleLlama) — Meta's CyberSecEval benchmarks plus Llama Guard, Prompt Guard and LlamaFirewall.
- [Adversarial Robustness Toolbox](https://github.com/Trusted-AI/adversarial-robustness-toolbox) — Evasion, poisoning, extraction and inference attacks and defenses for classic ML.

### Guardrails & isolation

- [NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) — Programmable rails for LLM conversations and tool use.
- [Guardrails AI](https://github.com/guardrails-ai/guardrails) `freemium` — Input and output validation with a hub of validators.
- [Presidio](https://github.com/data-privacy-stack/presidio) — Detect and redact PII before it reaches a model (originally from Microsoft).
- [sandbox-runtime](https://github.com/anthropics/sandbox-runtime) — OS-level filesystem and network sandboxing for agents and MCP servers.
- [agentgateway](https://github.com/agentgateway/agentgateway) — Policy-enforcing proxy for agent-to-tool and agent-to-agent traffic.
- [ToolHive](https://github.com/stacklok/toolhive) — Run MCP servers in isolated containers with least-privilege permissions.

### Model supply chain

- [ModelScan](https://github.com/protectai/modelscan) — Scan model files for unsafe code.
- [Fickling](https://github.com/trailofbits/fickling) — Analyze and detect malicious Python pickle files.
- [safetensors](https://github.com/safetensors/safetensors) — Tensor format that cannot execute code on load.
- [Model Signing](https://github.com/sigstore/model-transparency) — Sign and verify ML models with Sigstore.

### Agents & MCP

- [Agent Scan](https://github.com/snyk/agent-scan) — Scan agents, MCP servers and skills for prompt injection and tool poisoning (formerly mcp-scan).
- [MCP Scanner](https://github.com/cisco-ai-defense/mcp-scanner) — Cisco's scanner for MCP server threats.
- [Skill Scanner](https://github.com/cisco-ai-defense/skill-scanner) — Static and behavioral analysis of agent skills.
- [awesome-mcp-security](https://github.com/Puliczek/awesome-mcp-security) — Running list of MCP vulnerabilities and defenses.

### AI in the security workflow

- [claude-code-security-review](https://github.com/anthropics/claude-code-security-review) — GitHub Action that reviews pull requests for security issues.
- [Trail of Bits Skills](https://github.com/trailofbits/skills) — Agent skills for audits, variant analysis and secure development.
- [GhidraMCP](https://github.com/LaurieWired/GhidraMCP) — Let an LLM drive Ghidra for reverse engineering.
- [ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp) — MCP server for IDA Pro.
- [Buttercup](https://github.com/trailofbits/buttercup) — Trail of Bits' AIxCC system that finds and patches bugs automatically.

### Practice

- [Gandalf](https://gandalf.lakera.ai) — Lakera's prompt injection games, from the original Gandalf to Agent Breaker.
- [AI Red Teaming Playground Labs](https://github.com/microsoft/AI-Red-Teaming-Playground-Labs) — Microsoft's challenge set from its red-teaming course.
- [Damn Vulnerable MCP Server](https://github.com/harishsg993010/damn-vulnerable-MCP-server) — Deliberately vulnerable MCP implementation.
- [Web LLM attacks](https://portswigger.net/web-security/llm-attacks) — PortSwigger Academy labs on LLM-integrated web apps.

### Reading

- [Simon Willison on prompt injection](https://simonwillison.net/tags/prompt-injection/) — The longest-running, clearest coverage of the problem.
- [Embrace The Red](https://embracethered.com/blog/) — Johann Rehberger's research on real-world AI product exploits.
- [prompt-injection-defenses](https://github.com/tldrsec/prompt-injection-defenses) — Every practical defense, cataloged.
- [awesome-ai-security](https://github.com/ottosulin/awesome-ai-security) — Curated AI security resources.

<p align="right"><a href="#contents">↑ contents</a></p>

---

<a id="specialist"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/group-specialist-dark.svg">
  <img alt="Specialist. Go deep. Mobile, binaries and bug discovery." src="assets/group-specialist-light.svg" width="100%">
</picture>

[Mobile Security](#mobile-security) · [Reverse Engineering & Binary](#reverse-engineering--binary) · [Fuzzing](#fuzzing)

## Mobile Security

### Analysis

- [MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF) — Automated static and dynamic analysis for Android and iOS apps.
- [jadx](https://github.com/skylot/jadx) — Dex to Java decompiler with a GUI.
- [Apktool](https://github.com/iBotPeaches/Apktool) — Decode, modify and rebuild APKs.
- [Androguard](https://github.com/androguard/androguard) — Python toolkit for analyzing Android apps.
- [APKiD](https://github.com/rednaga/APKiD) — Identify packers, obfuscators and compilers in APKs.
- [APKLeaks](https://github.com/dwisiswant0/apkleaks) — Scan APKs for URIs, endpoints and secrets.
- [Bytecode Viewer](https://github.com/Konloch/bytecode-viewer) — Several Java and Android decompilers behind one GUI.
- [Quark Engine](https://github.com/ev-flow/quark-engine) — Android malware scoring by behavior.
- [blutter](https://github.com/worawit/blutter) — Reverse engineering tool for Flutter apps on Android.
- [reFlutter](https://github.com/Impact-I/reFlutter) — Framework for analyzing Flutter apps and their traffic.

### Instrumentation

- [Frida](https://github.com/frida/frida) — Dynamic instrumentation toolkit for every platform.
- [Objection](https://github.com/sensepost/objection) — Runtime mobile exploration built on Frida.
- [r2frida](https://github.com/nowsecure/r2frida) — Radare2 and Frida joined together.
- [Medusa](https://github.com/Ch0pin/medusa) — Modular Frida framework for Android and iOS analysis.
- [drozer](https://github.com/ReversecLabs/drozer) — Android attack-surface assessment.
- [HTTP Toolkit](https://github.com/httptoolkit/httptoolkit) `freemium` — One-click HTTPS interception for Android apps.
- [scrcpy](https://github.com/Genymobile/scrcpy) — Mirror and control an Android device from the desktop.
- [Android Studio](https://developer.android.com/studio) — Official toolchain and emulator; use Xcode for the iOS equivalent.
- [frida-interception-and-unpinning](https://github.com/httptoolkit/frida-interception-and-unpinning) — Frida scripts for inspecting HTTPS traffic from Android and iOS apps under test.

### Standards & practice

- [OWASP MASTG](https://github.com/OWASP/mastg) — Mobile Application Security Testing Guide.
- [OWASP MASVS](https://github.com/OWASP/masvs) — Mobile Application Security Verification Standard.
- [OVAA](https://github.com/oversecured/ovaa) — Oversecured Vulnerable Android App.
- [AndroGoat](https://github.com/satishpatnayak/AndroGoat) — Vulnerable Kotlin Android app.

<p align="right"><a href="#contents">↑ contents</a></p>

## Reverse Engineering & Binary

### Disassemblers & decompilers

- [Ghidra](https://github.com/NationalSecurityAgency/ghidra) — Full reverse engineering suite with a strong decompiler.
- [IDA Pro](https://hex-rays.com/ida-pro) `paid` — Industry-standard disassembler and debugger; IDA Free covers x86/x64.
- [Binary Ninja](https://binary.ninja) `freemium` — Fast, scriptable reversing with clean intermediate languages.
- [radare2](https://github.com/radareorg/radare2) — Command-line reverse engineering framework.
- [Cutter](https://github.com/rizinorg/cutter) — Qt GUI for the Rizin engine with the Ghidra decompiler built in.
- [dnSpyEx](https://github.com/dnSpyEx/dnSpy) — .NET debugger and assembly editor (maintained fork).
- [ILSpy](https://github.com/icsharpcode/ILSpy) — .NET decompiler.
- [Recaf](https://github.com/Col-E/Recaf) — Modern Java bytecode editor.
- [Decompiler Explorer](https://dogbolt.org) — Compare the output of many decompilers side by side.
- [Compiler Explorer](https://godbolt.org) — See what compilers do with your source.
- [Rizin](https://github.com/rizinorg/rizin) — Fork of radare2 focused on usability and stability; the engine behind Cutter.

### Debuggers

- [x64dbg](https://github.com/x64dbg/x64dbg) — Open-source Windows user-mode debugger.
- [pwndbg](https://github.com/pwndbg/pwndbg) — GDB and LLDB plugin that makes low-level debugging bearable.
- [GEF](https://github.com/hugsy/gef) — Single-file GDB enhancement.
- [rr](https://github.com/rr-debugger/rr) — Record and replay debugging for Linux.
- [WinDbg](https://learn.microsoft.com/windows-hardware/drivers/debugger/) — Microsoft's kernel and user-mode debugger with time travel.
- [edb](https://github.com/eteran/edb-debugger) — Graphical debugger for Linux binaries, in the spirit of OllyDbg.
- [ret-sync](https://github.com/bootleg/ret-sync) — Keep a debugger and a disassembler pointed at the same address.

### Analysis frameworks

- [angr](https://github.com/angr/angr) — Binary analysis platform with symbolic execution.
- [Qiling](https://github.com/qilingframework/qiling) — Cross-platform binary emulation framework.
- [Unicorn](https://github.com/unicorn-engine/unicorn) — CPU emulator framework.
- [Capstone](https://github.com/capstone-engine/capstone) — Disassembly framework for many architectures.
- [LIEF](https://github.com/lief-project/LIEF) — Parse and modify ELF, PE and Mach-O files.
- [pwntools](https://github.com/Gallopsled/pwntools) — CTF and binary analysis library for Python.
- [checksec](https://github.com/slimm609/checksec) — Report which hardening features a binary uses.
- [Triton](https://github.com/JonathanSalwan/Triton) — Dynamic binary analysis library with symbolic execution and taint tracking.
- [miasm](https://github.com/cea-sec/miasm) — Reverse engineering framework with its own IR, emulation and symbolic execution.
- [Keystone](https://github.com/keystone-engine/keystone) — Assembler framework; the counterpart to Capstone.

### Diffing & identification

- [BinDiff](https://github.com/google/bindiff) — Compare binaries to find changed and similar functions.
- [Diaphora](https://github.com/joxeankoret/diaphora) — Program diffing for IDA.
- [ghidriff](https://github.com/clearbluejar/ghidriff) — Command-line patch diffing on Ghidra.
- [fnprint](https://github.com/1rhino2/fnprint) — Behavioral function fingerprinting: names functions in stripped ELF binaries by microexecution.

### Files & firmware

- [ImHex](https://github.com/WerWolv/ImHex) — Hex editor with a pattern language for reverse engineers.
- [binwalk](https://github.com/ReFirmLabs/binwalk) — Identify and extract embedded files from firmware.
- [unblob](https://github.com/onekey-sec/unblob) — Accurate extraction of 30+ archive, compression and filesystem formats.
- [EMBA](https://github.com/e-m-b-a/emba) — Firmware security analyzer that extracts, emulates and reports.

<p align="right"><a href="#contents">↑ contents</a></p>

## Fuzzing

### Coverage-guided

- [AFL++](https://github.com/AFLplusplus/AFLplusplus) — The community-maintained AFL with every modern improvement.
- [LibAFL](https://github.com/AFLplusplus/LibAFL) — Rust library for building custom fuzzers.
- [libFuzzer](https://llvm.org/docs/LibFuzzer.html) — In-process fuzzing in LLVM (maintenance mode, still everywhere).
- [Honggfuzz](https://github.com/google/honggfuzz) — Multi-process fuzzer with hardware-based feedback.
- [FuzzTest](https://github.com/google/fuzztest) — Property-based fuzz tests for C++ in the style of unit tests.
- [WinAFL](https://github.com/googleprojectzero/winafl) — AFL for Windows binaries.
- [Sanitizers](https://github.com/google/sanitizers) — AddressSanitizer, MemorySanitizer and friends: the bug detectors that make fuzzing pay off.

### Language-specific

- [Jazzer](https://github.com/CodeIntelligenceTesting/jazzer) — Coverage-guided fuzzing for the JVM.
- [Atheris](https://github.com/google/atheris) — Coverage-guided fuzzing for Python.
- [cargo-fuzz](https://github.com/rust-fuzz/cargo-fuzz) — libFuzzer for Rust.
- [Go fuzzing](https://go.dev/doc/security/fuzz/) — Native fuzzing built into the Go toolchain.
- [Hypothesis](https://github.com/HypothesisWorks/hypothesis) — Property-based testing for Python.

### Protocol, kernel & specialized

- [boofuzz](https://github.com/jtpereyda/boofuzz) — Network protocol fuzzing (Sulley successor).
- [AFLNet](https://github.com/aflnet/aflnet) — Greybox fuzzer for stateful network protocols.
- [syzkaller](https://github.com/google/syzkaller) — Coverage-guided kernel fuzzer.
- [kAFL](https://github.com/IntelLabs/kAFL) — Hardware-assisted fuzzing for kernels and hypervisors.
- [Fuzzilli](https://github.com/googleprojectzero/fuzzilli) — JavaScript engine fuzzer.
- [Echidna](https://github.com/crytic/echidna) — Property-based fuzzing for Ethereum smart contracts.
- [RESTler](https://github.com/microsoft/restler-fuzzer) — Stateful REST API fuzzing (see API Security).
- [wtf](https://github.com/0vercl0k/wtf) — Snapshot-based, coverage-guided fuzzer for user-mode and kernel-mode Windows targets.

### Infrastructure & learning

- [OSS-Fuzz](https://github.com/google/oss-fuzz) — Continuous fuzzing for open-source projects.
- [ClusterFuzz](https://github.com/google/clusterfuzz) — Scalable fuzzing infrastructure.
- [FuzzBench](https://github.com/google/fuzzbench) — Fuzzer benchmarking as a service.
- [Fuzzing101](https://github.com/antonio-morales/Fuzzing101) — Step-by-step exercises on real targets.
- [The Fuzzing Book](https://www.fuzzingbook.org) — Free interactive textbook on test generation.
- [FuzzingPaper](https://github.com/wcventure/FuzzingPaper) — Index of academic fuzzing papers by topic.

<p align="right"><a href="#contents">↑ contents</a></p>

---

<a id="workbench"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/group-workbench-dark.svg">
  <img alt="Workbench. The glue. Daily-driver utilities, labs, reporting and your own security." src="assets/group-workbench-light.svg" width="100%">
</picture>

[Helper Utilities](#helper-utilities) · [Labs, Distros & Reporting](#labs-distros--reporting) · [Personal Security & Privacy](#personal-security--privacy)

## Helper Utilities

### Search & files

- [ripgrep](https://github.com/BurntSushi/ripgrep) — Very fast recursive grep.
- [fd](https://github.com/sharkdp/fd) — A friendlier, faster `find`.
- [fzf](https://github.com/junegunn/fzf) — Fuzzy finder for anything that produces lines.
- [bat](https://github.com/sharkdp/bat) — `cat` with syntax highlighting and paging.
- [zoxide](https://github.com/ajeetdsouza/zoxide) — A smarter `cd` that learns the directories you use.
- [eza](https://github.com/eza-community/eza) — Modern `ls` with git status and a tree view.

### Data wrangling

- [jq](https://github.com/jqlang/jq) — Slice and transform JSON.
- [yq](https://github.com/mikefarah/yq) — The same idea for YAML, XML and TOML.
- [gron](https://github.com/tomnomnom/gron) — Flatten JSON so you can grep it.
- [fq](https://github.com/wader/fq) — jq for binary formats: pcap, ELF, mp4 and a hundred others.
- [anew](https://github.com/tomnomnom/anew) — Append only the lines that are new; the backbone of recon pipelines.
- [unfurl](https://github.com/tomnomnom/unfurl) — Pull domains, paths and parameters out of URL lists.
- [Ciphey](https://github.com/bee-san/Ciphey) — Automatically identify and decode encodings and classical ciphers.
- [fx](https://github.com/antonmedv/fx) — Interactive JSON viewer for the terminal.
- [delta](https://github.com/dandavison/delta) — Readable, syntax-highlighted diffs for git and plain files.
- [difftastic](https://github.com/Wilfred/difftastic) — Structural diff that understands syntax; handy for comparing configs and decompiled code.

### HTTP & terminal

- [HTTPie](https://github.com/httpie/cli) — Human-friendly HTTP client.
- [tmux](https://github.com/tmux/tmux) — Terminal multiplexer; keep long jobs alive and logged.
- [pv](https://www.ivarch.com/programs/pv.shtml) — Progress meter for pipes.
- [notify](https://github.com/projectdiscovery/notify) — Pipe tool output to Slack, Discord, Telegram or email.
- [asciinema](https://github.com/asciinema/asciinema) — Record terminal sessions as text for evidence and demos.
- [uv](https://github.com/astral-sh/uv) — Install and run Python tools in isolated environments without breaking the system.
- [xh](https://github.com/ducaale/xh) — Fast HTTPie-compatible HTTP client in a single binary.
- [Zellij](https://github.com/zellij-org/zellij) — Terminal workspace with discoverable keybindings and saved layouts.

### Cheat sheets

- [tldr](https://github.com/tldr-pages/tldr) — Short, example-first man pages.
- [navi](https://github.com/denisidoro/navi) — Interactive cheat sheets in the terminal.
- [explainshell](https://explainshell.com) — Paste a command, see what each part does.

<p align="right"><a href="#contents">↑ contents</a></p>

## Labs, Distros & Reporting

### Distros

- [Kali Linux](https://www.kali.org) — The default security testing distro.
- [Parrot OS](https://parrotsec.org) — Security-focused distro with a lighter footprint.
- [Exegol](https://github.com/ThePorgs/Exegol) — Container-based security testing environments that stay reproducible.
- [REMnux](https://remnux.org) — Malware analysis distro.
- [SIFT Workstation](https://www.sans.org/tools/sift-workstation/) — SANS forensic workstation.
- [Tsurugi Linux](https://tsurugi-linux.org) — DFIR and OSINT-focused distro.
- [Security Onion](https://github.com/Security-Onion-Solutions/securityonion) — Network security monitoring and log management distro.

### Vulnerable by design

- [OWASP Juice Shop](https://github.com/juice-shop/juice-shop) — The modern insecure web app, with a scoreboard.
- [DVWA](https://github.com/digininja/DVWA) — Damn Vulnerable Web Application.
- [WebGoat](https://github.com/WebGoat/WebGoat) — OWASP's guided lessons in a deliberately insecure app.
- [Vulhub](https://github.com/vulhub/vulhub) — Docker Compose environments for hundreds of real CVEs.
- [OWASP WrongSecrets](https://github.com/OWASP/wrongsecrets) — Examples of how not to store secrets.
- [Ludus](https://github.com/badsectorlabs/ludus) — Build and tear down complex cyber ranges on Proxmox.

### Reporting & notes

- [SysReptor](https://github.com/Syslifters/sysreptor) `freemium` — Customizable pentest reporting in Markdown and HTML.
- [Ghostwriter](https://github.com/GhostManager/Ghostwriter) — Engagement management and reporting from SpecterOps.
- [PwnDoc](https://github.com/pwndoc/pwndoc) — Collaborative pentest report generator.
- [Dradis CE](https://github.com/dradis/dradis-ce) `freemium` — Collaboration and reporting framework.
- [WriteHat](https://github.com/blacklanternsecurity/writehat) — Markdown-based reporting tool.
- [public-pentesting-reports](https://github.com/juliocesarfort/public-pentesting-reports) — Published reports from consultancies; read these before writing your first.
- [Trilium](https://github.com/TriliumNext/Trilium) — Hierarchical note-taking for building a personal knowledge base.
- [Flameshot](https://github.com/flameshot-org/flameshot) — Screenshot tool with quick annotation.
- [Joplin](https://github.com/laurent22/joplin) — Open-source notes with end-to-end encrypted sync.
- [Obsidian](https://obsidian.md) `freemium` — Local Markdown notes with links and a large plugin ecosystem.
- [CherryTree](https://github.com/giuspen/cherrytree) — Hierarchical notes kept in a single file.
- [ShareX](https://github.com/ShareX/ShareX) — Screenshots and screen recording for Windows, with annotation and workflows.

<p align="right"><a href="#contents">↑ contents</a></p>

## Personal Security & Privacy

### Passwords & 2FA

- [Bitwarden](https://github.com/bitwarden/clients) `freemium` — Open-source password manager with sync across every platform.
- [KeePassXC](https://github.com/keepassxreboot/keepassxc) — Offline password manager; the database is a file you control.
- [Vaultwarden](https://github.com/dani-garcia/vaultwarden) — Lightweight self-hosted server compatible with Bitwarden clients.
- [Aegis Authenticator](https://github.com/beemdevelopment/Aegis) — Open-source 2FA app for Android with encrypted backups.
- [Ente Auth](https://ente.com/auth/) — Cross-platform open-source 2FA app with end-to-end encrypted sync.
- [2FA Directory](https://2fa.directory) — Which services support two-factor authentication, and how.
- [Have I Been Pwned](https://haveibeenpwned.com) — Check whether your accounts appear in known breaches.

### Browsing & network

- [uBlock Origin](https://github.com/gorhill/uBlock) — Wide-spectrum content blocker.
- [Pi-hole](https://github.com/pi-hole/pi-hole) — Network-wide DNS sinkhole for ads and trackers.
- [AdGuard Home](https://github.com/AdguardTeam/AdGuardHome) — DNS-level blocking with encrypted upstream DNS.
- [OpenSnitch](https://github.com/evilsocket/opensnitch) — Application firewall for Linux that asks before a program connects out.
- [Portmaster](https://github.com/safing/portmaster) `freemium` — Per-application firewall and privacy filter for Windows and Linux.
- [LuLu](https://github.com/objective-see/LuLu) — Outbound firewall for macOS.

### Files

- [VeraCrypt](https://github.com/veracrypt/VeraCrypt) — Disk and container encryption.
- [Cryptomator](https://github.com/cryptomator/cryptomator) — Client-side encryption for cloud storage folders.

### Guides

- [Privacy Guides](https://www.privacyguides.org/en/) — Community recommendations with clear criteria.
- [EFF Surveillance Self-Defense](https://ssd.eff.org) — Threat-model-first guides for individuals.
- [Personal Security Checklist](https://github.com/Lissy93/personal-security-checklist) — A long checklist for hardening your own digital life.
- [NCSC top tips for staying secure online](https://www.ncsc.gov.uk/collection/top-tips-for-staying-secure-online) — Plain-language basics for everyone else in your life.

<p align="right"><a href="#contents">↑ contents</a></p>

---

<a id="learn"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/group-learn-dark.svg">
  <img alt="Learn. Build the skills. Reading, certs, labs, courses and compliance." src="assets/group-learn-light.svg" width="100%">
</picture>

[Books](#books) · [Certifications](#certifications) · [Hands-On Training Platforms](#hands-on-training-platforms) · [Courses & Structured Programs](#courses--structured-programs) · [Stay Current](#stay-current) · [Compliance](#compliance) · [Related Lists](#related-lists)

## Books

### On-ramp

- [How Cybersecurity Really Works](https://nostarch.com/cybersecurityreallyworks) — Sam Grubb. Gentle, hands-on introduction for true beginners.
- [Linux Basics for Hackers, 2nd ed.](https://nostarch.com/linux-basics-hackers-2nd-edition) — OccupyTheWeb. The Linux you need before anything else.
- [The Basics of Hacking and Penetration Testing, 2nd ed.](https://shop.elsevier.com/books/the-basics-of-hacking-and-penetration-testing/engebretson/978-0-12-411644-3) — Patrick Engebretson. Lab-driven introduction to method.

### Foundations

- [Security Engineering, 3rd ed.](https://www.cl.cam.ac.uk/archive/rja14/book.html) — Ross Anderson. Design, threat models, protocol failures, economics. Free online.
- [Serious Cryptography, 2nd ed.](https://nostarch.com/serious-cryptography-2nd-edition) — Jean-Philippe Aumasson. Modern cryptography for engineers.
- [Real-World Cryptography](https://www.manning.com/books/real-world-cryptography) — David Wong. Pragmatic crypto and modern protocols.
- [Building Secure and Reliable Systems](https://sre.google/books/) — Google. Security and reliability at scale. Free online.
- [Threat Modeling: Designing for Security, 2nd ed.](https://shostack.org/books/threat-modeling-book-2nd-edition) — Adam Shostack. The process and the patterns.
- [Secure by Design](https://www.manning.com/books/secure-by-design) — Dan Bergh Johnsson, Daniel Deogun, Daniel Sawano. Design choices that remove whole bug classes.
- [Designing Data-Intensive Applications](https://dataintensive.net) — Martin Kleppmann. The distributed systems background every security engineer needs.

### Networks & blue team

- [Practical Packet Analysis, 3rd ed.](https://nostarch.com/packetanalysis3) — Chris Sanders. Wireshark workflows.
- [The Practice of Network Security Monitoring](https://nostarch.com/nsm) — Richard Bejtlich. The NSM mindset.
- [Attacking Network Protocols](https://nostarch.com/networkprotocols) — James Forshaw. Capture, analyze and break protocols.
- [Windows Internals, 7th ed.](https://learn.microsoft.com/sysinternals/resources/windows-internals) — Russinovich et al. OS depth for detection and DFIR.
- [Windows Security Internals](https://nostarch.com/windows-security-internals) — James Forshaw. Authentication, authorization and auditing from the inside.
- [Linux Hardening in Hostile Networks](https://www.informit.com/store/linux-hardening-in-hostile-networks-server-security-9780134173269) — Kyle Rankin. Practical server hardening.

### Web & AppSec

- [The Web Application Hacker's Handbook, 2nd ed.](https://www.wiley.com/en-us/The+Web+Application+Hacker%27s+Handbook%2C+2nd+Edition-p-9781118026472) — Stuttard and Pinto. Dated in places, still the methodical foundation.
- [Real-World Bug Hunting](https://nostarch.com/bughunting) — Peter Yaworski. Bug classes explained through real reports.
- [Bug Bounty Bootcamp](https://nostarch.com/bug-bounty-bootcamp) — Vickie Li. Modern web bugs and how to find them.
- [Hacking APIs](https://nostarch.com/hacking-apis) — Corey Ball. API testing from recon to exploitation.
- [API Security in Action](https://www.manning.com/books/api-security-in-action) — Neil Madden. Building APIs that hold up.
- [The Tangled Web](https://nostarch.com/tangledweb) — Michal Zalewski. Why browser security is the way it is.

### Reverse engineering & malware

- [Practical Malware Analysis](https://nostarch.com/malware) — Sikorski and Honig. Still the standard introduction.
- [Practical Binary Analysis](https://nostarch.com/binaryanalysis) — Dennis Andriesse. Instrumentation, taint analysis, symbolic execution.
- [The Ghidra Book, 2nd ed.](https://nostarch.com/ghidra-book-2e) — Eagle and Nance. Reverse engineering workflows in Ghidra.
- [Practical Reverse Engineering](https://www.wiley.com/en-us/Practical+Reverse+Engineering-p-9781118787311) — Dang et al. x86, x64, ARM and the Windows kernel.
- [Evasive Malware](https://nostarch.com/evasive-malware) — Kyle Cucci. How malware hides from analysts and sandboxes.

### DFIR & detection

- [The Art of Memory Forensics](https://www.wiley.com/en-us/The+Art+of+Memory+Forensics-p-9781118825099) — Ligh et al. Windows, Linux and macOS memory analysis.
- [Practical Linux Forensics](https://nostarch.com/practical-linux-forensics) — Bruce Nikkel. Post-mortem analysis of Linux systems.
- [Intelligence-Driven Incident Response, 2nd ed.](https://www.oreilly.com/library/view/intelligence-driven-incident-response/9781098120672/) — Brown and Roberts. Tying threat intelligence to response.

### Cloud, containers & AI

- [Practical Cloud Security, 2nd ed.](https://www.oreilly.com/library/view/practical-cloud-security/9781098148164/) — Chris Dotson. Provider-neutral cloud security fundamentals.
- [Container Security](https://www.oreilly.com/library/view/container-security/9781492056690/) — Liz Rice. What containers are and where their isolation ends.
- [Hacking Kubernetes](https://www.oreilly.com/library/view/hacking-kubernetes/9781492081722/) — Martin and Hausenblas. Threat-driven cluster hardening.
- [The Developer's Playbook for Large Language Model Security](https://www.oreilly.com/library/view/the-developers-playbook/9781098162191/) — Steve Wilson. Building LLM applications that survive contact with users.

### Free standards worth bookmarking

- [OWASP WSTG](https://owasp.org/projects/web-security-testing-guide) — Web testing methodology.
- [OWASP ASVS](https://github.com/OWASP/ASVS) — Security requirements catalog.
- [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — Technical guide to security testing and assessment.

<p align="right"><a href="#contents">↑ contents</a></p>

## Certifications

> Get what your target role asks for. For hands-on roles, practical exams beat multiple choice.

### Entry

- [ISC2 CC](https://www.isc2.org/certifications/cc) — Certified in Cybersecurity: broad fundamentals with free training.
- [CompTIA Security+](https://www.comptia.org/en-us/certifications/security/) — The common baseline for junior roles.
- [Google Cybersecurity Certificate](https://www.coursera.org/professional-certificates/google-cybersecurity) — Guided beginner program on Coursera.
- [HTB CJCA](https://academy.hackthebox.com/preview/certifications) — Hack The Box's junior associate cert covering both offense and defense.
- [eJPT](https://ine.com/security/certifications/ejpt-certification) — INE's practical junior penetration tester exam.

### Penetration testing

- [OSCP+ and the OffSec track](https://www.offsec.com/courses/) — PEN-200 leads to OSCP+; OSWE, OSEP and OSED go deeper.
- [PNPT and PJPT](https://certifications.tcm-sec.com) — TCM Security's practical exams with a real report and debrief.
- [HTB CPTS, CWES, CWEE, CAPE](https://academy.hackthebox.com/preview/certifications) — Penetration testing, web and Active Directory tracks with long practical exams.
- [Burp Suite Certified Practitioner](https://portswigger.net/web-security/certification) — PortSwigger's web security exam.
- [GPEN, GWAPT, GXPN](https://www.giac.org/certifications/) — GIAC's penetration testing family.

### Blue team & DFIR

- [BTL1 and BTL2](https://www.centri.org) — Centri's practical SOC and incident response exams (formerly Security Blue Team).
- [HTB CDSA and CDEP](https://academy.hackthebox.com/preview/certifications) — Defensive analyst and detection engineering exams.
- [GCIH, GCIA, GCFA, GCFE, GREM](https://www.giac.org/certifications/) — GIAC's incident handling, intrusion analysis, forensics and malware family.
- [SC-200](https://learn.microsoft.com/credentials/certifications/security-operations-analyst/) — Microsoft Security Operations Analyst (Defender and Sentinel).
- [CompTIA CySA+](https://www.comptia.org/en-us/certifications/cybersecurity-analyst/) — Analyst-level detection and response.

### Cloud & platform

- [AWS Certified Security – Specialty](https://aws.amazon.com/certification/certified-security-specialty/) — Depth in AWS security services.
- [AZ-500 and SC-100](https://learn.microsoft.com/credentials/) — Azure Security Engineer and Cybersecurity Architect.
- [Google Professional Cloud Security Engineer](https://cloud.google.com/learn/certification/cloud-security-engineer) — GCP security design and operations.
- [CKS](https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist/) — Certified Kubernetes Security Specialist; hands-on.
- [CCSP](https://www.isc2.org/certifications/ccsp) — ISC2 cloud security architecture.

### Governance, privacy & AI

- [CISSP](https://www.isc2.org/certifications/cissp) — Broad management and architecture; the HR filter.
- [CISM and CISA](https://www.isaca.org/credentialing) — ISACA's management and audit tracks.
- [CIPP/E and CIPM](https://iapp.org/certify/) — IAPP privacy law and program management.
- [AIGP](https://iapp.org/certify/aigp/) — IAPP's AI governance professional.

<p align="right"><a href="#contents">↑ contents</a></p>

## Hands-On Training Platforms

### All-rounders

- [TryHackMe](https://tryhackme.com) `freemium` — Guided browser-based rooms and paths; the gentlest start.
- [Hack The Box](https://www.hackthebox.com) `freemium` — Machines, Sherlocks (DFIR), Pro Labs and the Academy.
- [OffSec Proving Grounds](https://www.offsec.com/products/proving-grounds/) `freemium` — Practice boxes in the OSCP style.
- [pwn.college](https://pwn.college) — ASU's free, structured path from Linux basics to kernel exploitation.
- [OverTheWire](https://overthewire.org/wargames/) — Classic wargames; start with Bandit.
- [Root-Me](https://www.root-me.org) `freemium` — Hundreds of challenges across every category.
- [VulnHub](https://www.vulnhub.com) — Downloadable vulnerable VMs for local labs.
- [CTFtime](https://ctftime.org) — Calendar and archive of CTF events worldwide.

### Web

- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — The best free web labs, with theory.
- [PentesterLab](https://pentesterlab.com) `freemium` — Focused exercises on real web vulnerabilities and code review.
- [Hacker101](https://www.hacker101.com) — HackerOne's free videos and CTF.

### Blue team & DFIR

- [CyberDefenders](https://cyberdefenders.org) `freemium` — SOC and DFIR labs built on real data.
- [Blue Team Labs Online](https://blueteamlabs.online) `freemium` — Investigation-style defensive challenges.
- [LetsDefend](https://letsdefend.io) `freemium` — SOC simulator with alert triage.
- [KC7](https://kc7cyber.com) — Free threat-hunting games on realistic intrusion data using KQL.
- [Malware Traffic Analysis](https://www.malware-traffic-analysis.net) — Real pcaps with exercises and write-ups.
- [Splunk Boss of the SOC](https://bots.splunk.com) — Investigation datasets and scenarios.

### Specialist & events

- [CryptoHack](https://cryptohack.org) — Learn modern cryptography by breaking it.
- [Cryptopals](https://cryptopals.com) — The classic crypto challenge set.
- [Microcorruption](https://microcorruption.com) — Embedded reverse engineering in the browser.
- [Exploit Education](https://exploit.education) — VMs that teach memory corruption step by step.
- [Flare-On](https://flare-on.com) — Annual reverse engineering challenge with public archives.
- [SANS Holiday Hack Challenge](https://www.sans.org/cyber-ranges/holiday-hack-challenge) — Yearly broad CTF; every past edition stays online.
- [Immersive](https://www.immersivelabs.com) `paid` — Enterprise skills labs and exercises.
- [RangeForce](https://www.rangeforce.com) `paid` — Team-oriented defensive training ranges.

<p align="right"><a href="#contents">↑ contents</a></p>

## Courses & Structured Programs

### Free & academic

- [MIT 6.5660 Computer Systems Security](https://css.csail.mit.edu/6.858/) — Research-grade systems security (formerly 6.858), with labs.
- [Stanford CS155 Computer and Network Security](https://cs155.stanford.edu) — Public slides, readings and projects.
- [Berkeley CS 161 textbook](https://textbook.cs161.org) — Clear free textbook covering memory safety, crypto, web and network security.
- [OpenSecurityTraining2](https://ost2.fyi) — Deep free courses in architecture, reversing and exploitation.
- [Cryptography I](https://www.coursera.org/learn/crypto) — Dan Boneh's Stanford course on Coursera.
- [Microsoft Security-101](https://github.com/microsoft/Security-101) — Seven-week open curriculum for beginners.
- [Cisco Networking Academy](https://www.netacad.com) — Free networking and intro security courses.
- [Professor Messer](https://www.professormesser.com) — Free video courses for CompTIA exams.
- [roadmap.sh Cyber Security](https://roadmap.sh/cyber-security) — Community skill roadmap for planning what to learn next.

### Vendor & platform programs

- [HTB Academy](https://academy.hackthebox.com) `freemium` — Modular courses with integrated labs and certs.
- [OffSec](https://www.offsec.com) `paid` — Labs-first courses behind the OSCP family.
- [SANS](https://www.sans.org) `paid` — Premium courses mapped to GIAC certifications.
- [TCM Security Academy](https://tcm-sec.com/academy/) `freemium` — Affordable practical courses.
- [Antisyphon Training](https://www.antisyphontraining.com) `freemium` — Pay-what-you-can classes from working practitioners.
- [INE](https://ine.com) `paid` — Structured tracks behind the eJPT and related certifications.
- [Centri](https://www.centri.org) `freemium` — Defensive training behind BTL1 and BTL2.
- [13Cubed](https://training.13cubed.com) `paid` — Focused Windows, Linux and memory forensics courses.

<p align="right"><a href="#contents">↑ contents</a></p>

## Stay Current

### Newsletters

- [tl;dr sec](https://tldrsec.com) — Weekly digest of the best tools, talks and research.
- [This Week in 4n6](https://thisweekin4n6.com) — Everything published in DFIR, every week.
- [Detection Engineering Weekly](https://www.detectionengineering.net) — News and how-tos for detection engineers.
- [CloudSecList](https://cloudseclist.com) — Weekly cloud security reading.
- [SANS NewsBites](https://www.sans.org/newsletters/newsbites/) — Twice-weekly news with expert commentary.

### News & research

- [BleepingComputer](https://www.bleepingcomputer.com) — Fast, technical breach and malware news.
- [Krebs on Security](https://krebsonsecurity.com) — Investigative reporting on cybercrime.
- [The Record](https://therecord.media) — Security news with policy coverage.
- [SANS Internet Storm Center](https://isc.sans.edu) — Daily handler diaries on what is being exploited right now.
- [PortSwigger Research](https://portswigger.net/research) — Where new web attack classes get published.
- [Google Project Zero](https://projectzero.google) — Deep vulnerability research write-ups.
- [The DFIR Report](https://thedfirreport.com) — Full intrusion timelines with detections.
- [Trail of Bits Blog](https://blog.trailofbits.com) — Tooling, audits and research.
- [SpecterOps Blog](https://specterops.io/blog/) — Identity attack paths and tradecraft.
- [Datadog Security Labs](https://securitylabs.datadoghq.com) — Cloud and container threat research.
- [Schneier on Security](https://www.schneier.com) — Bruce Schneier's long-running blog on security, policy and cryptography.
- [Cisco Talos](https://blog.talosintelligence.com) — Threat research backed by one of the largest telemetry sets around.
- [Unit 42](https://unit42.paloaltonetworks.com) — Palo Alto Networks threat research and incident response findings.
- [Google Threat Intelligence](https://cloud.google.com/blog/topics/threat-intelligence) — Mandiant and Google research on campaigns and zero-days.
- [Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/) — Microsoft Threat Intelligence write-ups on actors and techniques.
- [Elastic Security Labs](https://www.elastic.co/security-labs) — Malware analysis and detection research with published rules.
- [Wiz Blog](https://www.wiz.io/blog) — Cloud vulnerability and incident research.

### Annual reports

- [Verizon DBIR](https://www.verizon.com/business/resources/reports/dbir/) — The yearly Data Breach Investigations Report; the best source of base rates.
- [Red Canary Threat Detection Report](https://redcanary.com/threat-detection-report/) — The techniques seen most often in real environments, with detection guidance.
- [ENISA Threat Landscape](https://www.enisa.europa.eu/topics/cyber-threats/threat-landscape) — The EU agency's yearly overview of threats and trends.

### Podcasts & video

- [Risky Business](https://risky.biz) — Weekly news and analysis for people in the industry.
- [Darknet Diaries](https://darknetdiaries.com) — Stories from the dark side of the internet.
- [Critical Thinking – Bug Bounty Podcast](https://www.criticalthinkingpodcast.io) — Technical bug-hunting discussion.
- [IppSec](https://ippsec.rocks) — Searchable index of Hack The Box walkthrough videos by technique.
- [13Cubed](https://www.youtube.com/@13Cubed) — Short, precise DFIR explainers.
- [DEF CON talks](https://media.defcon.org) — Every year's recordings and slides.
- [media.ccc.de](https://media.ccc.de) — Chaos Communication Congress recordings.
- [Conferences](https://github.com/onhexgroup/Conferences) — Slides and material from security conferences, organized by event and year.

<p align="right"><a href="#contents">↑ contents</a></p>

## Compliance

> Goal: understand the frameworks, map controls to real telemetry, automate evidence, and monitor continuously. EU-centric items are included.

### Frameworks & regulation

- [ISO/IEC 27001:2022](https://www.iso.org/standard/27001) — The ISMS certification standard; pair with 27002 for control guidance.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — Govern, Identify, Protect, Detect, Respond, Recover.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — The big catalog of security and privacy controls.
- [CIS Controls](https://www.cisecurity.org/controls) — 18 prioritized safeguards with implementation groups.
- [SOC 2](https://www.aicpa-cima.com/resources/landing/system-and-organization-controls-soc-suite-of-services) — AICPA Trust Services Criteria attestation.
- [PCI DSS v4.x](https://www.pcisecuritystandards.org/standards/pci-dss/) — Cardholder data security.
- [GDPR](https://gdpr.eu) — EU data protection regulation.
- [NIS2 Directive](https://eur-lex.europa.eu/eli/dir/2022/2555/oj) — EU risk management and incident reporting duties for essential and important entities.
- [DORA](https://eur-lex.europa.eu/eli/reg/2022/2554/oj) — EU Digital Operational Resilience Act for the financial sector.
- [Cyber Resilience Act](https://eur-lex.europa.eu/eli/reg/2024/2847/oj) — EU security requirements for products with digital elements.
- [EU AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) — Risk-based obligations for AI systems.
- [ISO/IEC 42001](https://www.iso.org/standard/42001) — Management system standard for AI.
- [HIPAA Security Rule](https://www.hhs.gov/hipaa/for-professionals/security/index.html) — US safeguards for electronic health information.
- [Kubernetes Hardening Guide](https://www.cisa.gov/news-events/alerts/2022/03/15/updated-kubernetes-hardening-guide) — NSA and CISA guidance; pair with the CIS Kubernetes Benchmark.
- [NCSC 10 Steps to Cyber Security](https://www.ncsc.gov.uk/collection/10-steps) — A sensible organizational baseline from the UK's National Cyber Security Centre.

### How to learn compliance

1. **Pick two frameworks**: one management (ISO 27001 or NIST CSF) and one technical (CIS Controls or 800-53). Learn their structure and vocabulary.
2. **Scope and inventory**: define boundaries, then list devices, apps, data flows and cloud accounts. osquery, Steampipe and Cartography help.
3. **Risk basics**: keep a simple register (asset, threat, likelihood, impact, control). ISO 27005 or NIST 800-30 give the structure.
4. **Control mapping**: build a matrix mapping ISO 27001 Annex A to CIS Controls to NIST CSF. Keep it in git.
5. **Write the core policies**: acceptable use, access control, logging and monitoring, incident response, change management, secure development. Link each to controls.
6. **Implement telemetry**: turn on the logs that prove controls work, such as MFA enforcement, admin action auditing and EDR coverage.
7. **Collect evidence automatically**: scheduled config exports and queries into a timestamped folder per control.
8. **Monitor continuously**: pick ten controls and check them daily with osquery, Wazuh, cloud posture tools and IaC scanners.
9. **Audit yourself**: maintain a Statement of Applicability, schedule internal audits, track corrective actions in an issue tracker.
10. **Run tabletops**: two or three exercises a year (ransomware, credential compromise, lost laptop) and record the lessons.

### GRC platforms

- [CISO Assistant](https://github.com/intuitem/ciso-assistant-community) `freemium` — Open-source GRC covering 100+ frameworks with risk, audit and evidence management.
- [eramba](https://www.eramba.org) `freemium` — Long-running GRC platform with a community edition.
- [Comp AI](https://github.com/trycompai/comp) `freemium` — Open-source compliance automation for SOC 2, ISO 27001 and GDPR.
- [OSCAL](https://pages.nist.gov/OSCAL/) — NIST's machine-readable formats for controls, system plans and assessments.
- [Compliance Trestle](https://github.com/oscal-compass/compliance-trestle) — Manage compliance as code with OSCAL.

### Benchmark scanners

- [OpenSCAP](https://www.open-scap.org) — SCAP scanning and remediation, with profiles from [ComplianceAsCode](https://github.com/ComplianceAsCode/content).
- [Lynis](https://github.com/CISOfy/lynis) — Host auditing for Unix and Linux.
- [CIS-CAT Lite](https://learn.cisecurity.org/cis-cat-lite) — Free assessor for a subset of CIS Benchmarks.
- [Prowler](https://github.com/prowler-cloud/prowler) `freemium` — Cloud checks mapped to CIS, NIST, ISO, PCI and more.
- [Powerpipe](https://github.com/turbot/powerpipe) — Compliance dashboards over cloud and SaaS APIs.
- [kube-bench](https://github.com/aquasecurity/kube-bench) — CIS Kubernetes Benchmark.
- [Kubescape](https://github.com/kubescape/kubescape) — Kubernetes posture against NSA/CISA, CIS and MITRE frameworks.

### Policy as code

- [Open Policy Agent](https://github.com/open-policy-agent/opa) — General-purpose policy engine and the Rego language.
- [OPA Gatekeeper](https://github.com/open-policy-agent/gatekeeper) — OPA as a Kubernetes admission controller, with a [policy library](https://github.com/open-policy-agent/gatekeeper-library).
- [Kyverno](https://github.com/kyverno/kyverno) — Kubernetes-native policies written in YAML.
- [Conftest](https://github.com/open-policy-agent/conftest) — Test structured config files against Rego policies in CI.
- [Checkov](https://github.com/bridgecrewio/checkov) — IaC scanning with framework mappings.
- [Cloud Custodian](https://github.com/cloud-custodian/cloud-custodian) — Enforce cloud governance rules and remediate automatically.

### Continuous monitoring

- [osquery](https://github.com/osquery/osquery) — Scheduled SQL checks for disk encryption, firewall state, local admins.
- [Wazuh](https://github.com/wazuh/wazuh) — FIM, configuration assessment and PCI/HIPAA rule mappings.
- [Elastic Security](https://www.elastic.co/security) `freemium` — Detections mapped to ATT&CK and compliance dashboards.

### Privacy

- [EDPB guidelines](https://www.edpb.europa.eu) — The authoritative interpretations of GDPR.
- [IAPP resources](https://iapp.org/resources/) — Primers, trackers and mappings.

### Templates

- [SANS policy templates](https://www.sans.org/information-security-policy/) — Starter policies to adapt.
- [NCSC incident management](https://www.ncsc.gov.uk/collection/incident-management) — UK guidance on building response capability.
- [CISA Tabletop Exercise Packages](https://www.cisa.gov/resources-tools/services/cisa-tabletop-exercise-packages) — Ready-made scenarios.

### Student lab checklist (a mini ISMS)

- Scope a small lab: laptop, a Linux VM, a Windows VM, a small cloud account.
- Create an ISMS folder: `Policies/`, `RiskRegister.csv`, `Assets.csv`, `ControlMatrix.csv`, `Evidence/`.
- Enforce MFA, disk encryption, a baseline firewall, automatic patching and EDR.
- Centralize logs in Wazuh or Elastic and document retention.
- Run Lynis or OpenSCAP on hosts, Prowler on cloud, kube-bench if you use Kubernetes.
- Monthly: review users and admins, rotate keys, test a backup restore, run a tabletop.

<p align="right"><a href="#contents">↑ contents</a></p>

## Related Lists

- [awesome-security](https://github.com/sbilly/awesome-security) — Broad security list.
- [awesome-incident-response](https://github.com/meirwah/awesome-incident-response) — IR tools and resources.
- [awesome-forensics](https://github.com/cugu/awesome-forensics) — Forensic analysis tools.
- [awesome-malware-analysis](https://github.com/rshipp/awesome-malware-analysis) — Malware analysis tools and resources.
- [awesome-detection-engineering](https://github.com/infosecB/awesome-detection-engineering) — Detection engineering.
- [awesome-threat-intelligence](https://github.com/hslatman/awesome-threat-intelligence) — Threat intelligence resources.
- [awesome-osint](https://github.com/jivoi/awesome-osint) — OSINT tools by category.
- [awesome-cloud-security](https://github.com/4ndersonLin/awesome-cloud-security) — Cloud security resources.
- [awesome-web-security](https://github.com/qazbnm456/awesome-web-security) — Web security materials.
- [awesome-ai-security](https://github.com/ottosulin/awesome-ai-security) — AI security resources.
- [The Book of Secret Knowledge](https://github.com/trimstray/the-book-of-secret-knowledge) — Manuals, cheat sheets and one-liners.
- [awesome-security-hardening](https://github.com/decalage2/awesome-security-hardening) — Hardening guides, checklists and tools.
- [awesome-soc](https://github.com/cyb3rxp/awesome-soc) — SOC processes and tooling.
- [awesome-privacy](https://github.com/Lissy93/awesome-privacy) — Privacy-respecting software by category.

<p align="right"><a href="#contents">↑ contents</a></p>

---

## Contributing

Suggestions are welcome through issues and pull requests. The bar is deliberate:

- **Maintained and usable.** Active in the last year or so, documented, and something you can actually run.
- **Earns its place.** It does something its neighbors don't, or does it better. One strong tool beats five similar ones.
- **In scope.** Assessment, defense, secure engineering and learning. See the scope note at the top for what is left out.
- **Not an advert.** Vendor pages, brand-new projects with no users and SEO guides get declined. If the project is yours, say so.

One entry per pull request, in the same shape as its neighbors: `- [Name](url) — One sentence on what it does.` Add `freemium` or `paid` only when it applies.

## License

[CC0 1.0 Universal](LICENSE). Use the list however you like.
