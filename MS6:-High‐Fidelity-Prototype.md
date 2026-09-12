# MS6 – Centralia

## **1. Value Proposition**

Centralia is a private short-form video library that helps users save, organize, and rediscover TikTok videos, Instagram Reels, and YouTube Shorts in one place.

Unlike saving videos separately inside each platform, Centralia centralizes content across platforms while preserving the information that makes each video valuable: its source, creator, caption, duration, tags, notes, and original link. Users can save a video quickly, leave it unorganized for later, search across their entire collection, and use folders or suggested categories to keep their library useful over time.

Centralia is intentionally focused on short-form video. It is not a generic bookmarking app for articles, images, or web pages. This focused scope creates a faster and more relevant experience for people who frequently discover useful, inspiring, or entertaining videos but struggle to find them again.

## **2. UI/UX Desing**

### Color Palette, fonts, icons and images

[**Full resolution image**](https://github.com/user-attachments/assets/06833f4a-27da-469d-aebf-22d1f5fbcdd0)

<img width="1000" alt="Centralia-Design-Foundations" src="https://github.com/user-attachments/assets/06833f4a-27da-469d-aebf-22d1f5fbcdd0" />

The visual system is designed to keep Centralia calm, focused, and easy to scan while the saved videos remain the main point of attention.

**Colour palette:** `#FCFBF4` is used as the main warm canvas to avoid the visual heaviness of a pure-white interface. Black is reserved for primary actions, active selections, and high-priority information, creating a clear visual hierarchy. Red is a semantic colour used only for irreversible actions, such as confirming account or content deletion, so it retains its warning meaning.

**Typography:** Joan is reserved for the Centralia wordmark to give the brand a distinctive editorial personality. Instrument Serif is used for screen, sheet, and section titles, adding warmth without affecting usability. Inter is used for buttons, labels, navigation, metadata, and body text because it remains highly legible at small sizes and supports functional mobile interactions.

**Icons and images:** The interface uses familiar outline icons with consistent stroke weight and a minimum 44 pt touch target, following iOS interaction conventions. SwiftUI should use equivalent SF Symbols where possible. Every content preview uses a 9:16 portrait format and displays the platform, play affordance, duration, creator, and caption context. This makes each item immediately recognizable as a saved short-form video from TikTok, Instagram Reels, or YouTube Shorts.

### UI Prototype

The high-fidelity prototype applies these foundations across authentication, Library, Search, Save, Folders, Smart Organization, Video Detail, and Profile flows. It focuses exclusively on short-form video collection and organization rather than generic bookmarking.

### Navigational Patterns

Centralia uses a persistent five-item tab bar for Library, Search, Save, Folders, and Profile. Save is presented as a focused modal action, while detail screens use contextual back navigation to preserve the user’s previous search, filter, and scroll state. This structure gives users a predictable way to browse, save, organize, and rediscover videos without losing their place.

## **3. Detailed UI prototype and navigational patterns**

[**Full resolution image**](https://github.com/user-attachments/assets/82a391a7-04f5-40d2-b5b7-f0457a51103d)

<img width="1000" alt="Centralia-Short-Form-Prototype-V2" src="https://github.com/user-attachments/assets/82a391a7-04f5-40d2-b5b7-f0457a51103d" />

### Screen 1: Sign Up

<img width="377" alt="Screen-1-Sign-Up" src="https://github.com/user-attachments/assets/adeaede8-0a7c-4702-9789-03c908b47683" />

