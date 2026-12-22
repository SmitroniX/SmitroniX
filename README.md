<a href="https://smitronix.tech">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
    <img alt="Asmit Jogdand (SmitroniX) — Software & Systems Engineer" src="./assets/header-dark.svg" width="100%" />
  </picture>
</a>

<br />

<p align="left">
  <a href="https://smitronix.tech"><strong>smitronix.tech</strong> ↗</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/asmit-jogdand">LinkedIn ↗</a> &nbsp;·&nbsp;
  <a href="https://app.hackthebox.com/teams/overview/331386">Hack The Box #331386 ↗</a> &nbsp;·&nbsp;
  <a href="https://leetcode.com/u/SmitroniX/">LeetCode ↗</a> &nbsp;·&nbsp;
  <a href="https://www.hackerrank.com/jogdandasmit">HackerRank ↗</a> &nbsp;·&nbsp;
  <a href="https://smitronix.tech/resume.pdf">Resume (PDF) ↗</a> &nbsp;·&nbsp;
  <a href="mailto:jogdandasmit@gmail.com">jogdandasmit@gmail.com</a>
</p>

I'm a Computer Engineering student at RAIT (DY Patil University, Mumbai) going by **SmitroniX** online. I spend most of my time writing native Android/C++ graphics bridges, Go & Kotlin networking tools, and full-stack TypeScript web apps — and I captain our Hack The Box team, **sudo Unknown** (`#331386`).

---

### `01` — Selected Work

