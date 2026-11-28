# Sprint 4 — Micro-optimizations, New Views and the Final App

# Content Centralization (Centralia)

---

## Team

| Member | Platform | New view this sprint | Sprint 4 BQ |
| :--- | :--- | :--- | :--- |
| **Enrique Gomez** | Android | Rediscover (+ Android Trends and Insights) | BQ11 |
| **Alejandro Charry (Alex)** | Android | Watch later (+ Android Creators) | BQ12 |
| **David Caro** | iOS | Trends | BQ13 |
| **Alejandro Abril** | iOS | Creators | BQ14 |
| **Gustavo Candela** | iOS | Insights | BQ15 |

Both apps talk to the same backend (FastAPI + PostgreSQL). Both apps have all five views (mirror apps).

> All code paths on this page start at the root of each repo: `Kotlin/app/src/main/java/com/centralia/app/…` for Android, `Centralia-iOS/Centralia/…` for iOS and `Centralia-Backend/app/…` for the backend.

---

# 0. Summary per member

| Member | New feature and view (point 4) | New BQ (point 8) | Type | Main strategy of the feature |
|---|---|---|---|---|
| Enrique | **Rediscover**: shorts saved 7+ days ago and not opened in the last 14 | BQ11 | 3 | Multithreading |
| Alex | **Watch later**: an ordered queue of shorts, with a button on the video screen | BQ12 | 3 | Local storage (relational) |
| David | **Trends**: categories and tags the community saves most (only what 3+ people saved) | BQ13 | 1 | Caching |
| Alejandro | **Creators**: saved shorts grouped by creator | BQ14 | 3 | Multithreading + caching |
| Gustavo | **Insights**: saves per week, platforms, % in folders, top tags, streak | BQ15 | 3 | Local storage (file) |

All five views open from the **Discover** row on the Library, on both apps, and every one of them works offline (section 5.c).

```mermaid
flowchart LR
  L[Library] --> D{Discover row}
  D --> W[Watch later · Alex]
  D --> R[Rediscover · Enrique]
  D --> C[Creators · Alejandro]
  D --> T[Trends · David]
  D --> I[Insights · Gustavo]
  T -- GET /v1/trends --> API[(Centralia API)]
  W & R & C & T & I -- feature events --> AN[POST /v1/analytics/events] --> DB[(Dashboard · BQ11–15)]
```

---

# 1. Changes from the Sprint 3 feedback (point 1)

| Feedback from the oral exam | What we changed | Where |
|---|---|---|
| "The BQ dashboard should be parametrizable" | A **Business question parameters** panel on `/analytics`: date range, source platform, search target, library-load target, reopen window, minimum delay, AI rule and (Sprint 4) the Watch-later window. Every BQ is recalculated with these values, and they stay in the page address. | Backend `app/analytics/business.py` (`BQParams`), `app/routers/analytics.py`, `app/analytics/dashboard.html` |
| "The message for an inadmissible link should say more" | The backend sends a **title and an explanation per case** (missing https, TikTok profile instead of a video, Instagram post instead of a Reel, a regular YouTube video instead of a Short, unsupported site). Both apps show them. | Backend `app/services/import_pipeline.py`, `app/errors.py` · Android `domain/imports/LinkProblem.kt` · iOS `Domain/Import/LinkProblem.swift` |
| "What you just did should be saved" | **Done / Save** in the tag editor also adds the tag that was still being typed. | Android `domain/library/TagRules.kt` (`addPending`) · iOS `Features/Shared/TagCatalog.swift` (`TagRules`) |
| "Long tags push the data off the screen" | Tags limited to **30 characters** with a counter; the backend rejects longer ones (`tag_too_long`); chips show one line with "…". | Backend `app/schemas.py` · both apps' tag chips and editors |
| One pattern per member in each category | New patterns so no two members repeat one: Room (Enrique), Flow pipeline + ArrayMap + DataStore (Alex), Core Data + hand-written LRU (David), Keychain + TaskGroup prefetch (Gustavo). | See the Sprint 3 page |

---

# 2. Value proposition: promised vs delivered (point 2)

