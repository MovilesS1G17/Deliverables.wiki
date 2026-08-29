# MS4 - Content Centralization

## 1. Description of the Problems and the Proposed Solution

**Problem:**
People save valuable content (videos, reels, posts, shorts, tutorials) across different social media platforms, but over time that content becomes scattered, unorganized, and nearly impossible to retrieve. Users lose time re-searching for things they already saved, and eventually give up or duplicate their saves.

**Solution Statement:**
Content Centralization is a mobile app that lets users save content from any platform (TikTok, Instagram, YouTube) into one unified library. It organizes saved content into folders, tags it automatically at save-time, and offers a single search bar that works across every platform the user has saved from, eliminating the need to remember where something was originally saved.

---

## 2. Personas

<details>
  <summary><b>Analytics Persona: Gustavo Candela - Product Analyst</b></summary>

### Analytics Persona - Gustavo Candela

<img width="1522" height="1500" alt="Persona2 drawio" src="https://github.com/user-attachments/assets/55d801e8-10ea-4492-8c70-ad98a7677bee" />

  **Full resolution / Editable version:** [Link to Google Drive](https://drive.google.com/file/d/1_c6RAIGt6tctu2w53w_TxxmdZgMVLCCH/view?usp=sharing)

 
</details>

---

## 3. PAS (Problems, Alternatives, Solutions)

| # | Problem | Alternatives | Solution |
|---|---------|--------------|----------|
| 1 | Users accumulate saved content across social media platforms without organizing it, making useful content difficult to retrieve later. | 1. Organize content manually inside each social media app. 2. Send important posts through WhatsApp. 3. Save links in Notes or bookmarks. 4. Search for the content again when needed. | A centralized mobile library that lets users save content through the native Share Sheet and organize it using folders and tags. |
| 2 | Users cannot efficiently find previously saved content because it is fragmented across different platforms and there is no unified search mechanism. | 1. Search separately in TikTok, Instagram, and YouTube. 2. Search WhatsApp conversations using keywords. 3. Maintain manual lists of saved links. 4. Search again for similar content when the original cannot be found. | A cross-platform search system that allows users to retrieve centralized saved content using keywords, tags, folders, and source-platform filters. |
| 3 | Users lose track of which platform they originally saved content from, making it harder to revisit the original source. | 1. Screenshot everything as a backup. 2. Manually write down the source in a notes app. 3. Rely on memory alone. | Automatically tag each saved item with its source platform and a direct link back to the original post. |
| 4 | Users abandon organizing their saved content because creating folders or categories feels tedious in the moment. | 1. Organize everything in bulk once a month. 2. Use a single "miscellaneous" folder for everything. 3. Skip organizing entirely. | Suggest a folder automatically based on the type of content detected, so organizing takes one tap instead of manual setup. |
| 5 | Users save content they never intend to revisit, cluttering their library and making genuinely useful saves harder to find. | 1. Periodically delete old saves manually. 2. Let saved content pile up indefinitely. 3. Use platform-native "archive" features. 4. Unsave items impulsively without reviewing them. | Surface a periodic "review your saves" prompt that highlights items untouched for a set period, letting users archive, delete, or re-tag them in bulk. |
| 6 | Users hesitate to save content mid-scroll because switching apps or manually re-organizing later feels disruptive to their browsing flow. | 1. Save content anyway and organize it later (often never). 2. Skip saving and try to remember the content instead. 3. Rely on the platform's native "like" or "save" as a placeholder. 4. Take a screenshot to save quickly without leaving the app. | Enable one-tap saving via the native Share Sheet, so users can save without leaving the platform they're browsing, with organization happening automatically in the background. |
| 7 | Users save content with the goal of revisiting it, but most of this content is not reopened because it does not bring itself back to users’ attention once it leaves their screens. | 1. To go through your saved items one by one in the hopes of finding by chance something helpful- To make a personal reminder on a calendar or notes application 2. To save again the same information later on 3. To realize that most of the saved information will not be opened again | An innovative feature that helps users access items marked unread back to the user using a “Not yet viewed” category along with reminders according to the length of time an item is left unopened. |
| 8 |When the original post is either deleted, privatized, or deleted via the platform, all saved content is lost forever, and the user ends up with a broken link and no way of knowing what it contained. | 1.Screenshot the content before saving it. 2. Download the video or image manually to the device gallery. 3. Copy the caption or key details into a notes app. 4. Lose the content entirely and try to find a similar version. |Whenever you save something, store locally a snapshot of this information of the saved item thumbnail, title, caption and source metadata so that when it is in your archive, people will still be able to read and locate this information, even if the original post is unavailable. |
| 9 | Users often save multiple versions of the same or very similar content across different platforms, creating duplicates and making their library unnecessarily cluttered. | 1. Keep all copies without distinguishing them. 2. Manually compare saved items and delete duplicates. 3. Save content only from the platform where it was first found. 4. Ignore duplicates and search through all results when needed. | Automatically detect duplicate or highly similar saved content and group it into a single entry while preserving the different source links and platforms. |
| 10 | Users may remember what they want from a saved item but not the exact title, creator, platform, or folder where it was saved, making traditional keyword-based search ineffective. | 1. Try different keywords until the item appears. 2. Search separately on each social media platform. 3. Browse folders manually. 4. Search the web again for similar content. | Provide a smart search system that understands keywords and content metadata, allowing users to find saved items using descriptions, topics, creators, tags, or other relevant information even when they do not remember the exact title or source. |

---

## 4. Context Canvas

<details>
  <summary><b>Context Canvas: Content Centralization</b></summary>

<img width="834" height="453" alt="image" src="https://github.com/user-attachments/assets/0dfae5b7-2c84-45e6-89b8-89a9aad48cb6" />
 
> **Want to view the Context Canvas in better resolution?** [Click here to view the full-resolution image.](https://canva.link/eu54kxczga8z5ia)
</details>

---

## 5. Business Questions

| # | Question | Type |
|---|----------|------|
| 1 | Is the average content search response time below our target of 500ms across all supported devices? | Type 1 |
| 2 | Which content categories are most frequently saved by users across TikTok, Instagram, and YouTube? | Type 2 |
| 3 | What percentage of saved items are reopened by users within 7 days of saving them? | Type 2 |
| 4 | How many of the saved items are filed into the automatically suggested folder vs. a user created or manually selected folder? | Type 2 |
| 5 | How many items does the average user save each week, and how many of those are never put in any folder or tagged? | Type 2 |
| 6 | How does organizing saved content with folders or tags affect the likelihood that users retrieve and interact with that content later? | Type 3 |
| 7 | Are users manually creating folders and moving saved content into them frequently enough to justify building an AI-powered auto-organization feature? | Type 3 |
| 8 | Is there a relationship between the source platform of saved content (TikTok, Instagram, YouTube) and the likelihood that a user reopens it? | Type 3 |
| 9 | Based on a user's saving and organizing behavior during their first two weeks, can we predict which users will abandon the app due to unorganized content accumulation? | Type 4 |
| 10 | How does search response time affect whether users find and reopen previously saved content? | Type* |

---

## 6. VD Map

<details>
  <summary><b>VD Map - Data Sources per Business Question</b></summary>

![VD-MAP](https://github.com/MovilesS1G17/Deliverables/blob/main/Sprint%201/MS2/VD-MAP.jpg)
_Review the full quality image at: https://drive.google.com/file/d/1-gE31ECJN1uLUJqlVebvqFL5XxQFcFH1/view?usp=sharing_
 
</details>