<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Centralia - Sprint 2</h1>
<h2>1. Business questions</h2>

BQ | Question | Type | Owner | Brief rationale
-- | -- | -- | -- | --
BQ1 | Is the average content-search response time below 500 ms across supported devices? | Type 1 | David | Search is Centralia’s core rediscovery flow, so results must feel immediate on both supported mobile platforms. Measuring the client-observed search response time by device and comparing its average against the 500 ms threshold reveals performance regressions and guides API or query optimisation before release.
BQ2 | Which content categories are saved most often across TikTok, Instagram and YouTube? | Type 2 | Enrique | Tells us what kind of content people actually keep from each platform, so we know which categories deserve better organisation and which folder suggestions matter most. When a link is imported, the backend reads its title, caption and hashtags through the platforms' oEmbed data and logs a folder_suggested event with the category it inferred; the save itself is logged as video_saved with the source platform. bq_categories in app/analytics/business.py joins both events through the keyed URL fingerprint, so no raw link is stored. A save counts in the inferred category, or in the folder the user picked when there was no suggestion, or as Uncategorized. The result ranks categories with their share of all saves and gives the top category for TikTok, Instagram and YouTube separately.
BQ3 | What percentage of saved items are reopened within seven days? | Type 2 | Alejandro Abril | Measures whether saved content is actually rediscovered, addressing the Sprint 1 save–forget problem. The backend compares video_saved with video_opened or playback_requested for the same video, counting an opening from 30 minutes to seven days after saving. Only saves at least seven days old enter the denominator; the result can be broken down by iOS and Android.
BQ4 | How many saved items use the suggested folder versus a manually selected or created folder? | Type 2 | Alejandro Charry | This is how we find out if the smart folder suggestion is actually useful. If most organised saves end up in the suggested folder, the suggestion saves people work; if they keep picking another one, the classification needs to improve. When the import runs, POST /v1/imports/folder-suggestion logs a folder_suggested event with the folder it proposed, and the save logs video_saved with the folder the user really chose. bq_suggested_folder in app/analytics/business.py matches both events for the same user and link (through the URL fingerprint) and splits saves into three groups: into the suggested folder, into a folder the user created or picked, and with no folder. It reports each group as a count and as a share of organised saves and of all saves.
BQ5 | How many items does an average user save each week, and how many remain unorganised? | Type 2 | Gustavo | Shows whether people organise what they save or let it pile up, which was the main problem we found in Sprint 1. The backend computes it in bq_weekly_saves from analytics events. Every save from the app (POST /v1/videos) is logged as video_saved, together with whether it went into a folder and how many tags it has. A save counts as never organised when it had no folder and no tags and no later video_updated event added either one. The result gives the average and median saves per user per week and how many of those saves were never organised. A high weekly count where most saves stay unorganised means users are saving faster than they sort.


<hr>
<h2>Final check before publishing</h2>
<ul>
<li>[ ] All five BQs are from Sprint 1 and implemented in the analytics system.</li>
<li>[ ] The analytics pipeline diagram is included.</li>
<li>[ ] Both architecture diagrams have a rationale immediately below them.</li>
<li>[ ] Each member has an architectural-pattern and design-pattern contribution recorded.</li>
<li>[ ] The feature table reflects the final state of the iOS, Android and backend repositories.</li>
<li>[ ] No <code>[TODO]</code> or draft note remains.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Centralia - Sprint 2


## 1. Business questions

