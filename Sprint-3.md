# Sprint 3 — Concurrency, Local Storage, Caching and Eventual Connectivity

# Content Centralization (Centralia)

---

## Team

| Member | Platform | What they built this sprint | Sprint 3 BQ |
| :--- | :--- | :--- | :--- |
| **Enrique Gomez** | Android | Multithreading and caching | BQ7 (Sprint 1 #9) |
| **Alejandro Charry (Alex)** | Android | Local storage and eventual connectivity | BQ10 (Sprint 1 #8) |
| **David Caro** | iOS | Multithreading and the offline wiring | BQ6 (Sprint 1 #2) |
| **Alejandro Abril** | iOS | Local storage | BQ8 (Sprint 1 #7) |
| **Gustavo Candela** | iOS | Caching and eventual connectivity | BQ9 (Sprint 1 #14) |

Both apps talk to the same backend (FastAPI + PostgreSQL). Each of us wrote our own BQ there.

> All code paths on this page start at the root of each repo: `Kotlin/app/src/main/java/com/centralia/app/…` for Android, `Centralia-iOS/Centralia/…` for iOS and `Centralia-Backend/app/…` for the backend.

---

# 1. Sprint 2 features and what we fixed after the feedback

Everything we shipped in Sprint 2 still works on both apps. After the Sprint 2 review we changed the following:

| What the feedback said | What we did |
| --- | --- |
| In-app playback wasn't wired on iOS | The iOS tab shell now hands the playback repository to Library, Search and Folders, so shorts open in the native player (`Centralia/App/AuthenticatedAppView.swift`, `Centralia/ContentView.swift`). |
| The pipeline and interaction diagrams were broken images | Every diagram here is Mermaid, so GitHub draws it. No external images. |
| Code paths had the wrong prefixes | Paths now start at the repo root. |
| The Android release link was empty | We share the APK through Firebase App Distribution (section 9). |
| BQ2 was really Type 3, not Type 2 | This sprint's BQs come straight from our Sprint 1 list and keep the type they have there. None of them is shown to the user inside the app, so none is Type 2. |
| No BQ result was shown | Section 3.3 shows each result on the dashboard. |
| No milestone, issues or Kanban, and PRs were self-merged | We now use a Sprint 3 milestone, one issue per change, the Kanban board and PRs reviewed and merged by a teammate (section 9). |

---

# 2. Features in this delivery

| # | Feature | Sprint | Android | iOS |
| --- | --- | --- | --- | --- |
| 1 | Save a short from a TikTok, Instagram or YouTube link (we detect the platform, pull the metadata and suggest tags and a folder) | 2 | ✅ | ✅ |
| 2 | Library with platform filters, folders, tags and notes | 2 | ✅ | ✅ |
| 3 | Search across platforms, with recent searches | 2 | ✅ | ✅ |
| 4 | Video detail with the native player, a web fallback and "open in the app" | 2 | ✅ | ✅ |
| 5 | Accounts verified by email code, with password reset | 2 | ✅ | ✅ |
| 6 | Sensor: shake the phone to undo a delete | 2 | ✅ | ✅ |
| 7 | Context-aware: data-saver playback on mobile data | 2 | ✅ | ✅ |
| 8 | Smart feature: one-tap folder suggestion | 2 | ✅ | ✅ |
| 9 | Analytics pipeline and dashboard, one metric per BQ | 2 | backend | backend |
| 10 | The library, folders and search open with no connection | **3** | ✅ | ✅ |
| 11 | Delete, undo, move, tags and notes work offline and sync later | **3** | ✅ | ✅ |
| 12 | A banner that says you're offline and how many changes are waiting | **3** | ✅ | ✅ |
| 13 | Faster screens: parallel loading, playback cache and cover cache | **3** | ✅ | ✅ |
| 14 | Five new BQs from our Sprint 1 list on the dashboard | **3** | backend | backend |

---