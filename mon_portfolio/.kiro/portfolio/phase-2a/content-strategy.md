# CONTENT STRATEGY — HKN Portfolio
**Agent: Professional Content Strategist**
**Version: 2.0 — Final (all confirmed information integrated)**
**Language: English (professional)**

> Items marked [PENDING] still require owner input before publishing.

---

## SECTION 1 — HERO

**Objective:** Establish identity, credibility and primary CTA in under 5 seconds.

**Headline:**
> "I build mobile apps and web platforms."

**Sub-headline:**
> "Flutter · Next.js · Laravel — Developer from Benin, open to opportunities."

**Supporting line:**
> "From mobile UI to backend API — here's my work."

**CTAs:**
- Primary: `View my projects` → projects section
- Secondary: `Download CV` → `document/CV_Houankan.pdf`

**Photo:** [PENDING PREPARATION — photo exists, needs improvement]

---

## SECTION 2 — ABOUT

**Objective:** Tell the real story — honest, specific, credible.

**Proposed copy:**

> My name is Jérémie HOUANKAN. I go by HKN.
>
> I started writing code in 2023 through a structured web development training at UTC-Service, where I learned HTML and CSS. That first experience opened the door to mobile development, backend systems and modern web frameworks — all of which I pursued on my own, by building real projects.
>
> I recently completed my computer programming and mobile programming training at IMEN Bénin (diploma pending). My projects include a student messaging app built with Flutter and Laravel, and a full-stack community platform for a Catholic parish in Benin — built with Next.js, TypeScript, Express, Prisma and PostgreSQL.
>
> I'm based in Cotonou, Benin. Available for remote work.

**CTA:** `Let's work together` → contact section

**Note on UTC-Service:** Described as a structured training experience, not employment. Do not add dates or job title.

---

## SECTION 3 — TECHNICAL SKILLS

**Objective:** Show a recruiter exactly what you can build today.

**Grouping (verified proficiency only):**

### Currently Building With
- Flutter / Dart
- BLoC (flutter_bloc)
- go_router
- Laravel (PHP)
- Next.js (App Router)
- TypeScript
- Tailwind CSS
- REST APIs (dio, Express)
- Prisma ORM
- PostgreSQL

### Also Familiar With
- HTML / CSS / SCSS
- Bootstrap
- JavaScript (vanilla)
- SQLite (sqflite)
- Docker
- GitHub Actions

### Exploring
- AI API integration
- Firebase
- Node.js

**Presentation rule:** No percentage bars, no star ratings. Tags or grouped lists only.

---

## SECTION 4 — SERVICES

**Objective:** Tell clients and employers what you can actually deliver.

**Service 1 — Mobile Application Development**
> Cross-platform mobile apps with Flutter. I implement UI, navigation, state management (BLoC), local storage and REST API integration.
> *Evidence: COMCHILL*

**Service 2 — Web Development**
> Full-stack web applications with Next.js and TypeScript on the frontend, and Laravel or Express on the backend.
> *Evidence: Paroisse Platform*

**Service 3 — Landing Pages**
> Clean, fast, responsive landing pages for businesses, events and personal brands.
> *Evidence: web skills demonstrated*

**Service 4 — AI Tools & Automation**
> Interested in AI API integration and automation workflows. Currently planning conversational AI features for future projects.
> *Note: Presented as a planned direction, not an established service. Honest scope.*

**Service 5 — Website Maintenance**
> Updates, bug fixes, content changes and performance improvements for existing websites.
> *Evidence: frontend and backend skills confirmed*

---

## SECTION 5 — PROJECTS

### Project 1 — COMCHILL
**Display title:** COMCHILL — Student Messaging App

**Description:**
> COMCHILL is a cross-platform mobile messaging application designed for students. It provides authentication, contact management, instant messaging and an archive of conversations. Built with Flutter and a Laravel REST API backend.

**Technical stack:** Flutter · Laravel · BLoC · go_router · dio · sqflite · Tailwind CSS · Vite

**What was built (verified):**
- Splash screen + onboarding (smooth page indicator)
- Full authentication flow: login, registration, profile setup with photo
- Home screen with 3 tabs: contacts, discussions, AI
- Archive and individual message screens
- Settings, edit profile, about, team screens
- BLoC architecture (LoginCubit / LoginState)
- Repository pattern (AuthRepository → AuthService → ApiConfig/Dio)
- Local SQLite database (DbDefinition)
- Complete reusable widget library (8+ custom widgets)
- Laravel backend API (structure in place)

**AI tab — honest presentation:**
> The application includes a dedicated tab for a future AI conversational assistant. The vision is to offer students a space for educational support and a trusted companion. This feature is on the roadmap — the UI placeholder exists; the AI integration has not yet been developed.

