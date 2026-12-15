<div align="center">

# Bloom Learning Platform

### One Flutter codebase. 50+ published learning apps.

**Production white-label architecture for a portfolio of subject-specific educational applications**

[![Flutter](https://img.shields.io/badge/Flutter-stable-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.x-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![Architecture](https://img.shields.io/badge/Architecture-Clean%20%2B%20Feature--First-2E7D32)](#architecture)
[![State](https://img.shields.io/badge/State-Provider%20%2F%20MVVM-6A1B9A)](#state-management)
[![Platform](https://img.shields.io/badge/Platform-Android%20%2F%20Google%20Play-3DDC84?logo=googleplay&logoColor=white)](#portfolio-evidence)
[![Status](https://img.shields.io/badge/Status-Active%20production-orange)](#project-status)

**Muhammad Saad** · Founder & Flutter Developer, **Bloom Code Studio** (Pakistan)
[GitHub](https://github.com/muhammadsaadbloom)

</div>

---

## TL;DR for Recruiters

| | |
|---|---|
| **What this is** | The engineering case study behind a reusable Flutter platform that powers **50+ production Android learning apps** on Google Play |
| **Headline result** | A flagship educational app with **1M+ Google Play downloads** and a **4.3-star rating** across thousands of ratings |
| **My role** | Solo end-to-end ownership: architecture, development, monetization, releases, and production maintenance |
| **Experience** | **3+ years** of hands-on Flutter development, shipping and maintaining real products |
| **Core skill on display** | Designing **one maintainable codebase that ships many branded products** — white-label configuration, feature-first Clean Architecture, offline-first data, and production monetization |
| **Stack** | Flutter · Dart · Provider/MVVM · Dio · WordPress REST · Hive CE · Firebase · RevenueCat · AdMob · gateway-mediated AI |

> **A note on this repository:** the production source code is private. This public repo is an **architecture case study** — it documents the design decisions, trade-offs, and lessons behind the platform, with product screenshots below. It intentionally contains no production credentials, backend configuration, or proprietary content.

---

## Screenshots

Real product screens from the published portfolio:

| | | |
|:---:|:---:|:---:|
| ![Bloom learning app screen 1](1.jpg) | ![Bloom learning app screen 2](2.jpg) | ![Bloom learning app screen 3](3.jpg) |

---

## Table of Contents

- [The Problem](#the-problem)
- [The Solution](#the-solution)
- [Portfolio Scale](#portfolio-scale)
- [My Role and Ownership](#my-role-and-ownership)
- [Skills This Project Demonstrates](#skills-this-project-demonstrates)
- [Architecture](#architecture)
- [White-Label Configuration](#white-label-configuration)
- [Feature Modules](#feature-modules)
- [The Learning System](#the-learning-system)
- [AI Features](#ai-features)
- [Networking and Offline-First Data](#networking-and-offline-first-data)
- [State Management](#state-management)
- [Monetization](#monetization)
- [Notifications, Firebase, and Theming](#notifications-firebase-and-theming)
- [Project Structure](#project-structure)
- [Key Engineering Challenges](#key-engineering-challenges)
- [Technical Decisions and Trade-offs](#technical-decisions-and-trade-offs)
- [Production Lessons Learned](#production-lessons-learned)
- [Testing Strategy](#testing-strategy)
- [Production and Release Workflow](#production-and-release-workflow)
- [Technical Debt and Migration](#technical-debt-and-migration)
- [What I Would Improve Next](#what-i-would-improve-next)
- [Technology Stack](#technology-stack)
- [Portfolio Evidence](#portfolio-evidence)
- [About the Developer](#about-the-developer)
- [Project Status](#project-status)
- [License](#license)

---

## The Problem

Building **one** educational app is straightforward. Maintaining **fifty** is a different engineering problem.

Every subject app needs the same foundations: authentication, content browsing, lessons, quizzes, exam simulation, flashcards, bookmarks, notes, progress tracking, streaks, notifications, offline storage, subscriptions, ads, and analytics. If each app implements those independently:

- The same bug gets fixed fifty times — or worse, fixed in one app and left broken in the rest
- Every new feature must be manually recreated per app
- API or backend changes ripple across dozens of projects
- Behavior drifts between apps, and users of one product get a worse experience than another
- Release maintenance cost grows linearly with the portfolio

The real challenge was never "build a learning app." It was **"build a learning platform that makes each new app mostly configuration and content — not new engineering."**

## The Solution

A **shared application engine** with a strict boundary between reusable engineering and per-product configuration:

```text
Shared Engineering (core + feature modules)
        +
Subject-Specific Configuration (brand, content source, monetization)
        +
Subject-Specific Content (lessons, quizzes, assets)
        =
An Independent, Publishable Educational App
```

Each app in the portfolio has its own subject, branding, assets, store listing, and product configuration — while the underlying systems (quiz engine, spaced repetition, mistake tracking, study planning, AI gateway client, offline cache, entitlement handling) are implemented **once** and reused everywhere.

The goal is not to make every app identical. The goal is to make the *engineering* reusable so product effort goes into content and positioning, where it creates user value.

## Portfolio Scale

Bloom Code Studio has independently developed and published **50+ production Android applications**, primarily in education:

| Category | Example subjects |
|---|---|
| **Nursing & Clinical** | Clinical Nursing Skills, Pharmacology for Nurses, Medical-Surgical Nursing, Maternal & Newborn Nursing, Nursing Fundamentals, Psychology Nursing, NCLEX-focused apps |
| **Business & Economics** | Business Management, Business Law & Ethics, Business Statistics, Economics, Startup & Business Planning, Workplace Skills |
| **Science & STEM** | Biology, Anatomy & Physiology, Chemistry, Computer Science, Data Science, Astronomy, Mathematics, Algebra & Trigonometry, 3D Printing & CAD |
| **Humanities & Social Sciences** | Philosophy, Anthropology, Lifespan Development, Psychology, and other social-science products |

A flagship educational application has surpassed **1M+ Google Play downloads** and maintained a **4.3-star rating** with thousands of ratings. Store metrics change over time — current numbers are best verified directly on Google Play.

## My Role and Ownership

I designed and built this platform independently at Bloom Code Studio. My responsibility covers the **complete mobile product lifecycle**, not just writing screens:

- **Product & architecture** — platform design, feature planning, white-label configuration model
- **Development** — Flutter UI, state management, API integration, offline-first data layer
- **Backend integration** — WordPress REST content APIs, Firebase services, AI gateway integration
- **Monetization** — RevenueCat subscriptions/entitlements, AdMob advertising, free/premium tier design
- **Engagement** — push/local notifications, streaks, XP, gamification, leaderboards
- **Quality** — debugging, performance work, crash/analytics monitoring
- **Release** — Android build configuration, signing, Google Play Console releases, store listings, ASO experimentation
- **Maintenance** — production fixes, iterative improvements, and long-term codebase evolution

This is production-oriented Flutter development: the constraints, trade-offs, and technical debt of real shipped products — not a tutorial app.

## Skills This Project Demonstrates

| Skill area | Evidence in this platform |
|---|---|
| **Mobile architecture** | Feature-first Clean Architecture (`data` / `domain` / `presentation` per feature) with a shared `core/` for cross-cutting concerns |
| **White-label / multi-product engineering** | One engine, per-app configuration contract; no subject-specific branching in feature code |
| **State management** | Provider + `ChangeNotifier` with MVVM-style ViewModels; scoped `Consumer`/`Selector` to limit rebuilds |
| **API integration** | Dio-based networking layer; WordPress REST as a content backend, isolated behind repository contracts |
| **Offline-first design** | Hive CE persistence and cache-first data access with deliberate freshness/invalidation handling |
| **AI integration** | Gateway-mediated AI tutor, AI quiz generation, and smart search — no provider secrets in the client |
| **Monetization** | RevenueCat subscriptions and entitlements, AdMob ads, free/premium usage limits |
| **Firebase** | Cloud Messaging, Crashlytics, Analytics, Authentication |
| **Engagement systems** | Streaks, XP, daily goals, achievements, leaderboards, friends/challenges, study plans |
| **Learning science features** | SM-2-style spaced repetition, mistake tracking, weak-area analysis, exam simulation |
| **Production operations** | Google Play releases, signing, store management, crash monitoring, iterative maintenance across 50+ apps |
| **Engineering judgment** | Documented trade-offs, known technical debt, and a migration path — see below |

## Architecture

Bloom follows **feature-first Clean Architecture** with MVVM-style presentation. Dependencies point inward: presentation depends on domain abstractions; data implements domain contracts; widgets never call APIs or storage directly.

```mermaid
flowchart TD
    UI["Presentation<br/>(widgets, screens)"] --> VM["ViewModel / Provider<br/>(ChangeNotifier)"]
    VM --> UC["Domain<br/>(entities, use cases, repository contracts)"]
    UC --> REPO["Repository implementation"]
    REPO --> CACHE["Local data<br/>Hive CE cache"]
    REPO --> NET["Remote data<br/>Dio / REST"]
    NET --> API["Backend APIs<br/>WordPress REST · AI gateway · Firebase"]

    CORE["Shared core<br/>network · storage · security · theme<br/>notifications · monetization · widgets"]
    CORE -.-> UI
    CORE -.-> REPO
```

### Why feature-first?

A structure organized by technical type (`screens/`, `models/`, `services/`, `providers/`, `utils/`) scatters one feature across the whole tree as the app grows. Bloom groups each feature together:

```text
features/
    quiz/
        data/            # API models, repository implementation
        domain/          # entities, contracts, business rules
        presentation/    # screens, widgets, ViewModels

    flashcards/
        data/
        domain/
        presentation/

    ai_tutor/
        data/
        domain/
        presentation/
```

Benefits at portfolio scale:

- Feature ownership is obvious; new functionality has a predictable home
- Business logic stays separated from UI and is independently testable
- Data implementations can change without rewriting presentation
- The shared `core/` holds only genuinely cross-cutting infrastructure

### Application flow

A typical content request:

```text
User opens a lesson
  → Presentation widget
  → Provider / ViewModel
  → Domain use case
  → Repository contract
  → Repository implementation
      ├─ Hive cache (hit → return immediately)
      └─ Remote API (Dio → WordPress REST → JSON → cache update)
  → Domain result
  → ViewModel state
  → UI (loading / content / empty / error / cached states)
```

The same pattern serves content, quizzes, study tools, and every other data-driven feature — which is exactly what makes the platform reusable.

## White-Label Configuration

The most important design boundary in the platform: **configuration separates the reusable engine from an individual product.** A new subject app must not require rewriting shared feature code.

A simplified representation of the configuration contract:

```dart
final class AppConfig {
  const AppConfig({
    required this.appId,
    required this.appName,
    required this.assetFolder,
    required this.contentHost,
    required this.rootCategoryId,
    required this.privacyPolicyUrl,
    required this.termsOfServiceUrl,
    // Monetization identifiers are supplied per app
    // through build configuration, never hardcoded in features.
  });

  final String appId;
  final String appName;
  final String assetFolder;
  final String contentHost;
  final int rootCategoryId;
  final String privacyPolicyUrl;
  final String termsOfServiceUrl;
}
```

The dependency direction is deliberate:

```text
Feature Code  →  Configuration Contract  →  Current Application
```

and never:

```text
Feature Code  →  if (biology) … else if (nursing) … else if (finance) …
```

Subject-specific branching inside shared features is how white-label codebases rot. Configuration — plus content and branding — is the only thing that changes between products.

**Build-time values:** sensitive or environment-specific values are supplied through build configuration (for example `--dart-define`) rather than embedded in feature code. Production configuration is intentionally excluded from this public case study; a public repository should never contain private credentials, signing material, or backend secrets.

## Feature Modules

The platform is organized around product capabilities. Each module is reusable across the portfolio; the exact combination enabled varies per app configuration.

| Module | Purpose |
|---|---|
| Educational Content | Structured courses, lessons, and learning material |
| Quiz Engine | Practice questions, answer evaluation, scoring |
| Exam Simulator | Timed, exam-style practice sessions |
| AI Tutor | Interactive, subject-aware learning assistance |
| AI Quiz Generator | AI-assisted question generation with usage limits |
| Smart Search | Search across available learning content |
| Flashcards | Review with SM-2-style spaced repetition |
| Mistakes | Incorrect-answer tracking and weak-area identification |
| Study Plan | Structured study recommendations and progress |
| Notebook | Personal learning notes |
| Bookmarks | Saved lessons and content |
| Mastery | Progress and learning-performance insight |
| Streaks & Daily Goals | Daily learning consistency |
| Gamification | XP, rewards, achievements, engagement loops |
| Leaderboards & Friends | Competitive and social learning |
| Video & Visual Learning | Video-based and visual educational content |
| Notifications | Local reminders and server-driven push |
| Monetization | Subscriptions, purchases, entitlements, ads |
| Analytics | Product and technical measurement |
| Onboarding | New-user application flow |

## The Learning System

Features are connected into one learning loop rather than existing as isolated screens:

```text
LEARN → PRACTICE → MAKE MISTAKES → ANALYZE → IDENTIFY WEAK AREAS
      → REVIEW (flashcards / mnemonics / notes) → PRACTICE AGAIN → IMPROVE
```

- **Quiz & exam engine** — question presentation, answer evaluation, scoring, completion, and mistake recording. The same engine serves Biology, Nursing, Pharmacology, Accounting, Computer Science, Psychology, Mathematics, and more, because content changes without rewriting presentation or business logic.
- **Flashcards & spaced repetition** — SM-2-style scheduling decides when an item is due for review; state persists locally between sessions so progress survives app restarts and offline use.
- **Mistake tracking** — incorrect answers are treated as learning data: they feed review queues, weak-topic detection, and study planning instead of merely lowering a score.
- **Study planning & mastery** — progress, weak areas, and scheduled review combine into a "what should I study next?" answer.
- **Consistency systems** — streaks, daily goals, XP, and achievements reward genuine study activity and bring learners back.

## AI Features

AI is integrated into the learning experience — tutor, study assistant, quiz generation, smart search — rather than bolted on as a generic chatbot screen.

The critical design decision: **the client never holds raw AI provider credentials.** Requests flow through a controlled application gateway:

```mermaid
flowchart LR
    APP["Flutter app"] -->|"authenticated request"| GW["Backend / AI gateway<br/>auth · rate limits · validation<br/>usage quotas · provider abstraction"]
    GW --> AI["AI provider"]
    AI --> GW
    GW -->|"validated response"| APP
```

This gives the platform a single place for authentication, authorization, rate limiting, cost control, request validation, and provider swapping — concerns that do not exist in static-content apps and must not be handled inside a mobile client.

## Networking and Offline-First Data

**Networking** uses Dio behind a centralized layer: HTTP configuration, authentication handling, error mapping, and connectivity-aware behavior live in one place. Features depend on repository contracts, never on Dio directly — so backend specifics (including WordPress REST conventions) cannot leak into UI code.

**Offline-first** is an architectural decision, not an afterthought. Educational apps must remain useful on unreliable connections:

```text
Request data
  → Check Hive cache
      ├─ Found   → return cached data (fast, offline-safe)
      └─ Missing → request API → save to cache → return data
```

Local persistence (Hive CE) covers bookmarks, flashcard records, mistake history, streak state, completed lessons, notebook entries, notification preferences, and cached content. Cache freshness, invalidation, storage size, and conflict handling are treated as data-layer responsibilities — handled once, correctly, instead of being duplicated across screens.

## State Management

Provider + `ChangeNotifier`, organized as MVVM-style ViewModels:

```text
Widget → Consumer / Selector → ViewModel → Use Case → Repository
```

- Scoped consumers and selectors limit unnecessary rebuilds in a large shared codebase
- Presentation state and interaction logic live outside widgets
- Business rules live in domain code, where they are testable without a UI

**Why Provider here?** It provides a lightweight dependency and state model while the architecture already separates presentation, domain, and data. That is a decision for *this* codebase — not a claim that Provider is universally superior to Riverpod or BLoC. The principle that matters is keeping state management behind clear presentation boundaries so business logic never couples directly to widgets.

## Monetization

The platform supports free and premium tiers across the portfolio:

| Capability | Free tier | Premium tier |
|---|---|---|
| Core learning content | Available, with per-app limits | Expanded access |
| AI functionality | Usage limits | Higher / expanded access |
| Exams & study tools | Usage limits per configuration | Expanded access |
| Advertising | Enabled | Removed where configured |
| Additional premium features | Limited | Available |

- **RevenueCat** manages subscriptions and entitlements where configured; pricing and entitlements resolve through the monetization system, never hardcoded into widgets
- **AdMob** provides advertising monetization in the free tier
- Monetization concerns are isolated from educational features — study code does not know billing-provider details, which keeps both sides maintainable across 50+ products

## Notifications, Firebase, and Theming

- **Notifications** — local reminders (learning, streaks, daily goals, study prompts) plus Firebase Cloud Messaging for server-driven announcements and re-engagement, integrated with user preferences and per-app configuration
- **Firebase** — Cloud Messaging, Crashlytics, Analytics, and Authentication used as infrastructure components, kept out of presentation widgets
- **Security posture** — secure local storage for sensitive values, AI credentials held server-side behind the gateway, build-time configuration for environment values, and a hard rule that public repositories contain no private keys, tokens, service-account files, or signing credentials
- **Theming & branding** — centralized light/dark themes, colors, typography, and reusable components; each subject app applies its own visual identity on shared UI infrastructure

## Project Structure

Simplified representation of the production codebase layout:

```text
lib/
├── firebase_options.dart
├── hive_registrar.g.dart          # generated — never hand-edited
│
├── model/                         # legacy shared models (migrating)
├── in-app purchase/               # legacy purchase module (migrating)
├── utils/                         # legacy utilities (migrating)
│
└── src/
    ├── core/                      # genuinely cross-cutting infrastructure
    │   ├── monetization/
    │   ├── network/
    │   ├── security/
    │   ├── services/
    │   ├── notifications/
    │   ├── storage/
    │   ├── theme/
    │   ├── utils/
    │   └── widgets/
    │
    └── features/                  # one folder per product capability
        ├── ai/            ├── ai_tutor/       ├── ai_history/
        ├── quiz/          ├── quiz_engine/    ├── exam_simulator/
        ├── flashcards/    ├── mistakes/       ├── notebook/
        ├── mastery/       ├── streak/         ├── gamification/
        ├── leaderboards/  ├── daily_goals/    ├── friends/
        ├── engagement/    ├── retention/      ├── educational_content/
        ├── smart_search/  ├── smart_study_plan/
        ├── monetization/  ├── notifications/  ├── onboarding/
        ├── analytics/     ├── cosmetics/      ├── discord/
        ├── video_companion/ └── visual_learning/
```

Each feature is progressively organized as `data/` + `domain/` + `presentation/` — the required direction for all new development.

## Key Engineering Challenges

**Supporting many products from one engine.** The central tension: maximize reuse without forcing every app to be identical. Solved through shared feature modules plus a strict configuration contract — and the discipline to refuse subject-specific branches in shared code.

**Remote + local data.** Content is remote; learning must work offline. Cache-first access introduces stale data, invalidation, and synchronization questions, handled at the repository level instead of in UI code.

**AI integration.** Provider costs, credential security, rate limits, and unpredictable responses require backend control — hence the gateway architecture rather than direct client-to-provider calls.

**Production debugging at scale.** API failures, auth errors, stale cache, Firebase misconfiguration, notification issues, release-build differences, and monetization behavior must be diagnosable across a portfolio. Layered architecture provides defined investigation points: UI → ViewModel state → domain result → repository → cache → network → backend.

**Shared-codebase responsibility.** Reuse cuts duplication but raises the blast radius of every change. Controlled changes, regression awareness, configuration discipline, and production monitoring are part of the process, not optional extras.

## Technical Decisions and Trade-offs

Architecture is a set of trade-offs, not a set of universally correct rules:

| Decision | Why here | Trade-off accepted |
|---|---|---|
| **Flutter** | One Dart codebase across the portfolio | Platform-specific behavior still needs care |
| **Feature-first Clean Architecture** | Scales with product count and feature count | More upfront structure per feature |
| **Provider / ChangeNotifier** | Lightweight; fits existing layering | Complex async flows need ViewModel discipline |
| **Dio** | Centralized HTTP, interceptors, error handling | Another dependency to keep current |
| **WordPress REST content backend** | Practical CMS workflow for a large educational catalog | Not a purpose-built learning backend — isolated behind data contracts |
| **Hive CE** | Fast local persistence, offline-first behavior | Sync/invalidation complexity must be managed |
| **Firebase** | Messaging, crash reporting, analytics, auth | Vendor coupling, contained in infrastructure layer |
| **RevenueCat + AdMob** | Proven subscription/ad infrastructure | Per-app configuration must stay disciplined |
| **Gateway-mediated AI** | Credential security, quotas, cost control | Extra backend hop to operate |

## Production Lessons Learned

- **Production architecture must account for failure.** Network, backend, auth, and third-party providers will misbehave. Loading, error, empty, cached, and retry states are designed into features from the start.
- **Reusability requires discipline.** Shared modules need clear boundaries and careful regression thinking; otherwise reuse becomes coupling.
- **Offline support adds complexity.** Freshness, invalidation, synchronization, storage size, and error recovery are real design work — not a checkbox.
- **AI requires backend control.** Costs, credentials, rate limits, and response validation belong behind a gateway.
- **Technical debt is part of product evolution.** The codebase has legacy areas from earlier stages. The professional move is to document them and migrate systematically without destabilizing production apps — see below.

## Testing Strategy

Testing focuses on business logic and high-risk behavior, where defects hurt most:

- Quiz scoring and exam rules
- Flashcard scheduling (spaced repetition intervals)
- Mistake tracking and weak-area logic
- Entitlement behavior and usage limits
- Repository behavior and data transformations
- Critical state transitions

Widget tests target interaction-heavy, rebuild-sensitive areas (quiz flows, streak displays, state-dependent learning screens). The long-term direction: as much logic as practical in testable Dart code, as little as possible embedded in widgets. Increasing automated coverage is an explicit roadmap item.

**Engineering conventions** enforced across the codebase: feature-first organization, inward dependency direction, strong typing over `dynamic`, `const` wherever practical, disciplined resource cleanup (`dispose`, subscription cancellation), and offline-aware feature design (cache, loading, empty, failure, retry states considered up front).

## Production and Release Workflow

```text
Development → Local testing → API / Firebase validation → Release build
→ Internal validation → Google Play Console → Production release
→ Crash & analytics monitoring → Fixes and iteration
```

Production ownership includes Android build configuration, application IDs, release signing, store requirements, privacy compliance, monetization configuration, Firebase configuration, and Play Console release management — repeated reliably across a 50+ app portfolio.

## Technical Debt and Migration

Documented honestly, because a real production codebase is never perfectly structured from day one:

- Legacy top-level locations (`lib/model/`, `lib/utils/`, an older `lib/in-app purchase/` module — including a directory name with a space, a known rename candidate)
- Ongoing migration toward `lib/src/core/` + `lib/src/features/`
- Historical naming conventions being normalized
- Generated Hive adapters that must stay synchronized with models (regenerated via `build_runner`, never hand-edited)

New functionality follows the feature-first structure rather than extending legacy locations. Documenting migration boundaries gives a more accurate picture of production engineering than pretending the project was always perfectly organized.

## What I Would Improve Next

Evaluated against product requirements, not architectural fashion:

- Complete the legacy-to-feature-first migration
- Increase automated test coverage, especially around high-risk logic
- Strengthen dependency injection and error/result modeling
- Improve CI/CD automation and observability
- Refine offline synchronization
- Sharpen modularity between shared and product-specific code
- Re-evaluate state-management patterns as feature complexity grows

## Technology Stack

| Category | Technology |
|---|---|
| Mobile framework | Flutter |
| Language | Dart |
| Architecture | Clean Architecture, feature-first |
| Presentation pattern | MVVM-style ViewModels |
| State management | Provider / ChangeNotifier |
| Networking | Dio · REST / JSON |
| Content backend | WordPress REST API |
| Local storage | Hive CE (offline-first) |
| AI | Gateway-mediated AI services |
| Push notifications | Firebase Cloud Messaging |
| Local notifications | Local notification infrastructure |
| Crash monitoring | Firebase Crashlytics |
| Analytics | Firebase Analytics |
| Authentication | Firebase / application-specific auth |
| Subscriptions | RevenueCat |
| Advertising | AdMob |
| Code generation | `build_runner` (Hive adapters) |
| Version control | Git / GitHub |
| Distribution | Google Play Console |

## Portfolio Evidence

The strongest evidence for this platform is not an architecture diagram — it is a portfolio of real applications distributed through Google Play, spanning nursing, pharmacology, biology, anatomy & physiology, chemistry, computer science, data science, business, finance & accounting, economics, mathematics, psychology, philosophy, workplace skills, and other educational subjects — including a flagship app with **1M+ downloads**.

A typical portfolio project demonstrates building a screen, a form, an API call, a Firebase feature. This platform demonstrates a harder problem:

> **How do you maintain one reusable mobile product across many applications without duplicating the entire engineering stack?**

That problem exercises architecture, configuration design, abstraction, data ownership, caching, offline behavior, state management, monetization, security, AI integration, notifications, testing, technical-debt management, production releases, and long-term maintenance — the full surface of professional mobile engineering.

## About the Developer

### Muhammad Saad

**Flutter Mobile Developer · Founder, Bloom Code Studio · Pakistan**

3+ years of hands-on Flutter development. I have independently designed, built, maintained, and published **50+ production Android applications**, including a flagship educational app with **1M+ Google Play downloads** and thousands of ratings.

My focus areas:

- Flutter & Dart application development
- Mobile architecture (Clean Architecture, feature-first, white-label/multi-product)
- Provider / MVVM state management
- REST APIs, including WordPress REST content backends
- Firebase (Messaging, Crashlytics, Analytics, Authentication)
- Hive and offline-first storage design
- AI-powered product features with secure gateway integration
- Monetization (RevenueCat, AdMob) and Google Play publishing
- Production debugging, performance, and long-term maintenance

I have taken applications from first commit through release and continued maintenance — including the parts of mobile development that happen *after* the initial UI: store compliance, crash triage, monetization tuning, and evolving a shared codebase without breaking shipped products.

**GitHub:** [github.com/muhammadsaadbloom](https://github.com/muhammadsaadbloom)

> Recruiters and collaborators: this repository is the best single overview of how I work. The architecture, trade-offs, and lessons documented here reflect how I approach production Flutter engineering.

## Project Status

**Active production platform.** The architecture and feature set continue to evolve as new educational applications are developed, existing applications are maintained, and production requirements change.

```text
Build → Release → Observe → Debug → Refactor → Reuse → Scale across products
```

## License

MIT License, where applicable to the source code contained in this repository.

Third-party services, trademarks, educational content, application assets, and external resources remain subject to their respective licenses and terms.
