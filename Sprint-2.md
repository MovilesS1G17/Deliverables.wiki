# Centralia - Sprint 2

> **Draft structure.** Complete every `[TODO]` with team-authored text and remove this note before publishing.

## 1. Business questions

> For every implemented BQ, the Sprint 2 brief requires its owner, type and a brief rationale. BQs must come from Sprint 1 and be implemented in the analytics system.

### Changes after Sprint 1 feedback

[TODO: Write `No changes` or briefly state what changed and why.]

| BQ | Question | Type | Owner | Brief rationale |
| --- | --- | --- | --- | --- |
| BQ1 | Is the average content-search response time below 500 ms across supported devices? | Type 1 | David | [TODO] |
| BQ2 | Which content categories are saved most often across TikTok, Instagram and YouTube? | Type 2 | Enrique | [TODO] |
| BQ3 | What percentage of saved items are reopened within seven days? | Type 2 | Alejandro Abril | Measures whether saved content is actually rediscovered, addressing the Sprint 1 save–forget problem. The backend compares `video_saved` with `video_opened` or `playback_requested` for the same video, counting an opening from 30 minutes to seven days after saving. Only saves at least seven days old enter the denominator; the result can be broken down by iOS and Android. |
| BQ4 | How many saved items use the suggested folder versus a manually selected or created folder? | Type 2 | Alejandro Charry | [TODO] |
| BQ5 | How many items does an average user save each week, and how many remain unorganised? | Type 2 | Gustavo | Tracks weekly saving volume per user together with the share of saves that stay in Unorganized. A high unorganised share means users save faster than they organise, which is the Sprint 1 problem of content piling up and becoming hard to find. It shows whether folders and folder suggestions are keeping up with saving behaviour and where organisation needs more support. |

---

## 2. Analytics pipeline

> The Sprint 2 brief requires a diagram of the analytics-pipeline design.

![Analytics pipeline](assets/sprint-2/analytics-pipeline.png)

*[TODO: Add the final pipeline diagram. Show event capture, storage, processing and the report/dashboard layer.]*

**Rationale.** [TODO: Explain the pipeline design, how both native apps feed the same analytics system and how analytics does not block the user flow.]

---

## 3. Architectural design

> The Sprint 2 brief requires: the system structure/components, their interactions, and the patterns and architectural tactics used. Every diagram must include a brief rationale.

### 3.1 System architecture

![System architecture](assets/sprint-2/system-architecture.png)

*[TODO: Show iOS and Android clients, FastAPI, PostgreSQL, the analytics components and relevant external services.]*

**Rationale.** [TODO]

### 3.2 Component interaction

![Component interaction](assets/sprint-2/component-interaction.png)

*[TODO: Show the client layers, repository interfaces, API client and backend layers/communication.]*

**Rationale.** [TODO]

### 3.3 Patterns and tactics

