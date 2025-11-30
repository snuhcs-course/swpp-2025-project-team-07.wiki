# Project: Clone

<img width="300" height="300" alt="clone_logo_trans" src="https://github.com/user-attachments/assets/db462cde-a525-4ea8-9460-8813f3f53ad8" />

## Table of Contents
1. [Document Revision History](#document-revision-history)
2. [Project Abstract](#project-abstract)
3. [Customer](#customer)
4. [Competitive Landscape](#competitive-landscape)
5. [Functional Requirements](#functional-requirements)
   - [User Stories](#user-stories)
     - [Epic 1: User Account Management](#epic-1-user-account-management)
     - [Epic 2: Core Chat Experience](#epic-2-core-chat-experience)
     - [Epic 3: Chat Memory & Context Recall](#epic-3-chat-memory--context-recall)
     - [Epic 4: Screen Recording & Visual Memory](#epic-4-screen-recording--visual-memory)
     - [Epic 5: Chat Session Management](#epic-5-chat-session-management)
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
| 2.0     | 2025-11-30 | Jack-Chun    | Major revision aligned with UAT documents |


# Project Abstract

**Clone** is a desktop app that creates a highly personalized AI assistant by continuously recording and understanding your digital activities. Built with Electron, Clone captures everything you see and do on your screen—from YouTube videos you watch to messages you receive—and makes this context instantly searchable through natural language queries. Instead of manually copying and pasting information, users can simply ask "What were the shoes mentioned in the fashion video I watched earlier?" or "Suggest a response to James's message" and receive contextually aware, personalized answers. The system performs on-device LLM inference and leverages Retrieval-Augmented Generation (RAG) with your screen history to provide uniquely tailored responses that no cloud-based AI can match. To enable this unprecedented level of personalization, Clone employs homomorphic encryption, ensuring that your complete digital history remains private and secure—processed locally and stored as encrypted vectors that even the service provider cannot interpret. Clone transforms passive screen time into an active, queryable memory that makes AI assistance truly personal.


# Customer

* **General Audience:** Productivity-focused individuals, knowledge workers, content creators, and lifelong learners who spend significant time on their computers and want AI assistance that understands their unique context, habits, and history without manual data entry or context switching.
* **Specific Customer Types:**
    * Information Synthesizers: Researchers, students, and professionals who consume large amounts of content (articles, videos, documents) and need to quickly recall and connect information across different sources. They want to ask "What did that expert say about climate policy in the podcast I listened to last week?" without searching through browser history.
    * Communication Power Users: People who manage multiple conversations across various platforms (email, Slack, messaging apps) and desire context-aware response suggestions. They benefit from queries like "Draft a professional response to the proposal I received from Sarah this morning" without copying the original message.
    * Personalization Enthusiasts: Early adopters who want AI that truly knows them—understanding their preferences, interests, work patterns, and personal context accumulated over time. They seek an AI assistant that evolves with them, learning from every interaction and screen they view.
    * Privacy-Aware Professionals: Individuals who want deep personalization but refuse to upload their entire digital life to external servers. They value the ability to have a completely personalized AI experience while maintaining full control over their data through local processing and encryption.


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


# Functional Requirements

## User Stories

### Epic 1: User Account Management
*Stories related to user registration, authentication, and session persistence.*

**Requirement:** As a new user, I want to register an account with email and password and then log in, so that I can securely access my personalized AI assistant and have my data saved across sessions.

#### Story 1.1: User Registration

**As a** new user,
**I want** to create an account with my email, username, and password,
**so that** I can have my own personalized AI assistant with my data saved securely.

**Acceptance Criteria:**

* **Scenario 1:** Access sign up form
  * **Given** App is launched and user is on login screen
  * **When** I click "Sign up" link below the login form
  * **Then** Sign up form is displayed with email, username, password, confirm password fields and terms checkbox

* **Scenario 2:** Password mismatch validation (Negative)
  * **Given** User is on sign up form
  * **When** I enter different values in password and confirm password fields
  * **Then** Error message "Passwords do not match" appears below confirm password field

* **Scenario 3:** Duplicate email validation (Negative)
  * **Given** User is on sign up form with an email already registered in the system
  * **When** I enter an email that is already registered and submit
  * **Then** Error message "user with this email already exists." appears

* **Scenario 4:** Successful registration (Positive)
  * **Given** User is on sign up form
  * **When** I enter valid email, username (2+ chars), strong password (8+ chars with uppercase, lowercase, number), check terms, and click Create account
  * **Then** Account is created, user is automatically logged in, and main chat interface is displayed


#### Story 1.2: User Login

**As a** registered user,
**I want** to log in with my email and password,
**so that** I can access my personalized AI assistant and continue where I left off.

**Acceptance Criteria:**

* **Scenario 1:** Invalid credentials (Negative)
  * **Given** User is on login screen with an existing account
  * **When** I enter correct email but incorrect password and click Sign in
  * **Then** Error message "Invalid email or password." appears

* **Scenario 2:** Successful login (Positive)
  * **Given** User is on login screen with a registered account
  * **When** I enter correct email and password and click Sign in
  * **Then** User is logged in successfully and chat interface with sidebar is displayed


#### Story 1.3: Session Persistence

**As a** returning user,
**I want** my login session to persist after closing the app,
**so that** I don't have to log in every time I open Clone.

**Acceptance Criteria:**

* **Scenario:** Session maintained after app restart
  * **Given** User is logged in
  * **When** I close and reopen the application
  * **Then** User session is maintained (token stored in localStorage) and user remains logged in


#### Story 1.4: User Logout

**As a** logged-in user,
**I want** to securely log out of my account,
**so that** I can protect my data when using shared devices.

**Acceptance Criteria:**

* **Scenario:** Successful logout
  * **Given** User is logged in
  * **When** I click the logout button
  * **Then** User session is terminated, token is cleared, and login screen is displayed


### Epic 2: Core Chat Experience
*Stories focused on the primary interaction with the AI assistant.*

**Requirement:** As a logged-in user, I want to have conversations with the AI assistant and receive intelligent responses, so that I can get help with my questions and tasks based on my personal context.

#### Story 2.1: Start a New Conversation

**As a** logged-in user,
**I want** to start a new chat conversation,
**so that** I can ask the AI assistant questions and get help with my tasks.

**Acceptance Criteria:**

* **Scenario 1:** Empty state greeting
  * **Given** User is logged in and on main chat interface with no session selected
  * **When** I view the main chat area
  * **Then** Empty state shows greeting "Hello, {username}" centered on screen with input field at bottom

* **Scenario 2:** Create new chat from sidebar
  * **Given** User is logged in and sidebar shows existing sessions
  * **When** I click "New Chat" button in sidebar
  * **Then** currentSessionId is set to null, main area shows greeting "Hello, {username}", and previous sessions remain in sidebar


#### Story 2.2: Send Messages and Receive Responses

**As a** user in a chat session,
**I want** to send messages and receive streaming AI responses,
**so that** I can have a natural, real-time conversation with the assistant.

**Acceptance Criteria:**

* **Scenario 1:** Send first message and auto-create session
  * **Given** User is on empty chat state (no session selected) and model is ready
  * **When** I type "Hello" and press Enter
  * **Then** New session is auto-created with title "New Conversation", user message appears on right side in rounded bubble, and AI response streams in on left side

* **Scenario 2:** Empty message prevention (Negative)
  * **Given** User is in chat session
  * **When** I leave input empty or type only spaces and observe Send button
  * **Then** Send button is disabled (grayed out with cursor-not-allowed class) and pressing Enter does nothing

* **Scenario 3:** Streaming response for complex queries
  * **Given** User is in chat session and model is ready
  * **When** I send a complex question that requires a long response
  * **Then** AI response appears token-by-token with streaming effect

* **Scenario 4:** Special characters and Unicode support
  * **Given** User is in chat session
  * **When** I send message with special characters, Unicode, and emoji (e.g., "!@#$%^&*(){}[]<>汉字🎉")
  * **Then** All characters display correctly in user bubble and AI responds appropriately with no encoding issues

* **Scenario 5:** AI provides appropriate responses
  * **Given** User is in chat session
  * **When** I send any message
  * **Then** The AI responds with an appropriate answer based on the user's query


#### Story 2.3: Stop Response Generation

**As a** user waiting for an AI response,
**I want** to stop the response generation at any time,
**so that** I can interrupt long responses or ask a different question.

**Acceptance Criteria:**

* **Scenario 1:** Stop button appears during streaming
  * **Given** AI is streaming response
  * **When** I observe the Send button area
  * **Then** Send button changes to Stop button (square icon) and input placeholder shows 'AI is thinking...'

* **Scenario 2:** Stop response mid-stream
  * **Given** AI is streaming response
  * **When** I click Stop button (square icon)
  * **Then** Response generation stops and partial response is preserved in chat

* **Scenario 3:** Stop before first token
  * **Given** AI is processing before first token appears
  * **When** I click Stop button before any tokens received
  * **Then** Empty AI message is removed from chat and status indicator shows stopping state


#### Story 2.4: Auto-Generated Chat Titles

**As a** user who starts new conversations,
**I want** the chat title to be automatically generated based on the conversation,
**so that** I can easily identify my chats without manually naming them.

**Acceptance Criteria:**

* **Scenario:** Title auto-generation after first exchange
  * **Given** New session with title "New Conversation" and no previous messages
  * **When** I send first message and wait for AI response to complete
  * **Then** After response completes, session title auto-updates from "New Conversation" to a generated title (max 5 words)


#### Story 2.5: Multiline Message Input

**As a** user composing a message,
**I want** to write multiline messages using Shift+Enter,
**so that** I can format longer or more complex questions.

**Acceptance Criteria:**

* **Scenario 1:** Shift+Enter creates new line
  * **Given** User is in chat session
  * **When** I type text, press Shift+Enter, then type more text
  * **Then** Shift+Enter creates new line in textarea, message is NOT sent, and textarea height auto-expands

* **Scenario 2:** Textarea auto-resizes for long messages
  * **Given** User is in chat session
  * **When** I type a long message and observe textarea behavior
  * **Then** Textarea auto-resizes up to max-h-35 (max height limit), then becomes scrollable, and message sends successfully


#### Story 2.6: Markdown Rendering in Responses

**As a** user receiving AI responses,
**I want** responses to render with proper Markdown formatting (code blocks, lists, headers),
**so that** I can read technical content and code more easily.

**Acceptance Criteria:**

* **Scenario:** Code block rendering with syntax highlighting
  * **Given** User is in chat session
  * **When** I send a message requesting code and wait for AI response
  * **Then** AI response renders with Markdown formatting—code blocks have syntax highlighting and proper formatting is preserved


#### Story 2.7: Video Search Toggle

**As a** user who sometimes wants faster responses,
**I want** to enable or disable video search,
**so that** I can choose between faster responses or more context-aware assistance.

**Acceptance Criteria:**

* **Scenario:** Toggle video search on
  * **Given** User is in chat session and Video search button is visible
  * **When** I click "Video search" toggle button
  * **Then** Button becomes highlighted (enabled state)


### Epic 3: Chat Memory & Context Recall
*Stories related to the AI remembering information across conversations.*

**Requirement:** As a user who wants personalized assistance, I want the AI to remember what I've told it in past conversations and use that information to provide more relevant responses, so that I don't have to repeat myself and the AI understands my preferences over time.

#### Story 3.1: Within-Session Context

**As a** user in a chat session,
**I want** the AI to remember what I said earlier in the conversation,
**so that** I can have a coherent dialogue without repeating myself.

**Acceptance Criteria:**

* **Scenario 1:** Store personal information
  * **Given** User is in a new chat session with no prior messages
  * **When** I send a message with personal information (e.g., "My name is Alex and I study computer science at SNU")
  * **Then** AI acknowledges the information, message appears in chat, and status shows phases: searching → processing → generating

* **Scenario 2:** Recall name within session
  * **Given** Same session with at least one message exchange completed where user shared their name
  * **When** I ask "What is my name?"
  * **Then** AI recalls "Alex" from conversation history (local context)

* **Scenario 3:** Recall other details within session
  * **Given** Same session where user previously shared university information
  * **When** I ask "What university do I attend?"
  * **Then** AI recalls "SNU" from local conversation context (passed via messages array to LLM)


#### Story 3.2: Cross-Session Memory Retrieval

**As a** user with multiple past conversations,
**I want** the AI to recall information from my previous sessions,
**so that** it understands my preferences and context over time.

**Acceptance Criteria:**

* **Scenario 1:** Memory stored when starting new session
  * **Given** User has completed conversation with personal information in a previous session
  * **When** I click "New Chat" button to create new session
  * **Then** New empty session is created, previous session remains in sidebar, and memory service has stored bundled messages in background

* **Scenario 2:** Cross-session recall via vector search
  * **Given** User is in NEW session (different from previous session), and previous session memory is stored
  * **When** I send question about information from previous session (e.g., "What is my name?")
  * **Then** AI retrieves context via vector search and responds with previously stored information (e.g., "Alex")


#### Story 3.3: Memory Correction

**As a** user who may provide updated information,
**I want** the AI to acknowledge corrections to previously shared information,
**so that** my context stays accurate.

**Acceptance Criteria:**

* **Scenario 1:** Correct information within session
  * **Given** User previously told AI their name was Alex in current session
  * **When** I say "Actually, my name is Sam, not Alex"
  * **Then** AI acknowledges correction and updates understanding for current conversation context

* **Scenario 2:** Verify corrected information persists
  * **Given** Different session after correction
  * **When** I ask "What is my name?"
  * **Then** AI responds with the corrected name "Sam"


#### Story 3.4: Memory Search Feedback

**As a** user asking contextual questions,
**I want** to see status indicators when the AI searches my memories,
**so that** I understand what the AI is doing behind the scenes.

**Acceptance Criteria:**

* **Scenario:** Status indicator during memory search
  * **Given** User is in chat session
  * **When** I send a message related to the chat memory feature
  * **Then** The AI responds with an appropriate answer based on the user's query, with status indicators showing the search process


### Epic 4: Screen Recording & Visual Memory
*Stories related to capturing and recalling screen activity for context-aware assistance.*

**Requirement:** As a user who wants personalized assistance, I want the app to record my screen activities and retrieve relevant context when I ask questions, so that the AI can provide contextually-aware responses based on what I was doing.

#### Story 4.1: Start and Stop Screen Recording

**As a** user who wants personalized assistance,
**I want** to record my screen activities with a simple Start/Stop button,
**so that** the AI can understand what I'm working on.

**Acceptance Criteria:**

* **Scenario 1:** Start recording
  * **Given** User is logged in and not currently recording (Start button visible)
  * **When** I click "Start" button in header (primary button with Circle icon)
  * **Then** Button changes to red "Stop" button and recording begins

* **Scenario 2:** Recording indicator visible
  * **Given** Recording is active (Stop button visible)
  * **When** I observe the header button state
  * **Then** Red "Stop" button is displayed with Circle icon

* **Scenario 3:** Screen capture during recording
  * **Given** Recording is active
  * **When** I perform various screen activities (open apps, browse, type)
  * **Then** All screen activities are captured at 30fps, 5Mbps bitrate, VP9/VP8 codec, and video chunks are created

* **Scenario 4:** Stop recording
  * **Given** Recording is active with some chunks recorded
  * **When** I click "Stop" button (red destructive button)
  * **Then** Recording stops, final chunk is enqueued, button changes to "Processing..." (disabled), and chunks are processed sequentially

* **Scenario 5:** Processing completion
  * **Given** Recording stopped and chunks are being processed ("Embedding..." button shown)
  * **When** I wait for embedding to complete
  * **Then** Processing... button shows during processing, and once complete, button returns to "Start" state


#### Story 4.2: No Recording History Handling

**As a** user without recorded screen history,
**I want** the AI to acknowledge when it doesn't have visual context,
**so that** I understand the limitations of the response.

**Acceptance Criteria:**

* **Scenario:** Query with no recording history (Negative)
  * **Given** No recording history with video search ON
  * **When** I ask for information that AI cannot know without screen recording history (e.g., "What were the main concerns of Jack in the email he sent to me?")
  * **Then** AI acknowledges that it doesn't have information about the user's question


#### Story 4.3: Visual Memory Retrieval

**As a** user who has recorded screen activities,
**I want** to retrieve relevant screen recordings when asking questions,
**so that** the AI can provide context-aware responses based on what I was doing.

**Acceptance Criteria:**

* **Scenario:** Video candidates displayed for contextual query
  * **Given** Video search toggle is enabled and previous recordings exist
  * **When** I send contextual question like "What was I looking at earlier?"
  * **Then** CLIP text embedding is generated for query, vector search returns top videos (max 18), and video candidate grid is displayed


#### Story 4.4: Video Selection for Context

**As a** user with multiple screen recordings,
**I want** to select which recordings to use for my query (up to 3),
**so that** I can control which visual context the AI uses.

**Acceptance Criteria:**

* **Scenario 1:** View video candidate grid
  * **Given** Video candidates are displayed in grid after search
  * **When** I view the video candidate grid
  * **Then** Grid shows 6 videos per page (3 columns × 2 rows), max 3 pages (18 total), each video auto-plays muted as thumbnail, and pagination is shown if >6 videos

* **Scenario 2:** Select a video
  * **Given** Video grid is displayed with candidates
  * **When** I click on a video thumbnail to select it
  * **Then** Video gets emerald green border and shadow

* **Scenario 3:** Maximum selection limit (Negative)
  * **Given** 3 videos are already selected
  * **When** I try to select a 4th video
  * **Then** Selection is ignored—cannot select more than 3 videos, existing selections preserved

* **Scenario 4:** Deselect a video
  * **Given** A video is selected in grid
  * **When** I click the selected video again
  * **Then** Video is deselected, green border is removed, Circle icon is restored, and selection count is decremented


#### Story 4.5: Video Preview

**As a** user selecting screen recordings,
**I want** to preview videos before selecting them,
**so that** I can verify which recording contains the relevant content.

**Acceptance Criteria:**

* **Scenario 1:** Open video preview modal
  * **Given** Video grid is displayed
  * **When** I click the expand icon (Maximize2) on any video thumbnail
  * **Then** Video player modal opens with full video preview, video auto-plays with controls, and "Video preview" title is shown

* **Scenario 2:** Close video preview modal
  * **Given** Video preview modal is open
  * **When** I press Escape key or click X button
  * **Then** Modal closes smoothly with exit animation and returns to video grid selection


#### Story 4.6: Generate Response from Selected Videos

**As a** user who has selected relevant screen recordings,
**I want** to generate an AI response using the selected videos as context,
**so that** I receive contextually-aware answers.

**Acceptance Criteria:**

* **Scenario 1:** Generate with selected videos
  * **Given** 1-3 videos are selected and Generate button is visible
  * **When** I click "Generate" button
  * **Then** Selected videos are sent to LLM and AI provides contextual response

* **Scenario 2:** Generate button disabled without selection (Negative)
  * **Given** Video grid is displayed but no videos are selected
  * **When** I observe Generate button state
  * **Then** Generate button is disabled until at least 1 video is selected

* **Scenario 3:** Pagination for many results
  * **Given** Many recordings stored (>6) and video search returns more than 6 results
  * **When** I view pagination controls at bottom of grid
  * **Then** Shows "Page 1 of N" with Previous/Next buttons, Previous is disabled on page 1, and Next navigates to page 2


### Epic 5: Chat Session Management
*Stories related to organizing and managing conversations.*

**Requirement:** As an active user, I want to create, view, rename, and delete my chat sessions, so that I can organize my conversations with the AI assistant.

#### Story 5.1: View Chat History

**As a** returning user,
**I want** to see a list of my previous chat sessions in the sidebar,
**so that** I can find and continue past conversations.

**Acceptance Criteria:**

* **Scenario:** View session list in sidebar
  * **Given** User is logged in with multiple chat sessions
  * **When** I view sidebar with session list
  * **Then** All sessions are displayed in sidebar with titles, sorted by most recent activity


#### Story 5.2: Switch Between Sessions

**As a** user with multiple conversations,
**I want** to switch between different chat sessions,
**so that** I can work on multiple topics without losing context.

**Acceptance Criteria:**

* **Scenario:** Switch to different session
  * **Given** Multiple sessions exist in sidebar
  * **When** I click on a different session in sidebar
  * **Then** Selected session loads, displays its full conversation history, and session is highlighted


#### Story 5.3: Delete Chat Sessions

**As a** user who wants to clean up,
**I want** to delete chat sessions I no longer need,
**so that** I can keep my chat history organized.

**Acceptance Criteria:**

* **Scenario 1:** Open delete confirmation dialog
  * **Given** User is viewing a chat session
  * **When** I click three-dot menu (⋯) on session, then click "Delete"
  * **Then** Confirmation dialog appears with title "Delete Chat?" and message about permanent deletion

* **Scenario 2:** Cancel deletion
  * **Given** Delete confirmation dialog is shown
  * **When** I click "Cancel" button
  * **Then** Dialog closes, session is NOT deleted, and remains in sidebar

* **Scenario 3:** Confirm deletion
  * **Given** Delete confirmation dialog is shown
  * **When** I click "Delete" button (red)
  * **Then** Session is deleted, removed from sidebar, and view switches to empty state


#### Story 5.4: Session Sync Across Devices

**As a** user with multiple devices,
**I want** my chat sessions to sync across devices,
**so that** I can continue conversations from any device.

**Acceptance Criteria:**

* **Scenario:** Sessions sync on login
  * **Given** User has sessions created on another device
  * **When** I login on current device with same account
  * **Then** Sessions are synced from server and visible, data persists across devices


# Non-functional Requirements

* **Personalization Quality:** The RAG-enhanced LLM must successfully retrieve relevant context from screen recordings with at least 80% accuracy for queries about recent activities (within the past week). Responses must demonstrably incorporate user-specific context that generic LLMs cannot provide.

* **Response Latency:** Standard chat queries must complete within 5 seconds, including search, return, and on-device model inference.

* **Security & Privacy:** All screen recordings must be AES-encrypted before leaving the device, while embeddings must be HE-encrypted to enable secure vector database operations. Secret keys must be stored and managed exclusively on the user's device. The system must protect against malicious attacks, ensuring zero plaintext exposure to service providers.

* **Recording Performance:** Screen recording must operate continuously with minimal performance impact—less than 10% CPU usage during idle periods and no more than 15% during active recording. Recording must not cause noticeable lag or frame drops in user applications.

* **Storage Efficiency:** Encrypted screen recordings must be efficiently compressed and stored.

* **Reliability:** The application must maintain 99% uptime for local operations. Screen recording must handle application crashes gracefully.

* **Transparency:** All cryptographic operations, data capture events, and RAG processes must be visualizable through status indicators, enabling users to verify that personalization doesn't compromise privacy.

* **Cross-Platform Compatibility:** Electron-based application must run smoothly on Windows, macOS, and Linux desktop environments with consistent functionality across all platforms.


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

**UI Reference:**

<img width="1000" height="646.4" alt="Screenshot 2025-11-30 at 22 40 33" src="https://github.com/user-attachments/assets/2ce7dcee-021c-454b-a735-8e6f1662c1d1" />



### 2. Sign Up Screen
**Purpose:** Account creation screen for new users.

**Layout & Components:**
- **App Icon:** Clone logo displayed at the top center
- **Header:** "Create an account"
- **Email Address Field:**
  - Label: "Email address"
  - Input field with envelope icon
- **Username Field:**
  - Label: "Username"
  - Input field (minimum 2 characters)
- **Password Field:**
  - Label: "Password"
  - Input field with lock icon (8+ chars with uppercase, lowercase, number)
- **Confirm Password Field:**
  - Label: "Confirm password"
  - Input field with lock icon
- **Terms Checkbox:** Agreement to terms and conditions
- **Create Account Button:** Full-width primary button
- **Sign In Link:** "Already have an account? Sign in"

**Error Handling:**
- Passwords do not match: Display "Passwords do not match"
- Email already exists: Display "user with this email already exists."
- Weak password: Display password requirements

**UI Reference:**

<img width="1000" height="646.4" alt="Screenshot 2025-11-30 at 22 40 43" src="https://github.com/user-attachments/assets/c4882585-ce1b-4dee-957a-bc9bdec3065a" />


### 3. Main Chat Interface
**Purpose:** Primary workspace for AI conversations with context-aware assistance.

**Layout & Components:**

**Left Sidebar (Chat History):**
- **New Chat Button:** "＋ New Chat" button at the top
- **Chat List:**
  - Each chat item displays:
    - Chat icon/avatar
    - Chat title (auto-generated, max 5 words)
    - Timestamp (e.g., "Just now", "1h ago")
  - Three-dot menu (⋯) for delete option on hover
  - Sessions sorted by most recent activity

**Header Area:**
- **Recording Controls:**
  - "Start" button (primary, Circle icon) when not recording
  - "Stop" button (red, destructive) when recording
  - "Processing..." button (disabled) during embedding
- **Video Search Toggle:** Enable/disable video context search
- **User profile icon** (right side)

**Center Panel (Conversation Area):**
- **Empty State:**
  - Greeting "Hello, {username}" centered on screen
  - Input field at bottom
- **Message Display:**
  - User messages: Right-aligned in rounded bubbles
  - AI messages: Left-aligned with avatar
  - Streaming indicator during response generation
  - Status phases: searching → processing → generating
- **Markdown Rendering:**
  - Code blocks with syntax highlighting
  - Lists, headers, and formatting preserved

**Bottom Input Area:**
- **Message Input Field:**
  - Placeholder: "Type your message..."
  - Multi-line support (Shift+Enter for new line)
  - Auto-resize up to max height, then scrollable
- **Send/Stop Button:**
  - Send button (paper plane icon) when idle
  - Stop button (square icon) during AI response
  - Disabled state when input is empty
- **Helper Text:** "Press Enter to send, Shift + Enter for new line"

**Video Selection Interface (when video search returns results):**
- **Video Grid:**
  - 6 videos per page (3 columns × 2 rows)
  - Max 3 pages (18 total videos)
  - Auto-playing muted thumbnails
- **Selection UI:**
  - Emerald green border on selected videos
  - Max 3 videos selectable
  - Selection counter
- **Preview Modal:**
  - Expand icon (Maximize2) to open preview
  - Full video player with controls
  - Close with Escape or X button
- **Pagination:**
  - "Page 1 of N" display
  - Previous/Next buttons
- **Generate Button:**
  - Enabled when 1-3 videos selected
  - Disabled when no videos selected

**User Interactions:**
- Click "＋ New Chat" → Start a new conversation (currentSessionId = null)
- Click on chat in sidebar → Switch to that conversation
- Type message and press Enter → Send message to AI
- Shift+Enter → Add new line without sending
- Click Stop button → Interrupt response generation
- Click three-dot menu → Delete chat
- Click Video search toggle → Enable/disable video context
- Click Start/Stop → Control screen recording
- Click video thumbnail → Select/deselect for context
- Click expand icon → Preview video in modal
- Click Generate → Send selected videos to LLM

**Error Handling:**
- Network error during message send: Display "Failed to send message" with retry option
- LLM inference failure: Display "Unable to generate response. Please try again."
- Long response time: Show loading indicator with status phases

**UI Reference:**

<img width="1000" height="646.4" alt="Screenshot 2025-11-30 at 22 41 04" src="https://github.com/user-attachments/assets/1d8c29bb-d1fd-4316-aa06-e1d6178cd91a" />



### 4. Delete Confirmation Dialog
**Purpose:** Confirmation before permanently deleting a chat session.

**Layout & Components:**
- **Title:** "Delete Chat?"
- **Message:** Warning about permanent deletion
- **Cancel Button:** Secondary style
- **Delete Button:** Red/destructive style

**User Interactions:**
- Click "Cancel" → Close dialog, session preserved
- Click "Delete" → Delete session, return to empty state

**UI Reference:**

<img width="1000" height="646.4" alt="Screenshot 2025-11-30 at 22 41 34" src="https://github.com/user-attachments/assets/c8e1dc7e-9609-453d-8c46-bc3f06c8309e" />


### 5. Settings Screen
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
  - Input field with current value
- **Email Address Field:**
  - Label: "Email Address"
  - Input field with current value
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

**Error Handling:**
- Invalid email format: Display "Please enter a valid email address"
- Image too large: Display "Image must be smaller than 2MB"
- Network error on save: Display "Failed to save changes" with retry option
- Successful save: Display "Profile updated successfully" toast notification

**UI Reference:**

<img width="1000" height="646.4" alt="Screenshot 2025-11-30 at 22 41 46" src="https://github.com/user-attachments/assets/3c81c58d-8cac-410d-8aaf-6344b380fd88" />



## Navigation Flow

```
Sign In Screen
    ↓ (successful login)
Main Chat Interface (default landing)
    ↔ (sidebar) Chat History
    → (new chat) Empty state with greeting
    → (profile icon) Settings
        → Profile / Appearance / Notifications / Privacy tabs
    → (three-dot menu) Delete confirmation dialog

Sign Up → Main Chat Interface (auto-login on success)

Returning users:
App Launch → (session persisted) → Main Chat Interface
```
