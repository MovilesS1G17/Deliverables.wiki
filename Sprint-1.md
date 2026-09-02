# Sprint 1 — Solution Context and Design

## Content Centralization

---

## Team Members

| Member |
|---|
| Enrique Gomez |
| David Alejandro Abril Medina |
| David Caro |
| Gustavo Candela |
| Alejandro Charry |

---

# 1. Selected Problem, Proposed Solution, Revenue Model and Value Proposition

## 1.1 Selected Problem

People save valuable content such as videos, reels, posts, shorts, tutorials, recipes, and recommendations across different social media platforms. Over time, this content becomes scattered across TikTok, Instagram, YouTube, screenshots, favorites, and messaging applications.

As the amount of saved content increases, users have difficulty remembering where something was saved and retrieving it when they actually need it. This often leads to wasted time, duplicated saves, repeated searches, and valuable content never being revisited.

---

## 1.2 Proposed Solution

*Content Centralization* is a mobile application that allows users to save, organize, and retrieve content from different social media platforms in a single unified library.

Users can save content directly from applications such as TikTok, Instagram, and YouTube through the phone's native *Share Sheet*, avoiding the need to manually copy links or switch between applications.

The application provides:

•⁠  ⁠A centralized library for saved content.
•⁠  ⁠Folders and tags for organization.
•⁠  ⁠Automatic identification of the source platform.
•⁠  ⁠Cross-platform search.
•⁠  ⁠Filtering by platform, folder, or tag.
•⁠  ⁠Smart organization features.
•⁠  ⁠Local caching for recently accessed content.
•⁠  ⁠Optional location information for location-related content.
•⁠  ⁠Duplicate-content detection.
•⁠  ⁠Direct access to the original publication.

The goal is to transform the current *"save now, find never"* experience into an organized and searchable personal content library.

---

## 1.3 Revenue Model

	⁠*TODO:* Add the final revenue model selected by the team.

### Proposed Model: Freemium

The application can use a freemium business model in which users have access to the essential content-centralization functionality for free, while advanced functionality is available through a premium subscription.

### Free Plan

•⁠  ⁠Save content using the Share Sheet.
•⁠  ⁠Basic folders.
•⁠  ⁠Basic tags.
•⁠  ⁠Basic search.
•⁠  ⁠Platform filters.
•⁠  ⁠Limited saved-content capacity.

### Premium Plan

•⁠  ⁠AI-powered smart search.
•⁠  ⁠Automatic tagging.
•⁠  ⁠Automatic folder suggestions.
•⁠  ⁠Duplicate-content detection.
•⁠  ⁠Advanced organization.
•⁠  ⁠Additional storage capacity.
•⁠  ⁠Advanced backup and content snapshots.
•⁠  ⁠Additional personalization features.

	⁠*NOTE:* Validate this revenue model with the team before final submission.

---

## 1.4 Value Proposition

Content Centralization allows users to save, organize, and retrieve valuable content from multiple social media platforms through a single searchable library.

Instead of requiring users to remember whether they saved something on TikTok, Instagram, YouTube, WhatsApp, or another application, Content Centralization provides one place where saved content can be easily found and organized.

### Main Value

*Save from anywhere. Find everything in one place.*

### User Benefits

•⁠  ⁠Reduce the time required to find previously saved content.
•⁠  ⁠Avoid searching independently across multiple platforms.
•⁠  ⁠Reduce duplicated saved content.
•⁠  ⁠Improve organization through folders and tags.
•⁠  ⁠Retrieve content even when the user does not remember the original platform.
•⁠  ⁠Reduce friction when saving content.
•⁠  ⁠Increase the probability that useful saved content is actually revisited.

---

# 2. Problems, Alternatives and Solutions (PAS)

The following PAS were derived from the problems identified during the research, interview, and design process.