**Value proposition.** Centralia is the single place to save, organize and find again the short videos people discover on TikTok, Instagram Reels and YouTube Shorts. Saving takes one link, organizing is suggested for you, and your library works even without a connection.

**How the implemented app delivers it:**

| Promise | Implemented features | Evidence (BQs and data) |
|---|---|---|
| One place for shorts from TikTok, Instagram and YouTube | Save by link with platform detection, metadata, suggested tags and folder (Sprint 2) | BQ2: categories saved per platform · BQ5: saves per user per week |
| Finding saved content again | Search with filters, folders, smart folder, Recently viewed, and in Sprint 4 Rediscover, Watch later and Creators | BQ1, BQ9: search speed and reopening · BQ8: organized shorts are reopened more · BQ11, BQ12, BQ14 |
| Works anywhere, even with bad connectivity | Offline-first library, outbox sync, data saver on mobile data, offline-ready Sprint 4 views | BQ6: library load time per device · BQ13: Trends cache hit rate and time saved |
| Organizing should be effortless | Smart folder suggestion, Smart organization, Insights | BQ4: saves into the suggested folder · BQ10: manual organization per week · BQ15: organizing after viewing Insights |

**Revenue model: freemium.**

- **Free tier.** Everything in this page: saving from the three platforms, folders, tags, search, offline use, Rediscover, Watch later, Creators, Trends and Insights. A free product grows the user base and the data the BQs need.
- **Centralia Member (premium subscription).** Features that cost us more to run or that power users value:
  - AI auto-organization of the whole library.
  - Following creators, with alerts when they post.
  - Long-term Insights history and export.
  - Larger offline storage of the playable copies.

  The account model already has a `membershipStatus` field (`centraliaMember`) prepared for this.
- **How the data supports the model:**
  - **BQ10** decides whether to build AI auto-organization. It is the main premium feature, and the rule is to build it at 1+ manual organization actions per user per week.
  - **BQ14** shows how much users repeat creators, which sizes the demand for "follow creators".
  - **BQ5** and **BQ15** show how actively people save and organize, the audience most likely to pay.
  - **Trends** stays free: it is the same for every user and cached on the phone, so it costs one aggregated query per window.

**Original proposal vs final app:**

| Sprint 1 plan | Final app | Why |
|---|---|---|
| Sign in with Apple and Google | Email accounts with a 6-digit verification code | Simpler and the same on both platforms; one account system in our own backend |
| Play shorts with each platform's web embed | Native player with an MP4 prepared by the backend, the web embed as a fallback, and the platform's app as the last option | Embeds showed a black picture on Android; the native player is reliable and allows data saver |
| Context-aware feature: time-of-day greeting | Context-aware playback: on mobile data the backend switches to data saver and the app says so | The greeting was too basic to count as context-aware |
| Saving a short offline would be queued (quality scenario 9.8) | Saving needs a connection and the app says so clearly; deletes, moves, tags and notes are queued offline | Saving needs the backend to read the link's metadata |
| Organizing by hand | Smart folder suggestion (Sprint 2), Smart organization, Rediscover, Creators and Insights (Sprint 4) | Users needed help finding saved content again, which is the core of the proposition |

---

# 3. Performance points of failure and micro-optimizations (point 3)

We followed the method from the *Performance bugs* class:
1. List the performance points of failure (PPoF).
2. Locate them in the code.
3. Decide whether each needs a worker thread or an async function.
4. Pick the strategy for each.

## 3.1 Performance points of failure

