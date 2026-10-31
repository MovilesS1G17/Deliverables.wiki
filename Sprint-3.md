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

# 3. Business questions

## 3.1 The five Sprint 3 BQs

All five come from the list we wrote in Sprint 1 and keep the type they had there. The Sprint 2 BQs (1 to 5) are still on the dashboard; these ones have their own "Sprint 3" row.

| BQ | Owner | Sprint 1 # | Type | Question |
| --- | --- | --- | --- | --- |
| BQ6 | David | #2 | 1 | What is the average time required to load the unified content library, and how does it vary across supported devices? |
| BQ7 | Enrique | #9 | 3 | Is there a relationship between the source platform of saved content (TikTok, Instagram, YouTube) and the likelihood that a user reopens it? |
| BQ8 | Alejandro Abril | #7 | 3 | How does organizing saved content with folders or tags affect the likelihood that users retrieve and interact with that content later? |
| BQ9 | Gustavo | #14 | 5 | How does search response time across different devices affect users' ability to retrieve and reopen previously saved content? |
| BQ10 | Alex | #8 | 3 | Are users manually creating folders and moving saved content into them frequently enough to justify building an AI-powered auto-organization feature? |

## 3.2 Where they are answered

Every BQ is computed in `Centralia-Backend/app/analytics/business.py` from the events in `analytics_events`, served at `GET /v1/analytics/report` and drawn as one tile on the `/analytics` dashboard. The tests are in `Centralia-Backend/tests/test_business_questions.py`.

```mermaid
flowchart LR
    A[Android app] --> API[Centralia API]
    I[iOS app] --> API
    API -->|middleware + domain events| E[(analytics_events)]
    E -->|worker every 15 min| M[(daily metrics)]
    M --> B[business.py: BQ6 to BQ10]
    B --> D[/analytics dashboard/]
```

| BQ | What we measure |
| --- | --- |
| BQ6 | Response time of the library request, split by platform (Android / iOS), average and p95, against a 2 s target |
| BQ7 | Share of saved shorts that get reopened, per source platform |
| BQ8 | Reopen rate of shorts with a folder or tags vs. shorts with neither |
| BQ9 | Each user's average search response time; users under 500 ms are "fast", the rest "slow"; reopen rate of each group |
| BQ10 | Manual organization actions (create folder, move, tag) per user per week, against a rule of 1 per week |

## 3.3 Results

These numbers come from the dashboard after loading simulated data (`python -m app.analytics simulate`: 40 users over 21 days). They show that every BQ is computed end to end; we will read them again with real users.

| BQ | Result | What it tells us |
| --- | --- | --- |
| BQ6 · David | 448 ms average (Android 436 ms, iOS 475 ms, p95 1516 ms) | Well under the 2 s target on both platforms. |
| BQ7 · Enrique | YouTube 43.2%, TikTok 41.9%, Instagram 39.0% reopened (gap 4.2 pts) | YouTube shorts are reopened the most, but the gap between platforms is small. |
| BQ8 · Alejandro Abril | -25.6 pts (organized 41.1% vs. not organized 66.7%, 195 saves) | Organized shorts are reopened less; organizing doesn't seem to drive reopening. |
| BQ9 · Gustavo | -0.6 pts (fast search 41.4% vs. slow 42.0%, 20 vs 6 users) | Search speed doesn't change reopening, but the slow group is too small to be sure. |
| BQ10 · Alex | 0.4 manual actions per user per week; 70.0% of users organize by hand | Below the 1/week rule, so AI auto-organization isn't justified yet. |

### BQ9 · Gustavo (Sprint 1 #14, Type 5)

**Question:** How does search response time across different devices affect users' ability to retrieve and reopen previously saved content?

**How we measure it:** the backend records how long every search takes (`api_request` on the search route) and whether the user opens one of the results afterwards. We split users into fast search (under 500 ms on average) and slow search, and compare how often each group reopens saved shorts.

**Where:** `Centralia-Backend/app/analytics/business.py`, BQ9 tile on the `/analytics` dashboard.

