# Sprint 1 — Solution Context and Design

# Content Centralization

---

## Team Members

| Member |
| :--- |
| **Enrique Gomez** |
| **Alejandro Abril** |
| **David Caro** |
| **Gustavo Candela** |
| **Alejandro Charry** |

---

# 1. Selected Problem, Proposed Solution, Revenue Model and Value Proposition

## 1.1 Selected Problem

People save valuable content (videos, reels, posts, shorts, tutorials) across different social media platforms, but over time that content becomes scattered, unorganized, and nearly impossible to retrieve.

Users lose time re-searching for things they already saved, and eventually give up or duplicate their saves.

The Content Centralization interview with Sakura Oquendo showed that she saves useful short-form content such as recipes on TikTok and Instagram without any kind of organization.

When she wants to retrieve previously saved content, she may spend approximately 10 minutes searching before giving up and searching for similar content again.

She also sometimes sends useful content through WhatsApp because she trusts filtering a WhatsApp conversation more than searching through her disorganized favorites.

---

## 1.2 Proposed Solution

Our solution is a **mobile content centralization app** that lets users save, organize, and retrieve content from different social media platforms: TikTok, Instagram, and YouTube Shorts, in a single, unified library, instead of scattering it across multiple apps, screenshots, and chat conversations.

### How it works

When a user finds something they want to keep, they save it into the app using their phone's native **Share Sheet**, directly from TikTok, Instagram, or YouTube, no copy-pasting links, no manual re-uploading, and no reliance on scraping content from third-party platforms.

The app automatically detects the source platform and pulls in a thumbnail and basic metadata.

At the moment of saving, the user is given an **optional organization step**: they can drop the content into a folder (e.g., "Recipes," "University," "Fitness") and add quick tags, or they can simply hit "Save" and organize it later.

Once saved, all content lives in one **searchable library**, filterable by platform, folder, or tag, replacing the fragmented experience of checking TikTok favorites, Instagram saved posts, and YouTube playlists separately.

A **cross-platform search bar** lets users find something using natural keywords, regardless of which app it originally came from.

To support connectivity and context-awareness requirements, the app also:

- **Caches recently saved and frequently accessed content locally**, so users can browse their library and open saved items even without an internet connection.
- **Optionally attaches location data** to saved content tied to physical places, enabling users to browse saved content by location later on.

Ultimately, the app turns an impulsive, disorganized "save now, sort never" habit into a structured personal library, without asking users to change how or how often they save content in the first place.

---

### 1.3 Revenue Model

The application will use a **freemium subscription model**, allowing users to access the core content-centralization features for free while offering advanced organization and smart features through a paid premium plan.

The goal of this model is to allow users to experience the main value of the application before deciding whether the additional productivity and automation features are worth paying for.

#### Free Plan

The free version will provide the essential functionality required to solve the main user problem:

- Save content from supported platforms through the native Share Sheet.
- Store content from TikTok, Instagram, and YouTube in a centralized library.
- Create a limited number of folders.
- Add tags to saved content.
- Search saved content using basic keywords.
- Filter content by platform, folder, or tag.
- Access recently cached content when offline.

This plan allows users to experience the main value proposition without requiring an initial payment.

#### Premium Plan

A monthly or annual subscription will unlock advanced features focused on automation, organization, and retrieval, including:

- Unlimited folders and advanced organization options.
- Smart search based on content metadata and descriptions.
- Automatic folder and tag suggestions.
- Duplicate and similar-content detection.
- Advanced reminders for saved content that has not been revisited.
- Extended offline storage and caching.
- Advanced filters and organization tools.
- Future AI-powered organization and search capabilities.

#### Revenue Generation

The primary source of revenue will be **recurring Premium subscriptions**. Instead of relying on advertising, the application will monetize users who obtain enough value from their personal content library to pay for more powerful organization and retrieval tools.

This model aligns revenue generation with user value: as users save more content and their libraries become larger, advanced search, organization, and automation features become increasingly useful, creating an incentive to upgrade to Premium.

---

### 1.4 Value Proposition

**Content Centralization helps people turn scattered social media saves into an organized and searchable personal library.**

Users frequently discover useful content on TikTok, Instagram, YouTube, and other platforms, but saving that content inside each individual application creates fragmented collections that become increasingly difficult to search and organize.

Our application provides a single place where users can save content directly through their phone's native Share Sheet without interrupting their normal browsing experience.

Instead of asking users to remember where something was saved, the application centralizes saved content and allows it to be retrieved using folders, tags, filters, source platforms, and search.

The main value provided to users is:

- **Centralization:** saved content from multiple platforms is available in one personal library.
- **Easy retrieval:** users can search across their saved content instead of searching each social media platform individually.
- **Low-friction saving:** content can be saved directly through the native Share Sheet without manually copying links or switching workflows.
- **Flexible organization:** users can organize content using folders and tags immediately or save it first and organize it later.
- **Automatic context:** the application keeps information such as the original platform, link, thumbnail, and relevant metadata.
- **Reduced content loss:** locally stored metadata can preserve useful information even when the original post becomes unavailable.
- **Smarter organization:** features such as folder suggestions and duplicate detection reduce the effort required to maintain a useful library.
- **Content rediscovery:** reminders and categories such as "Not yet viewed" help users revisit useful content instead of forgetting about it after saving.

Ultimately, the application reduces the **"save → forget → search → fail → search again"** cycle by transforming saved social media content into a structured personal knowledge library that is easier to organize, retrieve, and reuse.


---

# 2. Problems, Alternatives and Solutions — PAS

| # | Problem | Alternatives | Solution |
|---|---|---|---|
| **1** | Users accumulate saved content across social media platforms without organizing it, making useful content difficult to retrieve later. | 1. Organize content manually inside each social media app. 2. Send important posts through WhatsApp. 3. Save links in Notes or bookmarks. 4. Search for the content again when needed. | A centralized mobile library that lets users save content through the native Share Sheet and organize it using folders and tags. |
| **2** | Users cannot efficiently find previously saved content because it is fragmented across different platforms and there is no unified search mechanism. | 1. Search separately in TikTok, Instagram, and YouTube. 2. Search WhatsApp conversations using keywords. 3. Maintain manual lists of saved links. 4. Search again for similar content when the original cannot be found. | A cross-platform search system that allows users to retrieve centralized saved content using keywords, tags, folders, and source-platform filters. |
| **3** | Users lose track of which platform they originally saved content from, making it harder to revisit the original source. | 1. Screenshot everything as a backup. 2. Manually write down the source in a notes app. 3. Rely on memory alone. | Automatically tag each saved item with its source platform and a direct link back to the original post. |
| **4** | Users abandon organizing their saved content because creating folders or categories feels tedious in the moment. | 1. Organize everything in bulk once a month. 2. Use a single "miscellaneous" folder for everything. 3. Skip organizing entirely. | Suggest a folder automatically based on the type of content detected, so organizing takes one tap instead of manual setup. |
| **5** | Users save content they never intend to revisit, cluttering their library and making genuinely useful saves harder to find. | 1. Periodically delete old saves manually. 2. Let saved content pile up indefinitely. 3. Use platform-native "archive" features. 4. Unsave items impulsively without reviewing them. | Surface a periodic "review your saves" prompt that highlights items untouched for a set period, letting users archive, delete, or re-tag them in bulk. |
| **6** | Users hesitate to save content mid-scroll because switching apps or manually re-organizing later feels disruptive to their browsing flow. | 1. Save content anyway and organize it later. 2. Skip saving and try to remember the content instead. 3. Rely on the platform's native "like" or "save" as a placeholder. 4. Take a screenshot to save quickly without leaving the app. | Enable one-tap saving via the native Share Sheet, so users can save without leaving the platform they're browsing, with organization happening automatically in the background. |
| **7** | Users save content with the goal of revisiting it, but most of this content is not reopened because it does not bring itself back to users’ attention once it leaves their screens. | 1. To go through your saved items one by one in the hopes of finding by chance something helpful. 2. To make a personal reminder on a calendar or notes application. 3. To save again the same information later on. 4. To realize that most of the saved information will not be opened again. | An innovative feature that helps users access items marked unread back to the user using a “Not yet viewed” category along with reminders according to the length of time an item is left unopened. |
| **8** | When the original post is either deleted, privatized, or deleted via the platform, all saved content is lost forever, and the user ends up with a broken link and no way of knowing what it contained. | 1. Screenshot the content before saving it. 2. Download the video or image manually to the device gallery. 3. Copy the caption or key details into a notes app. 4. Lose the content entirely and try to find a similar version. | Whenever you save something, store locally a snapshot of this information of the saved item thumbnail, title, caption and source metadata so that when it is in your archive, people will still be able to read and locate this information, even if the original post is unavailable. |
| **9** | Users often save multiple versions of the same or very similar content across different platforms, creating duplicates and making their library unnecessarily cluttered. | 1. Keep all copies without distinguishing them. 2. Manually compare saved items and delete duplicates. 3. Save content only from the platform where it was first found. 4. Ignore duplicates and search through all results when needed. | Automatically detect duplicate or highly similar saved content and group it into a single entry while preserving the different source links and platforms. |
| **10** | Users may remember what they want from a saved item but not the exact title, creator, platform, or folder where it was saved, making traditional keyword-based search ineffective. | 1. Try different keywords until the item appears. 2. Search separately on each social media platform. 3. Browse folders manually. 4. Search the web again for similar content. | Provide a smart search system that understands keywords and content metadata, allowing users to find saved items using descriptions, topics, creators, tags, or other relevant information even when they do not remember the exact title or source. |

