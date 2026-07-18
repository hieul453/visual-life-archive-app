# Visual Life Archive — Build-and-Study Plan (Phase 1 MVP)

**How to read this:** Each phase is a chunk of the *app* you actually build, paired with the *skills* you learn to build it. You study just-in-time — never learning a topic far ahead of when you use it. Ship something real at the end of every phase.

**Confirmed setup:**
- Stack: **React Native + Expo (JavaScript)** + Supabase. JavaScript-first — types come later.
- Goal = a working, shipped MVP first. Testing/CI + TypeScript (Phase 9) are **deferred** until after the app is live.
- Pace: **~20+ focused hrs/week** — pacing below is anchored to that; more hours compresses it.

**The one rule about order:** JavaScript → React → React Native is a hard chain. Flexbox before RN styling. SQL/Supabase before backend. Don't skip ahead — you'll be learning two hard things at once and blame the wrong one.

---

## Phase 0 — Dev Foundations (setup)
**You build:** A configured machine and your first Git repo on GitHub. No app code yet.
**Ship:** A repo with a README, `.gitignore`, pushed from your machine.

**Skills:**
- Git — Phase 1, **Stages 1–2** (snapshot model, the daily add/commit/diff/log loop, `.gitignore`)
- GitHub — Phase 1, **Stage 1** (repo creation, GitHub-Flavored Markdown README, SSH/PAT auth)
- Install: **Node.js, VS Code, Expo Go** app on your phone

> Optional early win: start a **GitHub Project board** now (GitHub P1 Stage 3) to track your own build tasks as issues. Cheap habit, pays off all project long.

---

## Phase 1 — JavaScript Foundations
**You build:** Small standalone scripts and exercises — no app yet. This is the unavoidable base layer.
**Ship:** A tiny multi-file JS project you can run with Node (e.g. a caption/date data-munging script).

**Skills:**
- JavaScript — Phase 1, **Stages 1–3** minimum (core fundamentals; arrays/objects + `map`/`filter`/`reduce` + destructuring/closures; async: promises/`async-await`/`fetch`)
- JavaScript — Phase 1, **Stages 4–5** (DOM basics; npm, `package.json`, ES modules, Node) — S5 you'll lean on immediately in React

> Don't move to React until `.map()`, `async/await`, and `import/export` feel natural. They *are* React.

---

## Phase 2 — Frontend Mental Model (React + Layout)
**You build:** A throwaway **React web** scratch app — a static list/grid of hardcoded "day cards." Learn the model where feedback is instant (browser), before the mobile layer.
**Ship:** A React web page rendering a list of day-cards from an array, laid out with Flexbox.

**Skills:**
- React (core concepts) — **full Phase 1** (components, props + one-way flow, `useState`, `useEffect`, thinking in a component tree)
- Flexbox — **full Phase 1** (container/items, the two axes, justify/align, grow/shrink/basis, RN differences) — learn it in a browser sandbox; it transfers 1:1 to RN

---

## Phase 3 — App Skeleton (React Native + Expo)
**You build:** The real app opens on your phone via Expo Go. Static screens: a day-card **grid/list** and a **capture screen**, with navigation between them. Data still hardcoded.
**Ship:** App runs on your actual phone; you can navigate between a gallery screen and a capture screen.

**Skills:**
- React Native + Expo — Phase 1, **Stages 1–3** (RN mental model & first screen; core components + styling with Flexbox; `FlatList` + Expo Router navigation)

---

## Phase 4 — Capture (Device Features)
**You build:** The capture screen works for real — take or pick a photo, add a caption + date, held in local app state (not saved anywhere yet).
**Ship:** You can capture a moment and see it appear in the in-app grid — all local, no cloud.

**Skills:**
- React Native + Expo — Phase 1, **Stage 4** (permissions, camera, image picker / photos)

---

## Phase 5 — Backend Foundations (Data Layer)
**You build:** The Postgres schema in Supabase for days/captions/ownership. Manually insert and query rows in the Supabase SQL editor — no app connection yet.
**Ship:** A normalized schema you can `SELECT` from, with the right types, keys, and constraints.

