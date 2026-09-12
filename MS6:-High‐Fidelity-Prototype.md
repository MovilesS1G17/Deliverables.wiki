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

### Purpose

The Sign Up screen is the entry point for unauthenticated users. Its purpose is to help users create a Centralia account before accessing their personal short-form video library.

### User Flow

1. The user opens Centralia without an active account and lands on the Sign Up screen.
2. The user can choose one of three authentication methods:
   - **Continue with Apple** opens the native Apple authentication flow.
   - **Continue with Google** opens the Google authentication flow.
   - **Continue with email** opens the email account-creation flow.
3. After successful authentication, the user is redirected to the Library screen. If the user started from a shared TikTok, Instagram Reel, or YouTube Short link, Centralia returns them to the Save Short Video flow with the original link preserved.
4. If authentication is cancelled, the user remains on this screen. If it fails, Centralia displays a clear recoverable error without removing the user’s progress.
5. Users who already have an account can select **Log In**, which navigates to Screen 2: Log In.
6. The Terms of Service and Privacy Policy links open their respective documents in an in-app web view.

### Design Decisions

- **Brand-first introduction:** The Centralia logo and Joan wordmark are placed at the top to establish the brand before asking the user to complete an action.
- **Clear value proposition:** “Save every short worth keeping” immediately explains the product’s purpose. The supporting line explicitly communicates the initial supported platforms: TikTok, Instagram Reels, and YouTube Shorts.
- **Progressive choice architecture:** Apple and Google authentication are presented first because they offer a fast, low-effort onboarding path. Email remains available as an inclusive alternative for users who prefer not to use social sign-in.
- **Platform-native priority:** Apple sign-in appears first because Centralia is designed as an iOS application and follows Apple’s expected authentication conventions.
- **Primary-action hierarchy:** The email option uses a solid black button with white text, making it the strongest visible action. Apple and Google use outlined buttons to retain their recognizable brand identities without competing with the main interface colour system.
- **Focused experience:** The screen does not include the tab bar or other navigation controls. Authentication is a focused task that should not expose the rest of the application before the user has access to their private library.
- **Typography hierarchy:** Joan is used only for the Centralia wordmark. Instrument Serif communicates the value proposition with a warm editorial tone, while Inter is used for buttons, supporting text, and legal content to maintain clarity and readability.
- **Calm visual palette:** The warm `#FCFBF4` background makes the first interaction feel personal and calm. Black creates high contrast for the primary action, while muted grey text reduces emphasis on secondary information.
- **Trust and transparency:** The Terms of Service and Privacy Policy statement is visible near the bottom of the screen, communicating account expectations without interrupting the primary sign-up flow.

### Screen 2: Log in

<img width="377" alt="Screen-2-Log-In" src="https://github.com/user-attachments/assets/8fadf258-7a17-4093-955b-a131715ee8c6" />

### Purpose

The Log In screen allows returning users to securely access their existing Centralia library. It provides both email/password authentication and fast sign-in options through Apple and Google.

### User Flow

1. Users reach this screen by selecting **Log In** from the Sign Up screen.
2. The user enters their email address and password.
3. The user can use the show/hide password control to confirm the password before submitting.
4. Selecting **Log In** validates the entered information:
   - Valid credentials authenticate the user and open the Library screen.
   - Invalid or incomplete credentials show an inline error next to the relevant field.
   - A loading state prevents duplicate submissions while authentication is in progress.
5. Users can alternatively select **Continue with Apple** or **Continue with Google** to authenticate through the corresponding native provider.
6. Selecting **Forgot password?** opens a password-reset flow. After submitting a valid email address, the user receives confirmation and returns to the Log In screen.
7. Selecting **Create account** returns the user to Screen 1: Sign Up.
8. If the user was redirected from a shared supported video link, successful authentication continues to the Save Short Video flow instead of the Library screen.

### Design Decisions

- **Focused authentication task:** The tab bar is hidden because users should complete authentication before accessing private saved content. This reduces distraction and makes the next action clear.
- **Familiar form structure:** Email is placed before password, following common mobile authentication patterns. Clear field labels reduce ambiguity and support accessibility.
- **Password visibility control:** The show/hide password icon gives users control and helps prevent typing errors without requiring them to re-enter their password.
- **Strong visual hierarchy:** The black **Log In** button is the primary action because email/password is the main form flow. Secondary provider buttons are visually quieter but remain easy to find.
- **Recovery path is always visible:** **Forgot password?** is positioned close to the password field, where users naturally look after encountering an authentication issue.
- **Account creation remains available:** The “New to Centralia? Create account” prompt prevents users from reaching a dead end if they arrived at Log In without an existing account.
- **Consistent visual language:** The warm `#FCFBF4` background, high-contrast black actions, rounded input fields, and Inter functional text match the Sign Up screen and create continuity across the onboarding experience.
- **Privacy-oriented design:** Authentication is required before showing the user’s saved video library, ensuring that saved TikTok videos, Instagram Reels, and YouTube Shorts remain personal to each account.

### Screen 3: Home Library

<img width="377" alt="Screen-3-Home-Library" src="https://github.com/user-attachments/assets/d0e3ec3e-ad1c-474b-8104-4e5ad043ef45" />