| PPoF (class category) | Android / iOS location | Thread or async? | Strategy |
|---|---|---|---|
| HTTP requests | `data/remote/ApiClient.kt` / `Data/Network/APIClient.swift` | Yes: `Dispatchers.IO` / async URLSession | Multithreading + caching (Trends, playback) + offline-first |
| Local I/O | Room, library and outbox JSON, Insights snapshot / Core Data, files, Keychain | Yes: `Dispatchers.IO` / background Core Data context, `actor` | Multithreading + atomic writes |
| Long local tasks | Search on every keystroke, Rediscover scoring, grouping Creators, Insights | Yes: `Dispatchers.Default` / `Task.detached` + task group | Multithreading + **M1, M4** + LRU cache (Creators) |
| Painting scrollable lists | Library feed, folder counts | Main thread, so it must be cheap | **M3, M6** |
| Decoding responses (dates) | iOS `APIClient` decoder | Runs when data arrives | **M5** ("costly date-formatting" in the class taxonomy) |
| Bitmaps (covers) | Coil / `CoverImageLoader` | Yes: Coil, GCD `global(qos: .userInitiated)` | Memory + disk cache, parallel prefetch |
| App size and unused resources | Android release APK | n/a | **M7** (class items 10–11) |

## 3.2 Micro-optimizations

| # | App | Class item | Change | Profiling tool (evidence) |
|---|---|---|---|---|
| M1 | Android | 1. Unnecessary objects in loops · 4. indexed loops | `SearchIndex`: each short's text is normalized once per library, not on every keystroke. Query folded once; precompiled regex; ASCII fast path in `TextMatch.fold`. | Memory Profiler (allocations, GC) + CPU System Trace, section `search_filter` |
| M3 | Android | 1. Unnecessary objects · scrolling lists | Library: `filteredVideos` computed once per state (`by lazy`); feed rows with `contentType` so Compose reuses them | CPU Profiler while scrolling + Layout Inspector recomposition counts |
| M7 | Android | 10–11. APK size, unused resources | Release build with R8 (`isMinifyEnabled`) and `isShrinkResources` | Build ▸ Analyze APK + launch time (`Displayed` line in Logcat) |
| M4 | iOS | 1. Unnecessary objects | `VideoSearchIndex`: `folding` once per library instead of `localizedStandardContains` on 7 fields per term per keystroke | Instruments: Time Profiler + Allocations |
| M5 | iOS | Costly date formatting | Two shared `ISO8601DateFormatter`s instead of one new formatter per date | Time Profiler + Allocations (formatter instances) |
| M6 | iOS | Unneeded computation while drawing | Folder counts in one pass instead of folders × shorts on every redraw | Instruments: SwiftUI (`body` invocations) + Time Profiler |

**M1, before** (every keystroke, every short; `TextMatch.contains` folded both strings each time):

```kotlin
val searchable = listOf(video.displayTitle, video.creator, folderName) + video.tags
terms.all { term -> searchable.any { TextMatch.contains(it, term) } }   // NFD + regex per field per term
```

**M1, after** (`domain/search/SearchFilter.kt`):

```kotlin
// Built once when the library changes:
val haystacks = Array(videos.size) { i -> /* fold title, creator, folder, tags once */ }
// Per keystroke: fold the query only, then plain contains()
val terms = input.query.trim().split(WHITESPACE).filter { it.isNotEmpty() }.map(TextMatch::fold)
if (terms.isEmpty() || index.matchesText(i, terms)) results.add(video)
```

**M5, before and after** (`Data/Network/APIClient.swift`):

```swift
// Before: a new formatter for every date in every response
let formatter = ISO8601DateFormatter()
formatter.formatOptions = [.withInternetDateTime, .withFractionalSeconds]

// After: created once, shared (ISO8601DateFormatter is thread-safe for parsing)
if let date = APIDateFormatters.fractional.date(from: value) { return date }
```

**M6, before and after** (`Features/Library/LibraryView.swift`):

```swift
// Before: counts the whole library once per folder, on every redraw
itemCount: viewModel.videos.count { $0.folderID == folder.id }
// After: one pass for all folders
let counts = Dictionary(viewModel.videos.compactMap(\.folderID).map { ($0, 1) }, uniquingKeysWith: +)
itemCount: counts[folder.id] ?? 0
```

**M7** (`app/build.gradle.kts`):

```kotlin
release {
    isMinifyEnabled = true      // R8 removes unused code
    isShrinkResources = true    // and unused resources
}
```

## 3.3 Before and after: profiler evidence

Each pair of screenshots is taken on a real device: on the commit before Sprint 4 (before) and on the final commit (after). Until they are added, the JVM benchmark below is the measured evidence.

