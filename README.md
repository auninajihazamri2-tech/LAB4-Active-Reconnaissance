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
2. Demonstrate **at least five distinct active footprinting activities**.
3. Interpret each result honestly — separating what the evidence *proves*, what it only *suggests*, and what it *cannot establish* — with no exploitation or destructive testing.

> **Scope & authorization:** `pentest-ground.com` is a deliberately vulnerable practice target hosted by Pentest-Tools for legal security-testing practice, and it is on the approved target list for this lab. I limited myself to reconnaissance and service enumeration only — no exploitation, brute-forcing, password attacks, persistence, or destructive testing.

---

## 2. Lab & Target Setup

| Role | Host | Details |
|---|---|---|
| **Attacker** | Kali Linux | 10.0.2.15 |
| **Target** | pentest-ground.com | Resolves to **178.79.134.182** (rDNS: `178-79-134-182.ip.linodeusercontent.com`) |
| **Tools** | Nmap, WhatWeb, Gobuster | Standard Kali reconnaissance tools |

**Why this target:** Pentest-Ground is intentionally set up for authorized security testing and exposes real web services, so it let me practise active footprinting against a live host while staying fully within legal and ethical boundaries.

> **One thing I ran into:** the target silently drops ping probes, so my first scans reported it as "down." Adding `-Pn` (skip host discovery) fixed this, and I used it for every Nmap scan afterwards. That was a good reminder that "host seems down" doesn't always mean it really is.

---

## 3. Active Footprinting Activities

### Activity 1 — TCP Port Scan

I started with a default Nmap scan of the top 1000 TCP ports to see what was reachable.

```bash
nmap -Pn pentest-ground.com
```

![Port scan](images/act1-portscan.png)

**Finding:** The host (`178.79.134.182`) showed **996 filtered** ports and **4 open** ports:

| Port | State | Service (default guess) |
|---|---|---|
| 21/tcp | open | ftp |
| 80/tcp | open | http |
| 443/tcp | open | https |
| 7001/tcp | open | afs3-callback |

**Interpretation:** The large number of *filtered* ports tells me a firewall is actively dropping probes — that's good defensive behaviour, not an error on my side. These four open ports are the reachable attack surface. Importantly, the service names here are just Nmap's guesses based on the port number, so I verified them in the next step.

---

### Activity 2 — Service & Version Detection

Next I used version detection (`-sV`) on the open ports to find out what software is really running.

```bash
nmap -sV -Pn -p 21,80,443,7001 pentest-ground.com
```

![Service and version detection](images/act2-service-version.png)

**Finding:**

| Port | Service | Version |
|---|---|---|
| 21/tcp | ftp? | (service present, version not confirmed) |
| 80/tcp | http | nginx 1.31.10 |
| 443/tcp | ssl/http | nginx 1.31.10 |
| 7001/tcp | ssl/http | **Oracle WebLogic admin httpd** |

**Interpretation:** This step surprised me the most. Port 7001, which Activity 1 had labelled "afs3-callback", is actually an **Oracle WebLogic** admin service — something security-relevant that the port-number guess completely missed. It really showed me why you never trust the default service name. The web ports run **nginx 1.31.10**, and port 21 came back as `ftp?`, meaning Nmap saw a service but couldn't confirm the banner, so I noted it as uncertain rather than guessing.

---

### Activity 3 — Nmap Default Scripts (NSE)

I then ran the Nmap Scripting Engine (`-sC`) on the web ports to pull extra detail like HTTP titles and SSL certificate information.

```bash
nmap -sC -sV -Pn -p 80,443 pentest-ground.com
```

![NSE default scripts](images/act3-nse-scripts.png)

**Finding:**
- **Port 80 (HTTP):** nginx 1.31.10; the `http-title` script noted it *did not follow a redirect to https://pentest-ground.com* — the site forces HTTPS.
- **Port 443 (HTTPS):** nginx 1.31.10; page title **"Pentest-Ground"**.
- **SSL certificate:** `commonName = pentest-ground.com`, SAN `DNS:pentest-ground.com`, valid **2026-11-21 to 2027-02-19**.

**Interpretation:** This confirmed the site redirects all HTTP traffic to HTTPS (a security best practice) and has a valid, correctly-named, currently-valid TLS certificate. The certificate dates also give me a solid timestamp for when this recon was done, which the Week 5 notes stressed is important for every finding.

---

### Activity 4 — Web Technology Fingerprinting (WhatWeb)

Since the target is mainly a web app, I fingerprinted the web layer with WhatWeb.

