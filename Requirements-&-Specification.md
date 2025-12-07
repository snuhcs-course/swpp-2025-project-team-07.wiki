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
8. [Navigation Flow](#navigation-flow)

# Document Revision History

| Version | Date       | Username     | Key Changes                                 |
|---------|------------|--------------|---------------------------------------------|
| 1.0     | 2025-09-23 | leejoey0921  | Initial Draft [no contents]                 |
| 1.1     | 2025-10-04 | Jun-0913     | Initial Version                             |
| 1.2     | 2025-10-05 | cloneisme    | Update non-functional requirements.         |
| 1.3     | 2025-10-06 | cloneisme    | Update logo.                                |
| 1.4     | 2025-10-30 | Jun-0913     | Add Epic 7(about landing page)              |
| 1.5     | 2025-11-01 | Jun-0913     | Revise Data Flow Visualization              |
| 2.0     | 2025-11-30 | Jack-Chun    | Major revision aligned with UAT documents   |
| 2.1     | 2025-12-07 | Jack-Chun    | Supplemented the User Interface Requirements|
| 2.2     | 2025-12-07 | YongHyeon02  | Revised accuracy requirement                |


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

* **Personalization Quality:** The RAG-enhanced LLM must successfully retrieve relevant context from screen recordings with at least 20% accuracy for queries about recent activities (within a 10-minute recording). Responses must demonstrably incorporate user-specific context that generic LLMs cannot provide.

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


### 3. Forgot Password Screen
**Purpose:** Two-step password reset flow for users who forgot their password.

**Layout & Components:**

**Step 1 - Email Request:**
- **Header:** "Reset Password"
- **Subtitle:** "Enter your email to receive a reset code"
- **Email Field:** Input with envelope icon
- **Send Code Button:** Full-width primary button
- **Back to Login Link:** Returns to sign in screen

**Step 2 - OTP Verification & New Password:**
- **Header:** "Enter Reset Code"
- **OTP Input:** 6-digit code input field
- **New Password Field:** Password input with strength requirements
- **Confirm Password Field:** Must match new password
- **Reset Password Button:** Full-width primary button
- **Resend Code Link:** Request new OTP

**User Interactions:**
- Enter email → Receive 6-digit OTP via email
- Enter OTP + new password → Password reset complete
- Animated transition between steps

**Error Handling:**
- Invalid email: Display validation error
- Invalid OTP: Display "Invalid or expired code"
- Password mismatch: Display "Passwords do not match"
- Success: Redirect to login with success message

**UI Reference:**  
<img width="1000" height="646.4" alt="Screenshot 2025-12-07 at 12 43 02" src="https://github.com/user-attachments/assets/071b058b-2596-4db9-8b16-32f698ea6ef9" />
<img width="1000" height="646.4" alt="Screenshot 2025-12-07 at 12 43 23" src="https://github.com/user-attachments/assets/a1e0e6a8-868d-4ce9-993c-939d878f039e" />


### 4. Onboarding Tour
**Purpose:** Guided walkthrough for first-time users to learn key features.

**Layout & Components:**

**Tooltip Card:**
- Dark themed card (zinc-800 background)
- Rounded corners with shadow
- Max width: 400px
- Arrow pointing to target element

**Header:**
- Step title (bold, large text)
- Close button (X icon) in top-right corner

**Content:**
- Step description text
- Supportive instructions

**Footer:**
- Back button with arrow icon (hidden on first step)
- Next/Finish button with arrow icon
- Separated by border line

**Onboarding Steps:**

| Step | Target | Title | Content |
|------|--------|-------|---------|
| 1 | Recording button | "Start recording" | "Record your screen to share context with Clone." |
| 2 | Chat input | "Chat with Clone" | "Ask Clone about things you want to recall from screen recordings or your past chat history." |
| 3 | Video search toggle | "Toggle video search" | "Enable searching through your screen recordings for more context, disable it for faster responses." |

**Behavior:**
- Automatically starts on first login (if `onboarding_completed` not in localStorage)
- Skipping or completing sets `onboarding_completed = 'true'` in localStorage
- Overlay prevents interaction with background elements
- Cannot be closed by clicking outside or pressing Escape

**User Interactions:**
- Click "Next" → Advance to next step
- Click "Back" → Return to previous step (hidden on step 1)
- Click "X" → Skip tour and mark as completed
- Click "Finish" → Complete tour (on last step)

**UI Reference:**  
<img width="1000" height="646.4" alt="Screenshot 2025-12-07 at 12 44 34" src="https://github.com/user-attachments/assets/fafb0c19-2db5-4052-99fc-cae26d52caf2" />
<img width="1000" height="646.4" alt="Screenshot 2025-12-07 at 12 44 37" src="https://github.com/user-attachments/assets/52209367-cb2f-43b8-9df8-b334934ea1bf" />
<img width="1000" height="646.4" alt="Screenshot 2025-12-07 at 12 44 41" src="https://github.com/user-attachments/assets/aebbec92-0b4d-4b60-a349-85752fb0e1cf" />


### 5. Main Chat Interface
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
- **Model Selector Dropdown:**
  - Pill-shaped button showing current model name
  - Chevron down icon indicating dropdown
  - Dropdown menu with available models
  - Checkmark icon on selected model
- **Send/Stop Button:**
  - Send button (paper plane icon) when idle
  - Stop button (square icon) during AI response
  - Disabled state when input is empty
- **Helper Text:** "Press Enter to send, Shift + Enter for new line"

**User Interactions:**
- Click "＋ New Chat" → Start a new conversation (currentSessionId = null)
- Click on chat in sidebar → Switch to that conversation
- Type message and press Enter → Send message to AI
- Shift+Enter → Add new line without sending
- Click Stop button → Interrupt response generation
- Click three-dot menu → Delete chat
- Click Video search toggle → Enable/disable video context
- Click Start/Stop → Control screen recording
- Click Model selector → Open dropdown to switch LLM provider
- Click video thumbnail → Select/deselect for context
- Click expand icon → Preview video in modal
- Click Generate → Send selected videos to LLM

**Error Handling:**
- Network error during message send: Display "Failed to send message" with retry option
- LLM inference failure: Display "Unable to generate response. Please try again."
- Long response time: Show loading indicator with status phases

**UI Reference:**  
<img width="1000" height="646.4" alt="Screenshot 2025-12-07 at 13 25 28" src="https://github.com/user-attachments/assets/fc0dcefd-b95f-4586-a923-2439cceaac8d" />
<img width="1000" height="646.4" alt="Screenshot 2025-12-07 at 13 25 34" src="https://github.com/user-attachments/assets/822cd3e0-6125-44e0-a4b1-80f9ad4f2b3d" />
<img width="1000" height="646.4" alt="Screenshot 2025-12-07 at 13 27 46" src="https://github.com/user-attachments/assets/650981c8-9788-46cf-8c66-a1a113d3d789" />



### 6. Delete Confirmation Dialog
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


### 7. Settings Screen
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


### 8. Chat Status Indicators
**Purpose:** Multi-phase processing status display during AI response generation.

**Layout & Components:**

**Phase Indicator Card:**
- Rounded card with colored border (phase-specific)
- Emoji icon on the left
- Phase label (bold) and description text
- Spinning loader on the right

**Processing Phases (Local LLM - Ollama):**

| Phase | Emoji | Label | Description | Accent Color |
|-------|-------|-------|-------------|--------------|
| Understanding | 🤔 | "Understanding your request..." | "Analyzing the requirements for the video search" | Lime |
| Searching | 🔍 | "Searching your memories..." | "Encrypted recall in progress" | Blue |
| Processing | 🔐 | "Processing securely..." | "All data stays encrypted end-to-end" | Purple |
| Generating | ✨ | "Thinking about the best response for you..." | "Carefully combining context into a response" | Amber |

**Processing Phases (Cloud LLM - OpenAI):**

| Phase | Emoji | Label | Description | Accent Color |
|-------|-------|-------|-------------|--------------|
| Understanding | 🤔 | "Understanding your request..." | "Analyzing the requirements for the video search" | Lime |
| Searching | 🔍 | "Searching your memories..." | "Retrieving relevant context" | Blue |
| Processing | ☁️ | "Processing with cloud LLM..." | "Data is sent to the cloud LLM for processing" | Purple |
| Generating | ✨ | "Thinking about the best response for you..." | "Carefully combining context into a response" | Amber |

**Error State:**
- Warning emoji (⚠️)
- Red destructive styling
- Error message: "Secure processing interrupted: {error message}"

**Video Candidates Section (when videos found):**
- Dashed border container with rounded corners
- Header: "Related video candidates"
- Instructions: "Select 1–3 videos to use for this answer. If none of these videos match what you intended, stop and please try describing the video again using more specific words."
- Embedded VideoCandidateGrid component
- Selection counter: "{n} of 3 selected."
- "Answer with selected videos" button

**Empty Video State:**
- Dashed border container
- Message: "No related videos were found. If you have a specific video in mind, please describe it in more detail (for example, key scenes, actions, or timing)."

**Stop Indicator:**

| State | Emoji | Label | Description |
|-------|-------|-------|-------------|
| Stopping | 🛑 | "Stopping response..." | "Finishing up with the model—almost done." |
| Stopped | 🛑 | "Response stopped" | "You can send a new one." |

**User Interactions:**
- Observe status → Understand current processing stage
- Wait for completion → See final response
- On error → Retry or modify query

**UI Reference:**  
<img width="1000" height="646.4" alt="Screenshot 2025-12-07 at 12 55 51" src="https://github.com/user-attachments/assets/82add449-00f9-4438-8d71-0837d0b5f740" />
<img width="1000" height="646.4" alt="Screenshot 2025-12-07 at 12 56 49" src="https://github.com/user-attachments/assets/087a7f4f-759d-46ea-9b70-acf88ba419c1" />
<img width="1000" height="646.4" alt="Screenshot 2025-12-07 at 12 57 11" src="https://github.com/user-attachments/assets/5311aebd-d972-4978-a971-ebd708dcb69f" />
<img width="1000" height="646.4" alt="Screenshot 2025-12-07 at 12 58 08" src="https://github.com/user-attachments/assets/a3ad16fc-1fdf-4753-a123-e64829b0ed20" />
<img width="1000" height="646.4" alt="Screenshot 2025-12-07 at 13 01 22" src="https://github.com/user-attachments/assets/67fed927-61b1-403f-a8ca-d24153b1d310" />


### 9. Video Candidate Grid
**Purpose:** Grid display of video candidates from screen recordings for context selection.

**Layout & Components:**

**Grid Layout:**
- 3 columns × 2 rows = 6 videos per page
- Maximum 3 pages (18 videos total)
- Responsive spacing

**Video Thumbnail:**
- Auto-playing muted video loop
- Aspect ratio preserved
- Rounded corners

**Selection Overlay:**
- Checkbox icon (top-left corner)
- Selection number badge (1, 2, or 3)
- Emerald green border and shadow when selected

**Expand Button:**
- Maximize icon (top-right corner)
- Opens Video Player Modal on click

**Pagination Controls:**
- "Page X of Y" display
- Previous/Next buttons
- Disabled states at boundaries

**Selection Rules:**
- Minimum: 1 video required to generate
- Maximum: 3 videos can be selected
- Click thumbnail to toggle selection

**Visual States:**

| State | Border | Icon |
|-------|--------|------|
| Unselected | None | Circle |
| Selected | Emerald green with shadow | Check with number |
| Hover | Gray | - |

**User Interactions:**
- Click thumbnail → Toggle video selection
- Click expand icon → Open video preview modal
- Click Previous/Next → Navigate between pages

**UI Reference:**  
<img width="1000" height="646.4" alt="Screenshot 2025-12-07 at 12 57 21" src="https://github.com/user-attachments/assets/eccba3c7-344c-4036-afa8-72e37ae18e20" />
<img width="1000" height="646.4" alt="Screenshot 2025-12-07 at 12 57 41" src="https://github.com/user-attachments/assets/41744c1a-89e2-47d5-8783-fdf64f49df26" />
<img width="1000" height="646.4" alt="Screenshot 2025-12-07 at 12 58 36" src="https://github.com/user-attachments/assets/4a659606-3aea-4909-a79b-a30df07c52e6" />


### 10. Video Player Modal
**Purpose:** Full-screen video preview for screen recordings.

**Layout & Components:**

**Modal Overlay:**
- Dark backdrop with fade animation
- Click outside to close

**Video Container:**
- Full video player with native controls
- Auto-play on open (muted)
- Play/pause, seek, volume, fullscreen controls

**Header:**
- Title: "Video preview"
- Close button (X icon)

**Animation:**
- Scale and fade entrance effect
- Smooth exit animation

**User Interactions:**
- Click expand icon on video thumbnail → Open modal
- Press Escape key → Close modal
- Click X button → Close modal
- Click backdrop → Close modal
- Video controls → Play, pause, seek, fullscreen

**UI Reference:**  
<img width="1000" height="646.4" alt="Screenshot 2025-12-07 at 12 57 57" src="https://github.com/user-attachments/assets/bf4cfbff-6074-4ccd-8570-8ca377a5e1c1" />


### 11. Model Download Dialog
**Purpose:** LLM model download management with progress tracking.

**Layout & Components:**

**Header:**
- Title: "Model Download Required"
- Informational icon

**Model Information:**
- Model name: "Gemma 3 4B (Multimodal)"
- Components: Main LLM + Embedders
- Total size: ~6.9 GB

**Progress Section:**
- Progress bar with percentage
- Download speed (MB/s)
- ETA calculation
- Transferred/Total bytes display

**Action Buttons:**
- "Download" button (initiates download)
- "Cancel" button (during download)
- "Retry" button (on error)
- "Close" button (after completion)

**States:**

| State | Display | Actions |
|-------|---------|---------|
| Idle | Model info | Download button |
| Downloading | Progress bar, speed, ETA | Cancel button |
| Completed | Success message | Close button |
| Error | Error message | Retry button |

**User Interactions:**
- Click "Download" → Start model download
- Click "Cancel" → Abort download (with confirmation)
- Progress updates in real-time
- Close button disabled during download

**UI Reference:**  
<img width="1000" height="646.4" alt="Screenshot 2025-12-07 at 13 12 53" src="https://github.com/user-attachments/assets/93ab6e90-0e4f-4511-aa20-31db2d12db69" />
<img width="1000" height="646.4" alt="Screenshot 2025-12-07 at 13 12 59" src="https://github.com/user-attachments/assets/14bad983-1ad4-4685-b4ed-ddc13d7f7e7c" />



## Navigation Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                     AUTHENTICATION FLOW                         │
└─────────────────────────────────────────────────────────────────┘

Sign In Screen
    ├── (click "Sign up") → Sign Up Screen → Main Chat Interface
    ├── (click "Forgot password?") → Forgot Password Screen
    │       ├── Step 1: Enter email → Send OTP
    │       └── Step 2: Enter OTP + new password → Sign In Screen
    └── (successful login) → Main Chat Interface

Returning users:
    App Launch → (session persisted) → Main Chat Interface


┌─────────────────────────────────────────────────────────────────┐
│                      ONBOARDING (First-Time Users)              │
└─────────────────────────────────────────────────────────────────┘

First Login (onboarding_completed !== 'true'):
    Main Chat Interface → Onboarding Tour
        ├── Step 1: Recording button → "Start recording"
        ├── Step 2: Chat input → "Chat with Clone"
        ├── Step 3: Video search toggle → "Toggle video search"
        └── (Finish/Skip) → Set onboarding_completed = 'true' → Main Chat Interface


┌─────────────────────────────────────────────────────────────────┐
│                      MAIN CHAT INTERFACE                        │
└─────────────────────────────────────────────────────────────────┘

Main Chat Interface
    │
    ├── Sidebar (Chat History)
    │       ├── (click "New Chat") → Empty state with greeting
    │       ├── (click session) → Load conversation
    │       └── (click ⋯ → Delete) → Delete Confirmation Dialog
    │
    ├── Header
    │       ├── (click Start) → Begin screen recording
    │       ├── (click Stop) → Stop recording → Processing state
    │       └── (click avatar) → Profile Dropdown
    │               ├── Settings → Settings Dialog
    │               └── Sign out → Sign In Screen
    │
    └── Chat Area
            ├── (send message) → Chat Status Indicators
            │       ├── Understanding phase (🤔)
            │       ├── Searching phase (🔍)
            │       ├── Processing phase (🔐/☁️)
            │       └── Generating phase (✨) → AI Response
            │
            └── (video search enabled + send message)
                    └── Chat Status Indicators → Video Candidate Grid
                            ├── (click thumbnail) → Toggle selection
                            ├── (click expand) → Video Player Modal
                            │       └── (Escape/X/backdrop) → Back to grid
                            └── (click "Answer with selected videos") → AI Response


┌─────────────────────────────────────────────────────────────────┐
│                        MODEL DOWNLOAD                           │
└─────────────────────────────────────────────────────────────────┘

First Launch / Model Required:
    Main Chat Interface → Model Download Dialog
        ├── (click Download) → Downloading state (progress bar)
        ├── (click Cancel) → Abort download
        ├── (error) → Error state → (click Retry)
        └── (complete) → Close → Main Chat Interface (model ready)
```