**Status:** In active development (v1.0.0+1)
**GitHub:** [PENDING — confirm public repo URL]
**Demo:** Not available

---

### Project 2 — Paroisse Platform
**Display title:** Paroisse Platform — Community & Administrative Platform

**Description:**
> A full-stack web platform for Cathédrale Saint Sauveur de Natitingou (Benin). It centralises parish life: announcements, events, catechesis tracking, community management, historical archives, media, and internal administration — all in a secure, multi-role, PWA-enabled environment.

**Technical stack:** Next.js · TypeScript · Tailwind CSS · Express.js · Prisma ORM · PostgreSQL · Docker · GitHub Actions

**What was built (verified by code inspection):**

*Frontend (Next.js App Router):*
- 16 page routes: home, annonces, annonces/[slug], auth/connexion, auth/inscription, catéchèse, communautés, communautés/[slug], contact, dashboard, dirigeants, événements, événements/[slug], histoire, médias, messagerie, notifications, paramètres, profil
- Feature-based architecture (features/, components/, hooks/, services/, store/)
- Redux state management
- Auth middleware
- PWA: service worker (`sw.js`) + manifest

*Backend (Express + Prisma):*
- 15 API modules: analytics, announcements, attendance, auth, catechumens, comments, communities, events, history, leaders, notifications, sacred-rhythms, uploads, users + common utilities
- Role-based authentication (JWT, Admin / Catéchiste roles confirmed)
- Prisma schema with enums: UserStatus, PublicationStatus, EventStatus, AttendanceStatus, CatechumenStatus, MediaType, NotificationType
- 2 database migrations (May 2026 init, July 2026 catechumen extended fields)
- Seed data with demo accounts
- Audit trail (common/audit.ts)
- Input sanitization and validation
- Pagination utilities

*Infrastructure:*
- Docker: Dockerfile for web and API + docker-compose with PostgreSQL
- GitHub Actions: CI pipeline (`ci.yml`) — build + test with real PostgreSQL service
- GitHub Actions: deploy workflows (`deploy.yml`, `deploy-render.yml`)
- Swagger documentation at `/api/docs`
- Render deployment config (`render.yaml`)
- Playwright e2e test config

**Status:** Substantial implementation. Build pipeline and test infrastructure in place. Live deployment not independently verified.
**GitHub:** https://github.com/Jr6999/plateforme-paroisse ✅
**Live URL:** [PENDING — confirm if deployed on Render/Vercel/Neon]

---

### Project 3 — sprint_hosto
**Display title:** MediCare UI — Flutter Training Project

**Description:**
> A Flutter training project practicing UI development and widget architecture in a healthcare context.

**Technical stack:** Flutter · Dart

**What was built (verified):**
- Onboarding, login, sign-in, password recovery flow (3 screens)
- Home with doctor listings, activities, favorites, profile
- Bottom navigation bar, custom appbar
- Reusable widget library (8+ custom widgets)

**Status:** Training project — UI complete, not connected to a live backend
**Note:** Clearly labeled as a learning exercise.

---

## SECTION 6 — ACHIEVEMENTS

**Verified only:**
- Completed computer programming training at IMEN Bénin ✅
- Built COMCHILL: a Flutter + Laravel messaging app with clean architecture ✅
- Built Paroisse Platform: a full-stack web platform with 19 routes, 14 API modules, CI/CD, Docker and PWA ✅
- Implemented BLoC + repository pattern in a Flutter app ✅
- Implemented Next.js App Router + Prisma + PostgreSQL in a multi-role web platform ✅

**Not claimed:** user metrics, performance benchmarks, client satisfaction, production traffic.

---

## SECTION 7 — BLOG

**Objective:** Demonstrate technical depth and communication ability.

**Status:** Mark as "Coming soon" until first article is published.

**Recommended first article:**
> "Building a student messaging app with Flutter and BLoC — architecture decisions and what I learned"

---

## SECTION 8 — CONTACT

**Headline:** "Let's build something together."

**Sub-text:**
> Whether you have a project in mind, a role to fill, or just want to connect — I'm available and responsive.

**Channels:**
- Email: houankanjeremie@gmail.com ✅
- WhatsApp: +22954790477 ✅ (confirmed)
  - Link format: `https://wa.me/22954790477`
- LinkedIn: https://www.linkedin.com/in/jérémie-houankan-6621463b7 ✅
- GitHub: https://github.com/Jr6999 ✅
- Facebook: https://www.facebook.com/profile.php?id=61587704665023 ✅

**Form:** Name · Email · Subject · Message
**Backend:** Use Formspree, EmailJS or similar. Do NOT use contact_process.php.

**Location:** Cotonou, Benin · Available remote
