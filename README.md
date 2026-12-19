![Awesome Edge Error & Challenge Pages Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Edge-Error-Challenge-Pages/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Edge-Error-Challenge-Pages?style=flat-square" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Edge Error & Challenge Pages

**Curated List of SaaS/Commercial Platforms & Open-Source GitHub Projects for Edge Error Pages (4xx/5xx/WAF), Proof-of-Work (PoW) Bot Challenge Screens, Virtual Waiting Rooms, Maintenance Pages & Incident Status Portals**  

*Last updated: December 2026*

This repository tracks the leading **SaaS/commercial platforms** and **open-source projects** for **Edge Error & Challenge Pages**. Whether you are an SRE, edge security engineer, DevOps architect, or web developer, these tools help you render branded HTTP error pages (`403`, `404`, `429`, `502`, `503`, `504`), serve cryptographic Proof-of-Work (PoW) or privacy-preserving bot challenge screens, manage virtual waiting rooms during traffic surges, display static maintenance pages during origin outages, and host public incident status pages.

Contributions welcome! Open a PR to add or update entries.

---

## 📑 Table of Contents

- [🌐 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 🌐 Sector Overview & Market Dynamics

The global **CDN & Edge Security** market is valued at **$6.03B–$6.42B in 2026** (up from ~$5.33B–$5.62B in 2025, growing at ~13.5%–14.2% CAGR), while the broader **Edge Security** ecosystem (including SASE, WAAP, and bot management) reaches **$37.5B–$39.7B in 2026**. The sector exhibits a **moderately consolidated top tier**—led by hyperscalers and edge giants like AWS CloudFront, Cloudflare, and Akamai—coexisting with a **highly fragmented middle-to-lower tier** of specialized status page providers, privacy-first CAPTCHA alternatives, and niche edge middleware platforms.

---

## ☁️ SaaS / Hosted Platforms

*Sorted by Company Size (Revenue / Valuation, descending):*

| Product | Description | Company Size (Revenue / Valuation) | Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS CloudFront (Custom Error Responses & AWS WAF Captcha)](https://amazon.com)** | Managed CDN supporting custom error page caching/mapping for HTTP 4xx/5xx status codes alongside AWS WAF challenge interstitials and CloudFront Functions. | **~$169B+ ARR** (2026 run-rate; $128.7B FY25 revenue) | CloudFront starts at **$0.085/GB** (first 10 TB/month in NA/EU); AWS WAF Captcha is **$0.40 per 1,000 CAPTCHA attempts**. | Always-free CloudFront tier includes **1 TB data transfer out** and **10M HTTP/HTTPS requests/month**; AWS WAF Captcha has no free tier. |
| **[Cloudflare Custom Pages, Turnstile & Waiting Room](https://cloudflare.com)** | Edge customization and protection suite enabling branded WAF block pages, 5xx origin error templates, Turnstile smart bot challenges, and virtual waiting rooms across 300+ global cities. | **~$125B Market Cap** (~$3B ARR run-rate) | Pro starts at **$20/month** (billed annually) or **$25/month** (monthly); Business starts at **$200/month** (required for Waiting Room). | Free forever plan includes unlimited Turnstile verifications (up to 20 widgets, 10 hostnames/widget); Waiting Room is not included on Free/Pro. |
| **[Atlassian Statuspage](https://atlassian.com)** | Industry-standard hosted incident communication and status page service allowing teams to publish real-time outage updates, maintenance windows, and component health metrics. | **~$40B–$45B Market Cap** ($6.57B FY26 revenue) | Hobby starts at **$29/month** (250 subscribers, 5 team members, custom domain); Startup starts at **$99/month**. | Free forever plan (public pages only) includes **100 subscribers**, **2 team members**, **25 components**, and **2 metrics** (no custom domain/SMS). |
| **[Akamai EdgeWorkers & Akamai Failover/Error Pages](https://akamai.com)** | Global edge delivery platform providing custom branded error responses, Bot Manager challenge pages, and origin-down failover templates at ISP edge PoPs. | **$4.44B–$4.46B FY26E Revenue** ($4.21B FY25) | Enterprise contract pricing (requires Akamai Ion delivery base; contact sales for production rates). | Free Evaluation tier (unlimited time, non-production) or Free Trial via Akamai Ion; capped at **200 EdgeWorker IDs**, **512 KB** compressed bundle, **10 ms CPU / 1.5 MB RAM** (Basic Compute). |
| **[Vercel (Firewall Challenge & Custom Error Routing)](https://vercel.com)** | Frontend cloud platform offering custom `404`/`500` static fallback pages, Vercel Firewall bot challenge screens, IP blocking, and Edge Middleware maintenance redirects. | **$9.3B Valuation** (~$500M–$700M ARR) | Pro starts at **$20/month** per deploying seat (includes $20/month pooled usage credit). | Hobby free forever plan (non-commercial) includes **100 GB/month** bandwidth, **1M edge requests/month**, **1M function invocations/month**, and 4 hours active CPU. |
| **[Netlify (Custom Error Pages & Edge Middleware)](https://netlify.com)** | Composable web platform supporting declarative `_redirects` custom `404`/`500` error pages, password-protected previews, and Deno-powered Edge Functions for dynamic request interception. | **$2B Valuation** (~$130M ARR) | Pro starts at **$20/month** (3,000 monthly credits, unlimited team members). | Free forever plan includes **300 credits/month** (hard limit; sites pause when exhausted) and 1-day log/analytics retention. |
| **[Fastly (Synthetic Edge Responses & Waiting Room)](https://fastly.com)** | Programmable edge cloud allowing engineers to serve synthetic `503`/`504` branded error pages, edge maintenance screens, and virtual waiting rooms directly from VCL or Fastly Compute. | **$744M–$748M FY26E Revenue** ($624M FY25) | Pay-as-you-go starts at **$0.08–$0.12/GB** (North America/Europe) after free allowance. | Free Developer tier (credit card required) includes **100–200+ GB/month** CDN bandwidth, **1M–2M CDN requests/month**, and **10M Compute (Wasm) requests/month**. |
| **[Better Stack (Status Pages & Uptime)](https://betterstack.com)** | Modern developer observability and incident management platform featuring fast, customizable branded status pages, automated uptime checks, and subscriber notifications. | **~$50M–$100M Est. Valuation** (~$3.4M–$3.8M ARR) | Paid responder plans start at **$29/month** (or ~$24–$25/month billed annually). | Free forever plan includes **1 status page** (Better Stack branded), **10 monitors/heartbeats** (3-min checks), and **3 GB logs** (3-day retention). |
| **[Instatus](https://instatus.com)** | Fast, static-generated hosted status page platform offering custom domains, automated monitoring integrations, and instant outage notifications. | **~$624K ARR** (Bootstrapped) | Pro starts at **$20/month** (or **$15/month** billed annually); Business starts at **$300/month**. | Starter free forever plan includes **1 public status page** (no custom domain), **15 monitors** (2-min checks), **200 email subscribers**, and **5 team members**. |
| **[Cachet (Hosted / Enterprise Distributions)](https://cachethq.io)** | Popular status page system with a clean Bootstrap interface, REST API for automated incident updates, scheduled maintenance notices, and multi-language support. | **Open-Source Core ($0)** (3rd-party managed hosts) | Core software is **$0** (BSD-3-Clause self-hosted); third-party managed hosting (e.g., Stellar Hosted) starts at **€49/month**. | Self-hosted core has **no artificial limits** (unlimited components, metrics, subscribers); third-party managed hosts offer time-limited trials rather than a permanent free tier. |

---

## 🔓 Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending):*

- **[Uptime Kuma](https://github.com/louislam/uptime-kuma)** [![Stars](https://img.shields.io/github/stars/louislam/uptime-kuma?style=social&color=white)](https://github.com/louislam/uptime-kuma/stargazers)  
  Self-hosted open-source monitoring tool featuring built-in public status pages, incident banners, SSL/HTTP health checks, and 90+ notification integrations.

- **[Caddy (`caddyserver/caddy` with `handle_errors`)](https://github.com/caddyserver/caddy)** [![Stars](https://img.shields.io/github/stars/caddyserver/caddy?style=social&color=white)](https://github.com/caddyserver/caddy/stargazers)  
  Modern, memory-safe open-source web server and edge reverse proxy written in Go featuring declarative `handle_errors` blocks for serving branded `404`/`502`/`503` templates and maintenance modes.

- **[Traefik](https://github.com/traefik/traefik)** [![Stars](https://img.shields.io/github/stars/traefik/traefik?style=social&color=white)](https://github.com/traefik/traefik/stargazers)  
  Cloud-native edge router and reverse proxy with `errors` middleware for intercepting upstream 4xx/5xx responses and serving custom branded error pages.

- **[NGINX](https://github.com/nginx/nginx)** [![Stars](https://img.shields.io/github/stars/nginx/nginx?style=social&color=white)](https://github.com/nginx/nginx/stargazers)  
  High-performance HTTP reverse proxy and edge web server supporting `error_page` directives, maintenance mode flags, and custom upstream failover responses.

- **[Envoy Proxy](https://github.com/envoyproxy/envoy)** [![Stars](https://img.shields.io/github/stars/envoyproxy/envoy?style=social&color=white)](https://github.com/envoyproxy/envoy/stargazers)  
  Cloud-native L7 edge and service proxy featuring `local_reply` configuration for customizing synthetic error responses, rate-limit screens, and maintenance pages.

- **[Anubis (`TecharoHQ/anubis`)](https://github.com/TecharoHQ/anubis)** [![Stars](https://img.shields.io/github/stars/TecharoHQ/anubis?style=social&color=white)](https://github.com/TecharoHQ/anubis/stargazers)  
  Viral open-source HTTP reverse-proxy firewall written in Go that protects upstream websites from aggressive AI scrapers and DDoS bots using a lightweight SHA-256 Proof-of-Work browser challenge page.

- **[SafeLine WAF (`chaitin/SafeLine`)](https://github.com/chaitin/SafeLine)** [![Stars](https://img.shields.io/github/stars/chaitin/SafeLine?style=social&color=white)](https://github.com/chaitin/SafeLine/stargazers)  
  Self-hosted open-source Web Application Firewall featuring semantic attack analysis, bot challenge pages, and custom block templates.

- **[Upptime](https://github.com/upptime/upptime)** [![Stars](https://img.shields.io/github/stars/upptime/upptime?style=social&color=white)](https://github.com/upptime/upptime/stargazers)  
  Zero-server open-source uptime monitor and status page powered entirely by GitHub Actions, GitHub Issues (for incident updates), and GitHub Pages.

- **[CrowdSec](https://github.com/crowdsecurity/crowdsec)** [![Stars](https://img.shields.io/github/stars/crowdsecurity/crowdsec?style=social&color=white)](https://github.com/crowdsecurity/crowdsec/stargazers)  
  Open-source collaborative IPS/WAF engine (with NGINX/Caddy/Traefik bouncers) that dynamically triggers CAPTCHA challenge pages or IP bans at the reverse proxy upon detecting attacks.

- **[Cachet (`cachethq/cachet`)](https://github.com/cachethq/cachet)** [![Stars](https://img.shields.io/github/stars/cachethq/cachet?style=social&color=white)](https://github.com/cachethq/cachet/stargazers)  
  Flagship open-source status page system built on Laravel featuring component health indicators, incident timelines, scheduled maintenance announcements, and webhook/API automation.

- **[Gatus](https://github.com/TwiN/gatus)** [![Stars](https://img.shields.io/github/stars/TwiN/gatus?style=social&color=white)](https://github.com/TwiN/gatus/stargazers)  
  Developer-oriented open-source health dashboard and status page configured via YAML that evaluates HTTP/DNS/TCP assertions and displays clean uptime history badges.

- **[BunkerWeb](https://github.com/bunkerity/bunkerweb)** [![Stars](https://img.shields.io/github/stars/bunkerity/bunkerweb?style=social&color=white)](https://github.com/bunkerity/bunkerweb/stargazers)  
  Next-generation, open-source Web Application Firewall (WAF) built on NGINX featuring built-in antibot challenge screens (CAPTCHA/cookie/JS challenges), custom error pages, and CrowdSec integration.

- **[OpenStatus](https://github.com/openstatusHQ/openstatus)** [![Stars](https://img.shields.io/github/stars/openstatusHQ/openstatus?style=social&color=white)](https://github.com/openstatusHQ/openstatus/stargazers)  
  Modern open-source synthetic monitoring platform and status page builder enabling multi-region latency checks, incident updates, and custom domains.

- **[Coraza WAF](https://github.com/corazawaf/coraza)** [![Stars](https://img.shields.io/github/stars/corazawaf/coraza?style=social&color=white)](https://github.com/corazawaf/coraza/stargazers)  
  Enterprise-grade open-source OWASP CRS-compatible WAF library written in Go for Caddy, Envoy, and Traefik edge proxies.

- **[ALTCHA](https://github.com/altcha-org/altcha)** [![Stars](https://img.shields.io/github/stars/altcha-org/altcha?style=social&color=white)](https://github.com/altcha-org/altcha/stargazers)  
  Self-hosted, GDPR-compliant, open-source Proof-of-Work CAPTCHA and challenge widget requiring zero cookies, zero fingerprinting, and zero third-party tracking servers.

- **[mCaptcha](https://github.com/mCaptcha/mCaptcha)** [![Stars](https://img.shields.io/github/stars/mCaptcha/mCaptcha?style=social&color=white)](https://github.com/mCaptcha/mCaptcha/stargazers)  
  Privacy-first, open-source Proof-of-Work anti-bot system written in Rust that protects web endpoints and challenge screens without invasive visual puzzles.

- **[Statping-ng](https://github.com/statping-ng/statping-ng)** [![Stars](https://img.shields.io/github/stars/statping-ng/statping-ng?style=social&color=white)](https://github.com/statping-ng/statping-ng/stargazers)  
  Self-hosted open-source status page and monitoring server built in Go with built-in Prometheus metrics, incident announcements, and a single-binary deployment.

- **[Vigil](https://github.com/valeriansaliou/vigil)** [![Stars](https://img.shields.io/github/stars/valeriansaliou/vigil?style=social&color=white)](https://github.com/valeriansaliou/vigil/stargazers)  
  Fast, lightweight open-source microservices status page written in Rust monitoring active probes, system load, and application heartbeats with Slack/Matrix/Webhook alerts.

- **[Friendly Captcha](https://github.com/FriendlyCaptcha/friendly-challenge)** [![Stars](https://img.shields.io/github/stars/FriendlyCaptcha/friendly-challenge?style=social&color=white)](https://github.com/FriendlyCaptcha/friendly-challenge/stargazers)  
  Privacy-first Proof-of-Work bot protection widget that solves cryptographic puzzles in the background without requiring user interaction.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Edge-Error-Challenge-Pages&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Edge-Error-Challenge-Pages&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Edge Error & Challenge Pages**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your SRE, DevOps, and security community

You can also support my open-source work by buying me a coffee via my **[GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)** ☕.
