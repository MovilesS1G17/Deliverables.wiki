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

People save valuable content such as videos, reels, posts, shorts, tutorials, recipes, recommendations, and other useful information across different social media platforms.

However, over time, this content becomes fragmented across different locations such as:

- TikTok favorites.
- Instagram saved posts.
- YouTube playlists.
- Screenshots.
- Notes.
- WhatsApp conversations.
- Other applications.

As users accumulate more saved content, retrieving a specific item becomes increasingly difficult. Users may remember what they saved but not the platform, folder, creator, title, or exact keywords associated with it.

This creates a recurring cycle in which users spend time searching through different applications, fail to find the original content, search for similar information again, and sometimes save duplicate content.

Our interviews confirmed that this problem can lead users to spend several minutes searching for something they know they previously saved and eventually give up.

---

## 1.2 Proposed Solution

Our solution is **Content Centralization**, a mobile application that allows users to save, organize, and retrieve content from different social media platforms such as TikTok, Instagram, and YouTube Shorts in a single unified library.

### How it works

When users find something they want to keep, they can save it directly into Content Centralization using their phone's native **Share Sheet**.

This avoids:

- Copying and pasting links manually.
- Taking unnecessary screenshots.
- Sending content to themselves through messaging applications.
- Searching separately through multiple social networks.

The application automatically identifies the source platform and stores basic metadata associated with the content.

At the moment of saving, users can optionally:

- Select a folder.
- Add tags.
- Accept an automatically suggested folder.
- Save immediately and organize the content later.

Once saved, all content becomes available through a **single searchable library**.

Users can search and filter their content using:

- Keywords.
- Platform.
- Folder.
- Tags.
- Content category.
- Creator or source metadata.

The application also supports local caching of recently accessed content, allowing users to browse part of their library even when connectivity is temporarily unavailable.

For content related to physical places, users may optionally associate location information with the saved item.

Ultimately, Content Centralization transforms the current **"save now, find never"** behavior into an organized and searchable personal content library without requiring users to significantly change their existing social media habits.

---

## 1.3 Revenue Model

Content Centralization follows a **Freemium subscription model**.

The objective is to allow users to experience the core value of the application for free while offering advanced organization and intelligent retrieval features through a premium subscription.

### Free Plan

The free version provides access to the essential functionality:

- Save content through the native Share Sheet.
- Create folders.
- Add manual tags.
- Search saved content.
- Filter by source platform.
- Access the centralized library.
- Limited saved-content capacity.
- Basic local caching.

### Premium Plan

The premium version can provide advanced functionality such as:

- AI-powered semantic search.
- Automatic tagging.
- Automatic folder suggestions.
- Duplicate-content detection.
- Advanced content organization.
- Larger storage capacity.
- Advanced metadata extraction.
- Saved-content snapshots.
- Intelligent reminders for forgotten content.
- Advanced filters and personalization.

The premium subscription provides additional convenience and intelligent organization for users with larger libraries or more intensive content-saving habits.

---

## 1.4 Value Proposition

**Save from anywhere. Find everything in one place.**

Content Centralization provides users with a single organized and searchable space for content saved across multiple social media platforms.

Instead of requiring users to remember whether a video, recipe, tutorial, recommendation, or post was originally saved on TikTok, Instagram, YouTube, WhatsApp, or another application, the system centralizes the information and makes it retrievable through one search experience.

### Main User Benefits

- Reduce the time required to retrieve saved content.
- Eliminate the need to search independently across multiple platforms.
- Reduce duplicate saves.
- Improve organization through folders and tags.
- Allow users to retrieve content even when they do not remember its original platform.
- Minimize friction during the saving process.
- Increase the probability that useful saved content is actually revisited.
- Preserve basic information about content even when the original publication becomes unavailable.

---

# 2. Problems, Alternatives and Solutions — PAS

The following PAS were developed from the problems identified during the interview, research, and design processes.

