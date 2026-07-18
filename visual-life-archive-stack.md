# Visual Life Archive — Project & Tech Stack
 
## Project Description
 
A personal **visual life archive built for rediscovery**.
 
**Problem:** Memories fade over time, and photos/videos get scattered across
devices and apps — so rediscovery only ever happens by accident.
 
**Solution (Phase 1):** A personal app where you capture at least one moment
per day — a photo or video with a date and a short caption. At this stage it
works like a **visual diary**, laying the foundation for intentional
rediscovery features later.
 
**Phase 1 requirements:**
- Available on all platforms — **web, Android, iOS**
- Data stored in the **cloud** and kept **consistent across all platforms**
- Real user accounts from day one (personal now, possibly shared later)
**Purpose:** A project-based learning vehicle for entering IT — build a real
app, learn what each layer requires, then map those skills to a career roadmap.
 
**Builder profile:** Complete beginner · one language across everything ·
Windows machine · free-first budget · flexible time.
 
---
 
## Tech Stack
 
| Layer | Choice | Why |
|-------|--------|-----|
| **Language + framework** | **React Native + Expo (TypeScript)** | One codebase → iOS, Android, web. TypeScript is the most transferable language in IT. Builds iOS in the cloud (solves Windows). |
| **Backend** | **Supabase** | Managed (ship fast) but transparent (real DB, auth, storage — you actually learn). |
| **Database** | **PostgreSQL** (via Supabase) | Stores captions, dates, ownership. Teaches SQL — the most transferable DB skill. |
| **Authentication** | **Supabase Auth** | Email/password + Google login + per-user data isolation. |
| **Media storage** | **Supabase Storage** (→ Cloudflare R2 later) | Holds the actual photos/videos. Move heavy media to R2 when you outgrow the free tier. |
| **Web hosting** | **Vercel** | Free tier, auto-deploys from Git. |
| **App store deployment** | **Expo EAS Build + Submit** | Cloud-compiles iOS/Android and ships to stores. |
| **Dev tooling** | **Git + GitHub · VS Code · Node.js** | Version control, editor, JS toolchain. Learn first. |
 
### Framework fork (still open)
- **Primary: React Native + Expo (TypeScript)** — recommended for language
  reusability across the whole IT field.
- **Alternative: Flutter (Dart)** — slightly cleaner single-codebase feel, but
  Dart transfers only to Flutter.
Android/iOS support is identical either way — the difference is language reach,
not platform coverage.
 
### Windows + platforms
- **Android:** easiest — build locally, test instantly via the **Expo Go** app.
- **iOS:** can't build locally on Windows (Apple requires macOS), but
  **EAS Build** compiles it in the cloud. Test on iPhone via **Expo Go**.
- **Web:** runs from the same codebase, hosted on Vercel.
### Costs
- **Building & learning:** $0 — every service above has a free tier.
- **Publishing to stores:** Apple Developer **$99/year**, Google Play **$25 once**.
- **Media storage:** grows over time; the first paid cost you'll hit as you scale.