| # | Problem | Alternatives | Solution |
|---|---------|--------------|----------|
| 1 | Users accumulate saved content across social media platforms without organizing it, making useful content difficult to retrieve later. | 1. Organize content manually inside each social media app. 2. Send important posts through WhatsApp. 3. Save links in Notes or bookmarks. 4. Search for the content again when needed. | A centralized mobile library that lets users save content through the native Share Sheet and organize it using folders and tags. |
| 2 | Users cannot efficiently find previously saved content because it is fragmented across different platforms and there is no unified search mechanism. | 1. Search separately in TikTok, Instagram, and YouTube. 2. Search WhatsApp conversations using keywords. 3. Maintain manual lists of saved links. 4. Search again for similar content. | A cross-platform search system that allows users to retrieve centralized saved content using keywords, tags, folders, and source-platform filters. |
| 3 | Users lose track of which platform they originally saved content from. | 1. Screenshot everything. 2. Write the source manually in Notes. 3. Rely on memory. | Automatically tag each saved item with its source platform and a direct link to the original post. |
| 4 | Users abandon organizing saved content because creating folders or categories feels tedious. | 1. Organize everything later. 2. Use a miscellaneous folder. 3. Skip organization entirely. | Automatically suggest a folder based on the type of content detected. |
| 5 | Users save content they never revisit, creating unnecessary clutter. | 1. Delete saves manually. 2. Allow content to accumulate. 3. Use native archive features. 4. Unsave content manually. | Periodically surface old content and allow users to archive, delete, or reorganize it. |
| 6 | Users hesitate to save content because switching applications interrupts their browsing experience. | 1. Save and organize later. 2. Try to remember the content. 3. Use native likes/saves. 4. Take screenshots. | One-tap saving through the native Share Sheet. |
| 7 | Saved content is often forgotten after leaving the user's screen. | 1. Manually browse saved content. 2. Create reminders. 3. Save the same content again. | A "Not Yet Viewed" category and reminders for content that has not been reopened. |
| 8 | When an original post is deleted or privatized, users may lose access to information they previously saved. | 1. Screenshot the content. 2. Download it manually. 3. Copy information into Notes. 4. Search for similar content again. | Store a local snapshot containing basic metadata such as thumbnail, title, caption, and source information. |
| 9 | Users save duplicate or highly similar content across different platforms. | 1. Keep duplicates. 2. Delete duplicates manually. 3. Save from only one platform. 4. Ignore duplicates. | Automatically detect similar content and group duplicate saves while preserving their original sources. |
| 10 | Users may remember the meaning of saved content without remembering its exact title, creator, platform, or folder. | 1. Try different keywords. 2. Search every platform. 3. Browse folders manually. 4. Search the web again. | Smart search based on descriptions, topics, creators, tags, and metadata. |

---

# 3. Context Canvas

The following Context Canvas summarizes the users, features, application context, backend services, constraints, and other contextual elements associated with Content Centralization.

<details>
  <summary><b>View Context Canvas</b></summary>

<br>