| # | Problem | Alternatives | Solution |
|---|---|---|---|
| **1** | Users accumulate saved content across social media platforms without organizing it, making useful content difficult to retrieve later. | 1. Organize content manually inside each social media app. 2. Send important posts through WhatsApp. 3. Save links in Notes or bookmarks. 4. Search for the content again when needed. | A centralized mobile library that lets users save content through the native Share Sheet and organize it using folders and tags. |
| **2** | Users cannot efficiently find previously saved content because it is fragmented across different platforms and there is no unified search mechanism. | 1. Search separately in TikTok, Instagram, and YouTube. 2. Search WhatsApp conversations using keywords. 3. Maintain manual lists of saved links. 4. Search again for similar content. | A cross-platform search system that allows users to retrieve centralized saved content using keywords, tags, folders, and source-platform filters. |
| **3** | Users lose track of which platform they originally saved content from, making it harder to revisit the original source. | 1. Screenshot everything as a backup. 2. Write the source manually in a Notes application. 3. Rely on memory. | Automatically tag each saved item with its source platform and maintain a direct link to the original publication. |
| **4** | Users abandon organizing their saved content because creating folders or categories feels tedious while browsing social media. | 1. Organize everything later. 2. Use one miscellaneous folder. 3. Skip organization completely. | Automatically suggest a folder based on the type of content detected, allowing organization with one tap. |
| **5** | Users save content they never revisit, cluttering their library and making valuable content more difficult to find. | 1. Periodically delete content manually. 2. Allow saved content to accumulate indefinitely. 3. Use native archive features. 4. Randomly remove old saves. | Periodically surface old or unopened content and allow users to archive, delete, or reorganize several items efficiently. |
| **6** | Users hesitate to save content because changing applications or manually organizing content interrupts their browsing experience. | 1. Save content and organize later. 2. Try to remember the content. 3. Use the platform's native Save or Like function. 4. Take screenshots. | Enable one-tap saving through the native Share Sheet without requiring users to leave the application they are browsing. |
| **7** | Users save content intending to revisit it, but much of it is forgotten once it leaves their screen. | 1. Browse saved items manually. 2. Create external reminders. 3. Save the same content again. 4. Accept that some content will never be revisited. | Provide a **Not Yet Viewed** category and optional reminders for content that has remained unopened for a defined period. |
| **8** | When an original publication is deleted, privatized, or otherwise becomes unavailable, users may lose all useful information about what they saved. | 1. Screenshot the publication. 2. Download the media manually. 3. Copy important information into Notes. 4. Search for similar content again. | Store a basic snapshot containing the thumbnail, title, caption, source, and relevant metadata associated with the saved item. |
| **9** | Users often save duplicate or highly similar content across different platforms, unnecessarily increasing library clutter. | 1. Keep every duplicate. 2. Compare content manually. 3. Save content only from one platform. 4. Ignore duplication. | Automatically identify duplicate or highly similar items and group them while maintaining their different original sources. |
| **10** | Users may remember the meaning or topic of saved content without remembering its exact title, creator, platform, or folder. | 1. Try different keywords. 2. Search independently on every social media platform. 3. Browse folders manually. 4. Search the web again. | Provide smart search using descriptions, topics, creators, tags, platform metadata, and other available information. |

---

# 3. Context Canvas

The Context Canvas summarizes the environment surrounding Content Centralization, including its users, application features, contextual variables, backend services, and relevant constraints.

<details>
  <summary><b>View Context Canvas — Content Centralization</b></summary>

<br>

