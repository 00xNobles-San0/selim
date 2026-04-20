# مشروع سليم | Project SELIM
**طفل بيعمل محتوي للاطفال — Kid-Creator Content Ecosystem**

> Owner: 0XEryX  
> Status: Planning / Pre-MVP  
> Last updated: 2026-04-20  
> Region: Egypt (MENA-first, global-ready)  
> License: Proprietary

---

## 0. Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Vision, Mission & Brand](#2-vision-mission--brand)
3. [Target Audience & Personas](#3-target-audience--personas)
4. [Core Concept & Content Pillars](#4-core-concept--content-pillars)
5. [⚠️ Child Safety, Safeguarding & Compliance (Non-Negotiable)](#5-child-safety-safeguarding--compliance)
6. [Product Modules](#6-product-modules)
7. [Technical Architecture](#7-technical-architecture)
8. [Cloud Infrastructure](#8-cloud-infrastructure)
9. [Cybersecurity](#9-cybersecurity)
10. [AI Integration](#10-ai-integration)
11. [Content Moderation Strategy](#11-content-moderation-strategy)
12. [Data Model (High-Level)](#12-data-model-high-level)
13. [Monetization Model](#13-monetization-model)
14. [Legal & Compliance](#14-legal--compliance)
15. [Team, Roles & RACI](#15-team-roles--raci)
16. [Phases & Roadmap](#16-phases--roadmap)
17. [KPIs & Success Metrics](#17-kpis--success-metrics)
18. [Risks & Mitigations](#18-risks--mitigations)
19. [Appendix: Glossary & References](#19-appendix)

---

## 1. Executive Summary

**SELIM** is a child-safe content ecosystem built around a single child-creator brand (“Selim”) producing educational and entertaining content for kids aged **4–10**, primarily in **Arabic (Egyptian dialect)** with English localization.

The project is **not** just a YouTube channel. It is a full digital infrastructure:

- A **public website** (stories, shows, games, printables).
- A **native mobile app** (ad-free, offline-first, controlled by parents).
- A **Parent Dashboard** for consent, screen-time, content filtering, and purchases.
- A **CMS / Production backoffice** for the family + editors to plan, publish, and distribute episodes across YouTube, TikTok (parent-run), Instagram Reels, and own platforms.
- A **Commerce layer** (merch, printables, digital workbooks).
- **AI-assisted** content ideation, translation, moderation, and personalization — always human-in-the-loop when a child is involved.

**Guiding principle:** *Every technical decision is filtered through child safety first, revenue second.* If a feature risks a child’s privacy, mental health, or dignity — it does not ship.

---

## 2. Vision, Mission & Brand

### Vision
أن يكون "سليم" أكبر علامة محتوى عربي للأطفال، موثوق بها من الأهل ومحبوبة من الأطفال.

### Mission
Produce joyful, educational, Arabic-first content — and operate the safest, most transparent kid-creator business in the region.

### Brand Pillars
1. **Safety first** — every asset, feature, and decision.
2. **Arabic-first** — pride in dialect, storytelling, culture.
3. **Learning through play** — soft curriculum (numeracy, literacy, values).
4. **Family-operated, professionally-run** — Selim’s family stays in control; the business operates to adult standards.

### Brand Identity (deliverables)
- Name system (Arabic + Latin), pronunciation guide.
- Logo suite (light/dark, square/wide, favicon, app icon).
- Color palette (WCAG AA contrast).
- Typography (Arabic: e.g. *IBM Plex Sans Arabic*, *Cairo*; Latin: *Inter*).
- Illustration style guide.
- Voice & tone guide (warm, playful, respectful — **never** sarcastic at kids).

---

## 3. Target Audience & Personas

### Primary viewers
- **Kids 4–6:** co-viewing with a parent, short videos (≤3 min), high contrast, lots of singing.
- **Kids 7–10:** independent viewing under parent profile, longer episodes (5–10 min), quizzes, challenges.

### Primary decision-makers
- **Parents 28–45**, mostly Egyptian/Gulf, smartphone-first, price-sensitive, value-sensitive, trust-driven.

### Personas (sample)
- **Omar, 6** — Cairo. Watches tablet during breakfast. Loves dinosaurs. Mom picks what he watches.
- **Mama Hend, 34** — Alexandria. Wants Arabic content that isn’t preachy or violent. Pays for “Noor Junior”. Would pay for SELIM Pro if it’s ad-free.
- **Baba Ahmed, 39** — Riyadh. Wants content aligned with Arab values; wary of Western-only streaming for kids.

---

## 4. Core Concept & Content Pillars

**Selim** is a curious, kind 8-year-old who invites other kids to discover the world with him.

### Content Pillars (rotating weekly)
1. **ليه؟ (Why?)** — science explainers.
2. **حكاوي سليم (Selim’s Tales)** — animated stories with values.
3. **لعب ومغامرة (Play & Adventure)** — real-world challenges (supervised, safe).
4. **اتعلم معايا (Learn With Me)** — letters, numbers, simple English.
5. **ضيف سليم (Selim’s Guest)** — interviews with kid-friendly professionals (vet, pilot, artist — **all adults are pre-vetted; parent present on-camera**).

### Formats
- **Shorts** (45–60s) for YouTube Shorts / Reels / TikTok (TikTok account run by parent only).
- **Episodes** (5–10 min) for YouTube + website + app.
- **Printables** (coloring, worksheets) — lead magnets for the newsletter.
- **Audio stories** (for sleep / car) — distributed to Spotify Kids, Anghami.

---

## 5. Child Safety, Safeguarding & Compliance

> **This section overrides every other section.** Build, review, and ship nothing that conflicts with it.

### 5.1 The creator is a child — safeguard Selim first
- **Working hours cap:** filming limited to short, age-appropriate sessions; no late nights; school/homework always prioritized. Document every shoot day (start/end, breaks, activities).
- **Mental & emotional health:** a licensed child psychologist consults quarterly. Any signs of burnout → pause immediately.
- **Education never compromised.** Contractual clause that schooling takes priority.
- **Earnings trust:** establish a **trust account / locked savings** for Selim (Egypt: investigate legal wrappers — lawyer review required). A defined percentage (e.g. 30–50%) of net profit is locked until age of majority.
- **Consent & assent:** Selim must genuinely want to participate each day. Visible opt-outs; no coercion on camera.
- **On-camera privacy:** no home address shown, no school uniform visible, no last name published, no real-time location.
- **Comments on Selim’s videos:** **disabled** on YouTube (per YT Kids policy for content “made for kids”) and moderated/disabled on own platforms.

### 5.2 The audience is children — safeguard viewers
- **No behavioral ads targeted to kids.** Ever.
- **No DMs, no chat, no public comments** between users in own app.
- **No user accounts for children.** Only a *parent* account with child *profiles* inside it.
- **Age-gating** at signup is parent-verified (credit card token, OTP, or national ID check in KSA/UAE if expanding).
- **No dark patterns.** No “Buy now to keep watching”, no loot boxes, no FOMO countdowns aimed at kids.
- **Screen-time defaults** are conservative (e.g. 20-min sessions, clear stop signals).
- **Content review:** every piece of content passes a **two-person safety review** before publish.

### 5.3 Regulatory surface (at minimum)
| Jurisdiction | Framework | Why it matters |
|---|---|---|
| 🇪🇬 Egypt | **Child Law No. 12/1996 (amended 2008)** | Child rights, work, media appearances. |
| 🇪🇬 Egypt | **Personal Data Protection Law No. 151/2020** | Data handling; children’s data is sensitive. |
| 🇪🇬 Egypt | **NTRA regulations** | Telecom / online service operation. |
| 🇺🇸 US | **COPPA (FTC)** | Applies if accessible to US kids under 13. |
| 🇪🇺 EU | **GDPR Art. 8 (GDPR-K)** | Parental consent for EU minors. |
| 🌍 Global | **YouTube “Made for Kids”** | Mandatory flag; disables personalized ads & comments. |
| 🇬🇧 UK | **Age Appropriate Design Code** | If UK users access the app. |

> **Action:** engage a lawyer specialized in child-media + data protection in Egypt, plus a US/EU counsel if publishing cross-border. Do NOT ship to production without written legal review of T&C, Privacy, and Parental Consent flows.

### 5.4 Safeguarding policy document (separate file)
Create `SAFEGUARDING.md` covering:
- Code of conduct on set.
- Mandatory reporting contacts.
- Who can be in the room during shoots.
- Background checks for every adult on set.
- Emergency pause procedure.

---

## 6. Product Modules

### 6.1 Public Website (`selim.app`)
- Landing, About, Episodes, Shorts, Printables, Parents area, Shop, Contact, Press.
- Multilingual: **AR (default)**, **EN**.
- Fully responsive; RTL-first.
- Performance budget: LCP < 2.0s on 4G, CLS < 0.05.

### 6.2 Mobile App (iOS + Android)
- Parent sign-in → create child profiles → curated feed per profile.
- **Offline downloads** of episodes (DRM-lite for premium).
- Watch-time limits, bedtime lock, "Ask parent" PIN on purchases/settings.
- **No third-party ads** inside the app.

### 6.3 Parent Dashboard
- Consent & privacy center (one-click data export/delete).
- Screen-time reports per child profile.
- Content filters (age, topic).
- Purchase history & subscription management.
- Communications preferences.

### 6.4 Admin CMS / Studio
- Episode pipeline: **Idea → Script → Shoot plan → Edit → Safety review → Approve → Publish → Distribute**.
- Asset library (videos, thumbnails, subtitles, printables).
- Multi-platform publisher (YouTube, TikTok, IG, own app).
- Reviewer queue with two-person approval.
- AI assistants (see §10) — always as drafts, never auto-publish.

### 6.5 Commerce
- Merch (t-shirts, plushies), printable bundles, digital workbooks.
- Integrations: Paymob, Fawry (EG); Stripe (global); Tabby/Tamara (Gulf, later).
- Parent-only checkout. Kids cannot buy.

### 6.6 Analytics
- Product analytics (own) — privacy-preserving (see §9.3).
- Creator analytics — YouTube Data API, TikTok Business API (if available to parent-run account).

---

## 7. Technical Architecture

### 7.1 Stack (aligned with your existing toolset)

| Layer | Choice | Why |
|---|---|---|
| Web frontend | **Next.js 15 (App Router) + TypeScript** | RTL, SSR, SEO, i18n. |
| Mobile | **React Native (Expo)** or **Flutter** | One codebase; Expo is faster for you. |
| Backend API | **NestJS (TypeScript)** | Modular, matches your stack. |
| DB | **PostgreSQL 16** + **Prisma** | You know it; strong for relational + JSON. |
| Jobs / queues | **BullMQ + Redis** | Ingest, transcode triggers, moderation pipelines. |
| Search | **Meilisearch** or **Typesense** | Arabic tokenization support. |
| Cache | **Redis** | Sessions, rate limiting, hot reads. |
| Storage | **S3-compatible** (DO Spaces or Cloudflare R2) | Cheap egress with R2. |
| Video | **Cloudflare Stream** or **Mux** | HLS/DASH, DRM-lite, thumbnails, captions. |
| CDN/Edge | **Cloudflare** | You’re already using them; free tier WAF + rules. |
| Auth | **Auth.js / Clerk / self-hosted** | Parent-only accounts; MFA. |
| Emails | **Resend** or **AWS SES** | Transactional + newsletters. |
| Payments | **Paymob, Fawry, Stripe** | Local + global. |
| Observability | **Sentry + OpenTelemetry + Grafana** | Errors + traces + dashboards. |
| AI | **Claude API** (primary), **OpenAI** (fallback) | Moderation, drafts, translation. |

### 7.2 High-Level Diagram (text)

```
[ Kids/Parents Browsers & App ]
            │
      (Cloudflare: DNS, WAF, CDN, Bot mgmt)
            │
   ┌────────┴─────────┐
   │   Next.js Web    │          ┌────────────────┐
   │   (SSR/ISR)      │◀────────▶│  NestJS API     │
   └──────────────────┘          │  (REST + tRPC)  │
                                 └───────┬─────────┘
                                         │
             ┌────────────┬──────────────┼────────────────┬──────────────┐
             ▼            ▼              ▼                ▼              ▼
         PostgreSQL     Redis       S3/R2 storage    Cloudflare      BullMQ workers
         (Prisma)    (cache/queue)  (assets/video)    Stream        (moderation,
                                                    (playback)       transcode hooks,
                                                                     analytics, emails)
                                         │
                                         ▼
                                  Claude API (guarded
                                  via internal AI Gateway)
```

### 7.3 Environments
- `local` → Docker Compose (pg, redis, minio, api, web).
- `dev` → small droplet or preview env (Vercel for web, DO App Platform for API).
- `staging` → mirrors prod, uses sanitized data.
- `production` → hardened, monitored, backed-up.

### 7.4 Repos (monorepo)
- `apps/web` — Next.js.
- `apps/mobile` — Expo.
- `apps/api` — NestJS.
- `apps/worker` — BullMQ workers.
- `packages/ui` — shared components.
- `packages/config` — eslint, tsconfig, tailwind.
- `packages/db` — Prisma schema + migrations.
- Tooling: **Turborepo**, **pnpm**.

---

## 8. Cloud Infrastructure

### 8.1 Provider strategy
- **DigitalOcean** for compute + managed Postgres + Spaces (you know it, cost-effective in EG-adjacent regions).
- **Cloudflare** for DNS, CDN, WAF, R2 object storage, Stream (video), Turnstile (CAPTCHA).
- **Optional AWS SES** for transactional email deliverability.
- Keep an **exit plan**: all infra defined in Terraform so migration to AWS/GCP/Azure is feasible later if scale or enterprise deals demand it.

### 8.2 Regions
- Primary: **Frankfurt (FRA1)** — best latency for EG + EU users on DO.
- Edge: Cloudflare global.
- Backups: cross-region replication (DO snapshots + R2 bucket replication).

### 8.3 Environments & IaC
- **Terraform** modules per environment.
- **GitHub Actions** for CI/CD.
- **Docker images** published to GHCR / DO Container Registry.
- Deployments:
  - **Web** → Vercel (or DO App Platform).
  - **API + workers** → DO App Platform or Kubernetes (DOKS) when scale demands.
- **Feature flags:** Unleash (self-hosted) or ConfigCat.

### 8.4 Scaling plan
| Stage | Users | Setup |
|---|---|---|
| MVP | <10k MAU | Single API instance, single worker, managed PG (2GB), R2, CF CDN. |
| Growth | 10k–100k MAU | Autoscaled API (2–6 pods), 2+ workers, PG read replica, Redis cluster. |
| Scale | 100k–1M MAU | DOKS or AWS EKS, multi-AZ, separate microservices for video and moderation. |

### 8.5 Backups & DR
- **Postgres:** managed automated daily backups + point-in-time recovery (min 7 days, target 30).
- **S3/R2:** versioning + lifecycle rules; critical buckets replicated.
- **RPO ≤ 1 hour, RTO ≤ 4 hours** for prod.
- **Quarterly DR drill** — restore from backup to staging, verify integrity.

### 8.6 Cost control
- Cloudflare free/Pro where possible; **R2 has no egress fees** (huge for video thumbnails/static).
- Use CF Stream for video — flat per-minute pricing beats self-hosted transcode at early scale.
- Tag everything, monthly cost review, budget alerts.

---

## 9. Cybersecurity

> Because a platform for kids is also a prime target — reputational damage from a breach is existential.

### 9.1 Threat model (top risks)
1. **Exposure of children’s data** (profiles, watch history, printables orders).
2. **Compromise of Selim’s identity/images** (deepfake abuse).
3. **Account takeover** of parent accounts.
4. **Malicious comment/UGC injection** via integrations.
5. **Supply-chain attack** (npm dep, admin plugin).
6. **Abuse of admin tools** (insider risk, misconfigured S3).
7. **DDoS / scraping**.

### 9.2 Controls (layered)

**Network / Edge**
- Cloudflare WAF with managed rules + custom rules (block TOR exit nodes from admin paths, geo-block admin panel to EG/whitelist IPs only).
- Rate limiting per IP and per account.
- Bot management (Turnstile on signup & contact forms).
- DDoS protection (CF by default).

**Application**
- Strict CSP, HSTS, SameSite=Lax cookies, CSRF tokens.
- SSRF protections on any fetch by the AI pipeline.
- Input validation with **Zod**; parameterized queries (Prisma handles most).
- Output encoding; never render raw user HTML.
- File upload: MIME + magic-byte validation, virus scan (ClamAV job), signed URLs only for writes.

**Identity**
- **Parents only** can register. Enforced **MFA** on admin accounts.
- Session hardening: short-lived JWTs + refresh tokens, rotation, device binding.
- **Password policy:** NIST 800-63B (length > complexity), breached-password check (HIBP API).
- Admin access via SSO (Google Workspace / Azure AD).
- **Principle of least privilege**: role-based scopes in API.

**Data**
- **Encryption in transit**: TLS 1.3 everywhere, HSTS preload.
- **Encryption at rest**: managed DB encryption, server-side encryption on S3/R2.
- **Secrets management**: Doppler or AWS Secrets Manager; no secrets in env files committed.
- **Tokenization** of payment data (delegated to Paymob/Stripe).
- **Children’s data minimization**: no precise geolocation, no device advertising IDs stored.
- **Right to erasure** endpoint in Parent Dashboard — hard delete within 30 days.

**Operations**
- Audit logs (immutable, 1-year retention) for admin actions.
- Infrastructure changes require PR review + CI gate.
- **SCA / SAST** in CI: `npm audit`, Snyk or Socket.dev, CodeQL.
- **Container scanning** (Trivy) on every image.
- **SBOM** generated per release.
- **Dependabot / Renovate** auto PRs; weekly review.

**Monitoring & IR**
- Centralized logging (Grafana Loki / BetterStack).
- Sentry for errors.
- SIEM-lite: alert on abnormal login patterns, admin actions at odd hours, sudden egress spikes.
- **Incident response plan** (`INCIDENT_RESPONSE.md`): severity levels, on-call rota, comms tree, breach-notification duty (per EG PDPL & GDPR: 72h).

### 9.3 Privacy-preserving analytics
- Prefer **server-side + cookieless** analytics (Plausible or self-hosted Umami).
- **No third-party trackers** in child-facing pages.
- Aggregate by cohort; never store PII in analytics warehouses.

### 9.4 Anti-abuse for Selim’s image
- Watermarking on raw footage archives.
- Reverse-image monitoring (manually or via service) for stolen/deepfaked content.
- Takedown playbook (`TAKEDOWN.md`): DMCA + local counterparts, platform contacts.

---

## 10. AI Integration

> AI is a **tool for adults on the team**, not a toy for kids. No AI feature speaks autonomously to a child without a human in the loop at publish time.

### 10.1 Where AI helps
| Use case | Model | Trigger | Output | Human review |
|---|---|---|---|---|
| Script ideas in Egyptian Arabic | Claude | Manual, in CMS | Draft outline | ✅ always |
| Translation AR ↔ EN | Claude | On episode finalize | Subtitle draft | ✅ proofread |
| Safety pre-check of scripts | Claude | Auto on save | Flags (violence, scary, ads to kids) | ✅ reviewer decides |
| Thumbnail copy A/B suggestions | Claude | On request | 5 variants | ✅ adult chooses |
| Comment moderation (YouTube via API) | Claude + heuristics | Stream | Hold/allow/report | ✅ daily sweep |
| Image moderation on uploads | Open-source (NSFW, violence classifiers) + Claude vision | On upload | Block/allow | ✅ |
| Parent support chatbot | Claude | Parent dashboard | Answers policy/FAQ | Escalate to human for anything sensitive |
| Personalization (recommendations) | In-house rules + light ML | Per child profile | Ordered playlist | Safety-first constraints |

### 10.2 AI Gateway (internal)
- A thin NestJS module `@app/ai-gateway`:
  - Centralizes keys (vaulted).
  - Injects **system prompts** per use case.
  - Enforces **budget caps**, **rate limits**, and **PII scrubbing** before sending to providers.
  - Logs prompts and responses (redacted) for audit.
  - Supports provider fallback (Claude → GPT) with evaluation harness.

### 10.3 Safety rails on AI outputs
- Never auto-publish AI output to kid-facing surfaces.
- Strict **JSON schemas** for structured outputs (Zod validation).
- **Toxicity, child-unsafe, and bias filters** on every generation.
- **Prompt-injection defense**: strip/escape user content; separate system vs user; deny tool-use for unauthorized actions.
- **Model drift monitoring**: golden-set tests in CI (if outputs regress, block deploy).

### 10.4 AI for business ops
- Weekly **insights digest** (your Google Maps review aggregator pattern, repurposed for YouTube comments sentiment across Selim’s content).
- Idea backlog generator based on what’s trending in kids’ EG/Gulf search.

---

## 11. Content Moderation Strategy

### 11.1 Content produced by the team
- **Two-person rule**: every episode requires approval from two different roles (e.g. Producer + Safety Reviewer).
- **Checklist** (auto-enforced in CMS):
  - No real names/addresses/school uniforms.
  - No risky stunts, no food challenges that could choke.
  - No medical/health claims.
  - No disparaging other kids, nationalities, religions.
  - Positive representation; gender-inclusive where relevant.
  - Captions/subtitles present.
  - Thumbnail is not clickbait or scary.

### 11.2 External comments & feedback
- **YouTube**: flagged “Made for Kids” ⇒ comments disabled by platform.
- **Own app**: no public comments; only **parent-authored feedback** that routes to a private inbox.
- **Contact form**: Turnstile-protected, triaged by an adult; nothing routes back to Selim unfiltered.

### 11.3 Incident handling
- “Red flag” button on every piece of content in the CMS → instant unpublish + alert.
- Post-incident review within 72h, written report, preventive action.

---

## 12. Data Model (High-Level)

```prisma
model ParentAccount {
  id              String   @id @default(cuid())
  email           String   @unique
  phoneE164       String?  @unique
  passwordHash    String
  mfaSecret       String?
  country         String
  locale          String   @default("ar-EG")
  consentVersion  String
  consentedAt     DateTime
  createdAt       DateTime @default(now())
  deletedAt       DateTime?
  children        ChildProfile[]
  orders          Order[]
}

model ChildProfile {
  id           String   @id @default(cuid())
  parentId     String
  displayName  String   // nickname only, NEVER real full name
  birthYear    Int      // year only; no exact DOB stored
  avatarKey    String?
  maxDailyMin  Int      @default(30)
  contentTier  ContentTier @default(AGE_4_6)
  parent       ParentAccount @relation(fields: [parentId], references: [id])
  watchEvents  WatchEvent[]
}

enum ContentTier { AGE_4_6 AGE_7_10 }

model Episode {
  id            String   @id @default(cuid())
  slug          String   @unique
  titleAr       String
  titleEn       String?
  summaryAr     String
  pillar        Pillar
  ageMin        Int
  ageMax        Int
  durationSec   Int
  videoAssetId  String   // Cloudflare Stream UID
  thumbKey      String
  status        EpisodeStatus @default(DRAFT)
  safetyReviewA String?  // reviewer id
  safetyReviewB String?  // reviewer id
  publishedAt   DateTime?
  createdAt     DateTime @default(now())
}

enum Pillar { WHY TALES PLAY LEARN GUEST }
enum EpisodeStatus { DRAFT IN_REVIEW APPROVED PUBLISHED UNPUBLISHED }

model WatchEvent {
  id          String   @id @default(cuid())
  childId     String
  episodeId   String
  startedAt   DateTime
  secondsWatched Int
  // no device ids, no precise geo
}

model Order { /* merch/printables — parent-owned */ }
model Consent { /* parental consent history, immutable */ }
model AuditLog { /* admin actions */ }
```

Principles:
- **Minimize** what’s collected about children (no last name, no DOB day/month, no IP in analytics tables).
- Consent is versioned and immutable.
- Hard-delete job runs nightly on `deletedAt`-flagged records older than grace period.

---

## 13. Monetization Model

Diversified, parent-trust-first. No behavioral ads to kids. Ever.

1. **YouTube revenue** (made-for-kids; contextual ads per YT policy).
2. **Subscriptions** — “SELIM Pro” (ad-free app, offline downloads, printables bundle). ~EGP 49/mo or annual.
3. **Direct-to-parent commerce** — merch, plushies, printables, workbooks.
4. **Licensing** — characters/stories to publishers, educational TV.
5. **Brand partnerships** — *only* with vetted, kid-appropriate brands (no sugary snacks, no ed-tech that upsells to kids, etc.). Strict disclosure.
6. **Live shows / events** (later stage).

> **Never**: gambling-style mechanics, loot boxes, “tap to unlock” pressure, ads targeted via kid behavior.

---

## 14. Legal & Compliance

Documents to produce (with lawyer review):

- `TERMS.md` — general terms.
- `PRIVACY.md` — plain-Arabic + Arabic-formal + English.
- `PARENTAL_CONSENT.md` — the consent flow text.
- `COOKIES.md` — cookie policy (child-facing pages: essential only).
- `DMCA.md` / takedown procedure.
- `DATA_PROCESSING_ADDENDUM.md` — for vendors handling data.
- `SAFEGUARDING.md` — internal policy for working with Selim.
- `INCIDENT_RESPONSE.md`.
- Contracts: with Selim’s legal guardians (even though they are the family, written is essential), editors, freelancers (with NDAs), guest appearances (kid-guests require guardian consent + full safeguarding).

Regulatory checklists to maintain:
- EG PDPL register of processing activities.
- GDPR Art. 30 record (if any EU reach).
- YouTube “Made for Kids” flag on every video.
- App Store & Play Store kids category compliance (stricter review).

---

## 15. Team, Roles & RACI

### Minimum viable team
- **Founder / Product** (you).
- **Selim’s Guardians** — creative, on-set safety.
- **Child Psychologist (part-time / advisory)**.
- **Lawyer (advisory)**.
- **Editor/Videographer**.
- **Illustrator/Motion designer** (freelance).
- **Safety Reviewer** (can be shared role early on; never the same person as the editor of that episode).
- **Backend dev** — you / contractor.
- **Frontend/Mobile dev** — you / contractor.
- **Community manager** (parent-facing only).

### Simplified RACI
| Activity | Founder | Guardian | Legal | Safety | Dev |
|---|---|---|---|---|---|
| Episode script approval | C | A | I | R | I |
| Publish decision | A | R | I | R | I |
| Data incident response | A | C | R | C | R |
| Feature release | A | I | C | C | R |
| Parental consent flow | A | C | R | R | R |

*R=Responsible, A=Accountable, C=Consulted, I=Informed.*

---

## 16. Phases & Roadmap

### Phase 0 — Foundation (Weeks 0–4)
- Brand identity, legal entity, bank account, trust structure for Selim’s earnings.
- Safeguarding policy + lawyer sign-off.
- Repo, CI/CD, IaC skeleton.
- Cloudflare, DO, Postgres, R2 set up.
- Privacy + Terms v1 drafted.

### Phase 1 — MVP Website + YouTube (Weeks 4–10)
- Next.js website (home, episodes list, about, parents, contact, printables).
- CMS v1 (episode model, publish flow, two-person review).
- 6 pilot episodes produced + published on YouTube (made-for-kids).
- Email capture for printables.

### Phase 2 — Parent account + Mobile app MVP (Weeks 10–20)
- Parent auth + child profiles.
- Mobile app v1 (Expo): login, profiles, watch, screen-time, offline.
- CF Stream integration.
- Paymob + Stripe for future subscription.

### Phase 3 — SELIM Pro & Commerce (Weeks 20–30)
- Subscriptions.
- Merch store.
- Advanced analytics.
- Cross-platform publisher in CMS.

### Phase 4 — AI & Personalization (Weeks 30–40)
- Internal AI Gateway.
- Subtitle/translation automation.
- Comment sentiment digest.
- Rule-based personalization under safety constraints.

### Phase 5 — Scale & Licensing (Month 10+)
- Gulf expansion.
- Partnership/licensing pipeline.
- DOKS/EKS migration if justified by load.

---

## 17. KPIs & Success Metrics

**North Star:** *Weekly unique co-watching households*.

### Content
- Episodes published / week.
- Average view duration (YT).
- Audience retention > 50% on target episodes.
- Subscriber growth rate.

### Product
- Parent signups / week.
- SELIM Pro conversion rate.
- D7 / D30 retention on app.
- Average screen-time (optimizing for *quality*, not maximization).

### Trust
- Complaint/report rate per 1k views.
- Time to resolve safety reports (target: <24h).
- Data subject request turnaround (target: <15 days).

### Business
- MRR, ARR.
- CAC / LTV (parent cohort).
- Gross margin.

### Engineering
- p95 API latency.
- Error rate < 0.5%.
- Deployment frequency, MTTR.
- Vulnerability count (critical = 0).

---

## 18. Risks & Mitigations

| # | Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|---|
| 1 | Harm or burnout to Selim | Catastrophic | Med | Strict working hours, psychologist, guardian veto, pause procedures. |
| 2 | Data breach of children’s data | Catastrophic | Low–Med | §9 controls, minimization, MFA, audits, IR plan. |
| 3 | Regulatory action (EG/US/EU) | High | Low | Lawyer-reviewed flows, PDPL register, COPPA/GDPR-K compliance. |
| 4 | YouTube policy change | High | Med | Diversify: own app, newsletter, licensing. |
| 5 | Deepfake/impersonation of Selim | High | Med | Watermarking, monitoring, takedown playbook, crisis comms. |
| 6 | Vendor lock-in | Med | Med | Terraform, standard APIs, exportable data. |
| 7 | Burnout of founder/team | High | Med | Realistic roadmap, freelancers, clear scope. |
| 8 | Cost overrun on video | Med | Med | Start with CF Stream flat pricing; review quarterly. |
| 9 | Inappropriate brand partnership | High | Low | Partnership committee of 3 people; written policy. |
| 10 | Insider misuse of admin panel | High | Low | Least privilege, audit logs, quarterly access review. |

---

## 19. Appendix

### 19.1 Glossary
- **Made for Kids (MFK):** YouTube flag limiting ads/comments on kid content.
- **COPPA:** US rule for handling data of children under 13.
- **PDPL:** Egypt’s Personal Data Protection Law (151/2020).
- **RPO/RTO:** how much data loss / downtime is tolerable.
- **AI Gateway:** internal service that mediates all AI provider calls.

### 19.2 References to gather (fill in links as you go)
- Egyptian Child Law No. 12/1996.
- EG PDPL 151/2020 + executive regulations.
- YouTube “Made for Kids” policy docs.
- Google Play / App Store kids category guidelines.
- Cloudflare for Kids / safe content policies.

### 19.3 File layout (to create alongside this doc)
```
/docs
  SELIM.md              ← this file
  SAFEGUARDING.md
  INCIDENT_RESPONSE.md
  PRIVACY.md
  TERMS.md
  PARENTAL_CONSENT.md
  TAKEDOWN.md
  SECURITY.md
  ARCHITECTURE.md
  DATA_MODEL.md
  RUNBOOK.md
```

---

**Version log**
- v0.1 — Initial plan (2026-04-20).

> الخلاصة: سليم مش قناة. سليم منظومة. والأولوية الأولى — والدايمة — هي سلامة الطفل (سليم، وكل طفل بيتفرج). كل قرار تقني أو تجاري بيعدّي على الفلتر ده الأول.