<img width="900" alt="Content Centralization Context Canvas" src="PASTE_IMAGE_URL_HERE" />

	⁠*Want to view the Context Canvas in better resolution?*  
	⁠[Click here to view the full-resolution image.](https://canva.link/eu54kxczga8z5ia)

</details>

---

# 4. Personas

Our personas were developed based on the information obtained during the research and interview process.

## 4.1 Prospective Persona — Natalia Quiroga

<details>
  <summary><b>View Natalia Quiroga Persona</b></summary>

<br>

<img width="900" alt="Natalia Quiroga Persona" src="PASTE_EXISTING_GITHUB_IMAGE_URL_HERE" />

</details>

---

## 4.2 Prospective Persona — Sakura Oquendo

<details>
  <summary><b>View Sakura Oquendo Persona</b></summary>

<br>

<img width="900" alt="Sakura Oquendo Persona" src="PASTE_EXISTING_GITHUB_IMAGE_URL_HERE" />

</details>

---

## 4.3 Analytics Persona — Product Analyst

<details>
  <summary><b>View Analytics Persona</b></summary>

<br>

<img width="900" alt="Analytics Persona - Product Analyst" src="PASTE_EXISTING_GITHUB_IMAGE_URL_HERE" />

</details>

---

# 5. Empathy Maps

The empathy maps summarize what prospective users *Think, See, Feel, and Do*, connecting their behavior with the problems identified during the research process.

## 5.1 Natalia Quiroga

<details>
  <summary><b>View Empathy Map</b></summary>

<br>

<img width="900" alt="Natalia Quiroga Empathy Map" src="PASTE_EXISTING_GITHUB_IMAGE_URL_HERE" />

</details>

---

## 5.2 Sakura Oquendo

<details>
  <summary><b>View Empathy Map</b></summary>

<br>

<img width="900" alt="Sakura Oquendo Empathy Map" src="PASTE_EXISTING_GITHUB_IMAGE_URL_HERE" />

</details>

---

## 5.3 Alejandra Rodríguez

<details>
  <summary><b>View Empathy Map</b></summary>

<br>

<img width="900" alt="Alejandra Rodriguez Empathy Map" src="PASTE_EXISTING_GITHUB_IMAGE_URL_HERE" />

</details>

---

## 5.4 Juan Manuel Ramírez

<details>
  <summary><b>View Empathy Map</b></summary>

<br>

<img width="900" alt="Juan Manuel Ramirez Empathy Map" src="PASTE_EXISTING_GITHUB_IMAGE_URL_HERE" />

</details>

---

## 5.5 Naylin Añez

<details>
  <summary><b>View Empathy Map</b></summary>

<br>

<img width="900" alt="Naylin Añez Empathy Map" src="PASTE_EXISTING_GITHUB_IMAGE_URL_HERE" />

</details>

---

# 6. Business Questions

The following Business Questions define the analytics needs of Content Centralization.

The final set contains:

•⁠  ⁠*2 Type 1 questions*
•⁠  ⁠*4 Type 2 questions*
•⁠  ⁠*4 Type 3 questions*
•⁠  ⁠*2 Type 4 questions*
•⁠  ⁠*2 Type 5 questions*

| # | Business Question | Type |
|---|-------------------|------|
| 1 | Is the average content search response time below our target of 500 ms across all supported devices? | Type 1 |
| 2 | *TODO* | Type 1 |
| 3 | Which content categories are most frequently saved by users across TikTok, Instagram, and YouTube? | Type 2 |
| 4 | What percentage of saved items are reopened by users within 7 days of saving them? | Type 2 |
| 5 | How many saved items are filed into an automatically suggested folder versus a manually selected folder? | Type 2 |
| 6 | How many items does the average user save each week, and how many remain without a folder or tag? | Type 2 |
| 7 | How does organizing saved content with folders or tags affect the likelihood that users retrieve and interact with that content later? | Type 3 |
| 8 | Are users manually creating folders and moving saved content into them frequently enough to justify an AI-powered auto-organization feature? | Type 3 |
| 9 | Is there a relationship between the source platform and the likelihood that saved content is reopened? | Type 3 |
| 10 | *TODO* | Type 3 |
| 11 | Based on a user's saving and organizing behavior during their first two weeks, can we predict which users will abandon the app due to unorganized content accumulation? | Type 4 |
| 12 | *TODO* | Type 4 |
| 13 | *TODO* | Type 5 |
| 14 | *TODO* | Type 5 |

---

# 7. VD Map

The following VD Map connects the 14 Business Questions with the data required to answer them and their corresponding data sources.

All data sources included in the VD Map must either:

1.⁠ ⁠Be obtainable through the designed solution, or
2.⁠ ⁠Be publicly available.

<details>
  <summary><b>View VD Map</b></summary>

<br>

<img width="1000" alt="Content Centralization VD Map" src="PASTE_UPDATED_VD_MAP_URL_HERE" />

	⁠*Full-resolution version:*  
	⁠[Click here to view the VD Map in full resolution.](PASTE_FULL_RESOLUTION_LINK_HERE)

</details>

---

# 8. Functional Scenarios

The functional scenarios describe how users interact with Content Centralization and how the system responds under a specific execution context.

## Functional Scenario 1 — Save Content Through Share Sheet

| Element | Description |
|---|---|
| *User Action* | TODO |
| *System Response* | TODO |
| *Execution Context* | TODO |

---

## Functional Scenario 2 — Search Saved Content

| Element | Description |
|---|---|
| *User Action* | TODO |
| *System Response* | TODO |
| *Execution Context* | TODO |

---

## Functional Scenario 3 — Organize Content Into a Folder

| Element | Description |
|---|---|
| *User Action* | TODO |
| *System Response* | TODO |
| *Execution Context* | TODO |

---

## Functional Scenario 4 — Add Tags

| Element | Description |
|---|---|
| *User Action* | TODO |
| *System Response* | TODO |
| *Execution Context* | TODO |

---

## Functional Scenario 5 — Filter Content by Platform

| Element | Description |
|---|---|
| *User Action* | TODO |
| *System Response* | TODO |
| *Execution Context* | TODO |

---

## Functional Scenario 6 — Open Original Content

| Element | Description |
|---|---|
| *User Action* | TODO |
| *System Response* | TODO |
| *Execution Context* | TODO |

---

## Functional Scenario 7 — Access Saved Content Offline

| Element | Description |
|---|---|
| *User Action* | TODO |
| *System Response* | TODO |
| *Execution Context* | TODO |

---

## Functional Scenario 8 — Detect Duplicate Content

| Element | Description |
|---|---|
| *User Action* | TODO |
| *System Response* | TODO |
| *Execution Context* | TODO |

---

## Functional Scenario 9 — Use Automatically Suggested Folder

| Element | Description |
|---|---|
| *User Action* | TODO |
| *System Response* | TODO |
| *Execution Context* | TODO |

---

## Functional Scenario 10 — Save Location-Related Content

| Element | Description |
|---|---|
| *User Action* | TODO |
| *System Response* | TODO |
| *Execution Context* | TODO |

---

# 9. Quality Scenarios

The following scenarios describe how the application should react to changes in its operating context while maintaining its required quality attributes.

## Quality Scenario 1 — Search Performance

| Element | Description |
|---|---|
| *Scenario Name* | Search Performance |
| *Quality Attribute* | Performance |
| *App Status and Context* | TODO |
| *Change in Context* | TODO |
| *System Reaction* | TODO |

---

## Quality Scenario 2 — Internet Connection Loss

| Element | Description |
|---|---|
| *Scenario Name* | Internet Connection Loss |
| *Quality Attribute* | Availability / Reliability |
| *App Status and Context* | TODO |
| *Change in Context* | TODO |
| *System Reaction* | TODO |

---

## Quality Scenario 3 — Connectivity Recovery

| Element | Description |
|---|---|
| *Scenario Name* | Connectivity Recovery |
| *Quality Attribute* | Reliability |
| *App Status and Context* | TODO |
| *Change in Context* | TODO |
| *System Reaction* | TODO |

---

## Quality Scenario 4 — Large Content Library

| Element | Description |
|---|---|
| *Scenario Name* | Large Content Library |
| *Quality Attribute* | Performance |
| *App Status and Context* | TODO |
| *Change in Context* | TODO |
| *System Reaction* | TODO |

---

## Quality Scenario 5 — Original Content Becomes Unavailable

| Element | Description |
|---|---|
| *Scenario Name* | Original Content Becomes Unavailable |
| *Quality Attribute* | Reliability |
| *App Status and Context* | TODO |
| *Change in Context* | TODO |
| *System Reaction* | TODO |

---

## Quality Scenario 6 — Backend Service Failure

| Element | Description |
|---|---|
| *Scenario Name* | Backend Service Failure |
| *Quality Attribute* | Availability |
| *App Status and Context* | TODO |
| *Change in Context* | TODO |
| *System Reaction* | TODO |

---

## Quality Scenario 7 — Low Device Storage

| Element | Description |
|---|---|
| *Scenario Name* | Low Device Storage |
| *Quality Attribute* | Reliability / Resource Efficiency |
| *App Status and Context* | TODO |
| *Change in Context* | TODO |
| *System Reaction* | TODO |

---

## Quality Scenario 8 — Network Change

| Element | Description |
|---|---|
| *Scenario Name* | Wi-Fi to Cellular Network Change |
| *Quality Attribute* | Reliability |
| *App Status and Context* | TODO |
| *Change in Context* | TODO |
| *System Reaction* | TODO |

---

## Quality Scenario 9 — Duplicate Save

| Element | Description |
|---|---|
| *Scenario Name* | Duplicate Content Detection |
| *Quality Attribute* | Usability / Data Integrity |
| *App Status and Context* | TODO |
| *Change in Context* | TODO |
| *System Reaction* | TODO |

---

## Quality Scenario 10 — User Privacy

| Element | Description |
|---|---|
| *Scenario Name* | Location and User Data Privacy |
| *Quality Attribute* | Security / Privacy |
| *App Status and Context* | TODO |
| *Change in Context* | TODO |
| *System Reaction* | TODO |

---

# 10. Design Process and Traceability

Content Centralization was selected through an iterative design process developed throughout MS2, MS3, and MS4.

## MS2 — Problem Exploration

The team initially explored five different problem spaces:

| Member | Initial Problem |
|---|---|
| Enrique Gomez | Carpooling |
| Alejandro Abril | SMS Scams / Smishing |
| David Caro | Content Centralization |
| Gustavo Candela | Parking Lot |
| Alejandro Charry | University Gastronomic Offer |

Each member conducted an interview and extracted four situations using the *What, Why, How, Who* methodology.

These observations were subsequently used to construct journey maps and identify Problems, Alternatives, and Solutions.

---

## MS3 — Defining the Solution

Using divergence and convergence techniques, the team compared the different problem spaces and potential solutions.

After analyzing the interview findings, user pain points, feasibility, and potential value, the team selected *Content Centralization* as the problem to continue developing.

	⁠*IMPORTANT:* This section must remain consistent with Content Centralization. Remove previous references that incorrectly state that the final selected solution was restaurant discovery or an academic marketplace.

The team then developed:

•⁠  ⁠Empathy Maps.
•⁠  ⁠Prospective Personas.
•⁠  ⁠Solution Description.
•⁠  ⁠Main application features.

---

## MS4 — Integrating Analytics

During MS4, the team expanded Content Centralization by defining:

•⁠  ⁠An Analytics Persona.
•⁠  ⁠10 PAS.
•⁠  ⁠Context Canvas.
•⁠  ⁠Business Questions.
•⁠  ⁠VD Map.
•⁠  ⁠Data requirements and sources.

These artifacts connect the application's design decisions with measurable user behavior and business objectives.

---

# 11. Prototype

The prototype demonstrates the principal interactions proposed for Content Centralization.

| Resource | Link |
|---|---|
| *Interactive Prototype* | [Click here to try the prototype](https://stitch.withgoogle.com/projects/1851155036131834887) |
| *Prototype Video* | [Click here to watch the prototype video](https://youtu.be/thEvnGfLM-k) |

---

# 12. Ethics Video

The team developed a video discussing the main ethical considerations associated with Content Centralization and the decisions made during Sprint 1.

| Resource | Link |
|---|---|
| *Ethics Video* | [Click here to watch the Ethics Video](PASTE_ETHICS_VIDEO_URL_HERE) |

*Duration:* TODO minutes

---

# 13. Repository and Collaboration Evidence

The team used GitHub collaboration tools throughout Sprint 1 to coordinate and document the development process.

## Issues

A total of *21 issues* were completed during the development of the deliverables.

[View GitHub Issues](https://github.com/MovilesS1G17/Deliverables/issues)

## Project / Kanban Board

[View Sprint 1 Project Board](PASTE_PROJECT_URL_HERE)

## Milestone

[View Sprint 1 Milestone](PASTE_MILESTONE_URL_HERE)

## Pull Requests

[View Pull Requests](https://github.com/MovilesS1G17/Deliverables/pulls)

---

# 14. Previous Micro-Sprints

For additional information about the design process and previous artifacts:

•⁠  ⁠[[MS2: Design Thinking Process Practice]]
•⁠  ⁠[[MS3 Defining a solution: problem, solution, empathy maps, and personas]]
•⁠  ⁠[[MS4: Integrating Analytics]]

---

# Sprint 1 — Final Checklist

•⁠  ⁠[x] Selected problem
•⁠  ⁠[x] Proposed solution
•⁠  ⁠[ ] Revenue model validated by the team
•⁠  ⁠[ ] Value proposition validated by the team
•⁠  ⁠[x] 10 PAS
•⁠  ⁠[x] Context Canvas
•⁠  ⁠[x] 2 Prospective Personas
•⁠  ⁠[x] Analytics Persona
•⁠  ⁠[x] At least 4 Empathy Maps
•⁠  ⁠[ ] 14 Business Questions
•⁠  ⁠[ ] Updated VD Map with all 14 Business Questions
•⁠  ⁠[ ] 10 Functional Scenarios
•⁠  ⁠[ ] 10 Quality Scenarios
•⁠  ⁠[ ] Ethics Video
•⁠  ⁠[x] GitHub Issues
•⁠  ⁠[ ] Project / Kanban verified
•⁠  ⁠[ ] Milestone verified
•⁠  ⁠[ ] Pull Requests / Reviews verified
•⁠  ⁠[ ] MS3 consistency corrected
•⁠  ⁠[ ] Final Wiki formatting review
•⁠  ⁠[ ] Viva Voce preparation