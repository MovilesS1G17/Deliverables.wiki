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
| BQ3 | What percentage of saved items are reopened within seven days? | Type 2 | Alejandro Abril | [TODO] |
| BQ4 | How many saved items use the suggested folder versus a manually selected or created folder? | Type 2 | Alejandro Charry | [TODO] |
| BQ5 | How many items does an average user save each week, and how many remain unorganised? | Type 2 | Gustavo | [TODO] |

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
| Layered architecture | Observer | Alejandro Abril | [TODO] | [TODO: diagram path/link] | [TODO] |
| Pipe-and-filter | Factory | Gustavo | [TODO] | [TODO: diagram path/link] | [TODO] |
| Event-driven architecture | Strategy | Alejandro Charry | [TODO] | [TODO: diagram path/link] | [TODO] |

| Quality attribute | Architectural tactic | Where it is implemented | Responsible member(s) |
| --- | --- | --- | --- |
| Security | [TODO] | [TODO] | [TODO] |
| Availability | [TODO] | [TODO] | [TODO] |
| Performance | [TODO] | [TODO] | [TODO] |
| Usability | [TODO] | [TODO] | [TODO] |
| Modifiability | [TODO] | [TODO] | [TODO] |
| Privacy | [TODO] | [TODO] | [TODO] |

---

## 4. Implemented features

> The Sprint 2 brief requires a list of the implemented features and the responsible person for each app. The capabilities below come from the current Centralia V3 backend contract; complete the iOS/Android ownership and adjust any row that is not implemented by the deadline.

| Area | Implemented backend capability | Main API routes | iOS owner | Android owner |
| --- | --- | --- | --- | --- |
| Authentication | Registration, email verification, resend code, login, password reset, device logout and logout everywhere | `/v1/auth/*` | David | David |
| Profile and sessions | Read/update profile, change password, device sessions, notification preferences, statistics and export | `/v1/me*` | David | David |
| Video library | Create, list, read, update, soft-delete and restore a saved short | `/v1/videos*` | [TODO] | [TODO] |
| Folders | Create, list, update and delete folders; move affected videos to Unorganized when needed | `/v1/folders*` | Gustavo | Gustavo |
| Search history | Read, create and clear the user's recent searches | `/v1/search-history*` | Alejandro Abril | Alejandro Abril |
| Import pipeline | Detect supported URL, retrieve metadata, suggest tags and suggest a folder before saving | `/v1/imports/detect`, `/metadata`, `/tags`, `/folder-suggestion` | Alejandro Charry | Alejandro Charry |
| External platform integration | Metadata and playable/embed source for TikTok, Instagram Reels and YouTube Shorts | Import routes and `GET /v1/videos/{id}/playback` | Enrique | Enrique |
| Playback | Signed native stream when available, with platform embed fallback | `GET /v1/videos/{id}/playback`, `/v1/streams/{id}` | Enrique | Enrique |
| Analytics | Server-side request/domain events, processing pipeline, reports and the five Sprint 2 BQs | `/v1/analytics/*`, `/analytics` | [TODO] | [TODO] |

### Required functionality coverage

| Sprint 2 requirement | Centralia feature | Responsible member(s) |
| --- | --- | --- |
| Authentication | Verified email/password account and authenticated API access | David |
| External service | Short metadata and playback integration for supported platforms | Enrique |
| Sensor | Shake to undo deletion | Alejandro Abril |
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