---

# 3. Context Canvas

<details>
  <summary><b>Context Canvas: Content Centralization</b></summary>

<br>

[**Full resolution image**](https://github.com/user-attachments/assets/0dfae5b7-2c84-45e6-89b8-89a9aad48cb6)

<img width="834" height="453" alt="Context Canvas - Content Centralization" src="https://github.com/user-attachments/assets/0dfae5b7-2c84-45e6-89b8-89a9aad48cb6" />

> **Want to view the Context Canvas in better resolution?**  
> [Click here to view the full-resolution image.](https://canva.link/eu54kxczga8z5ia)

</details>

---

# 4. Personas

## 4.1 Prospective Persona — Natalia Quiroga

<details>
  <summary><b>View Persona: Natalia Quiroga</b></summary>

<br>

[**Full resolution / Editable version**](https://drive.google.com/file/d/1TcuUqSkdEZxgdGedw5p07NgMG3I_x85e/view?usp=sharing)

<img width="900" alt="Persona Natalia Quiroga" src="https://github.com/user-attachments/assets/db143177-6d4a-47c4-826a-ad9c57b9d5c6" />

[**Full resolution image**](https://github.com/user-attachments/assets/db143177-6d4a-47c4-826a-ad9c57b9d5c6)

</details>

---

## 4.2 Prospective Persona — Sakura Oquendo

<details>
  <summary><b>View Persona: Sakura Oquendo</b></summary>

<br>

[**Full resolution image**](https://github.com/user-attachments/assets/143205c7-4c17-4100-b05c-aa7a5c1e260a)

<img width="900" alt="Persona Sakura Oquendo" src="https://github.com/user-attachments/assets/143205c7-4c17-4100-b05c-aa7a5c1e260a" />

</details>

---

## 4.3 Analytics Persona — Gustavo Candela — Product Analyst

<details>
  <summary><b>View Analytics Persona: Gustavo Candela — Product Analyst</b></summary>

<br>

[**Full resolution image**](https://github.com/user-attachments/assets/55d801e8-10ea-4492-8c70-ad98a7677bee)

<img width="900" alt="Analytics Persona Gustavo Candela Product Analyst" src="https://github.com/user-attachments/assets/55d801e8-10ea-4492-8c70-ad98a7677bee" />

[**Full resolution / Editable version**](https://drive.google.com/file/d/1_c6RAIGt6tctu2w53w_TxxmdZgMVLCCH/view?usp=sharing)

</details>

---

# 5. Empathy Maps

## 5.1 Natalia Quiroga

<details>
  <summary><b>View Empathy Map — Natalia Quiroga</b></summary>

<br>

[**Full resolution image**](https://github.com/user-attachments/assets/4f62f2ba-ca60-423b-86bc-f66d40440dcc)

<img width="800" alt="Empathy Map Natalia Quiroga" src="https://github.com/user-attachments/assets/4f62f2ba-ca60-423b-86bc-f66d40440dcc" />

</details>

---

## 5.2 Sakura Oquendo

<details>
  <summary><b>View Empathy Map — Sakura Oquendo</b></summary>

<br>

[**Full resolution image**](https://github.com/user-attachments/assets/a46db8b8-8f64-40b8-9982-4fb16efb9b99)

<img width="900" alt="Empathy Map Sakura Oquendo" src="https://github.com/user-attachments/assets/a46db8b8-8f64-40b8-9982-4fb16efb9b99" />

</details>

---

## 5.3 Alejandra Rodríguez

<details>
  <summary><b>View Empathy Map — Alejandra Rodríguez</b></summary>

<br>

[**Full resolution image**](https://github.com/user-attachments/assets/56080451-7960-4101-8b83-6f4aaa943d95)

<img width="847" alt="Empathy Map Alejandra Rodríguez" src="https://github.com/user-attachments/assets/56080451-7960-4101-8b83-6f4aaa943d95" />

</details>

---

## 5.4 Isabella Gomez Gaviria

<details>
  <summary><b>View Empathy Map — Isabella Gomez Gaviria</b></summary>

<br>

[**Full resolution image**](<img width="2744" height="3224" alt="empathy_map_template_style_saved_short_videos" src="https://github.com/user-attachments/assets/6a433b06-fe88-4f35-b96e-14ea919a9bd5" />)

<<img width="2744" height="3224" alt="empathy_map_template_style_saved_short_videos" src="https://github.com/user-attachments/assets/55e31225-af2e-4781-af52-b39f6a54db8d" />

</details>

---

## 5.5 Naylin Añez

<details>
  <summary><b>View Empathy Map — Naylin Añez</b></summary>

<br>

[**Full resolution image**](https://github.com/user-attachments/assets/cdf6ab63-f5ab-4813-bf0d-472ac4c41020)

<img width="800" alt="Empathy Map Naylin Añez" src="https://github.com/user-attachments/assets/cdf6ab63-f5ab-4813-bf0d-472ac4c41020" />

</details>

---

# 6. Business Questions

| # | Business Question | Type |
|---|---|---|
| **1** | Is the average content search response time below our target of 500ms across all supported devices? | Type 1 |
| **2** | What is the average time required to load the unified content library, and how does it vary across supported devices? | Type 1 |
| **3** | Which content categories are most frequently saved by users across TikTok, Instagram, and YouTube? | Type 2 |
| **4** | What percentage of saved items are reopened by users within 7 days of saving them? | Type 2 |
| **5** | How many of the saved items are filed into the automatically suggested folder vs. a user created or manually selected folder? | Type 2 |
| **6** | How many items does the average user save each week, and how many of those are never put in any folder or tagged? | Type 2 |
| **7** | How does organizing saved content with folders or tags affect the likelihood that users retrieve and interact with that content later? | Type 3 |
| **8** | Are users manually creating folders and moving saved content into them frequently enough to justify building an AI-powered auto-organization feature? | Type 3 |
| **9** | Is there a relationship between the source platform of saved content (TikTok, Instagram, YouTube) and the likelihood that a user reopens it? | Type 3 |
| **10** | How frequently do users use folders and tags when saving content, and how does their usage affect subsequent content retrieval? | Type 3 |
| **11** | Based on a user's saving and organizing behavior during their first two weeks, can we predict which users will abandon the app due to unorganized content accumulation? | Type 4 |
| **12** | Which aggregated content categories and source-platform trends could be valuable to external content providers based on users' saving and retrieval behavior? | Type 4 |
| **13** | How does users' organization behavior influence content retrieval, and which organization features should be prioritized to improve both user engagement and long-term retention? | Type5 |
| **14** | How does search response time across different devices affect users' ability to retrieve and reopen previously saved content? | Type 5 |
---

# 7. VD Map

<details>
  <summary><b>View VD Map — Data Sources per Business Question</b></summary>

<br>

[**View VD Map in full resolution**](https://github.com/MovilesS1G17/Deliverables/blob/main/Sprint%201/MS2/VD-MAP.jpg)

<img width="900" alt="VD Map - Data Sources per Business Question" src="https://github.com/MovilesS1G17/Deliverables/blob/main/Sprint%201/MS2/VD-MAP.jpg" />

</details>

---

# 8. Functional Scenarios

| # | User Action | System Response | Execution Context |
|---|---|---|---|
| 1 | Natalia pastes a Pinterest link into the Save Content screen | The app pulls in the title, thumbnail, and source platform on its own | User has an internet connection and is logged in |
| 2 | Natalia picks "Recipes" as the folder before saving | The item gets tagged with that folder and a "Saved to your library" screen confirms it | User already has at least one folder created |
| 3 | Sakura saves a TikTok video without picking a folder | The item lands under "Unorganized" by default | User taps "Save without organizing" |
| 4 | Sakura opens the Search tab and types "recipe" | Results come back from TikTok, Instagram, and YouTube saves, all in one list | User has saved content from at least two different platforms |
| 5 | Natalia opens a saved YouTube tutorial from his library | An "Open Original" button appears, linking back to the source video | The source app or browser is installed on the device |
| 6 | Sakura tries to save a link he already saved before | The app catches the match and warns: "This looks similar to something you already saved" | Duplicate detection is turned on |
| 7 | Natalia adds tags like "pasta" and "dinner" while saving | Those tags get stored and become searchable later | User is on the Save Content screen |
| 8 | A user swipes left on a saved item in their library | Quick actions show up: Edit, Move Folder, Delete | User is browsing their saved content library |
| 9 | Gustavo, the analytics persona, opens the admin dashboard | Usage metrics show up: percent of content organized, most-used folders, search frequency | User has admin-level access |
| 10 | Sakura hasn't opened a saved item in 30 days | The app resurfaces it with a notification: "You saved this a month ago, still relevant?" | The reminder feature is on and the item has sat untouched for 30+ days |

---

# 9. Quality Scenarios

## 9.1 Quality Scenario 1: Fast Search Results

| Field | Description |
|---|---|
| **Quality Attribute** | Performance |
| **App Status and Context** | The user is logged in and has a library containing up to 5,000 saved items. |
| **Changes in the Context** | The user searches for a keyword such as “recipe.” |
| **System Reaction** | The application displays the first relevant search results in no more than 2 seconds under a stable internet connection. |

---

## 9.2 Quality Scenario 2: Offline Library Access

| Field | Description |
|---|---|
| **Quality Attribute** | Availability |
| **App Status and Context** | The user has recently saved and opened content that is stored in the local cache. |
| **Changes in the Context** | The device loses its internet connection. |
| **System Reaction** | The application allows the user to browse cached items, folders, tags, thumbnails, and saved metadata without crashing, while clearly indicating that unavailable items require a connection. |

---

## 9.3 Quality Scenario 3: Reliable Content Saving

| Field | Description |
|---|---|
| **Quality Attribute** | Reliability |
| **App Status and Context** | The user is logged in and opens the native Share Sheet from TikTok, Instagram, or YouTube. |
| **Changes in the Context** | The user selects the application and confirms that they want to save shared content. |
| **System Reaction** | The application saves the link, source platform, thumbnail, and available metadata exactly once, then confirms the operation within 3 seconds. |

---

## 9.4 Quality Scenario 4: Clear Saving Feedback

| Field | Description |
|---|---|
| **Quality Attribute** | Usability |
| **App Status and Context** | The user is saving content through the Share Sheet. |
| **Changes in the Context** | The saving process succeeds or fails. |
| **System Reaction** | The application provides an understandable confirmation or error message, indicating whether the content was saved, the selected folder, and the next action the user can take. |

---

## 9.5 Quality Scenario 5: Duplicate Prevention

| Field | Description |
|---|---|
| **Quality Attribute** | Data Integrity |
| **App Status and Context** | The user’s library already contains a saved item with the same link or highly similar metadata. |
| **Changes in the Context** | The user attempts to save the same content again. |
| **System Reaction** | The application detects the possible duplicate before creating a new entry and presents the existing item or asks the user whether they want to keep another copy. |

---

## 9.6 Quality Scenario 6: Privacy of Saved Content

| Field | Description |
|---|---|
| **Quality Attribute** | Privacy |
| **App Status and Context** | The user has content stored in their personal library, including folders, tags, search history, and optional location data. |
| **Changes in the Context** | Another user attempts to access the library without authentication. |
| **System Reaction** | The application blocks access to private library information and requires the authenticated account owner to log in before displaying saved content. |

---

## 9.7 Quality Scenario 7: Secure Location Permission

| Field | Description |
|---|---|
| **Quality Attribute** | Security and Privacy |
| **App Status and Context** | The user chooses to attach a location to a saved item. |
| **Changes in the Context** | The application requests access to the device location. |
| **System Reaction** | The application explains why location access is needed, requests permission through the operating system, and continues saving the item normally if permission is denied. |

---

## 9.8 Quality Scenario 8: Graceful Recovery from Connection Failure

| Field | Description |
|---|---|
| **Quality Attribute** | Fault Tolerance |
| **App Status and Context** | The user is saving a link while connected to an unstable mobile network. |
| **Changes in the Context** | The network connection fails before metadata can be retrieved from the source platform. |
| **System Reaction** | The application preserves the shared link locally, informs the user that metadata will be completed later, and retries synchronization automatically when connectivity returns. |

---

## 9.9 Quality Scenario 9: Accessible Navigation

| Field | Description |
|---|---|
| **Quality Attribute** | Accessibility |
| **App Status and Context** | A user navigates the application using screen-reader tools, larger text settings, or high-contrast mode. |
| **Changes in the Context** | The user opens the library, searches for content, or uses folders and tags. |
| **System Reaction** | The application exposes meaningful labels for interactive elements, supports scalable text without hiding content, and maintains sufficient visual contrast for primary actions and information. |

---

## 9.10 Quality Scenario 10: Scalable Library Organization

| Field | Description |
|---|---|
| **Quality Attribute** | Scalability |
| **App Status and Context** | The user has accumulated thousands of saved items distributed across folders, tags, and source platforms. |
| **Changes in the Context** | The user filters the library by platform, folder, or tag. |
| **System Reaction** | The application applies the selected filters and displays the corresponding content without freezing or causing noticeable delays longer than 2 seconds. |


---

# 10. Design Process and Decision Traceability

## 10.1 Initial Problem Exploration — MS2

During MS2, each team member explored a different potential problem.

| Member | Problem |
| :--- | :--- |
| **Enrique Gomez** | Carpooling |
| **Alejandro Abril** | SMS Scams / Smishing |
| **David Caro** | Content Centralization |
| **Gustavo Candela** | Parking Lot |
| **Alejandro Charry** | University Gastronomic Offer |

---

## 10.2 Interview Research

### Enrique Gomez — Carpooling

**Interviewee:** Juan

The interview identified four main insights:

- Juan relies on TransMilenio and leaves his house at least 50 minutes early to arrive on time.
- He has never formally used carpooling applications but has accepted rides from trusted classmates.
- When using Uber or DiDi, he relies heavily on driver ratings as a proxy for trust.
- He would consider using a university carpooling application authenticated through institutional email, but logistical efficiency and coordination would remain important concerns.

---

### Alejandro Abril — SMS Scams / Smishing

**Interviewee:** Julián

The interview identified four main insights:

- Julián frequently receives SMS messages pretending to be delivery companies and asking him to make payments through suspicious links.
- He identifies fraudulent messages by inspecting URLs and other suspicious characteristics.
- His father previously entered credentials into a fraudulent website, requiring the family to change multiple passwords.
- Julián currently avoids SMS messages from unknown numbers and expressed interest in a tool capable of verifying senders and filtering deceptive messages.

---

### David Caro — Content Centralization

**Interviewee:** Sakura Oquendo

The interview identified four main insights:

- Sakura saves useful short-form content without organizing it.
- She sometimes sends content through WhatsApp because retrieving it later from a conversation can be easier than searching through favorites.
- She has spent approximately 10 minutes trying to retrieve previously saved content before giving up.
- She currently does not use folders or categories but expressed interest in organizing content using them.

---

### Gustavo Candela — Parking Lot

**Interviewee:** Gabriel Bohorquez

The interview identified four main insights:

- Real-time parking information is important for making decisions before arriving at campus.
- Security strongly influences which parking lots Gabriel considers acceptable.
- Peak hours between approximately 8:00 AM and 10:00 AM create significant parking demand.
- Gabriel believes reservation systems should include penalties for users who reserve parking spaces and fail to use them.

---

### Alejandro Charry — University Gastronomic Offer

The interview identified four main insights:

- The student usually chooses familiar restaurants instead of exploring new options.
- The student believes there are several gastronomic options but is unaware of many of them.
- Reviews, recommendations, and prices strongly influence the decision to try a new restaurant.
- The student expressed interest in an application providing personalized food recommendations and student reviews.

---

## 10.3 What, How, Why, Who Methodology

During MS2, the team analyzed the interviews using the **What, How, Why, Who** methodology.

This analysis was performed for the five initially explored problems:

- Carpooling.
- SMS Scams / Smishing.
- Content Centralization.
- Parking Lot.
- University Gastronomic Offer.

---

## 10.4 Brainstorming Process — MS2

The brainstorming process was conducted using Miro.

[**Open the Brainstorming Board in Miro**](https://miro.com/welcomeonboard/YkhtRDFPQUpmRm8ycENmMTg1Tk54Q2wvcUpOREh0dmFnK0NkTS80NVBtUTYzOUp1RmF0RUZFYjAwMU0zdHBUbWZLNWZObUc5QU5hakF1RHZnVDlBVnhSaGt0RUhYTEJ1Y3ppNVZsRlM0WmVRdjI5NnhMR2pwcnZoRi9NVXNyWWhQdGo1ZEV3bUdPQWRZUHQzSGl6V2NBPT0hdjE=?share_link_id=335260686882)

---

## 10.5 Divergence — MS3

To determine the problem to work on, the team used a divergence and convergence process.

The brainstorming process used the **"Yes, and..."** method to encourage the generation of different ideas.

[**View full-resolution divergence image**](https://github.com/user-attachments/assets/c72a2640-98a8-46a8-b562-14ae62f44449)

<img width="900" alt="Brainstorming Divergence" src="https://github.com/user-attachments/assets/c72a2640-98a8-46a8-b562-14ae62f44449" />

### Key Insights

- Multiple problem areas were explored.
- Ideas included fraud detection and file centralization repositories.
- Ideas were free-flowing and unrestricted during the initial phase.

---

## 10.6 Convergence — MS3

The team organized the generated ideas into categories according to their impact and viability.

The categories used during the process included:

- Sensible.
- Delightful.
- Darling.
- Long shot.

Each member was allowed three votes using post-it voting.

The concepts receiving the most votes were selected for further development.

[**View full-resolution convergence image**](https://github.com/user-attachments/assets/2dc41f42-041f-49e6-b620-7b47a29efdf7)

<img width="900" alt="Brainstorming Convergence" src="https://github.com/user-attachments/assets/2dc41f42-041f-49e6-b620-7b47a29efdf7" />

---

## 10.7 Final Decision



---

## 10.8 Smart Features Brainstorming

A new brainstorming session was conducted with an emphasis on smart features.

[**View full-resolution Smart Features image**](https://github.com/user-attachments/assets/8e7fd5cb-637a-4a0e-99aa-5f77b6a4a1c9)

<img width="900" alt="Smart Features Brainstorming" src="https://github.com/user-attachments/assets/8e7fd5cb-637a-4a0e-99aa-5f77b6a4a1c9" />

### Important Smart Features

- AI-powered search that reads the content inside files.
- Automatic event-based grouping and tagging.
- Detection of duplicates and recommendations for storage cleaning.
- Any app's share menu allows one-tap saving.

---

# 11. Journey Map Evidence

## 11.1 Parking Lot — Gustavo Candela

**Title:** Gabriel Bohorquez Parking Journey

[**View Journey Map**](https://drive.google.com/file/d/1qgdixtSuxnu7H-Q5HcqaD_AGMj1A68jF/view?usp=sharing)

### Journey

1. **Planning the Trip** — Waking up and realizing he has an 8:00 AM class.
2. **Driving to Campus** — 30–40 minute drive without parking information.
3. **Arriving at SD** — Reaches the lot at approximately 7:15 AM.
4. **Searching for a Spot** — Queues or explores alternatives.
5. **Parking & Walking** — Finally parks and walks to class.
6. **Reflection** — Remains frustrated about the experience.

### Key Metrics

| Metric | Observation |
|---|---|
| Wait time | 10–40 minutes |
| On-time arrival rate | 30% |
| Stress level | High → Higher → Peak → Relief → Frustration |
| Information gap | 100% until arrival |

### Opportunities Identified

- Real-time parking availability.
- Reserved spot confirmation.
- Alternative parking lot security ratings.
- Campus wayfinding.
- Reservation application.

---

## 11.2 Content Centralization — David Caro

**Title:** Sakura Oquendo Content Centralization Journey

[**View Journey Map**](https://canva.link/4d1hgjqyz3g3dbv)

### Journey

1. **Discover** — Scrolls TikTok/Instagram and saves useful short-form content without sorting it.
2. **Consider** — Saves to favorites or sends the content through WhatsApp.
3. **Decide** — Weeks later, searches through unsorted favorites and may give up after approximately 10 minutes.
4. **Use** — When retrieval succeeds, she uses the content.
5. **Retain** — Expresses interest in a product capable of centralizing content from multiple platforms.

### Key Metrics

| Metric | Observation |
|---|---|
| Daily social media consumption | Approximately 5–6 hours |
| Search time before giving up | Approximately 10 minutes |
| Platforms with saved content | TikTok and Instagram |
| Organization method | None / 0% categorization |
| Interest in centralized organization | Positive |

### Opportunities Identified

- Tagging and categorization when saving.
- Cross-platform search.
- Centralized content library.
- Folder system organized by topic.
- Reduce the save-search-fail-resave cycle.

---

# 12. Prototype

| Resource | Link |
|---|---|
| **Interactive Prototype** | [Click here to try the prototype](https://stitch.withgoogle.com/projects/1851155036131834887) |
| **Prototype Video** | [Click here to watch the prototype video](https://youtu.be/thEvnGfLM-k) |

---

# 13. Interview Evidence

## 13.1 Unified Podcast

[**Click here to listen to the Unified Podcast**](https://github.com/MovilesS1G17/Deliverables/raw/refs/heads/main/Sprint%201/MS2/Podcast%20Interviews.mp3)

<audio controls>
  <source src="https://github.com/MovilesS1G17/Deliverables/raw/refs/heads/main/Sprint%201/MS2/Podcast%20Interviews.mp3" type="audio/mpeg">
</audio>

---

## 13.2 Individual Interviews

| Member | Role | Complete Interview |
|---|---|---|
| **Enrique Gomez** | Student | [Link to Interview](https://drive.google.com/drive/folders/1AAytljEUNYAk3FFo9I34O2Z-z_tUPJZW?usp=drive_link) |
| **Alejandro Abril** | Student | [Link to Interview](https://drive.google.com/drive/folders/1eE5CxWN4tBIyltftux8Yypof8b12TZtN?usp=drive_link) |
| **David Caro** | Student | [Link to Interview](https://drive.google.com/file/d/1D7QkmC9oi-il82pchPq13MBdtkNc2usT/view?usp=sharing) |
| **Gustavo Candela** | Student | [Link to Interview](https://drive.google.com/file/d/10SdZiZz4Lf6NTQbQ0ZHJpc7TPrqXxQY5/view?usp=sharing) |
| **Alejandro Charry** | Student | [Link to Interview](https://github.com/MovilesS1G17/Deliverables/raw/refs/heads/main/Sprint%201/MS2/Interview_Alejandro_Charry.mp3) |

---

# 14. Repository Collaboration

The team used GitHub to coordinate, document, and track the work completed during Sprint 1. Since this sprint focused on documentation and visual artifacts, collaboration was mainly managed through GitHub Issues, the Deliverables Wiki, GitHub Projects, and the Sprint 1 milestone.

## 14.1 Issues

The Deliverables repository contains 29 completed issues related to the Sprint 1 artifacts, including research, PAS, Context Canvas, personas, empathy maps, VD Map, prototype, interviews, and Wiki documentation.

Each issue identifies a specific task and its responsible contributor. Issues were closed after the corresponding artifact was published or completed.

[View GitHub Issues](https://github.com/MovilesS1G17/Deliverables/issues)

## 14.2 Pull Requests

Sprint 1 focused on documentation and visual artifacts published in the GitHub Wiki. Therefore, the team did not use pull requests for the completed Wiki changes.

For future changes in the Backend, Swift and Kotlin repositories, the team will create pull requests linked to their corresponding issues. Each pull request will be reviewed by at least one team member before being merged.

## 14.3 Project / Kanban Board

The team uses the organization-level GitHub Project **Content Centralization Project** to centralize tasks from the Deliverables, Backend, Swift and Kotlin repositories.

The Kanban board organizes work using the following workflow:

- **Backlog:** Tasks that have not been prioritized.
- **Ready:** Tasks available to be assigned.
- **In progress:** Tasks currently being completed.
- **In review:** Completed work awaiting review.
- **Done:** Reviewed and completed tasks.

Completed Sprint 1 issues are registered in the board under the **Done** status. Pending work is assigned to team members and tracked through the remaining workflow stages.

[View Content Centralization Project](https://github.com/orgs/MovilesS1G17/projects/1)

## 14.4 Milestones

The team uses the **Sprint 1** milestone in the Deliverables repository to group the issues and artifacts associated with this deliverable.

The milestone includes completed work and remaining tasks, such as final documentation updates, scenario validation, the ethics video, and final consistency checks.

[View Sprint 1 Milestone](https://github.com/MovilesS1G17/Deliverables/milestone/1)

## 14.5 Reviews and Approvals

Before closing an issue, the team verifies that the related artifact is complete, readable, consistent with the selected problem and proposed solution, and correctly published in the Wiki.

When review feedback is needed, it is recorded in the corresponding GitHub Issue. The responsible team member addresses the feedback before the issue is closed.

## 14.6 Evidence of Contributions

The team maintains evidence of collaboration through:

- Assigned GitHub Issues and their activity history.
- Closed issues that document completed Sprint 1 tasks.
- The Deliverables Wiki revision history.
- The organization-level Kanban board.
- The Sprint 1 milestone.
- Comments and review feedback recorded in GitHub Issues.


---

# 15. Ethics Video



---

# 16. Previous Micro-Sprints

| Micro-Sprint | Focus | Link |
|---|---|---|
| **MS2** | Design Thinking Process Practice | [[MS2: Design Thinking Process Practice]] |
| **MS3** | Defining a Solution: Problem, Solution, Empathy Maps and Personas | [[MS3 Defining a solution: problem, solution, empathy maps, and personas]] |
| **MS4** | Integrating Analytics | [[MS4: Integrating Analytics]] |

---

# Sprint 1 Final Checklist

| Requirement | Status |
|---|---|
| Selected Problem | ✅ |
| Proposed Solution | ✅ |
| Revenue Model |  |
| Value Proposition |  |
| 10 PAS | ✅ |
| Context Canvas | ✅ |
| 2 Prospective Personas | ✅ |
| Analytics Persona | ✅ |
| At least 4 Empathy Maps | ✅ |
| 14 Business Questions |  |
| VD Map | ⚠️ Existing version |
| 10 Functional Scenarios |  |
| 10 Quality Scenarios |  |
| Journey Map Evidence | ✅ |
| Prototype | ✅ |
| Prototype Video | ✅ |
| Interview Evidence | ✅ |
| GitHub Issues | ✅ |
| MS3 consistency |  |
| Ethics Video |  |
| Project / Kanban |  |
| Milestone |  |
| Pull Request / Review Evidence |  |
| Squash and Merge Evidence |  |