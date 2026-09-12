# MS6 – Centralia

## **1. Value Proposition**

Centralia is a private short-form video library that helps users save, organize, and rediscover TikTok videos, Instagram Reels, and YouTube Shorts in one place.

Unlike saving videos separately inside each platform, Centralia centralizes content across platforms while preserving the information that makes each video valuable: its source, creator, caption, duration, tags, notes, and original link. Users can save a video quickly, leave it unorganized for later, search across their entire collection, and use folders or suggested categories to keep their library useful over time.

Centralia is intentionally focused on short-form video. It is not a generic bookmarking app for articles, images, or web pages. This focused scope creates a faster and more relevant experience for people who frequently discover useful, inspiring, or entertaining videos but struggle to find them again.

## **2. UI/UX Desing**

[**You can check out the figma file as well!**](https://www.figma.com/design/2LeBXCBsJbHcx04gZU96do/Centralia-High-Fidelity-Prototype?node-id=0-1&t=jyZ48xDcQnKoptQJ-1)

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

The prototype contains 11 primary screens, supporting sheets, confirmation states, and defined transitions for every visible action.

[**Full resolution image**](https://github.com/user-attachments/assets/82a391a7-04f5-40d2-b5b7-f0457a51103d)

<img width="1000" alt="Centralia-Short-Form-Prototype-V2" src="https://github.com/user-attachments/assets/82a391a7-04f5-40d2-b5b7-f0457a51103d" />

### Supporting Sheets and Confirmations

Supporting sheets and confirmations are used for focused tasks that support the main navigation flows without requiring users to leave their current screen. They keep the primary interface simple while providing enough space for editing, selecting, filtering, or confirming an action.

### Supporting Sheets

#### Folder Picker

The Folder Picker appears when users select a folder while saving a video, moving a video, or changing a Smart Organization suggestion.

**Flow:**

1. The user opens the folder picker from the current screen.
2. The user selects an existing folder, which applies the selection and returns to the previous screen.
3. The user can select **New Folder** to create a new folder without losing their current save or organization draft.
4. Selecting Cancel closes the sheet without changing the selected folder.

**Design decisions:**

- The sheet avoids forcing users to navigate away from an in-progress task.
- The selected folder is clearly marked to reduce accidental assignment.
- Creating a folder inside the picker supports uninterrupted organization.

#### Create and Rename Folder

The Create Folder sheet allows users to create a new collection, while the Rename Folder sheet updates an existing folder name.

**Flow:**

1. The user enters a folder name.
2. The interface validates that the name is not empty and does not duplicate an existing folder.
3. Selecting Save creates or updates the folder.
4. Selecting Cancel dismisses the sheet without changes.

**Design decisions:**

- The task is intentionally small and focused on one field.
- Inline validation prevents unclear or duplicate folder names.
- The sheet keeps the user within the existing organization context.

#### Tag Editor

The Tag Editor allows users to add or remove tags from a saved short-form video.

**Flow:**

1. The user opens the editor from Save Short Video or Video Detail.
2. Existing tags are displayed as removable chips.
3. The user can enter a new tag or select a suggested tag.
4. Selecting Save applies the changes; Cancel keeps the previous tag state.

**Design decisions:**

- Tags are optional metadata, so they are placed in a supporting sheet rather than the primary browsing experience.
- Removable chips make the current selection visible and easy to edit.
- Suggestions reduce typing effort and encourage consistent tag naming.

#### Personal Note Editor

The Personal Note Editor lets users add private context to a saved video.

**Flow:**

1. The user opens the editor from Save Confirmation or Video Detail.
2. The user writes or updates a note.
3. Selecting Save applies the note and returns to the original screen.
4. Selecting Cancel returns without changes.

**Design decisions:**

- Notes are private to the user and separate from the original platform metadata.
- The full-width text area supports longer thoughts without overcrowding Video Detail.
- Saving and cancelling are explicit so users retain control over personal content.

#### Search Filters and Sort

Filter and Sort sheets help users refine Search and Folder Detail results.

**Flow:**

1. The user selects a filter or sort control.
2. The sheet presents available options, such as platform, creator, folder, tags, date, or sorting order.
3. Selecting Apply refreshes the results.
4. Selecting Cancel preserves the previous result state.
5. Active filters can be removed individually from the parent screen.

**Design decisions:**

- Filters are kept in sheets to avoid cluttering the main search and folder layouts.
- Users can make multiple choices before committing them with Apply.
- The parent screen preserves the selected query, filters, results, and scroll position.

#### Edit Profile, Change Password, and Notification Preferences

These sheets support account management from the Profile screen.

**Flow:**

1. The user selects the relevant settings row from Profile.
2. The user updates their information, password, or preferences.
3. Save applies form-based changes, while notification toggles save immediately.
4. Back or Cancel returns to Profile.

**Design decisions:**

- Account settings are separated into focused tasks to avoid a crowded Profile screen.
- Familiar form fields and native toggle patterns make each task predictable.
- Password updates require clear validation and confirmation feedback.

#### Forgot Password

The Forgot Password sheet helps users recover access from the Log In screen.

**Flow:**

1. The user selects **Forgot password?**
2. The user enters their email address.
3. Selecting Submit sends a password-reset request.
4. A confirmation message explains that reset instructions have been sent.
5. The user returns to Log In.

**Design decisions:**

- Password recovery remains accessible without leaving the authentication context.
- The sheet uses clear, reassuring copy because the user may already be experiencing friction.
- The email field is validated before submission to prevent avoidable errors.

### Confirmations

Confirmations are reserved for actions that are destructive, disruptive, or could result in lost work. They use concise language, clearly identify the consequence, and always provide a neutral cancellation option.

#### Discard Save Draft Confirmation

This confirmation appears when a user tries to close Save Short Video after changing the URL, folder, tags, or note.

**Flow:**

1. The user selects Close or Cancel with unsaved changes.
2. Centralia asks whether the draft should be discarded.
3. Selecting **Discard** removes the draft and returns to the previous screen.
4. Selecting **Keep Editing** closes the confirmation and preserves the draft.

**Design decisions:**

- The confirmation prevents accidental loss of a partially completed save action.
- The safe option, **Keep Editing**, is visually neutral and easy to choose.
- Destructive language is direct so users understand what will be lost.

#### Delete Video Confirmation

This confirmation appears when users select Delete from Video Detail.

**Flow:**

1. The user selects **Delete**.
2. Centralia explains that the saved video will be removed from the library.
3. Selecting the red **Delete Video** action removes the item.
4. The user returns to the originating list and receives an Undo message.
5. Selecting Cancel keeps the video unchanged.

**Design decisions:**

- Red is used only for the final irreversible confirmation, preserving its warning meaning.
- The original Delete entry point does not need to be red because it is not the final commitment.
- Undo provides a recovery path for accidental deletion.

#### Delete Folder Confirmation

This confirmation appears when users select Delete Folder from Folder Detail.

**Flow:**

1. The user selects **Delete Folder** from the overflow menu.
2. Centralia explains that the folder will be removed, but its videos will move to Unorganized.
3. Selecting the red confirmation action deletes the folder.
4. Selecting Cancel keeps the folder unchanged.

**Design decisions:**

- The message clearly distinguishes deleting a folder from deleting its contents.
- Moving videos to Unorganized protects the user’s saved library.
- The confirmation prevents accidental loss of the folder structure.

#### Sign Out Confirmation

This confirmation appears after users select the black Sign Out button on Profile.

**Flow:**

1. The user selects **Sign Out**.
2. Centralia asks the user to confirm the action.
3. Selecting the red confirmation action signs the user out and returns them to Log In.
4. Selecting Cancel keeps the user signed in.

**Design decisions:**

- The Profile Sign Out button is black because signing out is an intentional account action, not a destructive deletion.
- The final confirmation button is red because it disrupts the active session and clears the authenticated navigation stack.
- The confirmation reduces accidental sign-outs while keeping the action understandable.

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

### Purpose

The Library screen is the default home screen for authenticated users. It gives users an immediate overview of their saved short-form videos and makes it easy to browse, filter, search, or open saved content.

### User Flow

1. After successful authentication, users land on the Library screen.
2. The user can select the search field to open the Global Search screen with the search input focused.
3. The user can select a platform filter:
   - **All** displays every saved short video.
   - **TikTok** displays only saved TikTok videos.
   - **Reels** displays only saved Instagram Reels.
   - **Shorts** displays only saved YouTube Shorts.
4. The user can select any video card to open the Video Detail screen.
5. The user can select a folder shortcut to open the corresponding Folder Detail screen.
6. The bottom tab bar allows users to move to Search, Save, Folders, or Profile.
7. Selecting the active **Library** tab again scrolls the feed back to the top.

### Design Decisions

- **Pinterest-inspired masonry layout:** Saved content is displayed in a two-column masonry grid because it reflects the visual and varied nature of short-form video. Different card heights make the library feel like a collection of real video content instead of a rigid list.
- **Short-form video context:** Every card uses a portrait format and includes a platform label, play affordance, duration, caption, creator, and overflow action. This makes each item immediately recognizable as a video rather than a generic bookmark.
- **Centralia brand presence:** The logo and Joan wordmark appear in the Library header because it is the main home screen and the central destination of the product. Secondary screens omit this lockup to preserve space for content and task-specific navigation.
- **Immediate search access:** Search is placed near the top because rediscovery is one of Centralia’s main goals. Users should be able to find a video without manually browsing their entire library.
- **Simple source filtering:** Platform chips provide a quick way to narrow the feed without opening a complex filter sheet. The selected chip uses black with white text to make the active state unmistakable.
- **Content-first visual hierarchy:** The warm `#FCFBF4` background and restrained interface elements keep attention on the saved video thumbnails. Accent colours are used only within thumbnails to create variety without changing the core product palette.
- **Persistent bottom navigation:** The five-item tab bar gives users predictable access to the most important product areas: Library, Search, Save, Folders, and Profile. The active Library tab is clearly highlighted to support wayfinding.
- **Fast capture access:** The plus button in the header and the Save tab both provide a clear entry point to saving a TikTok, Instagram Reel, or YouTube Short, reducing friction when users want to preserve a video quickly.

### Screen 4: Global Search

<img width="377" alt="Screen-4-Global-Search" src="https://github.com/user-attachments/assets/caba7024-95c8-49bf-8b04-0ede6a66a374" />

### Purpose

The Global Search screen helps users quickly rediscover saved short-form videos across their entire Centralia library. It supports searching by caption, creator, notes, tags, folders, and available transcripts.

### User Flow

1. Users open Global Search by selecting the Search tab or the search field on the Library screen.
2. The search field becomes active so users can immediately type a query.
3. As the user types, Centralia updates results after a short non-blocking delay. Submitting with the keyboard performs the search immediately.
4. Users can select the clear icon to remove the current query while keeping any selected filters.
5. Users can use filters to narrow results by:
   - **Platform**
   - **Creator**
   - **Folder**
   - **Tags**
   - **Date**
6. Selecting a filter opens a selection sheet. Applying a selection refreshes the results; cancelling preserves the previous filter state.
7. Users can select a recent search or an explore tag to start a search more quickly.
8. Selecting a video result opens the Video Detail screen.
9. Returning from Video Detail restores the search query, filters, results, and scroll position.
10. The bottom tab bar remains visible so users can move to another top-level area at any time.

### Design Decisions

- **Search-first layout:** The search field is placed at the top of the screen because users arrive here with a specific retrieval goal. It is visually prominent and automatically focused when opened from Library.
- **Unified search model:** Instead of separating search by content type, Centralia searches across captions, creators, tags, folders, notes, and transcripts in one place. This reduces cognitive load because users do not need to remember where information was stored.
- **Progressive filtering:** Platform, creator, folder, tags, and date are presented as compact chips. Advanced filtering is available when needed without overwhelming users before they enter a query.
- **Recent searches and tags:** These sections provide useful starting points for users who do not know exactly what to search for. They also make an otherwise empty search screen feel purposeful.
- **Consistent short-video representation:** Search results use the same portrait video cards as Library, preserving platform, duration, creator, play affordance, and caption context.
- **Clear active and inactive states:** Selected filters use black with white text, while inactive filters use soft neutral surfaces. This creates a predictable and accessible visual distinction.
- **State preservation:** Returning from a video detail view should not reset the user’s query or filters. Keeping search state supports the main Centralia value proposition: finding saved videos again with minimal effort.
- **Persistent navigation:** Search is a top-level destination, so the bottom tab bar remains visible. This lets users leave the search process without becoming trapped in a focused flow.

### Screen 5: Save Short Video

<img width="377" alt="Screen-5-Save-Short-Video" src="https://github.com/user-attachments/assets/7b748447-fe75-49bd-ba37-3c2605272167" />

### Purpose

The Save Short Video screen allows users to save a TikTok video, Instagram Reel, or YouTube Short into their Centralia library. It supports both manual link entry and links received through the native iOS Share Sheet.

### User Flow

1. Users open this screen by selecting the **Save** tab or sharing a supported video link from TikTok, Instagram, or YouTube.
2. The user pastes or receives a video URL in the input field.
3. Centralia validates the link and detects the source platform.
4. When the link is valid, the screen displays available metadata such as:
   - Platform
   - Portrait thumbnail
   - Creator or channel
   - Duration
   - Caption or title
5. The user can optionally select a folder, add tags, and write a personal note.
6. Selecting **Save Video** saves the video with the chosen organization details.
7. Selecting **Save without organizing** saves the video in the **Unorganized** collection while retaining its available metadata.
8. After saving, the user moves to the Save Confirmation screen.
9. If the link is unsupported, invalid, or is not a short-form video, Centralia shows a specific inline error without removing the entered URL.
10. Selecting **Close** or **Cancel** returns to the previous screen. If the user has edited the draft, Centralia asks for confirmation before discarding it.

### Design Decisions

- **Focused modal flow:** Save is treated as an action rather than a permanent destination. The screen hides the tab bar to keep attention on the capture task and reduce accidental navigation during data entry.
- **Supported-platform clarity:** The initial instruction explicitly mentions TikTok, Instagram Reels, and YouTube Shorts. This prevents users from assuming Centralia supports every type of link or media.
- **Immediate link validation:** Platform detection and metadata extraction happen after the URL is pasted, giving users immediate feedback that Centralia recognizes the video before they commit to saving it.
- **Preview before saving:** A portrait thumbnail, creator, platform, duration, and caption provide confidence that the correct short-form video is being added to the library.
- **Low-friction organization:** Folder, tags, and notes are optional. Users can organize a video immediately when useful, but they are never forced to do so before saving.
- **Unorganized as a deliberate safety net:** The **Save without organizing** option supports fast capture. Videos can be categorized later through the Smart Organization flow instead of being lost because the user did not have time to choose a folder.
- **Error prevention:** Invalid links remain visible when an error occurs, allowing users to correct or replace them without re-entering content from scratch.
- **Clear action hierarchy:** The black **Save Video** button is the primary action. The text-only **Save without organizing** option is visually secondary, communicating that it is a faster alternative rather than the default organization path.
- **Consistent visual language:** Rounded fields, soft neutral surfaces, black primary actions, and Inter functional text preserve the visual system established in the authentication and browsing screens.

### Screen 6: Save Confirmation

<img width="377" alt="Screen-6-Save-Confirmation" src="https://github.com/user-attachments/assets/f0e3b819-6671-411d-976e-9a38101993c8" />

### Purpose

The Save Confirmation screen confirms that a short-form video has been successfully added to Centralia. It provides immediate reassurance and offers clear next steps without interrupting the user’s momentum.

### User Flow

1. Users arrive on this screen after selecting **Save Video** or **Save without organizing** from the Save Short Video screen.
2. Centralia displays a success indicator and a summary of the saved video, including its thumbnail, platform, creator, duration, and assigned folder or Unorganized status.
3. Users can select **View Video** to open the Video Detail screen for the newly saved item.
4. Users can select **Add Note** to open a note editor. Saving the note returns the user to this confirmation screen with the update applied.
5. Users can select **Done**:
   - When the save action started inside Centralia, the user returns to Library and sees the newly saved video at the top of the feed.
   - When the save action started from the iOS Share Sheet, the extension closes and returns the user to the original source app.

### Design Decisions

- **Clear completion feedback:** A large checkmark and concise success message make the completed state immediately recognizable. The user does not need to guess whether the video was saved.
- **Confirmation through context:** The saved-video summary includes the thumbnail, source, creator, and duration so users can verify that Centralia stored the correct short-form video.
- **Focused next actions:** The screen offers only three decisions: inspect the saved video, add context through a note, or finish. This prevents unnecessary choices after a successful action.
- **Primary action hierarchy:** **View Video** uses the solid black primary button because it is the most likely next step for users who want to review what they saved. **Add Note** is outlined as a secondary action, while **Done** remains a lightweight completion action.
- **No persistent navigation:** The tab bar is hidden because this is a transitional confirmation state. Users should complete or dismiss the save flow before moving to another main section of the app.
- **Fast return to the user’s context:** The destination of **Done** depends on where the save flow started. This respects the user’s original context and avoids forcing them through unnecessary screens.
- **Consistent short-video language:** The preview uses the same portrait video format and metadata pattern as Library and Search, reinforcing that Centralia manages TikTok videos, Instagram Reels, and YouTube Shorts only.

### Screen 7: Video Detail

<img width="377" alt="Screen-7-Video-Detail" src="https://github.com/user-attachments/assets/06fdd93e-05ee-45d2-b952-6f97e9991a8a" />

### Purpose

The Video Detail screen provides the complete saved representation of one short-form video. It allows users to review its metadata, open the original source, update its organization, add personal context, or remove it from their library.

### User Flow

1. Users open this screen by selecting a video card from Library, Search, Folder Detail, Smart Organization, or Save Confirmation.
2. The user can select the portrait preview to play the available local preview inside Centralia.
3. The user can review the video title, creator, platform, duration, saved date, folder, tags, personal note, and transcript when available.
4. Selecting a tag opens Global Search with that tag already applied.
5. The user can select **Open in TikTok**, **Open in Instagram**, or **Open in YouTube** to open the original video in the corresponding platform.
6. The user can select **Edit Tags** to add or remove tags.
7. The user can select **Move Folder** to assign the video to a different folder.
8. The overflow menu provides additional actions:
   - **Share Link** opens the native iOS Share Sheet with the original video link.
   - **Report** opens a short form for unavailable videos or incorrect metadata.
9. Selecting **Delete** opens a destructive confirmation:
   - Confirming removes the video and returns the user to the originating list.
   - Centralia shows an Undo message after deletion.
   - Cancelling leaves the video unchanged.
10. Selecting Back returns to the original screen while preserving its filters, search query, and scroll position.

### Design Decisions

- **Portrait-first content layout:** The video preview is the dominant visual element because Centralia is built specifically for short-form vertical video. The 9:16 format makes the content immediately recognizable as a TikTok, Instagram Reel, or YouTube Short.
- **Metadata supports rediscovery:** Creator, title, duration, platform, tags, folder, notes, and transcript information are grouped beneath the preview so users can understand why the video was saved and find related content later.
- **Original source remains accessible:** Centralia stores and organizes the saved representation of a video but does not replace its source platform. The platform-specific action clearly communicates where the original video will open.
- **Personal context is valuable:** Notes and tags let users add information that the original platform may not provide, such as why the video is useful or when they want to revisit it.
- **Progressive disclosure:** Secondary actions such as sharing and reporting are placed in the overflow menu to keep the primary interface focused on viewing, organizing, and opening the video.
- **Safe destructive action:** Delete uses red only when the user reaches the irreversible confirmation step. This preserves the semantic meaning of red and reduces the risk of accidental deletion.
- **State preservation:** Back navigation restores the exact previous context. A user who opens a result from a filtered search or folder should not have to recreate their browsing state.
- **Focused navigation:** The tab bar is hidden because Video Detail is a subordinate screen. Back navigation provides a clear and familiar way to return to the originating collection.

### Screen 8: Folders

<img width="377" alt="Screen-8-Folders" src="https://github.com/user-attachments/assets/05a46564-fb14-4740-b31c-88435faecd0d" />

### Purpose

The Folders screen gives users a high-level view of how their saved short-form videos are organized. It provides access to user-created folders, the Unorganized collection, and folder-management actions.

### User Flow

1. Users open this screen by selecting the **Folders** tab in the bottom navigation bar.
2. The user can use the search field to find an existing folder by name.
3. Selecting **New Folder** opens a folder-creation sheet:
   - The user enters a folder name.
   - Selecting Save creates the folder and updates the grid.
   - Selecting Cancel closes the sheet without creating a folder.
4. Selecting a regular folder opens the Folder Detail screen.
5. Selecting **Unorganized** opens the Smart Organization screen.
6. The user can select the search shortcut to move to Global Search when they need to search saved videos rather than folders.
7. The bottom tab bar remains visible, allowing users to move to Library, Search, Save, or Profile.

### Design Decisions

- **Folders as visual collections:** Folders are displayed in a grid instead of a list because they represent distinct collections of saved video content. The layout is easy to scan and feels consistent with the visual nature of Centralia.
- **Unorganized has higher emphasis:** The Unorganized collection uses a black card with a visible pending count. This makes it distinct from regular folders and communicates that it requires attention without treating it as an error.
- **Low-friction folder creation:** The **New Folder** action is visible in the header, allowing users to create a collection exactly when they need one instead of searching through a hidden menu.
- **Folder counts provide context:** Each folder displays the number of saved shorts it contains. This helps users identify active collections before opening them.
- **Search separation:** Folder search is limited to folder names, while Global Search remains responsible for finding videos, creators, tags, and captions. Keeping these purposes separate makes each search interaction easier to understand.
- **Consistent interaction patterns:** Folder cards use familiar folder icons, rounded surfaces, and clear labels. The selected or high-priority state uses black consistently with the rest of the product.
- **Persistent navigation:** Folders is a top-level destination, so the tab bar remains visible. Users can freely move between organizing content and browsing or saving videos.
- **Short-form scope remains visible:** Folder counts are labelled as “shorts,” reinforcing that Centralia is designed only for TikTok videos, Instagram Reels, and YouTube Shorts.

### Screen 9: Folder Detail

<img width="377" alt="Screen-9-Folder-Detail" src="https://github.com/user-attachments/assets/af5a985c-d2ff-47e2-b156-1a470b3d7923" />

### Purpose

The Folder Detail screen allows users to browse, search, filter, and manage the short-form videos stored inside a specific folder.

### User Flow

1. Users open this screen by selecting a folder from the Folders screen or from a folder shortcut in Library.
2. The user can use the search field to search only within the current folder.
3. The user can select a platform chip:
   - **All** displays every video in the folder.
   - **TikTok** displays only saved TikTok videos.
   - **Reels** displays only saved Instagram Reels.
   - **Shorts** displays only saved YouTube Shorts.
4. The user can select **Sort** to reorder the folder by:
   - Recently Saved
   - Oldest Saved
   - Title
5. The user can select **Filters** to apply tag or date filters within the current folder.
6. Selecting a video card opens the Video Detail screen.
7. Selecting Back returns to the Folders screen or the original Library shortcut while preserving the previous context.
8. The overflow menu includes folder-management actions:
   - **Rename Folder** opens a rename form.
   - **Delete Folder** opens a confirmation dialog.
9. If the user confirms folder deletion, the folder is removed but its videos are moved to **Unorganized** rather than being deleted from the library.

### Design Decisions

- **Scoped search and filtering:** Search, sorting, and filters apply only to the current folder. This helps users narrow a specific collection without affecting the rest of their library.
- **Consistent video-card system:** The screen uses the same portrait masonry cards as Library and Global Search. This maintains visual consistency and preserves the key context of each saved short: platform, play affordance, duration, creator, and caption.
- **Simple source filters:** Platform chips give users a fast way to focus on one content source without opening an additional menu. Black indicates the currently active filter.
- **Folder context is always visible:** The folder name appears in the header so users always know where they are. Back navigation provides a clear route to the parent collection.
- **Flexible organization:** Sort and filter controls support different ways of revisiting content. A user may remember when a video was saved, its title, its tags, or its platform.
- **Safe folder deletion:** Deleting a folder does not delete its videos. Moving content to Unorganized protects the user’s library and makes the action reversible in practice.
- **Progressive disclosure for management:** Rename and Delete Folder are placed in the overflow menu because they are less frequent actions than browsing or filtering videos.
- **Focused subordinate navigation:** The tab bar is hidden because Folder Detail is a child screen within the Folders flow. This gives more vertical space to the video collection and keeps navigation focused on the current folder.

### Screen 10: Smart Organization

<img width="377" alt="Screen-10-Smart-Organization" src="https://github.com/user-attachments/assets/0272540e-d951-4b2b-8b63-fd2c42e20735" />

### Purpose

The Smart Organization screen helps users review and categorize videos in the Unorganized collection. It suggests a relevant folder for each saved short while allowing the user to accept, change, or skip every recommendation.

### User Flow

1. Users open this screen by selecting the **Unorganized** collection from the Folders screen.
2. Centralia displays the number of videos waiting to be organized.
3. Each suggestion card presents one saved short-form video with its portrait thumbnail, platform, creator, duration, caption, and suggested folder.
4. The user can select:
   - **Accept** to move the video into the suggested folder.
   - **Change** to open the folder picker and select a different folder.
   - **Skip** to leave the video in Unorganized and move it to the end of the current queue.
5. Selecting the video thumbnail or title opens Video Detail.
6. After **Accept** or a confirmed **Change**, the card is removed, the pending count decreases, and the next video is presented.
7. If there are no remaining actionable cards, Centralia displays a completion state.
8. Selecting **Back to Folders** from the completion state returns the user to the updated Folders screen.
9. The bottom tab bar remains visible, allowing users to leave the organization flow at any time.

### Design Decisions

- **User remains in control:** Folder suggestions are recommendations, not automatic actions. Every video requires an explicit user decision, preserving trust in the organization process.
- **One decision at a time:** Presenting a single suggestion card reduces cognitive load. Users can make a fast decision without comparing multiple complex controls at once.
- **Context-rich recommendations:** The card includes the portrait preview, platform, creator, duration, and caption so users can understand the video before accepting a suggested folder.
- **Accept, Change, and Skip create flexible paths:** Users can accept a useful suggestion immediately, choose a more appropriate folder, or defer the decision without losing the video.
- **Unorganized is not treated as failure:** The flow frames unorganized content as a manageable queue. This supports quick capture during everyday use and makes later organization feel lightweight rather than punitive.
- **Visible progress:** The pending count gives users a sense of progress as videos are organized. It also makes the task feel finite and encourages completion.
- **Consistent video representation:** The same 9:16 preview pattern used in Library, Search, and Folder Detail reinforces Centralia’s exclusive focus on short-form videos.
- **Persistent navigation:** The tab bar remains visible because Smart Organization can involve multiple decisions. Users should always be able to leave the triage process and return later without feeling trapped.
- **Completion state:** When the queue is empty, the interface replaces action controls with a clear completion message and a direct path back to Folders, giving the task a satisfying and understandable ending.

### Screen 11: Profile

<img width="377" alt="Screen-11-Profile" src="https://github.com/user-attachments/assets/eae223ea-217e-44ee-8cae-e5559d6c06e4" />

### Purpose

The Profile screen is the account and library-management destination for Centralia. It gives users access to their identity, account settings, storage information, saved-content statistics, export options, and sign-out controls.

### User Flow

1. Users open this screen by selecting the **Profile** tab in the bottom navigation bar.
2. The user can review their profile information, including their name, email address, and Centralia membership status.
3. Selecting **Edit Profile** opens a profile editor:
   - The user can update their personal information.
   - Selecting Save applies the changes and returns to Profile.
   - Selecting Cancel returns without changes.
4. Selecting **Change Password** opens the password-update flow:
   - The user enters their current password and a new password.
   - A successful update returns to Profile with a confirmation message.
5. Selecting **Notification Preferences** opens notification settings. Changes are saved as users toggle their preferences.
6. The user can review their library summary, including saved shorts, folders, and videos still waiting to be organized.
7. The platform summary shows how many saved videos come from TikTok, Instagram Reels, and YouTube Shorts.
8. The user can review current storage usage and select **Export Library Data** to generate an export of their saved metadata.
9. Selecting **Sign Out** opens a confirmation dialog:
   - Confirming signs the user out, clears the authenticated navigation stack, and returns to Log In.
   - Cancelling closes the confirmation dialog and keeps the user signed in.
10. The bottom tab bar remains visible because Profile is a top-level destination.

### Design Decisions

- **Account information is separated from actions:** The identity card gives users a clear view of who is signed in before presenting settings or destructive actions.
- **Library summary creates value visibility:** Showing saved shorts, folders, and unorganized videos reminds users of the value of their personal Centralia library and makes the Profile screen more useful than a simple settings page.
- **Platform distribution reinforces product scope:** TikTok, Instagram Reels, and YouTube Shorts are displayed as separate counts, reinforcing that Centralia is a dedicated short-form video library rather than a generic bookmarking tool.
- **Settings use familiar rows:** Edit Profile, Change Password, and Notification Preferences use standard iOS-style rows with chevrons. This makes the interaction predictable and signals that each row leads to a focused settings screen.
- **Storage information is transparent:** The storage progress indicator and export option make users aware of how their data is handled and give them control over their saved library.
- **Sign Out remains a normal primary action:** The Profile screen uses a black Sign Out button because leaving an account is an intentional but not irreversible action. Red is reserved only for the final confirmation when users explicitly commit to signing out.
- **Safe account action:** The confirmation step prevents accidental sign-outs and follows the same semantic colour rule used for other destructive or disruptive actions.
- **Persistent navigation:** Profile is part of the primary tab structure, so the bottom navigation remains visible. Users can move directly back to Library, Search, Save, or Folders.
- **Clear visual hierarchy:** Large statistics, high-contrast summary cards, and neutral settings surfaces make account information easy to scan while preserving the calm Centralia visual language.