<div align="center">

# Milad Jahani

**Censorship-resistant networking tooling — proxies, control planes and clients that run on the edge.**

[![Telegram](https://img.shields.io/badge/Telegram-%40miliconfig-29B6F6?style=flat-square&logo=telegram&logoColor=white)](https://t.me/miliconfig)
[![Followers](https://img.shields.io/github/followers/miladjahani?label=Followers&style=flat-square&color=84cc16)](https://github.com/miladjahani?tab=followers)

<sub>فارسی پایین‌تر ↓</sub>

</div>

---

## What I build

The **miliconfig** stack: self-hosted proxy infrastructure that runs on Cloudflare's edge and on
ordinary Android devices. Every project below documents what actually works — measured probes,
labelled limits, and explicit "not available" states instead of confident marketing.

| Project | Stack | What it does |
| --- | --- | --- |
| [**Milizeroooo**](https://github.com/miladjahani/Milizeroooo) | JavaScript · Workers & Pages · D1 | miliconfig v3.9.1 — proxy infrastructure control centre with auto-migrating D1, fixed-IP mode and multi-theme UI |
| [**Milinovpn**](https://github.com/miladjahani/Milinovpn) | Flutter · Go | Android client: VLESS, WARP, MASQUE, Psiphon, Tor and a real Cloudflare/WARP scanner |
| [**miliconfigpro-v1**](https://github.com/miladjahani/miliconfigpro-v1) | TypeScript · Workers · D1 | Control plane that deploys, validates and distributes proxy configurations — no external backend |
| [**Scanner**](https://github.com/miladjahani/Scanner) | Go (gomobile) · Flutter | IPv4/IPv6 Cloudflare endpoint scanner with TLS, trace-colo and speed scoring |
| [**Mizetusi**](https://github.com/miladjahani/Mizetusi) | Python · FastAPI · Xray-core | NEXUS control plane — real Xray users, probed nodes, per-client subscriptions |
| [**milios1**](https://github.com/miladjahani/milios1) · [**Milivonfigos4-1**](https://github.com/miladjahani/Milivonfigos4-1) | JavaScript · Workers · D1 | MiliconfigOS v4.0 — English and Persian / RTL editions |
| [**Simsimi23**](https://github.com/miladjahani/Simsimi23) | Python · FastAPI | Railway-ready panel for VLESS / VMess / Trojan / Shadowsocks with quota and subscriptions |

## Toolbox

![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-f7df1e?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776ab?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00add8?style=flat-square&logo=go&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175c2?style=flat-square&logo=dart&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569b?style=flat-square&logo=flutter&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Workers-f38020?style=flat-square&logo=cloudflare&logoColor=white)
![Cloudflare D1](https://img.shields.io/badge/D1-f38020?style=flat-square&logo=cloudflare&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ed?style=flat-square&logo=docker&logoColor=white)

## Working principles

- **Measure, don't claim.** A TCP handshake is reported as a TCP handshake, never as a working proxy.
- **No hidden backend.** State lives in D1, KV or SQLite that you own and can inspect.
- **One canonical repository per project.** Mirrors say so at the top.
- **GPL-3.0.** Everything here stays open, including improvements.

---

<div dir="rtl">

## به فارسی

ابزارهای شبکهٔ مقاوم در برابر سانسور می‌سازم: پنل‌های مدیریت پروکسی روی **Cloudflare Workers + D1**،
کلاینت اندروید با **Flutter + Go**، و اسکنر آی‌پی کلودفلر.

مستندات هر پروژه صادقانه است: هر عدد از یک بررسی واقعی می‌آید و هر قابلیتی که کار نکند،
به‌عنوان «در دسترس نیست» برچسب می‌خورد.

**پروژهٔ پرچم‌دار:** [Milizeroooo](https://github.com/miladjahani/Milizeroooo) ·
**کنترل‌پلین v4:** [miliconfigpro-v1](https://github.com/miladjahani/miliconfigpro-v1) ·
**کلاینت اندروید:** [Milinovpn](https://github.com/miladjahani/Milinovpn)

ارتباط: [@miliconfig](https://t.me/miliconfig)

</div>

---

<sub>All repositories are licensed under GPL-3.0 unless stated otherwise.</sub>