[**Full resolution image**](https://canva.link/eu54kxczga8z5ia)

<img width="900" alt="Content Centralization Context Canvas" src="https://github.com/user-attachments/assets/0dfae5b7-2c84-45e6-89b8-89a9aad48cb6" />

> **Want to view the Context Canvas in better resolution?**  
> [Click here to view the full-resolution image.](https://canva.link/eu54kxczga8z5ia)

</details>

---

# 4. Personas

The personas represent prospective users of Content Centralization and the Analytics Persona responsible for using the information generated by the application to support product decisions.

## 4.1 Prospective Persona — Natalia Quiroga

<details>
  <summary><b>View Persona: Natalia Quiroga</b></summary>

<br>

**Full resolution / Editable version:**  
[View in Google Drive](https://drive.google.com/file/d/1TcuUqSkdEZxgdGedw5p07NgMG3I_x85e/view?usp=sharing)

<img width="900" alt="Persona Natalia Quiroga" src="https://github.com/user-attachments/assets/db143177-6d4a-47c4-826a-ad9c57b9d5c6" />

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

## 4.3 Analytics Persona — Product Analyst

<details>
  <summary><b>View Analytics Persona: Gustavo Candela — Product Analyst</b></summary>

<br>

**Full resolution / Editable version:**  
[View in Google Drive](https://drive.google.com/file/d/1_c6RAIGt6tctu2w53w_TxxmdZgMVLCCH/view?usp=sharing)

<img width="900" alt="Analytics Persona Gustavo Candela Product Analyst" src="https://github.com/user-attachments/assets/55d801e8-10ea-4492-8c70-ad98a7677bee" />

</details>

---

# 5. Empathy Maps

The following Empathy Maps describe relevant user behaviors and perspectives identified during the research process.

They capture what users **Think, See, Feel, and Do** in relation to the problems explored by the team.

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

## 5.4 Juan Manuel Ramírez

<details>
  <summary><b>View Empathy Map — Juan Manuel Ramírez</b></summary>

<br>

[**Full resolution image**](https://github.com/user-attachments/assets/329149c5-17a8-425a-a805-2026528e6e74)

<img width="723" alt="Empathy Map Juan Manuel Ramirez" src="https://github.com/user-attachments/assets/329149c5-17a8-425a-a805-2026528e6e74" />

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

The Business Questions define the information that the Analytics Persona may use to understand user behavior, evaluate the application's performance, and support product decisions.

| # | Business Question | Type |
|---|---|---|
| **1** | Is the average content search response time below our target of 500 ms across all supported devices? | Type 1 |
| **2** | Is the percentage of successfully completed content-saving operations above 95%? | Type 1 |
| **3** | Which content categories are most frequently saved by users across TikTok, Instagram, and YouTube? | Type 2 |
| **4** | What percentage of saved items are reopened by users within 7 days of saving them? | Type 2 |
| **5** | How many saved items are filed into an automatically suggested folder versus a user-created or manually selected folder? | Type 2 |
| **6** | How many items does the average user save each week, and how many remain without any folder or tag? | Type 2 |
| **7** | How does organizing saved content with folders or tags affect the likelihood that users retrieve and interact with that content later? | Type 3 |
| **8** | Are users who frequently organize their content more likely to continue using the application than users who leave most of their library unorganized? | Type 3 |
| **9** | Is there a relationship between the source platform of saved content — TikTok, Instagram, or YouTube — and the likelihood that users reopen it? | Type 3 |
| **10** | How does search response time affect whether users successfully find and reopen previously saved content? | Type 3 |
| **11** | Based on a user's saving and organizing behavior during their first two weeks, can we predict which users are likely to abandon the application? | Type 4 |
| **12** | Based on previous content-saving and reopening behavior, can we predict which saved items are most likely to be useful to a user again? | Type 4 |
| **13** | Which users should receive a reminder about forgotten saved content in order to maximize the probability that they reopen it? | Type 5 |
| **14** | Which organization strategy — automatic folder suggestion, tags, or manual folders — should be recommended to each user to improve future content retrieval? | Type 5 |

### Business Question Distribution

| Type | Number of Questions |
|---|---:|
| Type 1 | 2 |
| Type 2 | 4 |
| Type 3 | 4 |
| Type 4 | 2 |
| Type 5 | 2 |
| **Total** | **14** |

---

# 7. VD Map

The VD Map connects the Business Questions with the information required to answer them and the data sources from which that information can be obtained.

The data represented in the VD Map comes from information generated by Content Centralization or from data that can reasonably be obtained through the application's operation.

<details>
  <summary><b>View VD Map — Data Sources per Business Question</b></summary>

<br>

[**View full-resolution VD Map**](https://github.com/MovilesS1G17/Deliverables/blob/main/Sprint%201/MS2/VD-MAP.jpg)

<img width="1100" alt="Content Centralization VD Map" src="https://github.com/MovilesS1G17/Deliverables/blob/main/Sprint%201/MS2/VD-MAP.jpg?raw=true" />

</details>

> **Important:** The VD Map must be updated so that its final version contains all **14 Business Questions** listed above.

---

# 8. Functional Scenarios

Functional scenarios describe a user action, the response provided by Content Centralization, and the execution context in which the interaction occurs.

## 8.1 Save Content Using Share Sheet

| Element | Description |
|---|---|
| **User Action** | The user finds useful content on TikTok, Instagram, or YouTube and selects Content Centralization from the phone's native Share Sheet. |
| **System Response** | The application receives the shared link, detects its source platform, retrieves available metadata, and presents the option to save the item. |
| **Execution Context** | The user is browsing another application and has an active internet connection. |

---

## 8.2 Save Content Without Organizing It

| Element | Description |
|---|---|
| **User Action** | The user shares content with Content Centralization and selects Save without choosing a folder or tags. |
| **System Response** | The application stores the item in the centralized library and marks it as unorganized so it can be classified later. |
| **Execution Context** | The user wants to save content quickly without interrupting the current browsing experience. |

---

## 8.3 Organize Content Into a Folder

| Element | Description |
|---|---|
| **User Action** | The user selects a saved item and assigns it to an existing folder such as Recipes, University, Fitness, or Travel. |
| **System Response** | The system updates the item's folder and makes it available through that folder's view and filters. |
| **Execution Context** | The user is browsing their centralized library. |

---

## 8.4 Create a New Folder

| Element | Description |
|---|---|
| **User Action** | The user chooses to create a new folder while organizing saved content. |
| **System Response** | The application creates the folder and allows the current and future saved items to be assigned to it. |
| **Execution Context** | The user cannot find an existing category that represents the content they want to organize. |

---

## 8.5 Search Saved Content

| Element | Description |
|---|---|
| **User Action** | The user enters keywords describing content they remember saving. |
| **System Response** | The system searches titles, captions, tags, folders, platform information, creators, and available metadata and displays relevant results. |
| **Execution Context** | The user remembers the content but may not remember where or when it was saved. |

---

## 8.6 Filter Content by Platform

| Element | Description |
|---|---|
| **User Action** | The user selects TikTok, Instagram, or YouTube from the platform filters. |
| **System Response** | The library displays only items originally saved from the selected platform. |
| **Execution Context** | The user remembers the original platform and wants to reduce the number of results. |

---

## 8.7 Open the Original Publication

| Element | Description |
|---|---|
| **User Action** | The user selects the original-source option from a saved item. |
| **System Response** | The application opens the corresponding publication in the original social media platform or browser. |
| **Execution Context** | The original publication is still publicly available and the device has internet connectivity. |

---

## 8.8 Access Cached Content Without Internet

| Element | Description |
|---|---|
| **User Action** | The user opens their saved library while the device temporarily has no internet connection. |
| **System Response** | The application displays locally cached metadata and recently accessed items and indicates which online functionality is temporarily unavailable. |
| **Execution Context** | The device has lost connectivity after previously synchronizing content. |

---

## 8.9 Detect Duplicate Content

| Element | Description |
|---|---|
| **User Action** | The user attempts to save content that is identical or highly similar to something already stored in their library. |
| **System Response** | The application identifies the possible duplicate and allows the user to keep both sources or group them into the existing saved item. |
| **Execution Context** | Similar content has been previously saved from the same or a different platform. |

---

## 8.10 Use an Automatically Suggested Folder

| Element | Description |
|---|---|
| **User Action** | The user saves new content and receives an automatically generated folder suggestion. |
| **System Response** | The system presents the suggested folder and allows the user to accept it, select another folder, or save without organization. |
| **Execution Context** | Enough metadata is available to infer the probable category of the saved content. |

---

# 9. Quality Scenarios

## 9.1 Search Response Time

| Element | Description |
|---|---|
| **Scenario Name** | Fast Content Search |
| **Quality Attribute** | Performance |
| **App Status and Context** | The application is running normally and the user has a large saved-content library. |
| **Change in Context** | The user performs a search using keywords. |
| **System Reaction** | The application should return the first relevant search results within the defined performance target of approximately 500 ms under normal operating conditions. |

---

## 9.2 Internet Connection Loss

| Element | Description |
|---|---|
| **Scenario Name** | Connectivity Loss |
| **Quality Attribute** | Availability / Reliability |
| **App Status and Context** | The user is browsing their synchronized content library with an active connection. |
| **Change in Context** | Internet connectivity becomes unavailable. |
| **System Reaction** | The application continues displaying locally cached content and clearly indicates which actions require connectivity. |

---

## 9.3 Connectivity Recovery

| Element | Description |
|---|---|
| **Scenario Name** | Automatic Synchronization After Connectivity Recovery |
| **Quality Attribute** | Reliability |
| **App Status and Context** | The user performed supported offline operations while connectivity was unavailable. |
| **Change in Context** | Internet connectivity becomes available again. |
| **System Reaction** | The application synchronizes pending information with backend services without requiring the user to repeat previously completed actions. |

---

## 9.4 Large Content Library

| Element | Description |
|---|---|
| **Scenario Name** | Large Library Performance |
| **Quality Attribute** | Performance / Scalability |
| **App Status and Context** | The user has accumulated a large number of saved items. |
| **Change in Context** | The user opens the library, applies filters, or performs a search. |
| **System Reaction** | The application should remain responsive and load content incrementally rather than blocking the interface while processing the entire library. |

---

## 9.5 Original Content Becomes Unavailable

| Element | Description |
|---|---|
| **Scenario Name** | Original Post Unavailable |
| **Quality Attribute** | Reliability |
| **App Status and Context** | A previously saved item references an external social media publication. |
| **Change in Context** | The original publication is deleted, privatized, or becomes unavailable. |
| **System Reaction** | The application maintains the locally stored metadata or snapshot and informs the user that the original source can no longer be accessed. |

---

## 9.6 Backend Service Failure

| Element | Description |
|---|---|
| **Scenario Name** | Temporary Backend Failure |
| **Quality Attribute** | Availability |
| **App Status and Context** | The mobile application is available but one or more backend services temporarily stop responding. |
| **Change in Context** | A request to the backend fails or exceeds the expected response time. |
| **System Reaction** | The application displays available cached information, informs the user that synchronization is temporarily unavailable, and retries when appropriate. |

---

## 9.7 Low Device Storage

| Element | Description |
|---|---|
| **Scenario Name** | Low Local Storage |
| **Quality Attribute** | Resource Efficiency / Reliability |
| **App Status and Context** | The application uses local storage for caching metadata and recently accessed content. |
| **Change in Context** | The device approaches its available storage limit. |
| **System Reaction** | The application reduces nonessential cached information and prioritizes critical metadata without deleting the user's centralized cloud library. |

---

## 9.8 Network Change

| Element | Description |
|---|---|
| **Scenario Name** | Wi-Fi to Cellular Transition |
| **Quality Attribute** | Reliability |
| **App Status and Context** | The application is synchronizing information while connected to Wi-Fi. |
| **Change in Context** | The device changes from Wi-Fi to cellular connectivity. |
| **System Reaction** | The application maintains the current state and continues or safely resumes synchronization according to the available network. |

---

## 9.9 Duplicate Save

| Element | Description |
|---|---|
| **Scenario Name** | Duplicate Content Handling |
| **Quality Attribute** | Data Integrity / Usability |
| **App Status and Context** | The user's library already contains a saved item with the same or highly similar content. |
| **Change in Context** | The user attempts to save another version of the item. |
| **System Reaction** | The application warns the user about the possible duplicate and provides options for grouping the sources or keeping them separately. |

---

## 9.10 Location and User Data Privacy

| Element | Description |
|---|---|
| **Scenario Name** | Optional Location Access |
| **Quality Attribute** | Security / Privacy |
| **App Status and Context** | The application supports optional location metadata for content related to physical places. |
| **Change in Context** | A feature requires location information and the user has not granted location permission. |
| **System Reaction** | The application requests permission transparently and continues functioning without location-based functionality if permission is denied. |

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

The team conducted interviews and analyzed specific situations using the **What, Why, How, Who** methodology.

These interviews revealed different pain points related to transportation, cybersecurity, content organization, parking availability, and university food discovery.

---

## 10.2 Content Centralization Research Insight

The Content Centralization interview with Sakura Oquendo provided particularly relevant evidence about fragmentation and retrieval of saved social media content.

The research showed that Sakura:

- Uses TikTok and Instagram frequently.
- Saves useful short-form content such as recipes.
- Usually does not categorize saved content.
- Sometimes sends useful posts through WhatsApp because finding them in a conversation can be easier than searching through social media favorites.
- Has spent approximately 10 minutes trying to recover previously saved content before giving up.
- Would benefit from folders and centralized organization.

These observations supported the development of the Content Centralization solution.

---

## 10.3 Divergence

During MS3, the team used divergence techniques to generate and explore multiple possible solutions.

The objective was to avoid selecting a solution too early and instead evaluate different opportunities identified throughout the interviews.

[**View full-resolution divergence image**](https://github.com/user-attachments/assets/c72a2640-98a8-46a8-b562-14ae62f44449)

<img width="900" alt="Brainstorming Divergence" src="https://github.com/user-attachments/assets/c72a2640-98a8-46a8-b562-14ae62f44449" />

---

## 10.4 Convergence and Selection

The team then organized the ideas into categories according to feasibility, potential value, and interest.

The ideas were grouped using concepts such as:

- Sensible.
- Delightful.
- Darling.
- Long shot.

Each team member participated in the voting and convergence process.

[**View full-resolution convergence image**](https://github.com/user-attachments/assets/2dc41f42-041f-49e6-b620-7b47a29efdf7)

<img width="900" alt="Brainstorming Convergence" src="https://github.com/user-attachments/assets/2dc41f42-041f-49e6-b620-7b47a29efdf7" />

After considering the evidence obtained during the interviews, user pain points, feasibility, and possible product value, the team decided to continue developing **Content Centralization**.

### Final Decision

The selected problem is:

> **Users save valuable digital content across different social media platforms, but the fragmentation and lack of organization make retrieving that information difficult when they need it again.**

The selected solution is:

> **A centralized mobile application that allows users to save, organize, search, and retrieve content from different social media platforms through a single library.**

---

## 10.5 Smart Features Brainstorming

After selecting Content Centralization, another brainstorming exercise focused specifically on smart features that could improve organization and retrieval.

[**View full-resolution Smart Features image**](https://github.com/user-attachments/assets/8e7fd5cb-637a-4a0e-99aa-5f77b6a4a1c9)

<img width="900" alt="Smart Features Brainstorming" src="https://github.com/user-attachments/assets/8e7fd5cb-637a-4a0e-99aa-5f77b6a4a1c9" />

Important ideas included:

- AI-powered search.
- Automatic grouping and tagging.
- Duplicate-content detection.
- Storage-cleaning recommendations.
- One-tap saving using the native Share Sheet.

These ideas contributed to the final set of features proposed for Content Centralization.

---

# 11. Journey Map Evidence

The Content Centralization Journey Map was developed from Sakura Oquendo's interview and represents the user's current content-saving experience.

### Sakura Oquendo — Content Centralization Journey

[**View full-resolution Journey Map**](https://canva.link/4d1hgjqyz3g3dbv)

The journey includes five main stages:

1. **Discover:** Sakura encounters useful content while scrolling TikTok or Instagram.
2. **Consider:** She saves it to favorites or shares it through WhatsApp.
3. **Decide:** Weeks later she attempts to recover the saved item.
4. **Use:** When retrieval is successful, she uses the content.
5. **Retain:** She recognizes the value of having an application that centralizes and organizes saved information.

Relevant observations from the interview include:

| Metric | Observation |
|---|---|
| Daily social media consumption | Approximately 5–6 hours |
| Search time before giving up | Approximately 10 minutes |
| Main platforms | TikTok and Instagram |
| Current organization | Little or no categorization |
| Current workaround | WhatsApp search |
| Interest in centralized organization | Positive |

---

# 12. Prototype

The prototype represents the proposed Content Centralization application and its main interactions.

| Resource | Link |
|---|---|
| **Interactive Prototype** | [Click here to try the prototype](https://stitch.withgoogle.com/projects/1851155036131834887) |
| **Prototype Video** | [Click here to watch the prototype video](https://youtu.be/thEvnGfLM-k) |

---

# 13. Repository Collaboration

The team used GitHub to coordinate the work completed throughout the Sprint.

## Issues

The repository contains **21 completed issues**, providing evidence of task definition, assignment, and progress throughout the development process.

[**View GitHub Issues**](https://github.com/MovilesS1G17/Deliverables/issues)

## Pull Requests

[**View Pull Requests**](https://github.com/MovilesS1G17/Deliverables/pulls)

## Repository

[**View Deliverables Repository**](https://github.com/MovilesS1G17/Deliverables)

---

# 14. Previous Micro-Sprints

The complete design process can also be reviewed through the previous Micro-Sprint Wiki pages.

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
| Revenue Model | ✅ |
| Value Proposition | ✅ |
| 10 PAS | ✅ |
| Context Canvas | ✅ |
| 2 Prospective Personas | ✅ |
| Analytics Persona | ✅ |
| At least 4 Empathy Maps | ✅ |
| 14 Business Questions | ✅ |
| VD Map | ⚠️ Update image to include all 14 final Business Questions |
| 10 Functional Scenarios | ✅ |
| 10 Quality Scenarios | ✅ |
| Prototype | ✅ |
| Prototype Video | ✅ |
| GitHub Issues | ✅ |
| MS3 consistency | ✅ Corrected in this Sprint 1 page |
| Ethics Video | ⏳ Add when completed |
| Project / Kanban | ⏳ Add link when verified |
| Milestone | ⏳ Add link when verified |
| Pull Request / Review evidence | ⏳ Verify before final submission |