**Skills:**
- SQL & Relational Databases — **full Phase 1** (relational model, querying, table/schema design, JOINs, aggregation, transactions, Postgres-in-Supabase + indexes)
- Supabase — Phase 1, **Stages 1–2** (platform mental model & setup; database layer + auto-generated API)
- REST API / HTTP — Phase 1, **Stage 1** (the client-server request/response model Supabase's API rides on)

---

## Phase 6 — Auth & Per-User Data
**You build:** Real accounts. Email/password + Google login; each user sees only their own moments (Row Level Security); Supabase keys wired in via environment variables.
**Ship:** Two different accounts on two devices each see only their own (still hardcoded/seeded) data.

**Skills:**
- Auth & Secrets — **full Phase 1** (how login/sessions/tokens work; which keys are safe to ship vs. must stay server-side)
- Supabase — Phase 1, **Stages 3–4** (Row Level Security & the auth-to-data model; Authentication in depth)

---

## Phase 7 — Assemble the Full Loop
**You build:** The whole thing end to end. Logged-in user captures → photo uploads to Supabase Storage → caption + date save to Postgres → user browses their own grid → consistent across web, Android, iOS.
**Ship:** The real MVP. Capture on your phone, see it on the web, all cloud-backed and per-user.

**Skills:**
- React Native + Expo — Phase 1, **Stages 5–6** (Supabase auth/database/storage from the client; auth-gated navigation + the full app loop)
- Supabase — Phase 1, **Stage 5** (Storage — files, buckets, access policies)

---

## Phase 8 — Ship It
**You build:** The app goes live. Web version deployed to a public URL; mobile builds compiled and submitted to test tracks — all from a Windows machine.
**Ship:** A live `*.vercel.app` web URL and installable iOS/Android builds in TestFlight / Play internal testing.

**Skills:**
- Vercel — **full Phase 1** (push-to-deploy, preview vs production, env vars, the Expo web export)
- EAS Build & Submit — **full Phase 1** (cloud builds with no Mac, app signing/identity, EAS Submit, the store-review gauntlet)

> Money note: everything to here is $0. Publishing needs Apple ($99/yr) + Google Play ($25 once). You can do almost all of EAS — including installing on your own devices — before paying.

---

## Phase 9 — QAOps & TypeScript (deferred until after ship)
You chose MVP-first, so this waits until the app is live. It's still part of your QAOps career goal — come back to it once Phase 8 is done, then it doubles as testing practice *on your own real app*.
**You build:** A test suite and a CI pipeline that gates merges; optionally migrate the app to typed code.

**Skills:**
- JavaScript — Phase 1, **Stages 6–7** (unit testing + Playwright E2E/API automation)
- GitHub — Phase 1, **Stages 2–6** (Issues/PR reviews, Projects, Actions CI, branch protection, releases)
- Supabase — Phase 1, **Stage 8** (testing against Supabase; seeding & verifying state)
- TypeScript — **full Phase 1** (once the app + concepts are solid — add types as a layer)

---

## Pacing (at ~20 hrs/week)
These are *study-hour* estimates from the roadmaps. Real project reps add time, so treat the calendar as a floor, not a promise. At 20 hrs/week you're looking at roughly **3 months to a shipped MVP**; more hours pulls that in.

| Phase | Focus | Rough hrs | ~Weeks | Cumulative |
|-------|-------|-----------|--------|------------|
| 0 | Dev setup | 10–14 | ~0.5–1 | Wk 1 |
| 1 | JavaScript S1–5 | 40–55 | ~2–3 | Wk 1–4 |
| 2 | React core + Flexbox | 30–43 | ~1.5–2 | Wk 4–6 |
| 3 | RN + Expo S1–3 | 25–30 | ~1.5 | Wk 6–7 |
| 4 | RN + Expo S4 (capture) | 8–12 | ~0.5 | Wk 7–8 |
| 5 | SQL + Supabase S1–2 | 36–51 | ~2–2.5 | Wk 8–10 |
| 6 | Auth + Supabase S3–4 | 20–28 | ~1–1.5 | Wk 10–12 |
| 7 | Full loop (RN S5–6 + Storage) | 20–27 | ~1–1.5 | Wk 12–13 |
| 8 | Ship (Vercel + EAS) | 16–24 | ~1 | Wk 13–14 |

**~14 weeks to live and shipped.** Two natural "you have a real thing" milestones to aim for: **Phase 3** (app runs on your phone) around week 7, and **Phase 7** (working MVP) around week 13.

---

## Critical path at a glance
```
Phase 0  Git/GitHub setup + Node/Expo
Phase 1  JavaScript (S1–5)
Phase 2  React core  +  Flexbox
Phase 3  RN + Expo (S1–3)          ← app first runs on your phone
Phase 4  RN + Expo (S4)            ← capture works, local
Phase 5  SQL + Supabase (S1–2)
Phase 6  Auth & Secrets + Supabase (S3–4)
Phase 7  RN + Expo (S5–6) + Supabase (S5)   ← MVP complete
Phase 8  Vercel + EAS               ← live & shipped
Phase 9  Testing / CI / TypeScript  (optional, can run in parallel)
```

**First moment you touch the real app:** Phase 3. Everything before is the unavoidable runway.