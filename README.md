# Lab 4: Active Reconnaissance & Footprinting

![Course](https://img.shields.io/badge/Course-IKB21403_Vulnerability_Analysis-blue)
![Lab](https://img.shields.io/badge/Week_5-Active_Footprinting-green)
![Target](https://img.shields.io/badge/Target-Pentest--Ground-red)
![Type](https://img.shields.io/badge/Type-Individual-orange)

| Item | Details |
|---|---|
| **Name** | NUR AUNI NAJIHA BINTI MOHD ZAMRI |
| **Class / Group** | L01-B04 |
| **Course** | IKB21403 - Vulnerability Analysis |
| **Lecturer** | Ts. Adani Kamal |
| **Target** | pentest-ground.com (178.79.134.182) |

---

## 1. Introduction & Objective

In Lab 3 I did passive footprinting, where I only collected information without ever touching the target. This lab is the opposite side of that coin: **active reconnaissance**, where I interact with the target directly by sending probe packets to see what it exposes. Going in, I expected active scanning to be more straightforward than passive, but what I actually learned is how much *interpretation* is needed — the same target can give different answers depending on how you ask.

My objectives for this lab were to:

1. Identify my own attacker host and confirm I could reach an authorized target.
2. Demonstrate **several distinct active footprinting activities** (I ended up with seven).
3. Interpret each result honestly — separating what the evidence *proves*, what it only *suggests*, and what it *cannot establish* — and attach a confidence level to every finding, with no exploitation or destructive testing.

> **Scope & authorization:** `pentest-ground.com` is a deliberately vulnerable practice target hosted by Pentest-Tools for legal security-testing practice, and it is on the approved target list for this lab. I limited myself to reconnaissance and service enumeration only — no exploitation, brute-forcing, password attacks, persistence, or destructive testing.

---

## 2. Lab & Target Setup

| Role | Host | Details |
|---|---|---|
| **Attacker** | Kali Linux | 10.0.2.15 |
| **Target** | pentest-ground.com | Resolves to **178.79.134.182** (rDNS: `178-79-134-182.ip.linodeusercontent.com`) |
| **Tools** | Nmap, WhatWeb, Gobuster, curl | Standard Kali reconnaissance tools |

**Why this target:** Pentest-Ground is intentionally set up for authorized security testing and exposes real web services, so it let me practise active footprinting against a live host while staying fully within legal and ethical boundaries.

> **One thing I ran into:** the target silently drops ping probes, so my first scans reported it as "down." Adding `-Pn` (skip host discovery) fixed this, and I used it for every Nmap scan afterwards. That was a good reminder that "host seems down" doesn't always mean it really is.

---

## 3. Active Footprinting Activities

Each activity below follows the same format: the command, the evidence, the finding, my interpretation, and a confidence rating.

### Activity 1 — TCP Port Scan

```bash
nmap -Pn pentest-ground.com
```

![Port scan](images/act1-portscan.png)

**Finding:** The host showed **996 filtered** ports and **4 open** ports: 21/tcp (ftp), 80/tcp (http), 443/tcp (https), 7001/tcp (afs3-callback — a default guess).

**Interpretation:** The large number of *filtered* ports tells me a firewall is actively dropping probes — good defensive behaviour, not an error on my side. These four open ports are the reachable attack surface. The service names here are only Nmap's port-number guesses, which I verify next.

**Confidence:** High — the open ports were consistently reachable across scans.

---

### Activity 2 — Service & Version Detection

```bash
nmap -sV -Pn -p 21,80,443,7001 pentest-ground.com
```

![Service and version detection](images/act2-service-version.png)

**Finding:** 21/tcp `ftp?` (version not confirmed), 80/tcp **nginx 1.31.10**, 443/tcp **nginx 1.31.10**, 7001/tcp **Oracle WebLogic admin httpd**.

**Interpretation:** This step surprised me most. Port 7001, which Activity 1 guessed as "afs3-callback", is actually an **Oracle WebLogic** admin service — something security-relevant the guess completely missed. It showed me never to trust the default service name.

**Confidence:** High for the nginx web ports and WebLogic; Medium for port 21, which returned `ftp?` (service present, version unconfirmed).

---

### Activity 3 — Default NSE Script Scan

```bash
nmap -sC -sV -Pn -p 80,443 pentest-ground.com
```

![NSE default scripts](images/act3-nse-scripts.png)

**Finding:** Port 80 noted it *did not follow a redirect to https://* (site forces HTTPS); port 443 title **"Pentest-Ground"**; SSL certificate `commonName = pentest-ground.com`, valid **2026-11-21 to 2027-02-19**.

**Interpretation:** Confirms the HTTP→HTTPS redirect and a valid, current TLS certificate. The certificate dates give a defensible timestamp for the recon.

**Confidence:** High — titles and certificate data come straight from the server.

---

### Activity 4 — Web Technology Fingerprinting (WhatWeb)

```bash
whatweb http://pentest-ground.com
```

![WhatWeb fingerprint](images/act4-whatweb.png)

**Finding:** http:// → `301` redirect to https:// (server **nginx/1.31.10**, UK, IP 178.79.134.182); https:// → `200 OK`, **HTML5**, nginx/1.31.10, title **"Pentest-Ground"**.

**Interpretation:** A second, independent tool confirming the same nginx stack and the forced HTTPS redirect raises my confidence that the fingerprint is correct and not a single-tool artefact.

**Confidence:** High — consistent with the Nmap results.

---

### Activity 5 — Directory Enumeration (Gobuster)

```bash
gobuster dir -u https://pentest-ground.com -w /usr/share/wordlists/dirb/common.txt -k
```

![Gobuster directory enumeration](images/act5-gobuster.png)

**Finding:** Found `/documents/` (301), `/img/` (301), and `/index.html` (200, 17408 bytes) out of 4613 entries.

**Interpretation:** Uncovered directories not advertised on the homepage, expanding the known footprint. Finding a directory isn't the same as finding a vulnerability.

**Confidence:** High over HTTPS. (Note: I first ran this on HTTP and got nothing useful because the site redirects everything with a `301` — switching to HTTPS gave clean results.)

---

### Activity 6 — Banner Grabbing (HTTP Headers)

```bash
curl -I http://pentest-ground.com
```

![Banner grabbing](images/act6-banner.png)

**Finding:** `HTTP/1.1 301 Moved Permanently`, **Server: nginx/1.31.10**, Content-Length 170, **Location: https://pentest-ground.com**.

**Interpretation:** A direct HTTP HEAD request confirms, from the raw headers this time, both the nginx version and the forced HTTPS redirect. This is now the third independent source agreeing on the nginx stack, which is strong corroboration. It also shows the server openly advertises its exact software version in the `Server` header — minor information disclosure.

**Confidence:** High — the headers come straight from the server's own response.

---

### Activity 7 — HTTP Enumeration (NSE http-enum)

```bash
nmap -p80 --script http-enum pentest-ground.com
```

![HTTP enumeration](images/act7-http-enum.png)

**Finding:** On this run, port 80 returned **filtered**, so the `http-enum` script produced no directory listing.

**Interpretation:** This is itself a meaningful result: it demonstrates the firewall filtering I noted earlier — the same port that was reachable in Activity 1 was dropped on this pass, so a single scan can never be treated as conclusive. Directory discovery was already achieved over HTTPS in Activity 5, so the overall footprint is still covered; this activity shows the importance of trying more than one method and timing.

**Confidence:** Low for enumeration on this run (port filtered); but High confidence in the *observation* that the host filters inconsistently.

---

## 4. Summary of Findings

| # | Activity | Tool | Key Result |
|---|---|---|---|
| 1 | Host / port scan | `nmap -Pn` | 4 open ports (21, 80, 443, 7001), 996 filtered |
| 2 | Service & version | `nmap -sV` | nginx 1.31.10; **Oracle WebLogic** on 7001 |
| 3 | Default scripts | `nmap -sC` | Forces HTTPS; valid TLS cert (exp. 2027-02-19) |
| 4 | Web fingerprint | `whatweb` | nginx 1.31.10, HTML5, title "Pentest-Ground" |
| 5 | Directory enum | `gobuster` | `/documents/`, `/img/`, `/index.html` |
| 6 | Banner grabbing | `curl -I` | Server header leaks nginx 1.31.10; 301→HTTPS |
| 7 | HTTP enumeration | `nmap http-enum` | Port filtered on this pass (shows filtering) |

**Overall:** The target runs an nginx 1.31.10 web stack over forced HTTPS with a valid certificate, exposes an Oracle WebLogic admin service on port 7001, hides most ports behind a firewall, and has at least two reachable directories. Three independent tools agreed on the web stack, which gives high confidence in that core finding.

---

## 5. Analysis & Evidence Assessment

- **What the evidence proves:** `pentest-ground.com` (178.79.134.182) is reachable and listening on TCP ports 21, 80, 443 and 7001, with most other ports filtered. It runs **nginx 1.31.10** for web, an **Oracle WebLogic** service on 7001, forces HTTPS with a valid TLS certificate, and exposes at least `/documents/` and `/img/`.
- **What the evidence suggests:** The Oracle WebLogic admin service on 7001 stands out, since WebLogic has a history of serious CVEs. In a real assessment this is exactly where I'd focus CVE research next — but only with authorization.
- **What the evidence cannot establish:** None of this confirms an exploitable vulnerability. Banners can be spoofed or back-ported, my results changed between scans because of filtering/rate-limiting, and I did no validation or exploitation.

---

## 6. Limitations & Operational Risks

1. **Filtering & inconsistent results:** The host filters most ports and rate-limits scans — a broad `-sV` first returned only `tcpwrapped`, and port 80 was reachable in Activity 1 but filtered in Activity 7. One scan is never conclusive; results must be corroborated, which is why I used several tools.
2. **Banner reliability & back-porting:** `-sV` and `curl` rely on service banners, which admins can hide or fake, and vendors often back-port security fixes without changing the version number. An "old-looking" version is not automatically vulnerable.
3. **High detection footprint:** Active scans send packets straight to the target and are easily logged. Against a real production system this would likely trigger IDS/IPS — which is why I used an approved practice target and non-intrusive options only.

---

## 7. Conclusion

Through seven active footprinting activities — port scanning, service/version detection, NSE scripts, web fingerprinting, directory enumeration, banner grabbing and HTTP enumeration — I mapped `pentest-ground.com` from its reachable ports down to specific service versions, headers and directories. The biggest takeaway was how the tools **check and correct each other**: version detection turned a meaningless "afs3-callback" guess into an Oracle WebLogic service, and three separate tools independently confirmed the nginx stack. Even the "failed" HTTP enumeration was useful, because it demonstrated the firewall's inconsistent filtering first-hand. It reinforced the Week 5 principle that every finding needs a source, a timestamp, an interpretation and a confidence level — and that spotting a service or path is never, by itself, proof that it can be exploited.

---

## 8. References

1. Universiti Kuala Lumpur (UniKL). (2026). *Chapter 3 (Week 5): Reconnaissance & Footprinting — Analysis & Threat Intelligence* [Lecture slides].
2. Pentest-Ground (Pentest-Tools) — authorized vulnerable practice target — https://pentest-ground.com
3. Nmap Reference Guide — https://nmap.org/book/man.html
4. WhatWeb — https://github.com/urbanadventurer/WhatWeb
5. Gobuster — https://github.com/OJ/gobuster
