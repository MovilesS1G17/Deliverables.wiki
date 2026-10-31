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

# 3. Business Questions

## 3.1 This sprint's questions

We took all five from the list we turned in for Sprint 1. They are different from the ones we used in Sprint 2 (Sprint 1 #1, #3, #4, #5 and #6).

| BQ | Sprint 1 # | Who | Type | Question | Why we care |
| --- | --- | --- | --- | --- | --- |
| 6 | #2 | David Caro | 1 | What is the average time required to load the unified content library, and how does it vary across supported devices? | The library is the first thing people see. If it's slow they leave. This tells us if one of the apps needs work and if we meet the 2-second scenario we set in Sprint 1. |
| 7 | #9 | Enrique Gomez | 3 | Is there a relationship between the source platform of saved content (TikTok, Instagram, YouTube) and the likelihood that a user reopens it? | It shows which platform's shorts people actually come back to, so we know where better import and playback pay off. |
| 8 | #7 | Alejandro Abril | 3 | How does organizing saved content with folders or tags affect the likelihood that users retrieve and interact with that content later? | Our whole pitch is "organize it and you'll find it again". This checks if that's true. |
| 9 | #14 | Gustavo Candela | 5 | How does search response time across different devices affect users' ability to retrieve and reopen previously saved content? | It connects speed with behavior: if slow search means fewer reopens, making search faster is worth it. |
| 10 | #8 | Alejandro Charry | 3 | Are users manually creating folders and moving saved content into them frequently enough to justify building an AI-powered auto-organization feature? | It decides if we build the premium AI organizer. Our rule: at least one manual organizing action per active user per week. |

## 3.2 How we answer them

Everything is computed from the raw analytics events in `Centralia-Backend/app/analytics/business.py`, and the results are served at `GET /v1/analytics/business-questions?days=30`. The apps didn't need any new code for this: the data comes from requests they already make.

| BQ | Data | How we count it |
| --- | --- | --- |
| 6 | `api_request` for `GET /v1/videos` and `GET /v1/folders`, split by app | Average and p95 time per app; the goal is a p95 under 2 s. When the library opens from the offline copy, nothing reaches the server, so those loads aren't counted. |
| 7 | `video_saved.video_platform` plus `playback_requested` / `video_opened` | Share of saved shorts played again between 30 minutes and 7 days after saving, per platform. Only saves at least 7 days old count. |
| 8 | `video_saved` (folder, tags), `video_updated` and the reopens | Reopen rate of organized shorts (folder or tags when saved or within 7 days) against unorganized ones. |
| 9 | Each user's search requests (the same ones as BQ1) and their reopens | We split users by their average search time (under or over 500 ms) and compare how much each group reopens, overall and per app. |
| 10 | `api_request` `POST /v1/folders` and `video_updated` with `folder` | Folders created plus shorts moved by hand, per active user per week, compared with the one-per-week rule. |

## 3.3 Results

The dashboard (`GET /analytics`) shows one tile per BQ. Sprint 3 has its own row, and every tile says which Sprint 1 question it answers.

FOTO_DASHBOARD

The numbers below come from the dashboard after loading simulated data (`python -m app.analytics simulate`: 40 users over 21 days), to check that every BQ is computed end to end.

| BQ | What the tile shows | Result |
| --- | --- | --- |
| 6 | Average library load time (green when p95 is under 2 s on both apps) | 448 ms average (Android 436 ms, iOS 475 ms, p95 1516 ms): under the 2 s target |
| 7 | Reopen rate of the most revisited platform and the gap to the least | YouTube 43.2% (TikTok 41.9%, Instagram 39.0%): gap of 4.2 pts |
| 8 | Difference in reopen rate, organized vs. not organized | -25.6 pts (organized 41.1% vs. not organized 66.7%, 195 saves) |
| 9 | Difference in reopen rate, fast vs. slow search | -0.6 pts (fast 41.4% vs. slow 42.0%, 20 vs. 6 users): search speed doesn't change reopening yet, but the slow group is too small to be sure |
| 10 | Manual organizing actions per user per week | 0.4 per user per week (70.0% of users organize by hand): below the 1/week rule |

## 3.4 The analytics pipeline

```mermaid
flowchart LR
    A[Android app] -->|REST + X-Client-Platform| M
    I[iOS app] -->|REST + X-Client-Platform| M
    M[AnalyticsMiddleware<br/>one api_request per call] --> E[(analytics_events<br/>PostgreSQL)]
    R[Routers<br/>domain events] --> E
    E --> P[Daily pipeline<br/>metrics per day]
    E --> B[business.py<br/>BQ1–BQ10]
    P --> D[Dashboard /analytics]
    B --> D
```

Why it's built this way: events are written after the response goes out, in their own transaction, so analytics can never slow down or break what the user is doing. The BQs read the raw events instead of the daily totals, so each answer is exact for the window you pick. We don't keep personal data: links are stored as a keyed hash and searches only as their length.

---

# 4. Multithreading

| App | Who | Where | What we did | Why |
| --- | --- | --- | --- | --- |
| Android | Enrique | `feature/library/LibraryViewModel.kt`, `feature/search/SearchViewModel.kt` | Videos, folders and recent searches load at the same time with `coroutineScope { async { … } }` | Before, each request waited for the previous one. Now the screen waits only for the slowest. |
| Android | Enrique | `data/offline/SyncManager.kt` | Sync runs on a background scope (`SupervisorJob() + Dispatchers.IO`), a `Mutex` allows one sync at a time and the reload goes back with `withContext(Dispatchers.Main)` | Network and disk work stay off the main thread, so no ANRs and no frozen UI. One failed job doesn't cancel the rest. |
| Android | Alex | `data/local/LocalLibraryStore.kt`, `data/local/PendingActionQueue.kt` | Every file read and write runs in `withContext(Dispatchers.IO)` behind a `Mutex` | Two coroutines writing the same file at once could corrupt it. |
| iOS | David | `Centralia/Features/Library/LibraryViewModel.swift`, `Centralia/Features/Search/SearchViewModel.swift` | Videos and folders load together with `async let` | Same idea as on Android: wait for the slowest, not the sum. |
| iOS | David | `Centralia/Data/Offline/SyncManager.swift`, `Centralia/Data/Offline/ConnectivityMonitor.swift` | Sync is an `actor` started from a `Task(priority: .utility)`. `NWPathMonitor` reports on its own serial `DispatchQueue` and hands each change to `DispatchQueue.main` | The actor stops two syncs from overlapping. Watching the network is constant background work, and only the result touches the UI. |
| iOS | Alejandro | `Centralia/Data/Local/LocalLibraryStore.swift`, `Centralia/Data/Local/PendingActionQueue.swift` | The files are owned by `actor`s | Only one call touches each file at a time, without hand-written locks, and never on the main thread. |
| iOS | Gustavo | `Centralia/Shared/Components/CoverImageLoader.swift` | Covers are decoded on `DispatchQueue.global(qos: .userInitiated)` with `preparingForDisplay()` | Decoding JPEGs on the main thread makes scrolling stutter. |

---

# 5. Local storage

| App | Who | What | Where | Why this kind of storage |
| --- | --- | --- | --- | --- |
| Android | Alex | Last copy of the library (videos and folders) | `filesDir/offline/library.json` (`data/local/LocalLibraryStore.kt`) | It's a list we always read and write whole, so a JSON file is enough; a database would add a schema for nothing. We write a temp file and rename it, so a crash never leaves half a file. |
| Android | Alex | Changes made offline (the outbox) | `filesDir/offline/outbox.json` (`data/local/PendingActionQueue.kt`) | They have to survive closing the app or restarting the phone until they reach the server. |
| Android | Alex | Profile, notification settings and recent searches | `SharedPreferences` (`data/offline/OfflineUserRepository.kt`, `data/offline/OfflineSearchHistoryRepository.kt`) | Small key-value data. |
| iOS | Alejandro | Last copy of the library | `Application Support/offline/library.json` (`Centralia/Data/Local/LocalLibraryStore.swift`) | Same reasons as Android. Written atomically and with file protection on. |
| iOS | Alejandro | Changes made offline (the outbox) | `Application Support/offline/outbox.json` (`Centralia/Data/Local/PendingActionQueue.swift`) | Same reasons as Android. |
| iOS | Alejandro | Profile, notification settings and recent searches | `UserDefaults` (`Centralia/Data/Offline/OfflineProfileRepositories.swift`) | Small key-value data. |

The outbox follows the same two rules on both apps: if you undo a delete that never reached the server, both are dropped; and if you edit the same thing twice (folder, note or tags), only the newest edit is kept. When you sign out we delete the offline copy, the outbox and the caches.

---

# 6. Caching

| App | Who | What | Where | Policy | Why |
| --- | --- | --- | --- | --- | --- |
| Android | Enrique | Library and folder lists | `data/local/LibraryMemoryCache.kt` | Kept in memory while the app is open | Switching between Library, Search and Folders offline doesn't reread the file. |
| Android | Enrique | Playback answers | `data/local/LibraryMemoryCache.kt` | `LruCache` with the last 32 shorts, for 10 minutes; the key is the video plus the network type | Opening a short again skips the `/playback` call. The video link lasts 6 hours, so 10 minutes is safe. We key by network because on mobile data the backend answers in data-saver mode. |
| Android | Enrique | Covers | `CentraliaApplication.kt` (Coil) | 20 % of the app's memory plus 100 MB on disk in `cacheDir/covers` | Covers you've already seen show up offline and don't download again. |
| iOS | Gustavo | Library and folder lists | `Centralia/Data/Local/LibraryMemoryCache.swift` | Kept in memory while the app is open | Same as Android. |
| iOS | Gustavo | Playback answers | `Centralia/Data/Local/LibraryMemoryCache.swift` | `NSCache` with 32 shorts, for 10 minutes, keyed by video and network | Same as Android, and `NSCache` gives memory back when the system needs it. |
| iOS | Gustavo | Covers | `Centralia/Shared/Components/CoverImageLoader.swift` | `NSCache` of 200 decoded images plus a 100 MB `URLCache` in `Caches/covers` that reads the cache first | Covers you've already seen show up offline. |

---

# 7. Eventual connectivity

## 7.1 One strategy per functionality

Both apps follow the same rules. On Android they live in `data/offline/OfflineFirstLibraryRepository.kt` (Alex); on iOS in `Centralia/Data/Offline/OfflineFirstLibraryRepository.swift` (Gustavo). Syncing is done by `SyncManager` (Enrique on Android, David on iOS).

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

Evidence recorded on a real iPhone running the app against the backend in Docker.

| # | Scenario | What the app does (Android and iOS) | Evidence |
| :---: | --- | --- | :---: |
| 1 | You open the app in airplane mode | Library, folders and search open with the saved copy, covers you've seen are there, and the banner is on | <img width="160" alt="IMG_4280" src="https://github.com/user-attachments/assets/6f43d0df-7894-4e4b-8d22-84727c31563c" /> |
| 2 | You delete a short offline and shake to undo | The delete and the undo cancel out; nothing is sent | <img width="160" alt="IMG_4274" src="https://github.com/user-attachments/assets/910a2580-ac6b-416f-84c2-77ba5ca6b58d" /> |
| 3 | You change tags and a folder offline, then reconnect | The banner says "Back online · syncing 2 changes…", the changes go out in order and the lists reload | <img width="160" alt="IMG_4259 2" src="https://github.com/user-attachments/assets/a517ee82-e12e-4598-a5e9-65d8e9dfd396" /> |
| 4 | You edit the same note twice offline | Only the last version is sent | [▶️ Watch video](https://github.com/user-attachments/assets/2db313e1-977a-4eb1-839e-5905069e02a8) |
| 5 | You try to save a short offline | You get the connection message and nothing is saved halfway | <img width="160" alt="IMG_4273" src="https://github.com/user-attachments/assets/0fdc4cf2-3a1a-4fc2-9183-f203e949dba2" /> |
| 6 | The connection drops in the middle of a sync | The sync stops and keeps the rest for next time | <img width="160" alt="IMG_4259 2" src="https://github.com/user-attachments/assets/aa4a139b-3a84-46df-9c90-167bb9daf298" /> |
| 7 | A change made offline points to a short deleted on another phone | The server answers 404 and that change is dropped so it doesn't block the queue | — |
| 8 | You reopen a short you watched less than 10 minutes ago | It plays without asking `/playback` again | [▶️ Watch video](https://github.com/user-attachments/assets/d456c619-87dd-4c52-a8b1-a6caecd7ac2b) |
| 9 | You play a short that isn't cached while offline | You get the offline message instead of a player stuck loading | <img width="160" alt="IMG_4260 2" src="https://github.com/user-attachments/assets/b1ef3ad0-889f-49a9-9ca5-83d043b1540f" /> |
| 10 | You sign out | The offline copy, the outbox and the caches are deleted | <img width="160" alt="IMG_4279" src="https://github.com/user-attachments/assets/702630af-a361-440f-b54c-6b36865cfee0" /> |
## 7.4 iOS test run

| Check | Result |
| --- | --- |
| Build | Builds in Xcode 27.1 and runs on a real iPhone |
| Unit tests (`CentraliaTests`) | 146 total: 142 pass. Every Sprint 3 test passes (outbox, local storage, playback cache, `X-Queued-At` / `X-Undo-Method`, sync failure rules). The 4 that fail come from earlier sprints (search wording, a URL policy edge case and two smart-folder tests). |
| Backend tests | 138 passed |

---

# 8. Justifying each other's strategies

> ✍️ Each of us writes this part ourselves. The notes in brackets only say what to cover.

## 8.1 Android

**Enrique on Alex's local storage and eventual connectivity**

_[Why a JSON file fits the library copy better than a database; why the outbox has to live on disk; why SharedPreferences for the profile and searches; why each functionality got the connectivity strategy it has.]_

**Alex on Enrique's multithreading and caching**

_[Why `Dispatchers.IO` and a `SupervisorJob` scope prevent ANRs; why `async`/`await` makes the screens faster; why an LRU cache with a 10-minute limit and the network in the key; why Coil's disk cache for covers.]_

## 8.2 iOS

**David on Alejandro's local storage and Gustavo's caching and connectivity**

Alejandro keeps the library snapshot and pending actions inside actors because more than one async task can try to read or update them at once. Without that protection, a save, delete, and sync could overwrite each other or leave the local JSON files inconsistent. The library and outbox live in Application Support because they must survive app restarts; keeping them only in memory would lose the user’s saved content and offline changes when the app closes. Small values such as recent searches and profile preferences can use `UserDefaults`, but a growing library snapshot and an outbox need their own persisted files.

Gustavo’s cache makes the offline experience feel immediate. `NSCache` keeps already decoded covers in memory, while `URLCache` avoids downloading the same image again and can reuse cached responses from disk. When the library cannot reach the backend, it falls back from the network to memory and then to the local persisted copy. This means the user can still browse previously saved shorts, folders, and covers even without a connection.

**Alejandro on David's multithreading and Gustavo's caching and connectivity**

David uses `async let` when videos and folders can load independently. Starting both requests together is faster than waiting for one before beginning the other, so Library, Search, and Folder Detail can show their content sooner. The app also uses `NWPathMonitor` on a background utility queue because connectivity events should not run on the main thread. Once the network state changes, the result returns to the main thread only to update the UI and request synchronization.

`SyncManager` is an actor because several events can request a sync at nearly the same time: reopening the app, reconnecting to the network, or saving a new offline change. The actor ensures that only one sync touches the outbox at a time, preserving the order of pending actions and preventing duplicate requests. Gustavo’s playback cache also depends on the current network type. A response stored while connected to Wi-Fi should not automatically be reused on cellular data, where Centralia may need data-saver behavior. Separating cache entries by network context keeps playback fast without ignoring mobile-data constraints.

**Gustavo on David's multithreading and Alejandro's local storage**

Covers are decoded on `DispatchQueue.global(qos: .userInitiated)` instead of the main thread, following the same background-queue rule David uses for `NWPathMonitor`. Turning a JPEG into pixels takes time, and doing it on the main thread makes scrolling stutter; only the finished image goes back to the UI. David's sync lives in an `actor` (`SyncManager`) outside the screens: if it lived in a ViewModel it would stop every time the user changed screens, and two syncs could start at once and send the same change twice. The actor lets one task touch the outbox at a time, and `NWPathMonitor` starts the sync on its own when the network comes back.

Alejandro saves the outbox to disk in Application Support, not in memory, Caches or `UserDefaults`. Memory is lost when the app closes, and iOS can wipe Caches when the phone is low on space, so either way the user's offline changes would disappear. Application Support isn't cleared by the system and is part of the phone's backup. `UserDefaults` is for small key-value data, not a list that grows. The file is written atomically, so a crash in the middle of a save never leaves it broken.

---

# 9. Real devices and how we worked

## 9.1 Testing on real devices

| Platform | How the TAs get the app |
| --- | --- |
| Android | We send the APK through Firebase App Distribution to the 7 TAs and post in the Teams general channel. _[link]_ |
| iOS | We message our TA on Teams to set up a test on a real iPhone. |

Any of us can run both apps on a real phone during the Viva Voce.

## 9.2 Repository

| Practice | How we used it | Link |
| --- | --- | --- |
| Milestone | Sprint 3 work is grouped in repository milestones for Android and iOS. | [Android](https://github.com/MovilesS1G17/Kotlin/milestone/1) · [iOS](https://github.com/MovilesS1G17/Centralia-iOS/milestone/1) |
| Issues | Issues track implementation work and follow-up activities, including strategy justifications, connectivity scenarios, real-device testing, and Firebase distribution. | [Android issues](https://github.com/MovilesS1G17/Kotlin/issues?q=is%3Aissue%20milestone%3A%22Sprint%203%22) · [iOS issues](https://github.com/MovilesS1G17/Centralia-iOS/issues?q=is%3Aissue%20milestone%3A%22Sprint%203%22) |
| Pull requests | Pull requests organize the changes proposed for each app. Their discussions and histories provide the review and merge records. | [Android PRs](https://github.com/MovilesS1G17/Kotlin/pulls?q=is%3Apr%20milestone%3A%22Sprint%203%22) · [iOS PRs](https://github.com/MovilesS1G17/Centralia-iOS/pulls?q=is%3Apr%20milestone%3A%22Sprint%203%22) |
| Kanban | The organization project **Content Centralization Project** tracks the team’s work. | [Project board](https://github.com/orgs/MovilesS1G17/projects/1) |
| Commits | Repository histories record the implementation changes and their authors. | [Android](https://github.com/MovilesS1G17/Kotlin/commits/main/) · [iOS](https://github.com/MovilesS1G17/Centralia-iOS/commits/main/) |

---

# 10. Ethics video

_[[Link to the Sprint 3 ethics video (6 minutes)](https://www.youtube.com/watch?v=EPmwpxZY9GA)]_