| BQ | Question | Type | Owner | Brief rationale |
| --- | --- | --- | --- | --- |
| BQ1 | Is the average content-search response time below 500 ms across supported devices? | Type 1 | David |Search is Centralia’s core rediscovery flow, so results must feel immediate on both supported mobile platforms. Measuring the client-observed search response time by device and comparing its average against the 500 ms threshold reveals performance regressions and guides API or query optimisation before release.|
| BQ2 | Which content categories are saved most often across TikTok, Instagram and YouTube? | Type 2 | Enrique | Tells us what kind of content people actually keep from each platform, so we know which categories deserve better organisation and which folder suggestions matter most. When a link is imported, the backend reads its title, caption and hashtags through the platforms' oEmbed data and logs a `folder_suggested` event with the category it inferred; the save itself is logged as `video_saved` with the source platform. `bq_categories` in `app/analytics/business.py` joins both events through the keyed URL fingerprint, so no raw link is stored. A save counts in the inferred category, or in the folder the user picked when there was no suggestion, or as Uncategorized. The result ranks categories with their share of all saves and gives the top category for TikTok, Instagram and YouTube separately. |
| BQ3 | What percentage of saved items are reopened within seven days? | Type 2 | Alejandro Abril | Measures whether saved content is actually rediscovered, addressing the Sprint 1 save–forget problem. The backend compares `video_saved` with `video_opened` or `playback_requested` for the same video, counting an opening from 30 minutes to seven days after saving. Only saves at least seven days old enter the denominator; the result can be broken down by iOS and Android. |
| BQ4 | How many saved items use the suggested folder versus a manually selected or created folder? | Type 2 | Alejandro Charry | This is how we find out if the smart folder suggestion is actually useful. If most organised saves end up in the suggested folder, the suggestion saves people work; if they keep picking another one, the classification needs to improve. When the import runs, `POST /v1/imports/folder-suggestion` logs a `folder_suggested` event with the folder it proposed, and the save logs `video_saved` with the folder the user really chose. `bq_suggested_folder` in `app/analytics/business.py` matches both events for the same user and link (through the URL fingerprint) and splits saves into three groups: into the suggested folder, into a folder the user created or picked, and with no folder. It reports each group as a count and as a share of organised saves and of all saves. |
| BQ5 | How many items does an average user save each week, and how many remain unorganised? | Type 2 | Gustavo | Shows whether people organise what they save or let it pile up, which was the main problem we found in Sprint 1. The backend computes it in `bq_weekly_saves` from analytics events. Every save from the app (`POST /v1/videos`) is logged as `video_saved`, together with whether it went into a folder and how many tags it has. A save counts as never organised when it had no folder and no tags and no later `video_updated` event added either one. The result gives the average and median saves per user per week and how many of those saves were never organised. A high weekly count where most saves stay unorganised means users are saving faster than they sort. |

---

## 2. Analytics pipeline

> The Sprint 2 brief requires a diagram of the analytics-pipeline design.

![Analytics pipeline](assets/sprint-2/analytics-pipeline.png)

*[TODO: Add the final pipeline diagram. Show event capture, storage, processing and the report/dashboard layer.]*

**Rationale.** [TODO: Explain the pipeline design, how both native apps feed the same analytics system and how analytics does not block the user flow.]

---

## 3. Architectural design

### 3.1 System architecture

