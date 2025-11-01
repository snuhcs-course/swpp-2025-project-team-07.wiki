# Project: Clone

<img width="300" height="300" alt="clone_logo_trans" src="https://github.com/user-attachments/assets/db462cde-a525-4ea8-9460-8813f3f53ad8" />

## Table of Contents
1. [Document Revision History](#document-revision-history)
2. [Project Abstract](#project-abstract)
3. [Customer](#customer)
4. [Competitive Landscape](#competitive-landscape)
5. [Functional Requirements](#functional-requirements)
   - [User Stories](#user-stories)
     - [Epic 1: User Account & Profile Management](#epic-1-user-account--profile-management)
     - [Epic 2: Core Chat Experience](#epic-2-core-chat-experience)
     - [Epic 3: Chat History & Management](#epic-3-chat-history--management)
     - [Epic 4: Screen Recording & Memory Management](#epic-4-screen-recording--memory-management)
     - [Epic 5: Privacy & Security](#epic-5-privacy--security)
     - [Epic 6: Advanced Personalization Features with Recorded Contents](#epic-6-advanced-personalization-features-with-recorded-contents)
     - [Epic 7: Service Discovery and Client Access](#epic-7-service-discovery-and-client-access)
6. [Non-functional Requirements](#non-functional-requirements)
7. [User Interface Requirements](#user-interface-requirements)

# Document Revision History

| Version | Date       | Username     | Key Changes                               |
|---------|------------|--------------|-------------------------------------------|
| 1.0     | 2025-09-23 | leejoey0921  | Initial Draft [no contents]               |
| 1.1     | 2025-10-04 | Jun-0913     | Initial Version                           |
| 1.2     | 2025-10-05 | cloneisme    | Update non-functional requirements.       |
| 1.3     | 2025-10-06 | cloneisme    | Update logo.                              |
| 1.4     | 2025-10-30 | Jun-0913     | Add Epic 7(about landing page)            |
| 1.5     | 2025-11-01 | Jun-0913     | Revise Data Flow Visualization            |
---
# Project Abstract

**Clone** is a desktop app that creates a highly personalized AI assistant by continuously recording and understanding your digital activities. Built with Electron, Clone captures everything you see and do on your screen—from YouTube videos you watch to messages you receive—and makes this context instantly searchable through natural language queries. Instead of manually copying and pasting information, users can simply ask "What were the shoes mentioned in the fashion video I watched earlier?" or "Suggest a response to James's message" and receive contextually aware, personalized answers. The system performs on-device LLM inference and leverages Retrieval-Augmented Generation (RAG) with your screen history to provide uniquely tailored responses that no cloud-based AI can match. To enable this unprecedented level of personalization, Clone employs homomorphic encryption, ensuring that your complete digital history remains private and secure—processed locally and stored as encrypted vectors that even the service provider cannot interpret. Clone transforms passive screen time into an active, queryable memory that makes AI assistance truly personal.

---
# Customer

* **General Audience:** Productivity-focused individuals, knowledge workers, content creators, and lifelong learners who spend significant time on their computers and want AI assistance that understands their unique context, habits, and history without manual data entry or context switching.
* **Specific Customer Types:**
    * Information Synthesizers: Researchers, students, and professionals who consume large amounts of content (articles, videos, documents) and need to quickly recall and connect information across different sources. They want to ask "What did that expert say about climate policy in the podcast I listened to last week?" without searching through browser history.
    * Communication Power Users: People who manage multiple conversations across various platforms (email, Slack, messaging apps) and desire context-aware response suggestions. They benefit from queries like "Draft a professional response to the proposal I received from Sarah this morning" without copying the original message.
    * Personalization Enthusiasts: Early adopters who want AI that truly knows them—understanding their preferences, interests, work patterns, and personal context accumulated over time. They seek an AI assistant that evolves with them, learning from every interaction and screen they view.
    * Privacy-Aware Professionals: Individuals who want deep personalization but refuse to upload their entire digital life to external servers. They value the ability to have a completely personalized AI experience while maintaining full control over their data through local processing and encryption.

---
# Competitive Landscape

Clone differentiates itself by making your entire digital history searchable and usable as context for AI interactions. While ChatGPT uses chat history and user-provided memory for RAG, Clone automatically captures and indexes your screen activity—enabling queries about anything you've seen or done on your computer without manual input. Unlike Cluely's stealth meeting assistance or Limitless's audio-only wearable approach, Clone combines comprehensive visual context capture with on-device processing and homomorphic encryption for true privacy-preserving personalization.

| Feature / Competitor | ChatGPT | [Cluely](https://cluely.com/) |[Limitless](https://www.limitless.ai/) | Ours (Clone) |
|----------------------|---------|--------|-----------|--------------|
| Continuous Screen Recording | X | O | X | O |
| RAG Context Source | Chat history + Manual memory | Screen + Audio | Audio only | Chat history + Screen recording |
| Natural Language Search of Screen History | X | X | X | O |
| On-Device LLM Inference | X | X | X | O |
| Homomorphic Encryption | X | X | X | O |
| Zero Server-Side Plaintext Access | X | X | X | O |
| Contextual Suggested Replies | O | O | O | O |
| Cross-Platform Desktop Support | O | O | X (wearable) | O |
| Data Flow Visualization | X | X | X | O |

---
# Functional Requirements

## User Stories

### Epic 1: User Account & Profile Management
*Stories related to user authentication, profiles, and personal settings.*

* **Story 1.1: Secure Sign-up and Login**
  
  **As a** new user, **I want** to sign up and log in securely, **so that** I can use Clone with my own encrypted data and personalized context.
  
  **User Acceptance Criteria:**
  * **Scenario:** Successful user registration
    * **Given** I am on the registration page
    * **When** I enter a valid email and a strong password
    * **Then** my account is created, encryption keys are generated locally on my device, and I am logged in to the main interface

* **Story 1.2: View Profile and Preferences**
  
  **As a** user, **I want** to view my profile and preferences, **so that** I can ensure the AI model settings, screen recording options, and UI align with my needs.
  
  **User Acceptance Criteria:**
  * **Scenario:** Accessing profile information
    * **Given** I am logged in
    * **When** I navigate to the profile settings page
    * **Then** I can see my account details, current LLM model selection, screen recording status, and UI preferences

* **Story 1.3: Edit Profile and Preferences**
  
  **As a** user, **I want** to edit my profile and preferences, **so that** I can adjust the AI model parameters, and UI theme to suit my workflow.
  
  **User Acceptance Criteria:**
  * **Scenario:** Modifying user preferences
    * **Given** I am on the profile settings page
    * **When** I change my AI model settings, or select a different theme, and click save
    * **Then** my preferences are updated immediately and reflected throughout the application

---

### Epic 2: Core Chat Experience
*Stories focused on the primary interaction with the LLM assistant.*

* **Story 2.1: Start a Chat and Get Fast Responses**
  
  **As a** user, **I want** to start a chat and see responses quickly, **so that** I can use the LLM like a normal assistant without frustrating delays.
  
  **User Acceptance Criteria:**
  * **Scenario:** Seamlessly initiate a conversation
    * **Given** I am on the main chat screen
    * **When** I type a message in the chat box and press enter
    * **Then** my message appears in the chat history and the LLM begins processing immediately with a visual indicator
  * **Scenario:** Receive a timely response
    * **Given** I have sent a message to the LLM
    * **When** the LLM has processed my query using on-device inference
    * **Then** I should see a response appear in the chat within 3 seconds for standard queries

* **Story 2.2: Maintain Conversation Context**
  
  **As a** user, **I want** the LLM to maintain context throughout the chat session, **so that** I can have a coherent and continuous conversation without needing to repeat previous information.
  
  **User Acceptance Criteria:**
  * **Scenario:** Context-aware follow-up questions
    * **Given** I am in an ongoing conversation about a specific topic
    * **When** I ask a follow-up question without restating the context
    * **Then** the LLM understands the reference and provides a relevant response based on the conversation history

* **Story 2.3: Get Personalized Responses Using My Screen History**
  
  **As a** user, **I want** the LLM to use my recorded screen history as context through RAG, **so that** I receive personalized answers that reference my actual activities without manual context provision.
  
  **User Acceptance Criteria:**
  * **Scenario:** Context-aware query about past screen content
    * **Given** I watched a YouTube video about sneakers two hours ago and the screen recorder captured it
    * **When** I ask "What were the shoe brands mentioned in the video I watched earlier?"
    * **Then** the LLM retrieves relevant segments from my encrypted screen history and provides an accurate answer with specific brand names

---

### Epic 3: Chat History & Management
*Stories related to managing and navigating past conversations.*

* **Story 3.1: View Paginated Chat List**
  
  **As a** returning user, **I want** a paginated chat list with last-message preview, **so that** I can find the right conversation thread quickly without scrolling endlessly.
  
  **User Acceptance Criteria:**
  * **Scenario:** Browsing past conversations
    * **Given** I have multiple chat sessions from previous days
    * **When** I open the chat history sidebar
    * **Then** I see a paginated list showing each chat's title, timestamp, and preview of the last message, with 20 chats per page

* **Story 3.2: Rename Chats with Auto-Suggestions**
  
  **As a** chat owner, **I want** inline rename functionality with auto-suggested titles, **so that** I don't have to manually type descriptive names for my conversations.
  
  **User Acceptance Criteria:**
  * **Scenario:** Renaming a conversation efficiently
    * **Given** I have a chat session that needs a better title
    * **When** I click on the chat title to rename it
    * **Then** the system suggests 3 contextually relevant titles based on the conversation content, and I can either select one or type my own

* **Story 3.3: Delete Chats with Confirmation and Undo**
  
  **As a** cautious user, **I want** delete confirmation with a brief undo period, **so that** I can recover from accidental deletions.
  
  **User Acceptance Criteria:**
  * **Scenario:** Safely deleting a conversation
    * **Given** I want to delete a chat from my history
    * **When** I click delete and confirm the action
    * **Then** the chat is removed from the list, a notification appears with an "Undo" button for 10 seconds, and if I don't undo, the chat is permanently deleted along with its encrypted data

---

### Epic 4: Screen Recording & Memory Management
*Stories focused on capturing, storing, and managing screen context.*

* **Story 4.1: Enable Screen Recording with Clear Consent**
  
  **As a** privacy-conscious user, **I want** a clear consent UI and persistent notification when recording is active, **so that** I know exactly what's being captured and can stop anytime.
  
  **User Acceptance Criteria:**
  * **Scenario:** First-time screen recording setup
    * **Given** I am setting up Clone for the first time
    * **When** I reach the screen recording setup step
    * **Then** I see a clear explanation of what will be recorded, how it's encrypted, where it's stored, and a prominent toggle to enable/disable the feature
  * **Scenario:** Active recording indicator
    * **Given** screen recording is enabled
    * **When** I am using my computer
    * **Then** I see a persistent but unobtrusive indicator showing that recording is active, with quick access to pause or stop

* **Story 4.2: View and Manage Recorded Memories**
  
  **As a** user, **I want** to browse, search, and selectively delete my recorded screen memories, **so that** I maintain control over what context is stored and used by the AI.
  
  **User Acceptance Criteria:**
  * **Scenario:** Accessing memory management
    * **Given** I have been using Clone with screen recording for several days
    * **When** I navigate to the Memory Management interface
    * **Then** I can see a timeline view of my recorded screens (represented as thumbnails or text summaries), filter by date or application, search by content, and delete individual memories or bulk selections

---

### Epic 5: Privacy & Security
*Stories focused on data encryption, consent, and transparency.*

* **Story 5.1: On-Device Encryption Before Cloud Sync**
  
  **As a** user, **I want** my captured screen content to be embedded on-device and encrypted homomorphically before cloud sync, **so that** the server never sees my plaintext data.
  
  **User Acceptance Criteria:**
  * **Scenario:** Secure data processing workflow
    * **Given** screen recording has captured new content
    * **When** the content is processed for storage
    * **Then** it is embedded into vectors locally on my device, encrypted using homomorphic encryption, and only the encrypted vectors are synced to cloud storage
  * **Scenario:** Verification of encryption
    * **Given** I want to verify my data is protected
    * **When** I access the Data Flow Visualization
    * **Then** I can see a real-time diagram showing data remaining in plaintext only on my device, with clear indicators that all cloud-bound data is encrypted


* **Story 5.2: Transparent Processing Visibility During Query**

  **As a** user, **I want** to see what happens behind the scenes when Clone generates a response, **so that** I can understand the processing steps and trust that my data is being handled securely.

  **User Acceptance Criteria:**

  * **Scenario:** Understanding processing during response generation
    * **Given** I have submitted a query to Clone
    * **When** the system is generating a response
    * **Then** I see real-time status indicators showing:
      - "🔍 Searching your memories..." (Retrieval phase with encrypted search)
      - "🔐 Processing securely..." (Embedding generation)
      - "✨ Generating response..." (RAG with retrieved context)
    * **And** I can see the approximate time spent on each phase
    * **And** I can optionally expand to see technical details (e.g., "Retrieved 5 relevant memories", "Processing encrypted data")

  * **Scenario:** Learning about the security process
    * **Given** I want to understand how my data stays private
    * **When** I visit the landing page's "How It Works" section
    * **Then** I see a detailed visual diagram showing:
      - Screen capture (on device)
      - Local embedding generation
      - Homomorphic encryption
      - Encrypted cloud sync
      - Secure retrieval process
    * **And** the diagram uses color coding to distinguish encrypted vs. plaintext data
    * **And** I can understand the full security architecture before using the service

---

### Epic 6: Advanced Personalization Features with Recorded Contents
*Stories that provide enhanced ways of interacting with the user's recorded context.*

* **Story 6.1: Natural Language Search of Past Screen Content**
  
  **As a** user, **I want** to retrieve information about my past actions or previously viewed screens using natural language queries, **so that** I can instantly access information without remembering where or when I saw it.
  
  **User Acceptance Criteria:**
  * **Scenario:** Searching for past content
    * **Given** I watched a tutorial video about Python yesterday
    * **When** I ask "What was the library recommended in the Python video I watched yesterday?"
    * **Then** the system searches my encrypted screen recordings using semantic similarity, retrieves the relevant segment, and provides an accurate answer with the library name
  * **Scenario:** Cross-application search
    * **Given** I read an article in my browser and received a related message in Slack
    * **When** I ask "What did the article about AI say, and how did my colleague respond?"
    * **Then** the system retrieves context from both applications and synthesizes a coherent answer

* **Story 6.2: Contextual Suggested Replies**
  
  **As a** user, **I want** the system to automatically suggest replies to recent messages shown on my screen without me providing explicit context, **so that** I can respond quickly and appropriately.
  
  **User Acceptance Criteria:**
  * **Scenario:** Smart reply generation
    * **Given** I received a message from James asking "Are you free for lunch tomorrow?"
    * **When** the screen recorder captures this message and I open Clone
    * **Then** the system proactively suggests contextually appropriate responses like "Yes, what time works for you?" or "Sorry, I have a meeting then" without me copying the message

* **Story 6.3: Timeline View of Digital Activities**
  
  **As a** user, **I want** to view a visual timeline of my recorded activities, **so that** I can browse my digital history and rediscover content I've interacted with.
  
  **User Acceptance Criteria:**
  * **Scenario:** Browsing activity history
    * **Given** I want to recall what I worked on last Tuesday
    * **When** I navigate to the Timeline view and select last Tuesday
    * **Then** I see a chronological visualization of my screen activities (websites visited, documents edited, videos watched) with thumbnails or text summaries, encrypted locally and decrypted only for display

---

### Epic 7: Service Discovery and Client Access

*Stories related to the public landing page (https://clone.is/) for information and client distribution.*

* **Story 7.1: Discover Service Information**
  
  **As a** potential user visiting `https://clone.is/`, **I want** to quickly understand the service's purpose, key features (like screen recording and RAG), and its strong privacy commitments, **so that** I can make an informed decision about whether to download and use 'Clone'.
  
  **User Acceptance Criteria:**
  * **Scenario:** Understanding the value proposition
    * **Given** I land on `https://clone.is/`
    * **When** I view the main "hero" section
    * **Then** I can clearly understand the service's main value proposition (e.g., personalized AI based on screen history)
  * **Scenario:** Exploring features and privacy
    * **Given** I am on the landing page
    * **When** I scroll down through the page
    * **Then** I can find distinct sections explaining core features, the technology (RAG, on-device LLM), and the privacy model (homomorphic encryption)

* **Story 7.2: Download the Client**
  
  **As a** new user, **I want** to find a clear and prominent call-to-action (CTA) on `https://clone.is/` to download the client, **so that** I can install 'Clone' on my desktop.
  
  **User Acceptance Criteria:**
  * **Scenario:** Locating the download
    * **Given** I am on the landing page
    * **When** I look for a way to get the application
    * **Then** I can easily find a "Download" or "Get Started" button
  * **Scenario:** Receiving the correct installer
    * **Given** I click the download button
    * **When** I am prompted to download
    * **Then** the website provides the correct installer file (e.g., `.dmg`, `.exe`) for my operating system, either via auto-detection or manual selection

---
# Non-functional Requirements

* **Personalization Quality:** The RAG-enhanced LLM must successfully retrieve relevant context from screen recordings with at least 80% accuracy for queries about recent activities (within the past week). Responses must demonstrably incorporate user-specific context that generic LLMs cannot provide.

* **Response Latency:** Standard chat queries must complete within 5 seconds, including search, return, and on-device model inference.

* **Security & Privacy:** All screen recordings must be AES-encrypted before leaving the device, while embeddings must be HE-encrypted to enable secure vector database operations. Secret keys must be stored and managed exclusively on the user's device. The system must protect against malicious attacks, ensuring zero plaintext exposure to service providers.

* **Recording Performance:** Screen recording must operate continuously with minimal performance impact—less than 10% CPU usage during idle periods and no more than 15% during active recording. Recording must not cause noticeable lag or frame drops in user applications.

* **Storage Efficiency:** Encrypted screen recordings must be efficiently compressed and stored.

* **Reliability:** The application must maintain 99% uptime for local operations. Screen recording must handle application crashes gracefully.

* **Transparency:** All cryptographic operations, data capture events, and RAG processes must be visualizable through the Data Flow Visualization interface, enabling users to verify that personalization doesn't compromise privacy.

* **Cross-Platform Compatibility:** Electron-based application must run smoothly on Windows, macOS, and Linux desktop environments with consistent functionality across all platforms.

---
# User Interface Requirements

[Figma](https://www.figma.com/make/UeSqCcHQV2wrSOyU1SA2LU/Desktop-App-Auth-Flow?node-id=0-1&t=N8JFKqT925rcPs5s-1)

## Implemented Screens

### 1. Sign In Screen
**Purpose:** Initial authentication screen for returning users.

**Layout & Components:**
- **App Icon:** Clone logo displayed at the top center
- **Header:** "Welcome back" with subtitle "Sign in to your account to continue"
- **Email Address Field:**
  - Label: "Email address"
  - Input field with envelope icon
  - Placeholder: "Enter your email"
- **Password Field:**
  - Label: "Password"
  - Input field with lock icon
  - Placeholder: "Enter your password"
  - Eye icon button to toggle password visibility
- **Forgot Password Link:** Right-aligned below password field
- **Sign In Button:** Full-width primary button
- **Divider:** "or" text centered with horizontal lines
- **Sign Up Link:** "Don't have an account? Sign up" with "Sign up" as clickable link

**User Interactions:**
- Click "Sign up" → Navigate to Sign Up screen
- Click "Forgot password?" → Navigate to Password Recovery flow
- Enter credentials and click "Sign in" → Validate and navigate to Main Chat Interface
- Toggle password visibility using eye icon

**Error Handling:**
- Invalid email format: Display "Please enter a valid email address"
- Wrong credentials: Display "Invalid email or password"
- Network error: Display "Connection failed. Please try again"
- Empty fields: Display "Please fill in all fields"

**Figma Reference:**

<img width="560" height="240" alt="Image" src="https://github.com/user-attachments/assets/699b494f-c58b-4cb5-9814-5a87151ce5c1" />

---

### 2. Sign Up Success Screen
**Purpose:** Confirmation screen shown immediately after successful account creation.

**Layout & Components:**
- **Success Icon:** Green checkmark with sparkle animation
- **Header:** "Welcome aboard!"
- **Subtitle:** "Your account has been successfully created"
- **Welcome Message:** "Hi there! We're excited to have you join our community."
- **User Email Display:** Shows the registered email address (e.g., "2668992@snu.ac.kr")
- **What's Next Section:**
  - "Complete your profile setup"
  - "Explore our features and tools"
  - "Connect with your team"
- **Continue Button:** "Continue to app →" full-width primary button

**User Interactions:**
- Click "Continue to app" → Navigate to Main Chat Interface
- Automatic key generation happens in background during this screen

**Success Flow:**
- User completes sign up → Encryption keys generated locally → Success screen shown → User clicks continue → Main Chat Interface

**Figma Reference:**

<img width="560" height="240" alt="Image" src="https://github.com/user-attachments/assets/b1867dc4-b2fd-426b-88cb-6bb38052a1b7" />

---

### 3. Main Chat Interface
**Purpose:** Primary workspace for AI conversations with context-aware assistance.

**Layout & Components:**

**Left Sidebar (Chat History):**
- **New Chat Button:** "＋ New Chat" button at the top
- **Chat List:**
  - Each chat item displays:
    - Chat icon/avatar
    - Chat title (e.g., "Project Planning Assistant", "Code Review Helper")
    - Preview of last message
    - Timestamp (e.g., "Just now", "1h ago")
  - Three-dot menu (⋯) for additional options on hover
- **App Version:** "AI Chat Assistant v1.0" displayed at bottom

**Center Panel (Conversation Area):**
- **Chat Header:**
  - AI icon/avatar
  - Message count indicator (e.g., "1 messages")
  - User profile icon (right side)
- **Message Display:**
  - AI messages with avatar and timestamp
  - User messages (not shown in current screenshot but will be right-aligned)
  - Timestamp format: "오후 08:31"
- **Empty State:** Large conversation area ready for messages

**Bottom Input Area:**
- **Message Input Field:**
  - Placeholder: "Type your message..."
  - Multi-line text input support
  - Send button (paper plane icon) on the right
- **Helper Text:** "Press Enter to send, Shift + Enter for new line"

**User Interactions:**
- Click "＋ New Chat" → Start a new conversation
- Click on chat in sidebar → Switch to that conversation
- Type message and press Enter → Send message to AI
- Click three-dot menu → Rename, delete, or manage chat
- Click user profile icon → Open Settings

**Features to be Implemented:**
- Visual indicator when AI is retrieving context from screen recordings
- Loading animations during LLM inference
- Screen recording status indicator in header
- Quick access to Memory Management and Data Flow Visualization

**Error Handling:**
- Network error during message send: Display "Failed to send message" with retry option
- LLM inference failure: Display "Unable to generate response. Please try again."
- Long response time: Show loading indicator with "Generating response..."

**Figma Reference:**

<img width="560" height="240" alt="Image" src="https://github.com/user-attachments/assets/39ea5471-6bb4-4902-8cc5-6dd9baefd19d" />

---

### 4. Settings Screen
**Purpose:** User profile and application configuration.

**Layout & Components:**

**Modal/Overlay Design:**
- Close button (×) in top-right corner
- Settings icon and "Settings" header

**Left Navigation Panel:**
- **Profile** (currently selected, highlighted)
- **Appearance**
- **Notifications**
- **Privacy**

**Right Content Area (Profile Settings):**
- **Profile Photo Section:**
  - Circular avatar with user initials (e.g., "AJ")
  - "Change Photo" button
  - Supported formats: "JPG, PNG or GIF. Max size 2MB"
- **Full Name Field:**
  - Label: "Full Name"
  - Input field with current value (e.g., "Alex Johnson")
- **Email Address Field:**
  - Label: "Email Address"
  - Input field with current value (e.g., "alexjohnson@example.com")
- **Action Buttons:**
  - "Cancel" button (secondary)
  - "Save Changes" button (primary, black)

**User Interactions:**
- Click settings tabs → Switch between Profile, Appearance, Notifications, Privacy
- Click "Change Photo" → Open file picker for image upload
- Edit Full Name or Email → Enable "Save Changes" button
- Click "Cancel" → Discard changes and close settings
- Click "Save Changes" → Update profile information and show success message
- Click × or outside modal → Close settings

**Additional Settings Sections (To be implemented):**
- **Appearance:**
  - Theme selector: Light / Dark / System
  - Font size adjuster
  - Display density options
- **Notifications:**
  - Enable/disable desktop notifications
  - Sound preferences
  - Message preview settings
- **Privacy:**
  - Screen recording controls
  - Data retention policies
  - Encryption key management
  - Export/delete account data

**Error Handling:**
- Invalid email format: Display "Please enter a valid email address"
- Image too large: Display "Image must be smaller than 2MB"
- Network error on save: Display "Failed to save changes" with retry option
- Successful save: Display "Profile updated successfully" toast notification

**Figma Reference:**

<img width="560" height="240" alt="Image" src="https://github.com/user-attachments/assets/53784960-cd3d-4592-8a18-e47a4b9ea211" />

---

## Screens to be Implemented

### 5. Memory Management Interface
**Purpose:** Dashboard for viewing, searching, and managing recorded screen context and chat history.

**Planned Components:**
- **Overview Dashboard:**
  - Total memories count and storage usage
  - Breakdown: Chat history vs. Screen recordings
  - Encryption status indicators
- **Timeline View:**
  - Chronological visualization of screen captures
  - Filter by date range, application, content type
  - Thumbnail/preview for each memory
  - Delete and export options
- **Search Functionality:**
  - Natural language search bar
  - Semantic search through encrypted memories
  - Results with relevance scoring
- **Settings:**
  - Retention period configuration
  - Auto-delete policies
  - Recording frequency options
  - Excluded applications list

---

### 6. Screen Recorder Setup Wizard
**Purpose:** Guided onboarding flow for enabling and configuring screen recording feature.

**Planned Steps:**
1. **Introduction:**
   - Explanation of personalization benefits
   - Visual diagram of data flow
   - Privacy guarantees
   - "Enable" or "Skip" options

2. **Permissions:**
   - OS-level screen recording permission request
   - Platform-specific instructions
   - Test recording functionality

3. **Configuration:**
   - Recording frequency selection
   - Application exclusions
   - Storage limits
   - Confirmation of active recording

---

### 7. Processing Status Indicators (In-Chat Processing Display)
**Purpose:** Real-time visibility into query processing steps to build trust and understanding of the system's secure operation.

**Location:** Within the Main Chat Interface, displayed during response generation

**Components:**
- **Phase Indicators:**
  - 🔍 "Searching your memories..." (Retrieval phase)
  - 🔐 "Processing securely..." (Embedding generation with encrypted data)
  - ✨ "Generating response..." (RAG with retrieved context)
- **Timing Information:**
  - Real-time elapsed time for current phase
  - Optional: breakdown of time spent per phase after completion
- **Expandable Details (Optional):**
  - "Retrieved 5 relevant memories"
  - "Processing encrypted data"
  - "Secure search completed"
  - Technical metrics (latency, number of embeddings searched)
---

## Navigation Flow

```
Sign In Screen
    ↓ (successful login)
Main Chat Interface (default landing)
    ↔ (sidebar) Chat History
    → (profile icon) Settings
        → Profile / Appearance / Notifications / Privacy tabs
    → (future) Memory Management
    → (future) Data Flow Visualization
    
Sign Up → Success Screen → Main Chat Interface

First-time users (future):
Sign Up → Success → Screen Recorder Setup Wizard → Main Chat Interface
```

---