| # | Before | After | Result |
|---|---|---|---|
| M1 | _(M1 before: screenshot pending)_ | _(M1 after: screenshot pending)_ | `search_filter`: pending · allocations: pending |
| M3 | _(M3 before: screenshot pending)_ | _(M3 after: screenshot pending)_ | recompositions while scrolling: pending |
| M7 | _(M7 before: screenshot pending)_ | _(M7 after: screenshot pending)_ | APK size: pending |
| M4 | _(M4 before: screenshot pending)_ | _(M4 after: screenshot pending)_ | `VideoSearch.filter`: pending |
| M5 | _(M5 before: screenshot pending)_ | _(M5 after: screenshot pending)_ | `ISO8601DateFormatter` instances: pending → 2 |
| M6 | _(M6 before: screenshot pending)_ | _(M6 after: screenshot pending)_ | `LibraryView.body` time: pending |

**Supporting benchmark (JVM, indicative only).** `MicroOptimizationBenchmark` gives these medians of 15 rounds. As seen in *Compilation & execution*, ART on the phone compiles differently (interpreter + JIT + profile-guided AOT), so the screenshots above are the real evidence.

| Case | Before | After |
|---|---|---|
| Search, 1 keystroke, 200 shorts | 322 µs | 13 µs |
| Search, 1 keystroke, 1000 shorts | 1157 µs | 56 µs |
| 2-tag filter, 1000 shorts | 390 µs | 40 µs |
| Building the index (once per library change) | — | 868 µs |

A change we measured and dropped: making the shake detector avoid `sqrt` and boxed `Long?` (class item 3) gave no measurable difference (≈9.5 ns per reading before and after), so the original code was kept.

**Lint and overdraw (class items 8–9).** Android Studio Lint (Code ▸ Inspect Code) and *Developer options ▸ Debug GPU overdraw* on the Library and the five new views: _(Lint: screenshot pending)_ _(Overdraw: screenshot pending)_

**How to reproduce:**
- **Android:**
  1. Install the release build (it is `profileable`) on a phone and open View ▸ Tool Windows ▸ Profiler.
  2. CPU ▸ System Trace: type "pasta bea" in Search and read `search_filter` on the `DefaultDispatcher` thread.
  3. Memory ▸ Record allocations during the same search.
  4. Build ▸ Analyze APK.
- **iOS:**
  1. Product ▸ Profile on an iPhone.
  2. Time Profiler (hide system libraries, invert the call tree) while searching.
  3. Allocations with Mark Generation before and after typing.
  4. The SwiftUI instrument on the Library.

---

# 4. New views (point 4)

| View | Member | What the user can do | Android | iOS |
|---|---|---|---|---|
| Rediscover | Enrique | See up to 6 forgotten shorts a day and why each was picked; open one, or hide it with "Not now" for 30 days | `feature/rediscover/` | `Features/Rediscover/` |
| Watch later | Alex | Add from the video screen; reorder, remove and clear watched shorts | `feature/watchlater/` | `Features/WatchLater/` |
| Trends | David | Top categories and tags this week or month, platform split, "Updated X ago", Refresh | `feature/trends/` | `Features/Trends/` |
| Creators | Alejandro | Creators sorted by saves, search, expand one to see its shorts | `feature/creators/` | `Features/Creators/` |
| Insights | Gustavo | This week vs last week, 8-week chart, platforms, % in folders, top tags, streak, "since your last visit" | `feature/insights/` | `Features/Insights/` |

| Android | iOS |
|---|---|
| _(Rediscover Android: screenshot pending)_ _(Watch later Android: screenshot pending)_ _(Trends Android: screenshot pending)_ _(Creators Android: screenshot pending)_ _(Insights Android: screenshot pending)_ | _(Rediscover iOS: screenshot pending)_ _(Watch later iOS: screenshot pending)_ _(Trends iOS: screenshot pending)_ _(Creators iOS: screenshot pending)_ _(Insights iOS: screenshot pending)_ |

---

# 5. Implemented functionalities (point 5)

