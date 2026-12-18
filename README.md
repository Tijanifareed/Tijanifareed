<!-- HEADER -->
<div align="center">


```

███████╗ █████╗ ██████╗ ███████╗███████╗██████╗
██╔════╝██╔══██╗██╔══██╗██╔════╝██╔════╝██╔══██╗
█████╗  ███████║██████╔╝█████╗  █████╗  ██║  ██║
██╔══╝  ██╔══██║██╔══██╗██╔════╝██╔══╝  ██║  ██║
██║     ██║  ██║██║  ██║███████╗███████╗██████╔╝
╚═╝     ╚═╝  ╚═╝╚═╝  ╚═╝╚══════╝╚══════╝╚═════╝

```

### **Fareed Tijani** | Full-Stack Software Engineer
#### `Backend · AI Systems · Frontend · Mobile · Product Engineering`

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://fareedtijani.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/fareed-tijani-b693492b9/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:fareedtijani2810@gmail.com)
[![HireJourney](https://img.shields.io/badge/HireJourney-5795c2?style=for-the-badge&logoColor=white)](https://hirejourney-alpha.vercel.app/)

</div>

---

## ⚡ The short version

I build and ship production software across **backend, frontend, mobile, and AI**.

I'm the founder and sole engineer behind **[HireJourney](https://hirejourney-alpha.vercel.app)** (AI career platform) and the builder of **FlameTrack** (LPG distribution and fleet operations platform). Beyond those, I've built AI agents, Flutter apps, e-commerce platforms, logistics systems, and backend APIs across fintech, healthcare, e-commerce, and logistics.

I work comfortably in existing codebases and from a blank repository. I learn quickly, ship fast, and use AI throughout my workflow to research, implement, debug, and iterate faster while still understanding, testing, and taking ownership of what I ship.

---

## 🚀 Flagship: HireJourney *(Live in Production)*

<div align="center">

**[→ Hirejourney ←](https://hirejourney-alpha.vercel.app)**

</div>

> An AI career platform helping job seekers analyze opportunities, improve resumes, practice interviews, track applications, and get personalized career guidance. **Designed, engineered, and shipped solo.**

### What's under the hood


```

✦ 40+ production REST APIs                  ✦ 1,000+ resumes processed
✦ 1,500+ ATS reports generated              ✦ Personalized AI career agent (Aria)
✦ Async LLM workflows + multi-model routing  ✦ React frontend + Chrome Extension
✦ JWT auth + Redis token blacklisting        ✦ 5+ job boards supported
✦ Paystack + Lemon Squeezy payments          ✦ IP-based local/global payment routing
✦ Webhooks + rate limiting                   ✦ Automated CI/CD

```

### Aria - Personalized AI Career Agent

Aria isn't just a chatbot sitting beside the application. It uses a user's **resume, job-fit analyses, interview history, applications, and ongoing career activity** as persistent context, incorporating new activity over time to build a sharper understanding of their **skills, gaps, interview performance, applications, and career goals**.

### Stack

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![OpenRouter](https://img.shields.io/badge/OpenRouter-FF6B35?style=flat-square&logoColor=white)
![Paystack](https://img.shields.io/badge/Paystack-00C3F7?style=flat-square&logoColor=white)
![Lemon Squeezy](https://img.shields.io/badge/Lemon%20Squeezy-7C3AED?style=flat-square&logoColor=white)
![Fly.io](https://img.shields.io/badge/Fly.io-7C3AED?style=flat-square&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)

---

## 🔥 FlameTrack - LPG Distribution & Fleet Operations Platform *(Live)*

> A full-stack LPG distribution and fleet operations platform bringing gas plants, retail outlets, operations managers, and delivery drivers into one synchronized operational system.

### The Problem

Managing an LPG distribution business spans inventory, tanker refills, retail sales, delivery trips, staff attendance, approvals, and financial records. Handled manually or across disconnected systems, inventory discrepancies and poor visibility quickly pile up. FlameTrack centralizes these workflows with real-time visibility across roles.

### 1. Backend Architecture & Auth

I chose Java deliberately after spending much of my recent backend time in Python—wanting to sharpen my Java and Spring Boot skills on a substantial, production-style system rather than revisiting tutorials.

The backend uses a layered architecture separating controllers, services, repositories, entities, and security components:

- Java 21, Spring Boot 4.1.2, Spring Data JPA/Hibernate, and Spring Validation
- PostgreSQL hosted on Neon, S3-compatible storage via Neon Bucket, and Spring Boot Actuator for health monitoring
- Spring Security with stateless JWT access/refresh tokens (`JJWT`), token versioning for session invalidation, and a custom access revocation filter

### 2. Real-Time Synchronization (SSE)

To avoid staff manually refreshing dashboards for sales, refill requests, approvals, or deliveries, I built an authenticated Server-Sent Events (SSE) layer:

- **Backend:** `SseEmitter` with `@TransactionalEventListener(phase = AFTER_COMMIT)` so events broadcast only after committed transactions, 25s heartbeats, 30m timeouts, and proxy buffering controls (`Cache-Control`, `X-Accel-Buffering`)
- **Frontend:** Custom streaming with Fetch API, `ReadableStream`, and `TextDecoder`, automatic JWT refresh, exponential backoff reconnection, debounced sync triggers, browser focus/online/visibility syncing, and 20s fallback polling

### 3. Inventory Integrity & Concurrency Control

To prevent negative inventory and double-counted updates under concurrent requests:

- Pessimistic database locking (`LockModeType.PESSIMISTIC_WRITE`)
- Atomic conditional stock decrements (`decrementStockIfSufficient`)
- Idempotent transaction identifiers (`clientTransactionId`)

### 4. Role-Based Workspaces

Five distinct operational workspaces tailored to each role's responsibilities: **Super Admin**, **Operations Manager**, **Plant Manager**, **Retail Attendant**, and **Keke Driver**—backed by the stateless JWT and administrative access revocation system above.

### 5. GPS-Geofenced Operations & Accountability

- GPS-geofenced staff attendance and sales logging (verifying retail attendants are within the registered station's permitted area before recording a sale)
- Photo-proof verification for tanker refills and Keke deliveries
- Immutable audit vault for operational activities

### 6. Automated Testing & API Documentation

- Unit and integration tests using **JUnit 5**, **Mockito**, and **Spring MockMvc** covering business logic, concurrency rules, RBAC enforcement, JWT filters, and SSE broadcasting
- Interactive REST API docs via **Springdoc OpenAPI / Swagger UI**

### Stack

![Java 21](https://img.shields.io/badge/Java%2021-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React%2019-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Fly.io](https://img.shields.io/badge/Fly.io-7C3AED?style=flat-square&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black)

### Try It Out

Preconfigured demo accounts are available for all five roles—no registration required.

- 🌐 [Open Live Application](https://lpg-frontend.fly.dev/dashboard)
- 📖 [Explore API Documentation](https://lpg-distribution-api.fly.dev/swagger-ui/index.html#)

**What's next:** Extending FlameTrack beyond internal plant operations so external retail shops can discover nearby LPG plants and place orders directly.

---

## 🛠 Full-Stack Arsenal

```python
stack = {
    "backend": [
        "Python · FastAPI · Django · Flask",
        "Java 21 · Spring Boot · Spring Security",
        "Node.js · REST APIs"
    ],

    "frontend": [
        "React · Next.js · TypeScript",
        "Vite · TailwindCSS · Responsive UI"
    ],

    "mobile": [
        "Flutter · Dart · Riverpod · Dio"
    ],

    "ai": [
        "AI Agents · LLM Orchestration",
        "Multi-Model Routing · Prompt Engineering",
        "Claude · GPT · Gemini · DeepSeek · OpenRouter"
    ],

    "databases": [
        "PostgreSQL · MySQL · MongoDB",
        "Redis · Supabase · Neon"
    ],

    "orm": [
        "SQLAlchemy · Alembic · Drizzle ORM",
        "Spring Data JPA · Hibernate"
    ],

    "payments_integrations": [
        "Paystack · Lemon Squeezy",
        "KYC · Webhooks · API Integrations"
    ],

    "cloud_infrastructure": [
        "Docker · Fly.io · Vercel",
        "Firebase · Cloudflare · CI/CD"
    ],

    "testing_tooling": [
        "Pytest · Jest · JUnit 5",
        "Mockito · Spring MockMvc",
        "Postman · Swagger/OpenAPI · Git · pnpm"
    ]
}

```

---

## 📂 Notable Projects

### 📈 Crypto Signal Agent - Adaptive AI Market Analysis

> An AI-driven trading-analysis agent combining live market data, financial news, technical indicators, funding data, and historical signal outcomes to generate and refine trading analyses.

Collects data from multiple sources, runs technical and fundamental analysis, and uses Claude through OpenRouter to reason over combined context. Past signal outcomes are fed back into subsequent runs rather than treating each signal as isolated. Signals are delivered in real time via Telegram.

`Python · FastAPI · Pandas · OpenRouter · Claude · Redis · NeonDB · CoinGecko · Binance API · Docker · Fly.io`

---

### 👟 Shoe Store E-Commerce Platform

> A full-stack footwear retailer platform with a customer storefront and separate admin dashboard for managing products, inventory, and orders.

[`Live Demo →`](https://lamore.com.ng)

`Next.js · TypeScript · PostgreSQL · Drizzle ORM · Cloudinary · Paystack`

---

### 🦻 CommsBridge - AI Assistive Mobile App

> An assistive mobile app helping hearing-impaired users follow conversations and identify environmental hazards.

Built the Flutter app alongside backend AI services for speech-to-text transcription, multilingual translation, conversation summarization, and sound-event detection (alarms, sirens) using TensorFlow's YAMNet—cutting audio-processing time by ~**40%**.

`Flutter · Dart · Java · Spring Boot · Python · FastAPI · TensorFlow · YAMNet · Gemini · AssemblyAI · Cloudinary · MySQL`

---

### 💄 Fabhands - Client Acquisition Platform

> A link-in-bio digital brochure for a UK-based freelance makeup artist, replacing repetitive DM/WhatsApp pricing and availability chats with service details, pricing, and direct booking.

[`Live Demo →`](https://fabhands-link.vercel.app/)

`React · Vite · TailwindCSS · Vercel`

---

### 📦 Consumer Data Ingestion System

> A backend system for ingesting, storing, and querying large consumer datasets with multi-field filtering and offset-based pagination, separating ingestion from query logic.

`Python · Django · PostgreSQL · Railway · Render · Postman`

---

### 📓 Trading Journal

> A personal trading journal built to track trades and performance over time and answer a simple question: **am I actually improving, or does it just feel that way?**

[`Live Demo →`](https://my-trading-journal-hazel.vercel.app/)

`TypeScript · Drizzle ORM · Supabase`

---

## 💼 Experience

### Semicolon Labs - Software Engineer

**August 2026 – Present**

Working across 3 production products in a shared pnpm monorepo, building responsive Next.js interfaces, translating Figma designs into production-ready components, integrating REST APIs, and contributing through GitHub pull requests and code reviews.

### HireJourney - Founder & Solo Engineer

**October 2025 – Present**

Built and operate the platform end to end across frontend, backend, AI systems, payments, browser extension, and infrastructure.

### Meerge Africa - Backend Developer

**May 2025 – June 2025**

Built and maintained 25+ REST APIs supporting logistics, orders, payments, and KYC workflows, including Paystack integrations, Redis caching, OTP authentication, testing, and CI/CD.

### 3ribe - Mobile Developer

**February 2025 – April 2025**

Worked on a Flutter-based mobile application, improving responsive interfaces and the overall user experience.

### Semicolon Africa - Software Engineering Fellow

**February 2024 – February 2025**

Built backend systems and REST APIs for web and mobile applications while contributing to sprint planning, code reviews, testing, and mentoring.

---

## 📌 About the Repositories

A significant portion of my production work—**including the full HireJourney codebase**—lives in private repositories. Some client projects are protected by NDA (including fintech and healthcare apps involving KYC, payments, and mobile development), and earlier work includes internal products without public commit trails.

**What's public here is only a fraction of what I've built and shipped.** I'm gradually building more in public through open-source projects, technical write-ups, and case studies.

---

## 🤖 How I Build

I use AI as part of my normal engineering workflow—not as a replacement for understanding the code—to research unfamiliar codebases, explore approaches, prototype, debug, review alternatives, and move faster through repetitive work.

---

## 📬 Let's Talk

If you're building something ambitious and need an engineer who can **take a problem from idea to production**, I'm open to remote opportunities and relocation.

📧 **fareedtijani2810@gmail.com**

[Portfolio](https://fareedtijani.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/fareed-tijani-b693492b9/) · [HireJourney](https://hirejourney-alpha.vercel.app)

---

Build it. Ship it. Learn from it. Build the next thing better.
