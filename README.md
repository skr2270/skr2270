# Hi there, I'm Sai Kumar Rayavarapu 👋

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sai-kumar-rayavarapu-167a6a2b0)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/skr2270)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sk.r.2270@gmail.com)
[![Portfolio / Projects](https://img.shields.io/badge/Architecture-Portfolio-blueviolet?style=for-the-badge&logo=codeforces&logoColor=white)](#-flagship-architectural-projects)

**Fractional CTO & Independent Solutions Architect**  
Partnering with startups & businesses on Distributed Microservices, Domain-Driven GraphQL Platforms, Headless Mobile Commerce, Document Intelligence & Cloud Systems.

</div>

---

### 👨‍💻 About Me

I am an independent **Fractional CTO and Principal Full-Stack Architect** with over 6 years of hands-on expertise taking products from research and system design to production scale—spanning distributed microservices, cross-platform mobile apps, cloud DevOps, FinOps, and enterprise cybersecurity.

- 💼 **Flagship Contract Partner:** Retained Contract Architect at **Gig Jobs India Private Limited** (*transitioned from Full-Time to Contract Partner in Dec 2026*), leading an Nx monorepo of 9 NestJS microservices, gRPC inter-service communication, Next.js 16 portals, React Native mobile apps, and 64.5% AWS FinOps optimization.
- 🏢 **Independent Consulting Practice:** Partnering as Fractional CTO with businesses like **The Horizon Collections** and **Rate My Employee (RME)**—shipping headless mobile commerce on Google Cloud Run, NestJS + PostGIS SaaS platforms, App Store / Play Store launches, Zoho POS/Razorpay/Shiprocket integrations, and retail staff enablement.
- 🎓 **Postgraduate Studies:** M.S. in Computer Science at **Woolf** (Licensed European Higher Education Institution, MFHEA License `2019-015` / ECTS).
- 🛡️ **Cybersecurity Foundation:** Former Cybersecurity Analyst (VAPT, Network Security, Digital Forensics & Incident Response) bringing security-by-design, DigiLocker KYC, and DPDPA 2023 compliance to every client build.
- ⚡ **AI-Augmented Velocity:** Utilizing AI development workflows across research, architecture, implementation, security auditing, and deployment.
- 📍 **Location:** Visakhapatnam, Andhra Pradesh, India *(Working with clients globally — Remote / Hybrid)*.

---

### 🚀 Flagship Architectural Projects

#### 1. Gig Jobs India (GJI) — *Retained Contract Ecosystem*
*High-Throughput 3-Persona Gig Workforce & Marketplace Infrastructure*
- **Full-Stack Ecosystem & Mobile:** 9 NestJS microservices in an Nx Monorepo (`gateway`, `auth`, `user`, `job`, `chat`, `notification`, `file`, `request`, `lookup`), Next.js 16 SSR marketplace (`gji-portal`: geo-matched Near-Me feed, quiet-hours scheduling, normalized 1–10 `JobReview` system, Google for Jobs `JobPosting` JSON-LD), static Next.js 16 console (`gji-admin`), and React Native `0.82.1` app (`gji-mobile` with OTP attendance check-in/out & GPS geofencing, hiring progress, & live chat).
- **gRPC, Queues, Invoices & Master Data:** Internal **gRPC (`Port 50051`)** RPCs (`CreditWallet`, `DebitWallet`, `GetSubscription`), 4-queue **BullMQ** + native Queue Manager (`/queues`) & Bull Board, **Socket.IO Redis Adapter**, `pdfkit` streamed **GST Rule 46 Tax Invoices** (<10 MB RAM), **160K+ IFSC & 155K+ Indian pincode** lookup service, and **NestJS Observe** distributed tracing.
- **Ops, FinOps & Security:** Built Redis-cached `profile.config` (<2ms hits), POV Avatar Framing, coupon/subscription billing, India heatmap, and a **42-procedure In-App Operations SOP Hub (`/sop`, `/help`)**; decommissioned unused Amazon MQ brokers (**64.5% / ~$95/mo AWS savings**), remediated 4 P0 vulns, cut sessions to `httpOnly` cookies, and deployed on **AWS EC2 (PM2 + Nginx SSL)**, **Amazon RDS PostgreSQL**, **ElastiCache Redis**, **AWS S3 / Cloudflare R2**, and **Netlify**.

#### 2. The Horizon Collections (HC) — *Headless Commerce & Retail Transformation*
*Headless Mobile Commerce & Multi-Store Retail Digital Transformation*
- **Mobile & Auth Security:** React Native / **Expo SDK 58 CNG** (`com.thehorizoncollections.app`) with Hermes, **21 Jest suites (183 tests)**, ProGuard/R8, **Android Keystore TEE**, **Shopify Storefront GraphQL (85% CDN payload cut)**, **OAuth 2.0 + RFC 7636 PKCE** Customer Account API, **Expo Observe**, and **EAS Build / Update OTA**.
- **Cloud Run BFF, Checkout & Logistics:** Containerized **Node.js 22 LTS Fastify BFF** on **Google Cloud Run (`asia-south1`)** handling raw-body `X-Breeze-Signature` HMAC-SHA256 webhooks, 503 circuit breaking, **Google Cloud Pub/Sub**, deduplicated **FCM HTTP v1**, 24-hr OAuth token rotation, dynamic multi-provider checkout (**Breeze / super.money Blaze SDK, Razorpay Magic, GoKwik**, UPI intent, native fallback), and live **4-carrier AWB tracking (`DTDC, Delhivery, India Post, Ekart`)**.
- **Business Operations:** Integrated Zoho POS, PhonePe, Shiprocket, MyOperator, Bitespeed & Linkfliq (Hey Pipr), scaled 4 retail stores (Visakhapatnam & Hyderabad), configured Google Merchant Center profiles, and trained store staff.

#### 3. PDF Consolidator — *Statutory Document Intelligence Engine*
*Enterprise Document Intelligence, Layout Auditor & Statutory Logistics Engine*
- **Layout Analyzer & Multi-ERP Parsing:** Python 3.10+ **5-module Layout & QC Audit Analyzer** (`geometry`, `typography`, `palette`, `table_grid`, flagging `Qty × Rate ≠ Amount` mismatches & ID gaps), multi-ERP parsers (**Zoho POS/Inventory, Tally, Spatial**) + OCR fallback, cloud-drive hydration check, and circular ingestion guards.
- **Consolidation, PDF/Excel & Web UI:** Incremental `--delta-report` & `--exclude-bags` 3-tuple SKU consolidation `(SKU, Cost Price, HSN)` with Indian currency words (`Crores/Lakhs/Paise`), two-pass **ReportLab GST Rule 55** delivery challans, Fleet Vehicle Manifests, 3-tab Excel (`.xlsx`) checklists, and **Flask Interactive Web Dashboard (`app.py`, `:8050`)** backed by SQLite & 8 `pytest` suites.

#### 4. Rate My Employee (RME) — *Enterprise Workforce Governance Platform*
*Enterprise Workforce Governance, Verification & Rating Ecosystem (`ratemyemployee.in`)*
- **Architecture & Privacy:** Domain-driven **NestJS v11** backend (**21 feature modules**, 3 REST controllers, 4-bucket `CustomThrottlerGuard`), **Apollo Server v4 GraphQL**, **PostgreSQL 16 + PostGIS** (27 migrations), salted HMAC-SHA256 `aadhaarHash` deduplication (zero plaintext Aadhaar), DigiLocker PKI validation, and **Next.js 15** portal (same-origin `/graphql` proxy + **`pdf-lib` / `jszip` vector QR poster engine**).
- **Mobile & Publishing:** **52-screen React Native (`v2.1.6`)** app across 5 journeys live on **Google Play Store** (Android 15 16 KB ELF alignment, MLKit QR scanner) and **Apple App Store** (Guideline 5.1.1(v)), running DigiLocker Aadhaar KYC & GSTIN checks on **Ubuntu 24.04 LTS (`PM2` + `Nginx TLS 1.3`)**.

#### 5. FluxRush & FluxRush Mobile — *Low-Latency CV Arcade Engine*
*Ultra-Low Latency Real-Time Finger-Tracking Arcade Game & CV Engine*
- **Threading Pipeline:** Decoupled dual-loop architecture running **MediaPipe** Hand Landmarker in Web Workers (20–30 FPS, automatic GPU-to-CPU fallback) while rendering at 60–120 FPS (<50ms latency) with auto-handover to touch/keyboard controls.
- **Signal Processing & Mobile Engine:** Adaptive 1Euro filter, Kalman drift reset, $O(1)$ spatial hash grid, double-buffered glow sprite cache, adaptive quality watchdog, colorblind-safe mode, 1,000+ particle stress test, **React Native Skia** C++ GPU canvas, **Vision Camera** (Kotlin/Swift), and procedural WebAudio synthesis.

#### 6. [Code My Resume (CMR)](https://github.com/skr2270/CodeMyResume)
*Architecture & Spec Complete (`v0.1.0-alpha`) — Ground-Truth Codebase-to-Career Compiler*
- **Design & Capabilities:** Offline scanner & compiler architecture covering multi-repo structural topology (microservices vs. modular monolith), git branch/remote & `Co-authored-by:` telemetry, non-git ZIP safety, Hybrid Corporate / NDA Brag-Doc Mode, multi-stack Java/.NET/IaC/ML discovery, `sanitizer.py` InfoSec redaction, and `ResumeAST` compilation into Two-Pass ReportLab PDF, HTML, Markdown, GitHub `README.md`, and LinkedIn Packs *(Phase 1 Python CLI implementation next)*.

#### 7. UWA 3D Experience — *Scroll-Driven WebGL Documentary*
*Immersive Scroll-Driven 5-Act WebGL 3D Cinematic Journey*
- **WebGL & Performance:** React 18, Vite 7, Three.js, R3F, Drei, Lenis 1.3, and GSAP 3.15 featuring custom GLSL XZ water mirror, `FluidCoreOrb` Fresnel sphere, Voronoi caustics, `onBeforeCompile` bottle/meniscus slosh shaders (`300ml–20L` PET/Jar), Frame-0 `gl.compile` pre-warm, 0-Hz React re-renders, zero-FBO mobile ACES fallback, `0` `knip` dead-code issues, and automated `llms.txt` deployed via **Hostinger Business** (`dev.uwawater.com` / `uwawater.com`).

#### 8. Kiki Photography — *Interactive Luxury Editorial Experience*
*Luxury Editorial Cinematography Brand Experience*
- **Creative Tech & Core Web Vitals:** Built with **Vite, Modern Vanilla JS, HTML5 Canvas 2D Engine, GSAP ScrollTrigger, Lenis, and Web Audio API**—featuring a Dual Aperture Engine (35mm/85mm) with iOS 0ms shutter acoustics, 2.5x macro loupe, 3D magazine spread, 120fps Canvas silk-wave & zari scrubber, **3-Way Color Lab** (`S-Log3` / `Kodak 2383 LUT` / `Master Grade`), Private Vault `<dialog>`, responsive **AVIF/WebP pipeline (`756.5 KB total` vs `~7.5 MB`)**, **100/100/100 Lighthouse**, 7-node Schema.org `@graph`, and `@vercel/analytics` on **Vercel Edge Network**.

---

### 🛠️ Technical Stack & Skills

```
┌──────────────────────────┬──────────────────────────────────────────────────────────────────┐
│ Domain                   │ Technologies & Frameworks                                        │
├──────────────────────────┼──────────────────────────────────────────────────────────────────┤
│ Languages                │ TypeScript, JavaScript (ESNext), Python 3, SQL, PHP              │
│ Full-Stack & 3D Web      │ Next.js 16/15 (React 19), React 18, Three.js/R3F (GLSL), Lenis,  │
│                          │ Tailwind CSS, GSAP, HTML5 Canvas 2D, Web Audio API, Flask        │
│ Mobile Engineering       │ React Native (0.82–0.87, Expo SDK 58 CNG & Bare), Shopify Skia,  │
│                          │ Vision Camera, EAS Build/OTA, ProGuard/R8, Android Keystore      │
│ Backend & Distributed    │ NestJS v11 (Nx Monorepo & Modular Design), gRPC, Apollo GraphQL, │
│                          │ BullMQ, Fastify, Express, Socket.IO Redis Adapter, NestJS Observe│
│ Databases & Caching      │ PostgreSQL 16, PostGIS, Amazon RDS, Redis (ElastiCache), MongoDB,│
│                          │ TypeORM, MySQL, SQLite                                           │
│ Cloud, DevOps & Deploy   │ AWS (EC2, RDS, S3, ElastiCache), Cloudflare R2, GCP (Cloud Run,  │
│                          │ Pub/Sub, FCM v1), Docker, Nginx, PM2, Hostinger/Netlify/Vercel   │
│ Security & Compliance    │ VAPT (Burp Suite, Nessus, Nmap, OWASP ZAP), DigiLocker KYC       │
│                          │ (HMAC-SHA256), DPDPA 2023, GST Rules 46/55, OAuth 2.0 PKCE       │
│ Business Integrations    │ Zoho POS/Inventory, Tally, PhonePe, Razorpay, Shiprocket, Breeze │
│                          │ (super.money), DTDC/Delhivery/Ekart, MyOperator, Bitespeed, GMC  │
└──────────────────────────┴──────────────────────────────────────────────────────────────────┘
```

---

### 🎓 Education

- **Master of Science (M.S.) in Computer Science**  
  *Woolf* (Licensed European Higher Education Institution, MFHEA License `2019-015` / ECTS)  
  *Expected Completion:* 2027  
  *Specialization: Advanced Distributed Systems, Scalable Cloud Architecture, Machine Learning, System Design*
- **Bachelor of Technology (B.Tech) in Computer Science & Engineering**  
  *Viswanadha Institute of Technology and Management (JNTUK)* | Graduated: April 2022

---

### 📬 How We Can Work Together & Client Inquiries

Partnering independently with founders, funded startups, and scaling businesses:
- **1-Week Architecture, AWS FinOps & VAPT Security Audit** *(Fixed-scope diagnostic targeting cloud spend reductions and critical vulnerability remediation)*
- **Fractional CTO Retainers** *(End-to-end technical leadership, vendor/agency oversight, and architecture reviews)*
- **0-to-1 MVP, Mobile App & SaaS Delivery** *(Next.js, NestJS, React Native / Expo — Play Store & App Store launch ready)*

- **Email (Client Inquiries & Audits):** [sk.r.2270@gmail.com](mailto:sk.r.2270@gmail.com)
- **LinkedIn:** [linkedin.com/in/sai-kumar-rayavarapu-167a6a2b0](https://www.linkedin.com/in/sai-kumar-rayavarapu-167a6a2b0)
- **GitHub:** [@skr2270](https://github.com/skr2270)
- **Location:** Visakhapatnam, India (Remote Global)