**Result:** -0.6 points. Users with fast search reopen 41.4% of the time and users with slow search 42.0% (20 vs 6 users). With these numbers, search speed doesn't change how often people reopen content, but the slow group is too small to be sure. We'll repeat it with real users.

**What we do with it:** for now, making search faster isn't worth the effort. If real data shows the slow group reopening less, the next step is caching the results of recent searches on the phone.

---

# 4. Multithreading

| | Android (Enrique) | iOS (David) |
| --- | --- | --- |
| Parallel loading | `coroutineScope { async {…} }` loads videos and folders at the same time in Library and Search | `async let` in Library and Search |
| Background work | App scope with `SupervisorJob() + Dispatchers.IO`: disk writes and syncing never block the main thread (no ANR) | `actor`s for disk, outbox and syncing; `Task(priority: .utility)` for syncing |
| Mutual exclusion | `Mutex` in `SyncManager`, `LocalLibraryStore` and `PendingActionQueue` | The `actor`s serialize access; `isSyncing` stops two syncs at once |
| Back to the UI | `withContext(Dispatchers.Main)` when syncing ends | `DispatchQueue.main.async` from the `NWPathMonitor` queue; `@MainActor` for UI state |
| Other | `ConnectivityManager` reports changes through a callback | Covers decoded on `DispatchQueue.global(qos: .userInitiated)` |

Code: Android `data/offline/SyncManager.kt`, `CentraliaApplication.kt`, `LibraryViewModel`, `SearchViewModel`. iOS `Centralia/Data/Offline/SyncManager.swift`, `ConnectivityMonitor.swift`, `LibraryViewModel`, `SearchViewModel`.

---

# 5. Local storage

| What | Android (Alex) | iOS (Alejandro Abril) | Why |
| --- | --- | --- | --- |
| Library copy (videos + folders) | `files/offline/library.json` (kotlinx.serialization, atomic write) | `Application Support/offline/library.json` (Codable, atomic and encrypted write) | It's structured data; one JSON file is simple and enough, no local database needed |
| Pending changes (outbox) | `files/offline/outbox.json` | `Application Support/offline/outbox.json` | They must survive closing the app or restarting the phone |
| Profile and recent searches | `SharedPreferences` | `UserDefaults` | Small key-value data |

Signing out deletes all of the above, and the caches.

Code: Android `data/local/LocalLibraryStore.kt`, `PendingActionQueue.kt`. iOS `Centralia/Data/Local/LocalLibraryStore.swift`, `PendingActionQueue.swift`, `PendingAction.swift`, `Centralia/Data/Offline/OfflineProfileRepositories.swift`.

---

# 6. Caching

## Android (Enrique)

| What | Where | Policy |
| --- | --- | --- |
| Library in memory | `data/local/LibraryMemoryCache.kt` (`@Volatile`) | Avoids re-reading the file between screens offline |
| Playback answers | `LruCache` of 32 entries, 10 minutes, key includes the network | Same rule as iOS |
| Covers | Coil: 20% of memory + 100 MB on disk (`cacheDir/covers`) | Cache falling back to network |

## iOS (Gustavo)

| What | Where | Policy | Why |
| --- | --- | --- | --- |
| Library in memory | `Centralia/Data/Local/LibraryMemoryCache.swift` | `NSCache`, filled after every successful load | Moving between screens offline doesn't re-read `library.json` from disk each time. |
| Playback answers | `Centralia/Data/Local/LibraryMemoryCache.swift` | `NSCache` of 32 entries, 10 minutes, key = video id + network type | The signed stream link lasts 6 hours, so 10 minutes never hands out an expired link. The network is part of the key because on mobile data the backend answers with the data-saver version. |
| Covers | `Centralia/Shared/Components/CoverImageLoader.swift` | `NSCache` in memory + `URLCache` of 100 MB on disk (`Caches/covers`); images decoded on `DispatchQueue.global(qos: .userInitiated)` | A cover you saw once still shows in airplane mode, and decoding never blocks the main thread. |