| # | Project | What it does | Stack | Links |
| :-: | :--- | :--- | :--- | :--- |
| `01` | **[ShadowLauncher](https://github.com/SmitroniX/ShadowLauncher)** | Native Android ARM64 runtime for Java Edition using custom GL4ES & LWJGL3 bridges (`138 FPS`, `<8ms` touch) | `C/C++` · `Java 21` · `NDK` · `GL4ES` | [Source](https://github.com/SmitroniX/ShadowLauncher) |
| `02` | **[AegisDNS](https://github.com/SmitroniX/AegisDNS)** | Encrypted DoH/DoT DNS resolver, CNAME-cloaking guard, per-app Android firewall & WireGuard/WARP stack (`98 tests`) | `Kotlin` · `Go` · `Python` · `WireGuard` | [Source](https://github.com/SmitroniX/AegisDNS) |
| `03` | **[Code With SmitroniX](https://github.com/SmitroniX/Code-With-SmitroniX)** | Browser IDE running 9 languages plus draggable virtual windows for interactive Java Swing/AWT programs | `React` · `TypeScript` · `Java` · `Node.js` | [Source](https://github.com/SmitroniX/Code-With-SmitroniX) |
| `04` | **[SmiTriX](https://github.com/SmitroniX/SmiTriX)** | Local-first gym & progressive overload tracker (`1,324` exercises) with WebAuthn passkeys and zero telemetry | `Flutter/Dart` · `React` · `WebAuthn` · `Docker` | [Source](https://github.com/SmitroniX/SmiTriX) |
| `05` | **[DYPU Connect](https://github.com/SmitroniX/DYPU-Connect-Releases)** | Campus network, real-time WebSocket chat & student marketplace across Web, Android APK & Windows | `React` · `TypeScript` · `WebSockets` · `MongoDB` | [Releases](https://github.com/SmitroniX/DYPU-Connect-Releases) · [Live](https://dypu-connect.netlify.app) |
| `06` | **[NovaPlex](https://github.com/SmitroniX/NovaPlex)** | Self-hosted media server and cinema PWA with adaptive 4K HLS transcoding & real-time HDR-to-SDR tonemapping | `React` · `TypeScript` · `Node.js` · `HLS` | [Source](https://github.com/SmitroniX/NovaPlex) |
| `07` | **[Shadow_API](https://github.com/SmitroniX/shadow_api)** | Redis-cached media metadata aggregator with sliding-window rate limits & circuit breakers (`<20ms` warm) | `TypeScript` · `Express` · `Redis` | [Source](https://github.com/SmitroniX/shadow_api) · [Live](https://shadowapi-bice.vercel.app) |
| `08` | **[GhostCLI](https://github.com/SmitroniX/GhostCLI)** | AEAD-encrypted local credential vault & profile switcher for AI coding and cloud CLIs (zero plaintext `.env`) | `Node.js` · `TypeScript` · `Crypto` · `Linux` | [Source](https://github.com/SmitroniX/GhostCLI) |
| `09` | **[Anipixel](https://github.com/SmitroniX/anipixel) & [SmitCloud](https://github.com/SmitroniX/SmitCloud-Hosting)** | Ad-free streaming frontend (`98` Lighthouse) paired with idempotent bare-metal NGINX / Docker / Wings scripts | `TypeScript` · `Bash` · `Docker` · `NGINX` | [Anipixel](https://github.com/SmitroniX/anipixel) · [SmitCloud](https://github.com/SmitroniX/SmitCloud-Hosting) |

---

### `02` — Under the hood

<a href="https://smitronix.tech/#architecture">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/schematics-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/schematics-light.svg" />
    <img alt="ShadowLauncher and AegisDNS system architecture schematics" src="./assets/schematics-dark.svg" width="100%" />
  </picture>
</a>

---

### `03` — Stack

| Area | Tools | Notes |
| :--- | :--- | :--- |
| **Languages** | `TypeScript` · `Java 21` · `C / C++` · `Go` · `Kotlin` · `Python` · `Dart` · `Bash` | Daily work across JVM, native NDK, Go networking, and typed web apps. |
| **Systems & Graphics** | `Android NDK` · `GL4ES` · `LWJGL3` · `OpenGL ES` · `tun2socks` · `WireGuard` · `Netty` | JNI bridges, packet-level Android `VpnService` firewalls, and GC tuning. |
| **Web & Backend** | `React` · `Next.js` · `Node.js` · `Express` · `WebSockets` · `Redis` · `PostgreSQL` · `MongoDB` | Offline-first PWAs, WebAuthn passkeys, and low-latency cached APIs. |
| **Security & Ops** | `GDB` · `Ghidra` · `Radare2` · `Burp Suite` · `Docker` · `NGINX` · `Linux` · `Cloudflare` · `AWS` | GLIBC heap/ROP CTF research, API hardening, and Linux automation. |

---

### `04` — Experience & Education

| Period | Role | Details |
| :--- | :--- | :--- |
| `Jun – Aug 2026` | **Web Development Intern** · Naviotech Solution Pvt. Ltd. | Cut redundant React 18 / TypeScript re-renders by `35%`, lowered median REST latency by `28%`, and hardened JWT/RBAC middleware. |
| `Sep 2024 – Present` | **Founder & Captain** · [sudo Unknown](https://app.hackthebox.com/teams/overview/331386) (`HTB #331386`) | Lead collegiate Hack The Box team across binary pwn, reverse engineering, web security, crypto, and forensics. |
| `Jan 2024 – Sep 2025` | **Plugin Developer & JVM Optimizer** · Hypixel Ecosystem | Profiled G1GC/ZGC pauses and Netty packet batching to hold locked `20.0 TPS` under peak multiplayer concurrency. |
| `2024 – 2025` | **Freelance Systems Engineer** · Independent | Deployed gateway-sharded Node.js & Redis workloads (`50K+` users, `99.9%` uptime) and automated bare-metal Linux servers. |
| `2025 – 2029` | **B.E. Computer Engineering** · RAIT, DY Patil University | `8.65 CGPA` (Sem 1: `8.80`, Sem 2: `8.50`) · Social Wing Lead organizing hackathons & Linux/cloud workshops. |

---

### `05` — Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SmitroniX/SmitroniX/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/SmitroniX/SmitroniX/output/github-contribution-grid-snake.svg" />
  <img alt="GitHub contribution grid" src="https://raw.githubusercontent.com/SmitroniX/SmitroniX/output/github-contribution-grid-snake-dark.svg" width="100%" />
</picture>

<br />

<a href="https://smitronix.tech">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg" />
    <img alt="Asmit Jogdand (@SmitroniX) — smitronix.tech" src="./assets/footer-dark.svg" width="100%" />
  </picture>
</a>