## 5.a Features by sprint

| Sprint | Feature | Android | iOS |
|---|---|---|---|
| 2 | Accounts with email verification code, sign in, password reset | ✓ | ✓ |
| 2 | Save a short by link: platform detection, metadata, suggested tags and folder | ✓ | ✓ |
| 2 | Library, search with filters, folders, video detail, notes, tags | ✓ | ✓ |
| 2 | Native playback (backend MP4) with a web fallback | ✓ | ✓ |
| 2 | Context-aware: data saver on mobile data | ✓ | ✓ |
| 2 | Sensor: shake to undo a delete | ✓ | ✓ |
| 2 | Smart feature: one-tap smart folder suggestion | ✓ | ✓ |
| 3 | Offline-first: local library, outbox, offline banner, automatic sync | ✓ | ✓ |
| 3 | Recently viewed (local relational database) | ✓ (Room) | ✓ (Core Data) |
| 3 | Remember my email | ✓ (DataStore) | ✓ (Keychain) |
| 3 (feedback) | Parametrizable BQ dashboard, clear link errors, 30-character tags | ✓ | ✓ |
| **4** | **Rediscover** | ✓ | ✓ |
| **4** | **Watch later** | ✓ | ✓ |
| **4** | **Trends** (new endpoint `GET /v1/trends`) | ✓ | ✓ |
| **4** | **Creators** | ✓ | ✓ |
| **4** | **Insights** | ✓ | ✓ |
| **4** | Micro-optimizations M1–M7 | ✓ | ✓ |

## 5.b Business questions of this sprint

| BQ | Sprint 1 question | Member | Type | Question | Rationale | Data |
|---|---|---|---|---|---|---|
| 11 | related to #4 | Enrique | 3 | Does Rediscover bring forgotten saved shorts back, and how old are the shorts it rescues? | Finding saved content again is the core of the value proposition | `rediscover_viewed {shown}`, `rediscover_opened {days_since_save}` |
| 12 | related to #4 | Alex | 3 | Do users actually watch what they add to Watch later, and how long do they wait? | Shows whether the queue helps or becomes another pile | `watch_later_added`, `watch_later_opened {hours_in_queue}`; window is a dashboard parameter |
| 13 | related to #2 | David | 1 | How long does Trends take to show its data, and how much does caching save compared with the network? | App performance, and the numeric case for the cache | `trends_loaded {source, duration_ms, stale}` |
| 14 | related to #12 | Alejandro | 3 | Do users keep saving shorts from the same creators? | Justifies the Creators view and the premium "follow creators" feature | `video_saved.creator` (server), `creators_viewed` |
| 15 | related to #10 | Gustavo | 3 | Do users who look at Insights file a bigger share of their saves into folders afterwards? | Tells whether showing users their habits makes them organize | `insights_viewed`, `video_saved.folder` |

