# Awesome-Edge-Error-Challenge-Pages

## Top Edge Error & Challenge Pages Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Custom Edge Error Pages (4xx/5xx/WAF), Proof-of-Work & Bot Challenge Screens, Waiting Rooms, Maintenance Pages & Incident Status Portals*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Edge Error & Challenge Pages**. These tools and middlewares render branded HTTP error pages (`403`, `404`, `429`, `502`, `503`, `504`), serve cryptographic Proof-of-Work (PoW) or privacy-preserving bot challenge screens, manage virtual waiting rooms during traffic surges, display static maintenance pages during origin outages, and host public incident status pages.



**Examples** include Cloudflare Custom Pages, Netlify, Vercel, Fastly, Akamai, AWS CloudFront, Atlassian Statuspage, Better Stack, Cachet, and Instatus (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, anti-bot Proof-of-Work challenge proxies (Anubis, GoAway, BunkerWeb), reverse-proxy custom error/maintenance interceptors (Caddy, NGINX, Traefik, Envoy), privacy-first CAPTCHA alternatives (ALTCHA, Friendly Captcha, mCaptcha), and open-source incident status pages (Cachet, Uptime Kuma, Gatus, Vigil) — ideal for SREs, edge security engineers, DevOps teams, and web architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Cloudflare Custom Pages, Turnstile & Waiting Room](https://cloudflare.com)** | Edge customization and protection suite enabling branded WAF block pages, 5xx origin error templates, Turnstile smart bot challenges, and virtual waiting rooms across 300+ global cities. | Pro starts at **$20/month** (billed annually) or **$25/month** (monthly); Business starts at **$200/month** (required for Waiting Room). | Free forever plan includes unlimited Turnstile verifications (up to 20 widgets, 10 hostnames/widget); Waiting Room is not included on Free/Pro. |
| **[Netlify (Custom Error Pages & Edge Middleware)](https://netlify.com)** | Composable web platform supporting declarative `_redirects` custom `404`/`500` error pages, password-protected previews, and Deno-powered Edge Functions for dynamic request interception. | Pro starts at **$20/month** (3,000 monthly credits, unlimited team members). | Free forever plan includes **300 credits/month** (hard limit; sites pause when exhausted) and 1-day log/analytics retention. |
| **[Vercel (Firewall Challenge & Custom Error Routing)](https://vercel.com)** | Frontend cloud platform offering custom `404`/`500` static fallback pages, Vercel Firewall bot challenge screens, IP blocking, and Edge Middleware maintenance redirects. | Pro starts at **$20/month** per deploying seat (includes $20/month pooled usage credit). | Hobby free forever plan (non-commercial) includes **100 GB/month** bandwidth, **1M edge requests/month**, **1M function invocations/month**, and 4 hours active CPU. |
| **[Fastly (Synthetic Edge Responses & Waiting Room)](https://fastly.com)** | Programmable edge cloud allowing engineers to serve synthetic `503`/`504` branded error pages, edge maintenance screens, and virtual waiting rooms directly from VCL or Fastly Compute. | Pay-as-you-go starts at **$0.08–$0.12/GB** (North America/Europe) after free allowance. | Free Developer tier (credit card required) includes **100–200+ GB/month** CDN bandwidth, **1M–2M CDN requests/month**, and **10M Compute (Wasm) requests/month**. |
| **[Akamai EdgeWorkers & Akamai Failover/Error Pages](https://akamai.com)** | Global edge delivery platform providing custom branded error responses, Bot Manager challenge pages, and origin-down failover templates at ISP edge PoPs. | Enterprise contract pricing (requires Akamai Ion delivery base; contact sales for production rates). | Free Evaluation tier (unlimited time, non-production) or Free Trial via Akamai Ion; capped at **200 EdgeWorker IDs**, **512 KB** compressed bundle, **10 ms CPU / 1.5 MB RAM** (Basic Compute). |
| **[AWS CloudFront (Custom Error Responses & AWS WAF Captcha)](https://amazon.com)** | Managed CDN supporting custom error page caching/mapping for HTTP 4xx/5xx status codes alongside AWS WAF challenge interstitials and CloudFront Functions. | CloudFront starts at **$0.085/GB** (first 10 TB/month in NA/EU); AWS WAF Captcha is **$0.40 per 1,000 CAPTCHA attempts**. | Always-free CloudFront tier includes **1 TB data transfer out** and **10M HTTP/HTTPS requests/month**; AWS WAF Captcha has no free tier. |
| **[Atlassian Statuspage](https://atlassian.com)** | Industry-standard hosted incident communication and status page service allowing teams to publish real-time outage updates, maintenance windows, and component health metrics. | Hobby starts at **$29/month** (250 subscribers, 5 team members, custom domain); Startup starts at **$99/month**. | Free forever plan (public pages only) includes **100 subscribers**, **2 team members**, **25 components**, and **2 metrics** (no custom domain/SMS). |
| **[Better Stack (Status Pages & Uptime)](https://betterstack.com)** | Modern developer observability and incident management platform featuring fast, customizable branded status pages, automated uptime checks, and subscriber notifications. | Paid responder plans start at **$29/month** (or ~$24–$25/month billed annually). | Free forever plan includes **1 status page** (Better Stack branded), **10 monitors/heartbeats** (3-min checks), and **3 GB logs** (3-day retention). |
| **[Cachet (Hosted / Enterprise Distributions)](https://cachethq.io)** | Popular status page system with a clean Bootstrap interface, REST API for automated incident updates, scheduled maintenance notices, and multi-language support. | Core software is **$0** (BSD-3-Clause self-hosted); third-party managed hosting (e.g., Stellar Hosted) starts at **€49/month**. | Self-hosted core has **no artificial limits** (unlimited components, metrics, subscribers); third-party managed hosts offer time-limited trials rather than a permanent free tier. |
| **[Instatus](https://instatus.com)** | Fast, static-generated hosted status page platform offering custom domains, automated monitoring integrations, and instant outage notifications. | Pro starts at **$20/month** (or **$15/month** billed annually); Business starts at **$300/month**. | Starter free forever plan includes **1 public status page** (no custom domain), **15 monitors** (2-min checks), **200 email subscribers**, and **5 team members**. |



## Open-Source GitHub Projects



- **[Anubis (`TecharoHQ/anubis`)](https://github.com)**  

  Viral open-source HTTP reverse-proxy firewall written in Go that protects upstream websites from aggressive AI scrapers and DDoS bots using a lightweight SHA-256 Proof-of-Work browser challenge page.



- **[GoAway](https://github.com)**  

  Fast, self-hosted open-source bot-mitigation reverse proxy written in Go serving customizable challenge pages, rate-limiting rules, and real-time block telemetry in front of web apps.



- **[BunkerWeb](https://github.com)**  

  Next-generation, open-source Web Application Firewall (WAF) built on NGINX featuring built-in antibot challenge screens (CAPTCHA/cookie/JS challenges), custom error pages, and CrowdSec integration.



- **[ALTCHA](https://github.com)**  

  Self-hosted, GDPR-compliant, open-source Proof-of-Work CAPTCHA and challenge widget requiring zero cookies, zero fingerprinting, and zero third-party tracking servers.



- **[mCaptcha](https://github.com)**  

  Privacy-first, open-source Proof-of-Work anti-bot system written in Rust that protects web endpoints and challenge screens without invasive visual puzzles.



- **[PowShield / Cap (`capjs/cap`)](https://github.com)**  

  Lightweight, modern open-source SHA-256 Proof-of-Work CAPTCHA and edge challenge page library offering an ultra-fast, self-hostable alternative to Cloudflare Turnstile and reCAPTCHA.



- **[Caddy (`caddyserver/caddy` with `handle_errors`)](https://github.com)**  

  Modern, memory-safe open-source web server and edge reverse proxy written in Go featuring declarative `handle_errors` blocks for serving branded `404`/`502`/`503` templates and maintenance modes.



- **[NGINX (`error_page` & `proxy_intercept_errors`)](https://github.com)**  

  Ubiquitous open-source edge web server and reverse proxy capable of intercepting upstream 4xx/5xx errors (`proxy_intercept_errors on`) and serving local static HTML maintenance/error pages when backends fail.



- **[OpenResty](https://github.com)**  

  Programmable NGINX + LuaJIT edge platform widely used to build custom Lua-driven bot challenge interstitials, cookie challenges, dynamic waiting rooms, and branded error pages.



- **[Traefik Proxy (`Errors` & `RateLimit` Middleware)](https://github.com)**  

  Cloud-native open-source edge router featuring built-in `Errors` middleware to catch backend HTTP error codes and proxy them to a dedicated custom error/maintenance page service.



- **[Envoy Proxy](https://github.com)**  

  CNCF graduated cloud-native edge proxy supporting `local_reply_config` to customize HTTP error status bodies, headers, and maintenance responses directly at the edge.



- **[HAProxy](https://github.com)**  

  High-performance open-source TCP/HTTP load balancer featuring `errorfile` and `http-request return` directives to serve instant, zero-dependency custom 503/504/429 pages from memory.



- **[Tarampampam Error Pages (`tarampampam/error-pages`)](https://github.com)**  

  Popular open-source Docker microservice and static template collection providing sleek, responsive, multi-theme HTTP error pages (`400`–`504`) ready for Traefik, NGINX, Caddy, and Ingress-NGINX.



- **[Cachet (`cachethq/cachet`)](https://github.com)**  

  Flagship open-source status page system built on Laravel featuring component health indicators, incident timelines, scheduled maintenance announcements, and webhook/API automation.



- **[Uptime Kuma](https://github.com)**  

  Self-hosted open-source monitoring tool featuring built-in public status pages, incident banners, SSL/HTTP health checks, and 90+ notification integrations.



- **[Gatus](https://github.com)**  

  Developer-oriented open-source health dashboard and status page configured via YAML that evaluates HTTP/DNS/TCP assertions and displays clean uptime history badges.



- **[OpenStatus](https://github.com)**  

  Modern open-source synthetic monitoring platform and status page builder enabling multi-region latency checks, incident updates, and custom domains.



- **[Vigil](https://github.com)**  

  Fast, lightweight open-source microservices status page written in Rust monitoring active probes, system load, and application heartbeats with Slack/Matrix/Webhook alerts.



- **[Statping-ng](https://github.com)**  

  Self-hosted open-source status page and monitoring server built in Go with built-in Prometheus metrics, incident announcements, and a single-binary deployment.



- **[Upptime](https://github.com)**  

  Zero-server open-source uptime monitor and status page powered entirely by GitHub Actions, GitHub Issues (for incident updates), and GitHub Pages.



### Additional Strong Open-Source Options



- **[CrowdSec (with NGINX/Caddy/Traefik Bouncers)](https://github.com)** — Open-source collaborative IPS/WAF engine that dynamically triggers CAPTCHA challenge pages or IP bans at the reverse proxy upon detecting attacks.

- **[SafeLine WAF (`chaitin/SafeLine`)](https://github.com)** — Self-hosted open-source Web Application Firewall featuring semantic attack analysis, bot challenge pages, and custom block templates.

- **[Coraza WAF](https://github.com)** — Enterprise-grade open-source OWASP CRS-compatible WAF library written in Go for Caddy, Envoy, and Traefik edge proxies.