| Architectural pattern | Design pattern | Responsible member | Where it is implemented | Diagram | Rationale |
| --- | --- | --- | --- | --- | --- |
| MVVM | Repository | David | [TODO] | [TODO: diagram path/link] | [TODO] |
| Client-server REST | Facade | Enrique | [TODO] | [TODO: diagram path/link] | [TODO] |
| Layered architecture | Observer | Alejandro Abril | Presentation (`SearchView` / `SearchScreen`) → state holder (`SearchViewModel`) → domain repository interfaces → data implementations (`APISearchHistoryRepository` on iOS; local `MockSearchHistoryRepository` on Android) → FastAPI routes and PostgreSQL where the API is used. SwiftUI observes iOS `@Observable` state; Android Compose collects `StateFlow` with `collectAsStateWithLifecycle`. Android `LibraryRevisions` also publishes library changes via `StateFlow`. | [Layered architecture and Observer diagram](#alejandro-abril-layered-architecture-and-observer) | Separating presentation, domain contracts and data access keeps screens independent of API/storage details. Observable state updates the UI after loading, searching or library changes without screens polling repositories; Android's local search history is shown as local until its API implementation exists. |
| Pipe-and-filter | Factory | Gustavo | iOS save flow: `SaveVideoViewModel` runs the import stages in sequence (detect → metadata → tags → folder suggestion) and finishes with `POST /v1/videos`. Client analytics events are built by factory methods on `ClientAnalyticsEvent` (`Features/Shared/AnalyticsTracking.swift`) and sent through `BatchingAnalyticsTracker` to the `AnalyticsRepository`. | [Pipe-and-filter and Factory diagram](#gustavo-pipe-and-filter-and-factory) | Saving a short is a fixed chain of independent stages, so each filter can be tested and changed alone, and enrichment stages can fail without blocking the save. Factory methods guarantee that every client event matches the `/v1/analytics/events` contract. |
| Event-driven architecture | Strategy | Alejandro Charry | [TODO] | [TODO: diagram path/link] | [TODO] |

### Alejandro Abril: layered architecture and Observer

```mermaid
flowchart TB
  subgraph Presentation[Presentation layer]
    UI[SwiftUI SearchView / Compose SearchScreen]
    VM[iOS @Observable / Android StateFlow SearchViewModel]
    UI -->|user actions| VM
    VM -.->|observed state; UI refresh| UI
  end
  subgraph Domain[Domain layer]
    Contract[SearchHistoryRepository interface]
  end
  subgraph Data[Data layer]
    IOSRepo[iOS APISearchHistoryRepository]
    AndroidRepo[Android local MockSearchHistoryRepository]
    APIClient[iOS APIClient]
  end
  subgraph Backend[Backend layer]
    Route[FastAPI /v1/search-history]
    DB[(PostgreSQL search_query)]
  end
  VM --> Contract
  Contract -->|iOS live| IOSRepo --> APIClient --> Route --> DB
  Contract -->|Android live today| AndroidRepo
```

**Rationale.** The arrows from the view model back to the screens represent state observation: SwiftUI tracks `@Observable` properties and Compose collects `StateFlow`. The repository interface isolates screen logic from the data source. The iOS live implementation reaches FastAPI and PostgreSQL; Android search history currently uses its local store, so the diagram does not claim an Android API call that is absent from the code.

### Gustavo: pipe-and-filter and Factory

```mermaid
flowchart LR
  subgraph Pipeline[Pipe-and-filter: iOS save flow]
    In[/Shared URL/] --> F1[Detect platform<br/>POST /v1/imports/detect]
    F1 --> F2[Fetch metadata<br/>POST /v1/imports/metadata]
    F2 --> F3[Suggest tags<br/>POST /v1/imports/tags]
    F3 --> F4[Suggest folder<br/>POST /v1/imports/folder-suggestion]
    F4 --> Sink[Create video<br/>POST /v1/videos]
    Sink --> Out[Save confirmation]
  end
  F1 -.->|invalid_url / unsupported_*| Err[Backend message shown<br/>no retry offered]
  Sink -.->|duplicate_video| Err
  F3 -.->|stage fails: empty tags| F4
  F4 -.->|stage fails: no suggestion| Sink
  subgraph Factory[Factory: client analytics events]
    VM[Library, Search, VideoDetail,<br/>Folders and Save ViewModels] -->|factory methods: screen_viewed,<br/>error_shown, play_started, play_failed| Tracker[BatchingAnalyticsTracker]
    Tracker -->|batches of up to 100,<br/>background retry with backoff| Repo[AnalyticsRepository]
    Repo --> API[POST /v1/analytics/events]
  end
  Err -.->|error_shown| VM
```

**Rationale.** Saving a short is modelled as a pipeline: each filter receives the output of the previous one (URL → platform → metadata → tags → folder) and can be tested or replaced independently. Blocking stages (detect, metadata and create) stop the chain and show the backend `detail` without offering a pointless retry for permanent errors such as `duplicate_video` or `unsupported_source`. Enrichment stages (tags and folder suggestion) degrade to empty results, so a failed suggestion never prevents saving. On the analytics side, screens never assemble event names or property dictionaries by hand: they call factory methods that return a valid `ClientAnalyticsEvent` (snake_case name, scalar properties), which keeps every event inside the backend contract and prevents the client from emitting events the server already records. `BatchingAnalyticsTracker` sends them in batches and retries in the background, so analytics never blocks the user flow. This work is in the iOS app; until the tracker is injected in the app container, screens use a no-op tracker, so the analytics branch shows the intended path.

| Quality attribute | Architectural tactic | Where it is implemented | Responsible member(s) |
| --- | --- | --- | --- |
| Security | Restrict playback sources: only HTTPS stream and embed URLs are loaded (plain HTTP only for local-network hosts in debug builds), and the embedded web player cannot navigate outside the embed host. | iOS `PlaybackURLPolicy`, `StreamPlayerView`, `EmbedPlayerView` | Gustavo, [TODO] |
| Availability | Graceful degradation and retry: optional import stages fall back to empty results; failed analytics batches are kept and retried with exponential backoff (capped at 60 s); playback falls back from the native stream to the platform embed. | iOS `SaveVideoViewModel`, `BatchingAnalyticsTracker`, `VideoDetailViewModel` | Gustavo, [TODO] |
| Performance | Client-side search and filtering over the loaded library (the V3 backend has no search endpoint), and batched analytics (up to 100 events per request) to reduce network calls. | iOS `VideoSearch`, `BatchingAnalyticsTracker` | Gustavo, [TODO] |
| Usability | Clear error messages from the backend `detail`; retry offered only for retryable errors; failed deletes or moves keep the list visible and show an alert; delete with undo. | iOS Library, Search, VideoDetail, Folders and Save screens (`FeatureError`) | Gustavo, [TODO] |
| Modifiability | [TODO] | [TODO] | [TODO] |
| Privacy | [TODO] | [TODO] | [TODO] |

---

## 4. Implemented features

> The Sprint 2 brief requires a list of the implemented features and the responsible person for each app. The capabilities below come from the current Centralia V3 backend contract; complete the iOS/Android ownership and adjust any row that is not implemented by the deadline.

| Area | Implemented backend capability | Main API routes | iOS owner | Android owner |
| --- | --- | --- | --- | --- |
| Authentication | Registration, email verification, resend code, login, password reset, device logout and logout everywhere | `/v1/auth/*` | David | David |
| Profile and sessions | Read/update profile, change password, device sessions, notification preferences, statistics and export | `/v1/me*` | David | David |
| Video library | Create, list, read, update, soft-delete and restore a saved short | `/v1/videos*` | Gustavo | [TODO] |
| Folders | Create, list, update and delete folders; move affected videos to Unorganized when needed | `/v1/folders*` | Gustavo | [TODO] |
| Search history | Read, record and clear recent searches; iOS uses the backend API, while Android currently persists recent searches locally | `/v1/search-history*` (iOS/backend); local JSON store (Android) | Alejandro Abril | Alejandro Abril |
| Import pipeline | Detect supported URL, retrieve metadata, suggest tags and suggest a folder before saving | `/v1/imports/detect`, `/metadata`, `/tags`, `/folder-suggestion` | Alejandro Charry | Alejandro Charry |
| External platform integration | Metadata and playable/embed source for TikTok, Instagram Reels and YouTube Shorts | Import routes and `GET /v1/videos/{id}/playback` | Enrique | Enrique |
| Playback | Signed native stream when available, with platform embed fallback | `GET /v1/videos/{id}/playback`, `/v1/streams/{id}` | Enrique | Enrique |
| Analytics | Server-side request/domain events, processing pipeline, reports and the five Sprint 2 BQs | `/v1/analytics/*`, `/analytics` | Gustavo (client events and batching) | [TODO] |

### Required functionality coverage

| Sprint 2 requirement | Centralia feature | Responsible member(s) |
| --- | --- | --- |
| Authentication | Verified email/password account and authenticated API access | David |
| External service | Short metadata and playback integration for supported platforms | Enrique |
| Sensor | **Pending:** shake-to-undo is not implemented in either native app. Both apps currently provide a manual Undo action after deletion. | Alejandro Abril |
| Context-aware | Time-of-day greeting | Gustavo |
| Smart feature | Folder and tag suggestions during the import flow | Alejandro Charry |
| Type 2 business questions | BQ2, BQ3, BQ4 and BQ5 through the analytics pipeline | Enrique, Alejandro Abril, Alejandro Charry and Gustavo |

---

## Final check before publishing

- [ ] All five BQs are from Sprint 1 and implemented in the analytics system.
- [ ] The analytics pipeline diagram is included.
- [ ] Both architecture diagrams have a rationale immediately below them.
- [ ] Each member has an architectural-pattern and design-pattern contribution recorded.
- [ ] The feature table reflects the final state of the iOS, Android and backend repositories.
- [ ] No `[TODO]` or draft note remains.