Each Sprint 4 BQ narrows one question from our Sprint 1 list (#2 library load time, #4 reopening saved items, #10 folder use and retrieval, #12 aggregated trends) to the new view that answers it. **Type 1** measures app performance. **Type 3** measures feature usage and is answered for the team on the dashboard. All five are answered on the dashboard (`/analytics`, row "Sprint 4") and by `GET /v1/analytics/business-questions`; the code is in `app/analytics/business.py`.

**Answers** (demo run with simulated data, 40 users over 21 days; the dashboard recomputes them from real usage):

| BQ | Answer |
|---|---|
| 11 | 13.8% of the shorts Rediscover suggests are opened again. 12 shorts were rescued in 19 visits, saved 10.5 days earlier on average (median). |
| 12 | 73.9% of Watch later shorts are watched within 7 days, after 46.7 hours in the queue (median). |
| 13 | Trends shows its data in 383 ms on average. 42.6% of loads come from the cache (memory 4 ms, disk 21 ms vs network 662 ms), saving 655 ms per load. |
| 14 | 40.2% of saves come from a creator the user already saved, and a user's top 3 creators make up 73.2% of what they save. |
| 15 | After opening Insights, users file 72.5% of their saves into a folder, vs 61.8% for users who never opened it (+10.7 points). |

_(Dashboard Sprint 4 row: screenshot pending)_

```mermaid
flowchart LR
  A[Android / iOS view] -- track(event) --> B[Batching tracker<br/>buffer up to 200, offline-safe]
  B -- batch when online --> C[POST /v1/analytics/events]
  S[Server routes] -- video_saved, api_request --> E[(analytics_events)]
  C --> E --> Q[business.py BQ11–15<br/>with dashboard parameters] --> D[Dashboard /analytics]
```

## 5.c Eventual connectivity

| Feature | Strategy | Offline, the user sees |
|---|---|---|
| Rediscover | Cache falling back to network (uses the library copy on the phone) | Works; note "These picks come from the copy of your library on this phone." |
| Watch later | Local only (Room / Core Data) | Works fully: add, reorder, remove |
| Trends | Network falling back to cache, 10-minute lifetime | The last copy with "Updated 3 h ago · you're offline"; if never loaded: "Trends needs a connection the first time…" |
| Creators | Cache falling back to network + LRU | Works with the library copy |
| Insights | Local first: show the stored snapshot, then recompute | Works; if the library can't be read, the last snapshot is shown |
| BQ events | In-memory buffer (max 200), flushed when the connection returns | Not lost while the app stays open |
| Sprint 2–3 features | Offline-first library, outbox + sync, playback cache, network-only actions with specific messages | See the Sprint 3 page |

```mermaid
sequenceDiagram
  participant V as Trends view
  participant M as Memory LRU
  participant F as Disk file
  participant API as GET /v1/trends
  V->>M: fresh (<10 min)?
  alt hit
    M-->>V: show (source = memory)
  else miss
    V->>F: fresh file?
    alt hit
      F-->>V: show (source = disk)
    else miss or Refresh
      V->>API: request
      alt online
        API-->>V: show, save to memory + disk (source = network)
      else offline
        F-->>V: last copy marked "Updated X ago"
      end
    end
  end
```

**Connectivity scenarios:**

| # | Scenario | Expected behavior |
|---|---|---|
| 1 | Airplane mode, open the five views | All open; Rediscover shows its offline note, Trends its saved copy |
| 2 | Add 3 shorts to Watch later offline, reorder, close and reopen the app | The queue keeps the new order |
| 3 | Open Trends online, switch to airplane mode, open it again | Comes from the copy, "Updated X ago · you're offline" |
| 4 | First time on Trends with no connection | "Trends needs a connection the first time…" |
| 5 | Sign out, sign in with another account | Watch later, Insights and Trends are empty |

## 5.d Local storage

| What | Android | iOS | Why this storage |
|---|---|---|---|
| Watch later queue | Room table `watch_later` (indexed position, `@Transaction` add/reorder, observed as a `Flow`); migration 1→2 keeps Recently viewed | Core Data `WatchLater.sqlite`, model in code, background context, unique `videoID` | It has an order the user changes and point queries ("is it queued?"): relational |
| Rediscover "Not now" | SharedPreferences (id → date) | UserDefaults | A few key/value pairs |
| Insights snapshot | JSON file in `filesDir/insights/`, atomic write | JSON in Application Support, atomic and file-protected | One document read and written whole |
| Trends copy | JSON in `cacheDir/trends/` | JSON in `Caches/trends/` | It is a cache: the system may delete it |

Signing out deletes all of it on both apps.

## 5.e Multithreading

| Where | Android | iOS | Why |
|---|---|---|---|
| Rediscover | `viewModelScope` (Main) → `withContext(Dispatchers.IO)` with 3 `async` (library, Room, SharedPreferences) → `Rediscover.pickInParallel`: one `async(Dispatchers.Default)` per chunk → state on Main | `async let` (library, Core Data) → `Task.detached` + `withTaskGroup`, one task per chunk → state on the main actor | Scoring the whole library is CPU work; on the main thread it would freeze the screen |
| Creators | Library on IO; `groupInParallel`: one `async(Default)` per platform | `Task.detached` + `withTaskGroup` per platform | Grouping and sorting is CPU work, and each platform is independent |
| Insights | Library on IO, computed on `Dispatchers.Default`, file on IO | `Task.detached`, file with `await` | Keeps the UI responsive |
| BQ events | `track` only appends to a buffer behind a `Mutex`; sending runs on the IO scope | Buffer with `NSLock`, sent from a `Task` | Measuring must never make the UI wait |

```mermaid
sequenceDiagram
  participant Main as Main (viewModelScope)
  participant IO as Dispatchers.IO
  participant CPU as Dispatchers.Default
  Main->>IO: withContext(IO) { async videos · async Room · async prefs }
  IO-->>Main: library, history, dismissed
  Main->>CPU: pickInParallel: async per chunk
  CPU-->>Main: top 6 picks
  Main->>Main: update state, track rediscover_viewed
```

## 5.f Caching

| What | Android | iOS | Policy |
|---|---|---|---|
| Trends | `LruCache` (4 entries, one per 7/30-day window) + file | Hand-written `LRUCache` inside an `actor` + file | 10-minute lifetime; memory → disk → network; stale copy when offline |
| Creators | `CreatorsCache` (LRU of 4) by library fingerprint | `CreatorsCache` (LRU with a lock) | Coming back without library changes doesn't regroup |
| Search | `SearchIndex` per library (M1) | `VideoSearchIndex` + Sprint 3 LRU of results | See section 3 |
| Covers, playback (Sprint 3) | Coil memory + disk; `LruCache` with a 10-minute lifetime | `NSCache` + `URLCache`; `NSCache` with a 10-minute lifetime | Unchanged |

---

# 6. Real devices and app sharing (points 6–7)

- **Android:** Firebase App Distribution invitation to each of the 7 TAs, named `isis3510-17-android-Sprint4`. The description gives the backend URL, a test user, and a note that a new account can be created (the code may land in spam). Right after, in the Teams general channel: "As group 17, we have sent an apk named of centralia-sprint4.apk. We work in kotlin for Android".
  - APK / release link: [Firebase App Distribution](INSERT-LINK)
- **iOS:** Teams message to the TA: "As group 17, we are ready to have our apps tested by the TAs. We work in swift for iOS".
- Any of us can run both apps on a real phone during the Viva Voce.

---

# 7. Repository process

| Practice | How we used it | Link |
| --- | --- | --- |
| Milestone | "Sprint 4 – App implementation and definition" groups the sprint's issues and PRs. | [Android](https://github.com/MovilesS1G17/Kotlin/milestone/2) |
| Issues | One issue per feature or wiki task, created and assigned by its owner, with labels. | [Android issues](https://github.com/MovilesS1G17/Kotlin/issues?q=is%3Aissue%20milestone%3A%22Sprint%204%20%E2%80%93%20App%20implementation%20and%20definition%22) |
| Pull requests | One PR per issue with several commits, reviewed and squash-merged by the other member of the platform. | [Android PRs](https://github.com/MovilesS1G17/Kotlin/pulls?q=is%3Apr%20milestone%3A%22Sprint%204%20%E2%80%93%20App%20implementation%20and%20definition%22) |
| Kanban | Board **Centralia Kotlin – Sprint 4** (Todo → In Progress → Review → Done). | [Board](https://github.com/orgs/MovilesS1G17/projects/3) |
| Commits | Each member's commits are on their own branch and PR. | [Android](https://github.com/MovilesS1G17/Kotlin/commits/main/) · [iOS](https://github.com/MovilesS1G17/Centralia-iOS/commits/main/) · [Backend](https://github.com/MovilesS1G17/Centralia-Backend/commits/main/) |

---

# 8. Use of generative AI

This sprint used **Claude (Anthropic, model Claude Opus)** as an assistant for:
- implementing and reviewing code in the three repositories;
- the micro-optimization benchmark;
- drafting this wiki page.

The team is responsible for this content: we review and build the code, test it on real devices and take the profiler screenshots and dashboard data from our own runs.

---

# 9. Ethics video

_[[Link to the Sprint 4 ethics video (6 minutes)](INSERT-LINK)]_