[**[Full Resolution Image](https://github.com/user-attachments/assets/11511963-79cd-4471-b016-0e1c1aeb1bf2)**](https://github.com/user-attachments/assets/11511963-79cd-4471-b016-0e1c1aeb1bf2)

<img width="1100" alt="Diagrama sin título drawio" src="https://github.com/user-attachments/assets/11511963-79cd-4471-b016-0e1c1aeb1bf2" />

**Rationale.** Centralia is a client-server system where both native apps use the same FastAPI backend and the same REST contract. Each app calls the API over HTTPS with JSON, sends a Bearer token and adds an `X-Client-Platform` header (`ios` or `android`), so analytics can split every metric by platform. On iOS the token is stored in the Keychain and the app is fully wired to the API; the Android network layer follows the same contract and is being connected this sprint. Inside the backend, every request first goes through `AnalyticsMiddleware`, which logs an `api_request` event with route, status and latency. The routers then handle the request and use services for email, media metadata, imports and streams. App data lives in PostgreSQL 16 through SQLAlchemy, with Alembic migrations applied on startup.

Analytics shares the same database but has its own path. Raw events, both server-side and the batches the apps send to `/v1/analytics/events`, go into `analytics_events`, written in a separate transaction so a failed write never breaks the user's request. A separate worker container aggregates them every 15 minutes into daily metrics by platform, and the dashboard and the business-question reports read from those tables with an admin token, never a user token. External calls all start in the backend: oEmbed for video metadata, SMTP for verification and password-reset codes, and yt-dlp with ffmpeg for native MP4 streams, which is turned off by default. When streams are off, the apps play videos through the platforms' own embed players. Everything runs locally with docker-compose (API, database, mail inbox and analytics worker); there is no cloud deployment yet.

### 3.2 Component interaction

![Component interaction](assets/sprint-2/component-interaction.png)

*[TODO: Show the client layers, repository interfaces, API client and backend layers/communication.]*

**Rationale.** [TODO]

### 3.3 Patterns and tactics

| Architectural pattern | Design pattern | Responsible member | Where it is implemented | Diagram | Rationale |
| --- | --- | --- | --- | --- | --- |
| MVVM | Repository | David | `Centralia-iOS/Centralia/Features/Library/LibraryView.swift` and `LibraryViewModel.swift` implement the View and ViewModel layers. Repository contracts are defined in `Centralia-iOS/Centralia/Domain/Library/VideoItemRepository.swift` and `FolderRepository.swift`; their API implementations are in `Centralia-iOS/Centralia/Data/Network/APILibraryRepositories.swift`. `DependencyContainer.swift` injects either live API repositories or mock repositories. | [[MVVM Repository diagram](https://claude.ai/chat/ab92e023-b838-4781-b56b-aa72daf1a5f5?artifact=db18d41e-b3f6-435e-9b59-d623e8715c39#david-caro-mvvm-repository-diagram)](#david-caro-mvvm-repository-diagram) | MVVM separates SwiftUI presentation from screen state and asynchronous business actions. The Repository pattern isolates data access behind domain contracts, allowing the same ViewModels to work with FastAPI-backed repositories in production and deterministic mock repositories in previews and tests. This improves testability, maintainability, and protects UI code from HTTP and persistence details. |
| Client-server REST | Facade | Enrique | Client side: `Centralia-iOS/Centralia/Data/Network/APIClient.swift` and `centraliaV3/centralia-android/app/src/main/java/com/centralia/app/data/remote/ApiClient.kt` are the facades every remote repository calls through `send` and `execute`. Server side: the FastAPI routers in `Centralia-Backend/app/routers/` (`videos.py`, `imports.py`) and the services behind them (`app/services/media.py` for oEmbed metadata, `app/services/streams.py` for signed MP4 streams). | [[Client-server and Facade diagram](https://claude.ai/chat/ab92e023-b838-4781-b56b-aa72daf1a5f5?artifact=db18d41e-b3f6-435e-9b59-d623e8715c39#enrique-client-server-rest-and-facade)](#enrique-client-server-rest-and-facade) | Both apps talk to one backend over a single REST contract, so business rules, external platform calls and analytics live in one place and iOS and Android behave the same. The API client hides everything a repository should not care about: base URL, JSON coding, the Bearer token, the `X-Client-Platform` header, timeouts and turning HTTP errors into typed errors. Repositories just ask for a path and a model, and changing how requests are made touches one class per app. |
| Layered architecture | Observer | Alejandro Abril | Presentation (`SearchView` / `SearchScreen`) → state holder (`SearchViewModel`) → domain repository interfaces → data implementations (`APISearchHistoryRepository` on iOS; local `MockSearchHistoryRepository` on Android) → FastAPI routes and PostgreSQL where the API is used. SwiftUI observes iOS `@Observable` state; Android Compose collects `StateFlow` with `collectAsStateWithLifecycle`. Android `LibraryRevisions` also publishes library changes via `StateFlow`. | [[Layered architecture and Observer diagram](https://claude.ai/chat/ab92e023-b838-4781-b56b-aa72daf1a5f5?artifact=db18d41e-b3f6-435e-9b59-d623e8715c39#alejandro-abril-layered-architecture-and-observer)](#alejandro-abril-layered-architecture-and-observer) | Separating presentation, domain contracts and data access keeps screens independent of API/storage details. Observable state updates the UI after loading, searching or library changes without screens polling repositories; Android's local search history is shown as local until its API implementation exists. |
| Pipe-and-filter | Factory | Gustavo | iOS save flow. `SaveVideoViewModel` calls the import stages in order (detect, metadata, tags, folder suggestion) and then `POST /v1/videos`. Analytics events are created with factory methods on `ClientAnalyticsEvent` (`Features/Shared/AnalyticsTracking.swift`) and sent by `BatchingAnalyticsTracker`. | [[Pipe-and-filter and Factory diagram](https://claude.ai/chat/ab92e023-b838-4781-b56b-aa72daf1a5f5?artifact=db18d41e-b3f6-435e-9b59-d623e8715c39#gustavo-pipe-and-filter-and-factory)](#gustavo-pipe-and-filter-and-factory) | Each stage has one job and passes its result to the next, so a stage can be tested or replaced on its own. If tags or the folder suggestion fail, the video is still saved. The factory methods build every event the same way, so a screen can't send a name or property the backend would reject. |
| Event-driven architecture | Strategy | Alejandro Charry | Events: routers call `track()` (`Centralia-Backend/app/analytics/capture.py`) when something happens, for example `folder_suggested` in `app/routers/imports.py` and `video_saved` in `app/routers/videos.py`; `AnalyticsMiddleware` writes them after the response, and the worker (`app/analytics/pipeline.py`) and `app/analytics/business.py` consume them later. Strategy: `ImportPipeline` in `app/services/import_pipeline.py` with `LiveImportPipeline` and `FixtureImportPipeline`, chosen by `get_pipeline()`; on iOS the `VideoImportPipeline` protocol with `APIVideoImportPipeline` and `MockVideoImportPipeline`, injected by `DependencyContainer`. | [[Event-driven and Strategy diagram](https://claude.ai/chat/ab92e023-b838-4781-b56b-aa72daf1a5f5?artifact=db18d41e-b3f6-435e-9b59-d623e8715c39#alejandro-charry-event-driven-architecture-and-strategy)](#alejandro-charry-event-driven-architecture-and-strategy) | The import and save flows only announce what happened; they don't know who will use the event. That keeps the user's request fast and lets us add a new metric or business question without touching the routers. Strategy lets the same save flow run against the real platforms or against fixed test data just by switching the implementation, so tests never depend on YouTube, TikTok or Instagram being online. |

### David Caro: MVVM Repository diagram

```mermaid
flowchart TB
    container["DependencyContainer"]

    subgraph presentationLayer["Presentation layer"]
        direction TB
        view["SwiftUI LibraryView"]
        viewModel["LibraryViewModel @Observable"]

        view -->|"user actions"| viewModel
        viewModel -.->|"observed state and UI refresh"| view
    end

    subgraph domainLayer["Domain layer"]
        direction TB
        repository["Repository interfaces: VideoItemRepository and FolderRepository"]
    end

    subgraph dataLayer["Data layer"]
        direction TB
        apiRepository["API repositories"]
        mockRepository["MockLibraryRepository"]
        apiClient["APILibraryClient"]
    end

    backend["Centralia FastAPI API"]

    container -.->|"injects dependencies"| viewModel
    viewModel -->|"uses abstractions"| repository
    repository -.->|"production implementation"| apiRepository
    repository -.->|"preview and test implementation"| mockRepository
    apiRepository --> apiClient
    apiClient -->|"HTTPS JSON"| backend
    backend -->|"DTO responses"| apiClient
    apiClient -->|"domain models"| viewModel

    classDef presentation fill:#4B5563,stroke:#E5E7EB,color:#FFFFFF
    classDef domain fill:#374151,stroke:#E5E7EB,color:#FFFFFF
    classDef data fill:#1F2937,stroke:#E5E7EB,color:#FFFFFF
    classDef external fill:#111827,stroke:#F59E0B,color:#FFFFFF

    class view,viewModel presentation
    class repository domain
    class apiRepository,mockRepository,apiClient data
    class backend external
```

**Rationale.** This diagram shows how Centralia applies MVVM and the Repository pattern across clearly separated layers. `LibraryView` is responsible only for presentation and user interaction, while `LibraryViewModel` owns screen state and coordinates asynchronous actions. The ViewModel depends on repository interfaces instead of concrete networking classes, so it does not contain HTTP or persistence logic.

`DependencyContainer` injects the appropriate implementation at app startup: API repositories for the production app and `MockLibraryRepository` for previews and automated tests. The API repositories use `APILibraryClient` to communicate with the shared FastAPI backend through authenticated JSON requests. This separation improves maintainability and testability, allows implementations to be exchanged without changing the UI, and keeps infrastructure concerns outside the presentation layer.

### Enrique: client-server REST and Facade

```mermaid
flowchart TB
  subgraph Clients[Client side]
    direction TB
    VM["iOS and Android ViewModels<br/>VideoDetail, SaveVideo, Library"]
    Repos["Remote repositories<br/>library, imports, auth"]
    subgraph Facade[Facade]
      IOSClient["iOS APIClient"]
      AndroidClient["Android ApiClient"]
    end
    VM --> Repos
    Repos -->|"send(path, model)"| IOSClient
    Repos -->|"send(path, model)"| AndroidClient
  end

  subgraph Server[Server: Centralia FastAPI]
    direction TB
    MW["AnalyticsMiddleware<br/>api_request event"]
    Routes["Routers<br/>/v1/imports/*, /v1/videos,<br/>/v1/videos/{id}/playback"]
    Media["media.py<br/>oEmbed metadata"]
    Streams["streams.py<br/>signed MP4 streams"]
    DB[(PostgreSQL)]
    MW --> Routes
    Routes --> Media
    Routes --> Streams
    Routes --> DB
  end

  subgraph External[External platforms]
    Platforms["YouTube, TikTok, Instagram"]
  end

  IOSClient -->|"HTTPS JSON + Bearer token<br/>X-Client-Platform: ios"| MW
  AndroidClient -->|"HTTPS JSON + Bearer token<br/>X-Client-Platform: android"| MW
  Media -->|"oEmbed / embed page"| Platforms
  Streams -->|"yt-dlp download"| Platforms
```

**Rationale.** The top block is the Facade. ViewModels never build HTTP requests; they call repositories, and every remote repository goes through one API client per app with a short `send` or `execute` call. That client is the only place that knows the base URL, adds the Bearer token and the `X-Client-Platform` header, encodes and decodes JSON, and turns error responses into a typed error with the backend's code and message. If the server answers 401, it clears the stored token so the app goes back to sign-in. Because of this, the save screen, the library and the video detail all handle failures the same way, and a change to how we call the API is made once per app instead of in every repository.

The bottom part is the client-server split. Both apps use the same REST contract, so the server is the single source of truth for videos, folders and metadata. My external-service feature sits here: when a user pastes a link, `/v1/imports/*` asks `media.py` for the short's title, creator and cover through the platform's oEmbed endpoint or public embed page. When the user plays it, `GET /v1/videos/{id}/playback` returns a signed stream URL from `streams.py` if the MP4 is ready, or the platform's embed URL otherwise. The phones never call YouTube, TikTok or Instagram directly, which keeps platform quirks and future API changes on the server. Every request also passes through `AnalyticsMiddleware`, and the save and import events it records are what BQ2 uses to count categories by platform.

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
flowchart TB
  subgraph Presentation[Presentation layer]
    View[SwiftUI SaveVideoView]
    VM[SaveVideoViewModel]
    View -->|shared URL| VM
    VM -.->|observed state; UI refresh| View
  end
  subgraph Pipeline[Pipe-and-filter: import stages]
    F1[Detect platform] --> F2[Fetch metadata] --> F3[Suggest tags] --> F4[Suggest folder]
  end
  subgraph Factory[Factory: analytics events]
    Make[ClientAnalyticsEvent factory methods<br/>screenViewed, errorShown,<br/>playStarted, playFailed]
    Tracker[BatchingAnalyticsTracker]
    Make --> Tracker
  end
  subgraph Data[Data layer]
    ImportRepo[iOS APIVideoImportPipeline]
    LibRepo[iOS APILibraryRepositories]
    AnaRepo[iOS APIAnalyticsRepository]
    APIClient[iOS APIClient]
  end
  subgraph Backend[Backend layer]
    Imports[FastAPI /v1/imports/*]
    Videos[FastAPI /v1/videos]
    Events[FastAPI /v1/analytics/events]
    DB[(PostgreSQL)]
  end
  VM -->|starts pipeline| F1
  VM -->|screen_viewed, error_shown| Make
  Pipeline -->|each stage| ImportRepo
  F4 -->|user confirms save| LibRepo
  Tracker -->|batches of up to 100| AnaRepo
  ImportRepo --> APIClient
  LibRepo --> APIClient
  AnaRepo --> APIClient
  APIClient --> Imports & Videos & Events
  Videos --> DB
  Events --> DB
```

**Rationale.** The diagram follows the layers of the iOS app from top to bottom. In the pipe-and-filter block, `SaveVideoViewModel` starts the import with the shared URL and each stage passes its result to the next one: the URL gives the platform, the platform gives the metadata, then tags and a folder suggestion. Each stage goes through the import repository to its own `/v1/imports/*` route, so it can be tested or replaced without touching the others. Detect and metadata are required: errors like `invalid_url` or `unsupported_source` stop the flow and the screen shows the backend message. Tags and folder suggestion are optional, so if one fails the flow continues with an empty result. When the user confirms, the video is saved through the library repository with `POST /v1/videos` and stored in PostgreSQL. Permanent errors such as `duplicate_video` don't offer a retry, since trying again would fail the same way.

In the Factory block, screens never write event names or properties by hand. They call static factory methods such as `screenViewed` or `playFailed`, which return a `ClientAnalyticsEvent` with a snake_case name and simple values, the format `/v1/analytics/events` accepts. The diagram shows the save screen, but Library, Search, Folders and FolderDetail send `screen_viewed` and `error_shown` the same way, and only the video detail sends `play_started` and `play_failed`. `BatchingAnalyticsTracker` sends events in batches of up to 100 in the background and retries failed batches, so a slow network never holds up a screen. The app container doesn't inject the tracker yet, so for now screens use a no-op tracker and the analytics path shows the intended design.

### Alejandro Charry: event-driven architecture and Strategy

```mermaid
flowchart TB
  subgraph Strategy[Strategy: import pipeline]
    direction TB
    Contract["ImportPipeline interface<br/>detect, metadata, tags, folder"]
    Live["LiveImportPipeline<br/>real oEmbed lookups"]
    Fixture["FixtureImportPipeline<br/>fixed data for tests"]
    Choose["get_pipeline()<br/>MEDIA_LOOKUP_ENABLED"]
    Choose --> Contract
    Contract -.->|"production"| Live
    Contract -.->|"tests"| Fixture
  end

  subgraph Producers[Event producers]
    direction TB
    Imports["/v1/imports/folder-suggestion<br/>emits folder_suggested"]
    Videos["POST /v1/videos<br/>emits video_saved"]
  end

  subgraph Bus[Event capture]
    direction TB
    Track["track() queues the event<br/>on the request"]
    MW["AnalyticsMiddleware<br/>writes after the response"]
    Store[("analytics_events")]
    Track --> MW --> Store
  end

  subgraph Consumers[Event consumers]
    direction TB
    Worker["Analytics worker<br/>daily metrics every 15 min"]
    BQ["business.py<br/>bq_suggested_folder (BQ4)"]
    Out["Dashboard and<br/>/v1/analytics/business-questions"]
    Worker --> Out
    BQ --> Out
  end

  Imports -->|"uses"| Contract
  Imports --> Track
  Videos --> Track
  Store --> Worker
  Store --> BQ
```

**Rationale.** The left part is the event-driven side. When the import suggests a folder, the router emits `folder_suggested`, and when the user saves, `POST /v1/videos` emits `video_saved` with the folder that was really chosen. The routers only call `track()`, which queues the event on the request; `AnalyticsMiddleware` writes it to `analytics_events` after the response has been sent, in its own transaction. So the user never waits for analytics, and if that write fails the save still works. The consumers read the events later and on their own schedule: the worker turns them into daily metrics, and `bq_suggested_folder` compares the suggested folder with the chosen one to answer BQ4. Adding another question only means adding another consumer, not changing the save flow.

The right part is the Strategy pattern behind the smart folder suggestion. Every router talks to the `ImportPipeline` interface (detect, metadata, tags and folder suggestion), and `get_pipeline()` decides which implementation to use: `LiveImportPipeline` calls the real platforms, and `FixtureImportPipeline` answers with fixed data, which is what the tests use so they don't depend on the network. The apps follow the same idea: on iOS the save screen uses the `VideoImportPipeline` protocol, and `DependencyContainer` gives it `APIVideoImportPipeline` in the app or `MockVideoImportPipeline` in previews and tests. The screen and the routers never change when the implementation does.

### 3.4 Quality attributes and architectural tactics

The following tactics connect each quality attribute with concrete implementations in the iOS client, Android client, and shared backend. They describe the current Sprint 2 solution; availability refers to dependency readiness and graceful recovery rather than multi-region production deployment.

| Quality attribute | Architectural tactic | Where it is implemented | Responsible member(s) |
| --- | --- | --- | --- |
| Security | Defence in depth: signed JWT bearer tokens, validation of per-device sessions and token version, scrypt password hashing, login lockout, and client-side token storage. | Backend: `Centralia-Backend/app/security.py`, `app/deps.py`, `app/routers/auth.py`, and `app/routers/profile.py`. iOS: `Centralia-iOS/Centralia/Data/Network/APIClient.swift` and `KeychainAuthenticationTokenStore.swift`. Android: `centraliaV3/centralia-android/app/src/main/java/com/centralia/app/data/remote/ApiClient.kt` and `RemoteRepositories.kt`. | David |
| Availability | Dependency readiness and graceful degradation: Docker starts the API only after PostgreSQL is healthy; iOS and Android expose loading, error, and retry states; analytics failures are isolated from the primary product flow. | Backend: `Centralia-Backend/docker-compose.yml`, `app/main.py`, and `app/analytics/capture.py`. iOS: `Centralia-iOS/Centralia/Features/Shared/BatchingAnalyticsTracker.swift`, `Features/Library/LibraryViewModel.swift`, and `Features/Search/SearchViewModel.swift`. Android: `centraliaV3/centralia-android/app/src/main/java/com/centralia/app/feature/library/LibraryScreen.kt` and `feature/search/SearchViewModel.kt`. | Enrique, Gustavo |
| Performance | Local filtering after the library loads avoids a network request for every search interaction. Saving a URL uses a 450 ms debounce, database indexes accelerate user-scoped library retrieval, and iOS analytics uses bounded batches. | Backend: `Centralia-Backend/app/models.py`. iOS: `Centralia-iOS/Centralia/Features/Search/SearchViewModel.swift`, `Domain/Search/VideoSearch.swift`, `Features/Save/SaveVideoViewModel.swift`, and `Features/Shared/BatchingAnalyticsTracker.swift`. Android: `centraliaV3/centralia-android/app/src/main/java/com/centralia/app/feature/search/SearchViewModel.kt` and `feature/save/SaveVideoViewModel.kt`. | David, Gustavo |
| Usability | Explicit loading, empty, validation, error, retry, and undo states make recovery understandable. The apps also provide contextual greetings, shake-to-undo deletion, and smart folder/tag suggestions to reduce user effort. | iOS: `Centralia-iOS/Centralia/Features/Shared/FeatureError.swift`, `Features/Library/LibraryView.swift`, `Features/Library/LibraryGreeting.swift`, `Shared/Components/ShakeToUndo.swift`, and `Features/SmartOrganization/`. Android: `centraliaV3/centralia-android/app/src/main/java/com/centralia/app/platform/ShakeSensor.kt`, `domain/greeting/TimeOfDayGreeting.kt`, `feature/library/LibraryGreeting.kt`, and `feature/smartorg/`. | Alejandro Abril, Alejandro Charry, Gustavo |
| Modifiability | Separation of concerns through MVVM, repository interfaces, dependency injection, DTO mapping, and interchangeable API or mock implementations. This permits the UI, backend client, and tests to evolve independently. | iOS: `Centralia-iOS/Centralia/App/DependencyContainer.swift`, `Features/*/*ViewModel.swift`, `Domain/*/*Repository.swift`, `Data/Network/`, and `Data/Mock/`. Android: `centraliaV3/centralia-android/app/src/main/java/com/centralia/app/app/DependencyContainer.kt`, `feature/*/*ViewModel.kt`, `domain/*/`, `data/remote/`, and `data/mock/`. | David, Enrique |
| Privacy | Data minimisation: analytics events exclude emails, captions, raw URLs, and search terms. URLs are represented with a keyed fingerprint, search terms are reduced to aggregate properties, and raw analytics data has a configurable retention period. | Backend: `Centralia-Backend/app/analytics/capture.py`, `app/analytics/pipeline.py`, `app/models.py`, and `app/config.py`. iOS and Android send events only through the shared API contract rather than keeping an independent analytics database. | Gustavo |

---

## 4. Implemented features

> The Sprint 2 brief requires a list of the implemented features and the responsible person for each app. The capabilities below come from the current Centralia V3 backend contract; complete the iOS/Android ownership and adjust any row that is not implemented by the deadline.

| Area | Implemented backend capability | Main API routes | iOS owner | Android owner |
| --- | --- | --- | --- | --- |
| Authentication | Registration, email verification, resend code, login, password reset, device logout and logout everywhere | `/v1/auth/*` | David | David |
| Profile and sessions | Read/update profile, change password, device sessions, notification preferences, statistics and export | `/v1/me*` | David | David |
| Video library | Create, list, read, update, soft-delete and restore a saved short | `/v1/videos*` | Gustavo | Gustavo |
| Folders | Create, list, update and delete folders; move affected videos to Unorganized when needed | `/v1/folders*` | Gustavo | Gustavo |
| Search history | Read, record and clear recent searches; iOS uses the backend API, while Android currently persists recent searches locally | `/v1/search-history*` (iOS/backend); local JSON store (Android) | Alejandro Abril | Alejandro Abril |
| Import pipeline | Detect supported URL, retrieve metadata, suggest tags and suggest a folder before saving | `/v1/imports/detect`, `/metadata`, `/tags`, `/folder-suggestion` | Alejandro Charry | Alejandro Charry |
| External platform integration | Metadata and playable/embed source for TikTok, Instagram Reels and YouTube Shorts | Import routes and `GET /v1/videos/{id}/playback` | Enrique | Enrique |
| Playback | Signed native stream when available, with platform embed fallback | `GET /v1/videos/{id}/playback`, `/v1/streams/{id}` | Enrique | Enrique |
| Analytics | Server-side request/domain events, processing pipeline, reports and the five Sprint 2 BQs | `/v1/analytics/*`, `/analytics` | [TODO] | [TODO] |

### Required functionality coverage

| Sprint 2 requirement | Centralia feature | Responsible member(s) |
| --- | --- | --- |
| Authentication | Verified email/password account and authenticated API access | David |
| External service | Short metadata and playback integration for supported platforms | Enrique |
| Sensor | Shake to undo with the accelerometer: after deleting a short, the "Video removed · Shake to undo" toast listens to the accelerometer, and shaking the phone (two jolts over 2.7 g within one second) restores the short, with a haptic to confirm. The listener only runs while the toast is visible. iOS uses Core Motion (`Shared/Components/ShakeToUndo.swift`, `Domain/Sensor/ShakeDetector.swift`); Android uses `SensorManager` (`platform/ShakeSensor.kt`, `domain/sensor/ShakeDetector.kt`). The manual Undo button still works too. | Alejandro Abril |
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