```bash
whatweb http://pentest-ground.com
```

![WhatWeb fingerprint](images/act4-whatweb.png)

**Finding:**
- **http://** → `301 Moved Permanently`, redirecting to `https://pentest-ground.com` (server: **nginx/1.31.10**, country: United Kingdom, IP 178.79.134.182).
- **https://** → `200 OK`, **HTML5**, server **nginx/1.31.10**, Open-Graph-Protocol (image/png), title **"Pentest-Ground"**.

**Interpretation:** WhatWeb confirmed the same nginx stack from the application side and independently proved the HTTP→HTTPS redirect, which is nice because two different tools agreeing makes me more confident in the result. Knowing the web technologies defines the main web attack surface — but identifying a technology is still not proof that it can be exploited.

---

### Activity 5 — Directory Enumeration (Gobuster)

Finally, I used Gobuster to brute-force common directory and file names to find content not linked on the homepage.

```bash
gobuster dir -u https://pentest-ground.com -w /usr/share/wordlists/dirb/common.txt -k
```

![Gobuster directory enumeration](images/act5-gobuster.png)

**Finding:** Out of 4613 entries tested, it found:

| Path | Status | Notes |
|---|---|---|
| `/documents/` | 301 | Redirect to directory |
| `/img/` | 301 | Redirect to directory |
| `/index.html` | 200 | Main page (17408 bytes) |

**Interpretation:** This uncovered `/documents/` and `/img/` directories that aren't advertised on the homepage, which expands the known footprint. Finding a directory isn't the same as finding a vulnerability — these are just more areas worth reviewing in an authorized assessment.

> I first ran this against HTTP and got nothing useful, because the HTTP site redirects *everything* with a `301`, which made Gobuster think every path existed. Switching to **HTTPS** gave clean, real results — another small lesson in reading what the tool is actually telling you.

---

## 4. Analysis & Evidence Assessment

- **What the evidence proves:** `pentest-ground.com` (178.79.134.182) is reachable and listening on TCP ports 21, 80, 443 and 7001, with most other ports filtered. It runs **nginx 1.31.10** for web, an **Oracle WebLogic** service on port 7001, forces HTTPS with a valid TLS certificate, and exposes at least `/documents/` and `/img/`.
- **What the evidence suggests:** The Oracle WebLogic admin service on 7001 stands out, since WebLogic has a history of serious CVEs. In a real assessment this is exactly where I'd focus CVE research next — but only with authorization.
- **What the evidence cannot establish:** None of this confirms an exploitable vulnerability. Banners can be spoofed or back-ported, my results changed between scans because of filtering/rate-limiting, and I did no validation or exploitation.

---

## 5. Limitations & Operational Risks

1. **Filtering & inconsistent results:** The host filters most ports and seems to rate-limit scans — my first broad `-sV` only returned a `tcpwrapped` result until I scanned the specific open ports. This taught me that one scan is never conclusive; results need to be corroborated.
2. **Banner reliability & back-porting:** `-sV` relies on service banners, which admins can hide or fake, and vendors often back-port security fixes without changing the version number. So an "old-looking" version is not automatically vulnerable.
3. **High detection footprint:** Active scans send packets straight to the target and are easily logged. Against a real production system, a scan like this would likely trigger IDS/IPS — which is exactly why I used an approved practice target and stuck to non-intrusive options.

---

## 6. Conclusion

Through five active footprinting activities — a TCP port scan, service/version detection, Nmap default scripts, web fingerprinting, and directory enumeration — I mapped `pentest-ground.com` from its reachable ports all the way down to specific service versions and hidden directories. The biggest takeaway for me was how the tools **check and correct each other**: version detection turned a meaningless "afs3-callback" guess into an Oracle WebLogic service, and a second tool confirmed the nginx stack I'd already found. It reinforced the Week 5 principle that every finding needs a source, a timestamp, an interpretation and a confidence level — and that spotting a service or a path is never, by itself, proof that it can be exploited.

---

## 7. References

1. Universiti Kuala Lumpur (UniKL). (2026). *Chapter 3 (Week 5): Reconnaissance & Footprinting — Analysis & Threat Intelligence* [Lecture slides].
2. Pentest-Ground (Pentest-Tools) — authorized vulnerable practice target — https://pentest-ground.com
3. Nmap Reference Guide — https://nmap.org/book/man.html
4. WhatWeb — https://github.com/urbanadventurer/WhatWeb
5. Gobuster — https://github.com/OJ/gobuster