We picked `NSCache` over a plain dictionary because iOS empties it on its own when the phone runs low on memory, so the cache can't get the app killed. Covers and playback use cache falling back to network because they almost never change and asking again only costs data and time. The library does the opposite (network falling back to cache) because the user wants the newest version and the saved copy is only the backup.

---

# 7. Eventual connectivity

## 7.1 One strategy per functionality

Both apps follow the same rules. On Android they live in `data/offline/OfflineFirstLibraryRepository.kt` (Alex); on iOS in `Centralia/Data/Offline/OfflineFirstLibraryRepository.swift` (Gustavo). Syncing is done by `SyncManager` (Enrique on Android, David on iOS). The offline banner is `ui/components/OfflineBanner.kt` on Android and `Centralia/Shared/Components/OfflineBanner.swift` on iOS.

| Functionality | Strategy | What happens offline |
| --- | --- | --- |
| Library, folders, search | Network falling back to cache (memory, then disk) | You see your saved copy and the banner "You're offline. Showing your saved library." |
| Delete, undo (shake or button), move, tags, notes | Local first, queued and synced when the network is back | The change shows right away, the banner counts it, and it's sent later with the time you made it (`X-Queued-At`). |
| Play a short | Cache falling back to network (10 minutes) | If it isn't cached: "You're offline. Playing a short needs a connection. Try again when you're back online." |
| Covers | Cache falling back to network | Covers you've seen are shown; the rest keep the card color. |
| Recent searches | Network falling back to cache | New searches are kept on the phone. |
| Profile and notifications | Network falling back to cache; changes need the network | You see your last profile; saving a change shows the offline message. |
| Create, rename or delete a folder | Network only | "You're offline. Creating a folder needs a connection…" |
| Save a short | Network only | "Couldn't save video. You're offline. Saving a short needs a connection." Nothing is saved halfway. |
| Log in, sign up, email code, password reset | Network only | A connection error, and you stay on the same screen. |

The screens never know where the data came from. They ask `OfflineFirstLibraryRepository`, and the repository decides: online it calls the API and refreshes the memory and disk copies; offline it answers from memory, and if memory is empty, from `library.json`.

## 7.2 How it fits together

```mermaid
flowchart TB
    UI[Screen / ViewModel] --> R[OfflineFirstLibraryRepository]
    R -->|online| API[Centralia API]
    R -->|offline| MEM[Memory cache]
    MEM -->|empty| DISK[(library.json)]
    R -->|change made offline| Q[(outbox.json)]
    C[Connectivity monitor] -->|back online| S[SyncManager]
    S -->|sends changes in order| API
    S -->|done| UI
```

```mermaid
sequenceDiagram
    participant U as User
    participant App
    participant Q as Outbox
    participant S as SyncManager
    participant API as Centralia API
    U->>App: Deletes a short (airplane mode)
    App->>Q: Queues the delete
    App-->>U: The short disappears, banner: 1 change will sync
    U->>App: Shakes the phone (undo)
    App->>Q: The undo cancels the queued delete
    Note over App: The connection comes back
    App->>S: requestSync()
    S->>API: Any other changes, in order
    API-->>S: 200 OK (a 4xx drops that change)
    S-->>App: Lists reload, banner goes away
```

## 7.3 Scenarios we handle

Evidence was recorded on a real iPhone running the app against the backend in Docker.

| # | Scenario | What the app does (Android and iOS) | Evidence (iOS) |
| --- | --- | --- | --- |
| 1 | You open the app in airplane mode | Library, folders and search open with the saved copy, covers you've seen are there, and the banner is on | EVIDENCIA_1 |
| 2 | You delete a short offline and shake to undo | The delete and the undo cancel out; nothing is sent | EVIDENCIA_2 |
| 3 | You change tags and a folder offline, then reconnect | The banner says "Back online · syncing 2 changes…", the changes go out in order and the lists reload | EVIDENCIA_3 |
| 4 | You edit the same note twice offline | Only the last version is sent | EVIDENCIA_4 |
| 5 | You try to save a short offline | You get the connection message and nothing is saved halfway | EVIDENCIA_5 |
| 6 | The connection drops in the middle of a sync | The sync stops and keeps the rest for next time | EVIDENCIA_6 |
| 7 | A change made offline points to a short deleted on another phone | The server answers 404 and that change is dropped so it doesn't block the queue | EVIDENCIA_7 |
| 8 | You reopen a short you watched less than 10 minutes ago | It plays without asking `/playback` again | EVIDENCIA_8 |
| 9 | You play a short that isn't cached while offline | You get the offline message instead of a player stuck loading | EVIDENCIA_9 |
| 10 | You sign out | The offline copy, the outbox and the caches are deleted | EVIDENCIA_10 |

