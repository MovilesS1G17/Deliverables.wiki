# Value Proposition (Complemented)
 
> Complements the basic value proposition defined in Sprint 1 by answering two questions:
> **How do the Smart Features help generate value?** and **How do the CAS (Context-Aware System) features help generate value?**
 
---
 
## 1. Base Value Proposition
 
**Content Centralization turns scattered social media saves into one personal library that is organized, searchable and always reachable.**
 
The product exists to break the cycle our research exposed:
 
> **save → forget → search → fail → search again (or save a duplicate)**
 
The real competition is not another app. It is the workarounds documented in the **Alternatives** column of our PAS: native bookmarks inside each platform, screenshots, and sending links to yourself on WhatsApp.
 
### 1.1 Core value pillars
 
| Pillar | What the user gets |
|---|---|
| **Centralization** | One library instead of three separate "saved" tabs (TikTok, Instagram, YouTube) |
| **Retrieval** | Cross-platform keyword search over everything saved |
| **Low-friction capture** | Saving through the native Share Sheet, without breaking the scroll |
| **Flexible organization** | Folders and tags, applied now or later ("save now, sort never" is respected) |
| **Automatic context** | Thumbnail, title, caption and source platform captured for the user |
| **Loss prevention** | A local snapshot survives if the original post is deleted |
| **Rediscovery** | Saved content resurfaces instead of dying in the library |
 
---
 
## 2. How the Smart Features Generate Value
 
**Definition for the defense:** the Smart Features are the capabilities where the app performs work the user would otherwise have to do with their own memory, attention and manual effort — classifying, recognizing, connecting and recalling. Without them the product is a *storage box*. With them the product behaves like a *librarian*.
 
**The value logic:** our interviews showed that the bottleneck is not saving content — saving is already easy in every platform. The bottleneck is **organizing and retrieving it**. Any feature that removes manual organization effort converts saved content from dead weight into a usable asset, and that is where the perceived value is created.
 