## 7.4 iOS test run

Tested in Xcode 27.1 and on a real iPhone, with the backend running locally in Docker.

| Check | Result |
| --- | --- |
| Build | Builds |
| Unit tests (`CentraliaTests`) | 146 total: 142 pass, 4 fail |
| UI tests (`CentraliaUITests`) | 11 total: 9 fail because they need a signed-in session; not counted as Sprint 3 tests |
| Backend tests | 138 passed |

Every new Sprint 3 test passes: the outbox, local storage, playback cache, the `X-Queued-At` and `X-Undo-Method` headers, the sync failure rules and `BatchingAnalyticsTracker`. The 4 failing unit tests come from earlier sprints and are still open:

| Test | Reason |
| --- | --- |
| `searchDoesNotClaimTranscriptOrCaptionMatching` | Expects search to ignore transcripts and captions, but the Sprint 2 search includes them |
| `httpToTheInternetIsRejectedEvenWhenLocalHTTPIsOn` | `PlaybackURLPolicy` treats `192.168.1.10.example.com` as a local host |
| `smartFolderSuggestionCreatesAndSelectsAMissingFolder` | Smart folder suggestion, still to review |
| `offersToCreateAMissingFolderWithAFittingIcon` | Smart folder suggestion, still to review |

---

# 8. Cross-justification

Each of us reviewed and justified the strategies of our teammates on the same platform.

### Enrique on Alex (Android)

PENDIENTE_ENRIQUE

### Alex on Enrique (Android)

PENDIENTE_ALEX

### David on Alejandro and Gustavo (iOS)

PENDIENTE_DAVID

### Alejandro Abril on David and Gustavo (iOS)

PENDIENTE_ALEJANDRO

### Gustavo on David and Alejandro (iOS)

David put syncing in an `actor` (`SyncManager`) that runs outside the screens. If syncing lived inside a ViewModel, it would stop every time the user changed screens, and two syncs could start together and send the same change twice. The `actor` lets only one task touch the outbox at a time, and `isSyncing` stops a second sync from starting. `NWPathMonitor` reports when the network comes back, so syncing starts without the user doing anything, and the UI update goes back to the main thread.

Alejandro keeps the outbox (`PendingActionQueue`) and the library copy in Application Support, not in Caches or `UserDefaults`. iOS can wipe Caches when the phone is low on space, and losing the outbox means losing the user's changes. Application Support isn't cleared by the system and is included in the phone's backup. `UserDefaults` is meant for small key-value data, not a list that keeps growing. The file is also written atomically, so if the app closes halfway through a save, the file isn't left broken.

---

# 9. Release and how we worked

**Android APK:** PENDIENTE_LINK_FIREBASE (Firebase App Distribution)

**iOS:** run from Xcode on a device; set `CentraliaAPIBaseURL` in `Centralia/Info.plist` to the backend address (see the iOS README).

**Backend:** `docker compose up --build` in `Centralia-Backend` (see its README).

**Process:**

- Every change has its own issue, assigned to its owner and linked to the **Sprint 3** milestone and the Kanban board.
- Each change went in through a pull request that closes its issue, and a teammate reviewed and merged it. Nobody merged their own PR.
- iOS: PRs #31 to #53 in `Centralia-iOS`, in the order we agreed so every step builds.
- Backend: PR #5 in `Centralia-Backend` (offline headers, shake-to-undo, data saver and BQ6 to BQ10).