| Smart Feature | Pain it attacks (PAS) | Value generated | How we know it works |
|---|---|---|---|
| **Automatic metadata and platform detection** | The user loses track of where a saved item came from (PAS #3) | Zero manual data entry: the item arrives already titled, illustrated and labeled by source | Save completed and confirmed in ≤ 3 s (Quality Scenario 3) |
| **Automatic folder suggestion** | People save fast and never sort (PAS #4, #6) | Organization becomes one tap instead of a task; the library stays usable without discipline | BQ: do users create folders often enough to justify automated organization? |
| **Duplicate detection and grouping** | The same content gets saved several times from different sources (PAS #9) | A clean, trustworthy library; the user stops doubting whether they already saved something | Data Integrity scenario: duplicates detected before creating the entry (Quality Scenario 5) |
| **Smart search by description / topic / creator** (premium) | The user does not remember the exact title, only the idea (PAS #10) | Retrieval works the way memory works; the library scales past the point where keyword search breaks | BQ: does organizing content increase the probability of successfully retrieving it? |
| **"Not yet viewed" category and resurfacing reminders** | Saved content is never reopened (PAS #7) | The save turns into an actual action later; the app earns a reason to be reopened | BQ: which factors predict whether a saved item is reopened? |
| **Analytics dashboard** (Analytics Persona) | The team cannot see whether organization actually improves retrieval | Value for the business: the roadmap is decided with evidence, not opinion | BQ + VD Map instrumentation |
 
### 2.1 The one-line argument
 
> The Smart Features are what make the value proposition **survive scale**. A library of 20 items works with any bookmark system. A library of 5,000 items only works if the app classifies, deduplicates and recalls for the user. That is precisely why they are also the natural boundary of our **freemium** model: the more content a user accumulates, the more the smart layer is worth paying for.
 
---
 
## 3. How the CAS (Context-Aware System) Features Generate Value
 
**Definition for the defense:** a Context-Aware System senses the situation the user is in — connectivity, location, time, the app they came from, the state of the device — and **adapts its behavior without being asked**. This is the dimension that makes the product genuinely *mobile* rather than a website in a phone-shaped frame.
 
**The value logic:** our Journey Map shows that both saving and retrieval happen in movement — on the bus, in a store, in a kitchen, in the middle of a scroll session. If the app only works under perfect conditions (good signal, user with time, user with intention), it fails exactly at the moments the user needs it. CAS features protect the value proposition when the context is hostile.
 
| Context dimension | Feature | Value generated | Evidence in the wiki |
|---|---|---|---|
| **Source application** | Native Share Sheet integration | Capture happens where the content lives, in two taps, without leaving the platform; the app knows the origin automatically | Functional Scenario: save from TikTok/IG/YouTube |
| **Connectivity** | Local cache of the recent and most used library | The library remains browsable with no signal — value is delivered offline | Quality Scenario 2 (Availability) |
| **Connectivity loss** | Link preserved and retried when connection returns | The user never loses a save because of a bad network; metadata completes itself later | Quality Scenario 8 (Fault Tolerance) |
| **Content persistence** | Local snapshot of thumbnail, title and caption | The saved item outlives the original post being deleted or made private | PAS #8 |
| **Physical location** (optional) | Location attached to place-related content | A saved restaurant or store stops being a link and becomes something actionable when the user is near it | Quality Scenario 7 (permission explained and optional) |
| **Time and usage behavior** | Reminders for content not opened after X days | The app intervenes at the moment the content is still relevant instead of waiting to be remembered | PAS #7 |
| **Device and accessibility settings** | Screen reader support, scalable text, contrast | The app adapts to how the person actually uses their phone | Quality Scenario 9 (Accessibility) |
| **Device load / library size** | Filtering and search kept responsive with thousands of items | Performance stays constant as the user's context grows heavier | Quality Scenarios 1 and 10 |
 
### 3.1 The one-line argument
 
> The Smart Features create value by **reducing effort**. The CAS features create value by **removing conditions**: no signal, no free hands, no time, no memory of where the content came from. Together they are what stops the user from falling back to the screenshot and the WhatsApp message to themselves.
 
---
 
## 4. Complemented Value Proposition Statement
 
**Content Centralization turns scattered social media saves into one personal library that is organized, searchable and always reachable.**
 
**Smart Features** remove the manual work that makes saved content unusable: metadata, classification, deduplication, meaning-based search and rediscovery happen for the user, so the library keeps working as it grows.
 
**CAS Features** make that library dependable in real mobile conditions: capture from within the source app, availability without connection, saves that are never lost, content tied to place and time, and performance that holds as the library scales.
 
> Value is created not at the moment of saving, but at the moment of **successful retrieval**. Smart Features increase how often retrieval succeeds; CAS Features increase the range of situations where it is possible at all.
 
---
 
## 5. Value Distribution Across the Revenue Model (Freemium)
 
| Tier | What it delivers | Value logic |
|---|---|---|
| **Free** | Unified library, Share Sheet capture, keyword search, folders and tags, offline cache | Enough value to replace bookmarks and screenshots and build the saving habit |
| **Premium** | Smart search, automatic organization, advanced rediscovery, higher limits | The value of the smart layer grows with the size of the library, so willingness to pay grows with usage rather than being demanded up front |
 
Advertising was discarded on purpose: the product's core promise is **less noise and less friction**, and ads would work against the very problem we set out to solve.
 
---
 
## 6. Traceability
 
Interview evidence → Empathy Map and Journey Map → problems documented in the **PAS** → Smart and CAS features that answer them → **Functional and Quality Scenarios** that verify them → **Business Questions and VD Map** that measure them in production.
 
Every value claim in this page can be traced back to a documented problem and forward to a measurable scenario. Nothing here is a feature that exists because it sounded good.

---
 
# Native Prototypes

We used our high-fidelity prototype in Figma as the main reference for the native implementations. The Kotlin and iOS versions follow the same design and structure while being adapted to each platform.

Here are the native prototypes:

Kotlin (Android): [Release link](https://github.com/MovilesS1G17/Kotlin)

iOS (Swift): [Release link](https://github.com/MovilesS1G17/Centralia-iOS/releases/tag/V1.0)

