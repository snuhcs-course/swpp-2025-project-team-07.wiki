# Project: Clone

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
     - [Epic 6: Advanced Personalization Features](#epic-6-advanced-personalization-features)
6. [Non-functional Requirements](#non-functional-requirements)
7. [User Interface Requirements](#user-interface-requirements)

# Document Revision History

| Version | Date       | Username     | Key Changes                               |
|---------|------------|--------------|-------------------------------------------|
| 1.0     | 2025-09-23 | leejoey0921  | Initial Draft [no contents]               |
| 1.1     | 2025-10-04 | Jun-0913     | Initial Version                           |

---
# Project Abstract

**Clone** is a desktop application that creates a personalized AI assistant by continuously recording and understanding your digital activities. Built with Electron, Clone captures everything you see and do on your screen—from YouTube videos you watch to messages you receive—and makes this context instantly searchable through natural language queries. Instead of manually copying and pasting information, users can simply ask "What were the shoes mentioned in the fashion video I watched earlier?" or "Suggest a response to James's message" and receive contextually aware, personalized answers. The system performs on-device LLM inference using Gemma 3 4B and leverages Retrieval-Augmented Generation (RAG) with your screen history to provide uniquely tailored responses that no cloud-based AI can match. To enable this unprecedented level of personalization, Clone employs homomorphic encryption for all stored data, ensuring that your complete digital history remains private and secure—processed locally and stored as encrypted vectors that even the service provider cannot access. Clone transforms passive screen time into an active, queryable memory that makes AI assistance truly personal.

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

Clone differentiates itself by making your entire digital history searchable and usable as context for AI interactions. Unlike traditional AI assistants that only know what you explicitly tell them, Clone automatically understands your context through continuous screen recording. While other tools focus on security or local processing, Clone uniquely combines deep personalization through RAG-enhanced responses with necessary privacy protections.

| Feature / Competitor | ChatGPT | Rewind AI | Microsoft Copilot | Ours (Clone) |
|----------------------|---------|-----------|-------------------|--------------|
| Continuous Screen Recording | X | O | X | O |
| Natural Language Search of History | X | O | X | O |
| Context-Aware AI Responses (RAG) | X | X | O | O |
| On-Device LLM Inference | X | X | X | O |
| Homomorphic Encryption | X | X | X | O |
| Zero Server-Side Plaintext Access | X | X | X | O |
| Contextual Suggested Replies | X | X | O | O |
| Cross-Platform Desktop Support | O | O (Mac only) | O | O |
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
    * **Then** I can see my account details, current LLM model selection, screen recording status, storage usage, and UI preferences

* **Story 1.3: Edit Profile and Preferences**
  
  **As a** user, **I want** to edit my profile and preferences, **so that** I can adjust the AI model parameters, screen recording frequency, and UI theme to suit my workflow.
  
  **User Acceptance Criteria:**
  * **Scenario:** Modifying user preferences
    * **Given** I am on the profile settings page
    * **When** I change my AI model settings, enable/disable screen recording, or select a different theme, and click save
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
    * **Then** I should see a response appear in the chat within 5 seconds for standard queries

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

* **Story 4.3: Configure Screen Recording Exclusions**
  
  **As a** user, **I want** to exclude specific applications or windows from recording, **so that** I can use Clone without capturing sensitive apps like banking or private conversations.
  
  **User Acceptance Criteria:**
  * **Scenario:** Setting up exclusion rules
    * **Given** I am in the screen recording settings
    * **When** I add applications to the exclusion list (e.g., banking apps, password managers)
    * **Then** those applications are never recorded, even when recording is active globally, and I receive confirmation of the exclusion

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

* **Story 5.2: Transparent Data Flow Visualization**
  
  **As a** user, **I want** to visualize how my data flows through the system in real-time, **so that** I can trust that my sensitive information is being handled securely.
  
  **User Acceptance Criteria:**
  * **Scenario:** Understanding the security architecture
    * **Given** I am concerned about data privacy
    * **When** I open the Data Flow Visualization interface
    * **Then** I see an animated, easy-to-understand diagram showing: screen capture → local embedding → on-device encryption → encrypted cloud storage, with color coding for encrypted vs. plaintext data

---

### Epic 6: Advanced Personalization Features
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
# Non-functional Requirements

* **Personalization Quality:** The RAG-enhanced LLM must successfully retrieve relevant context from screen recordings with at least 85% accuracy for queries about recent activities (within the past week). Responses must demonstrably incorporate user-specific context that generic LLMs cannot provide.

* **Response Latency:** Standard chat queries without RAG retrieval must complete within 5 seconds. Queries requiring screen history retrieval (RAG-enhanced) must return results within 10 seconds, including vector database search and re-ranking.

* **Security & Privacy:** All screen recordings, embeddings, and metadata must be homomorphically encrypted before leaving the device. Cryptographic keys must be stored and managed exclusively on the user's device. The system must protect against honest-but-curious server attacks, ensuring zero plaintext exposure to service providers. All data processing for personalization (embedding generation, RAG retrieval) must occur locally.

* **Recording Performance:** Screen recording must operate continuously with minimal performance impact—less than 10% CPU usage during idle periods and no more than 15% during active recording. Recording must not cause noticeable lag or frame drops in user applications.

* **Storage Efficiency:** Encrypted screen recordings must be efficiently compressed and stored. The system should support at least 30 days of continuous screen recording (8 hours/day) within 50GB of storage, with configurable retention policies.

* **Search Performance:** Natural language queries over the encrypted vector database must return relevant results within 3 seconds for databases containing up to 100,000 embedded screen captures. Semantic search must outperform keyword-based search in user satisfaction metrics.

* **Usability:** First-time users must be able to set up screen recording and make their first context-aware query within 5 minutes. The memory management interface must allow users to understand what's been recorded and delete specific memories within 3 clicks.

* **Reliability:** The application must maintain 99% uptime for local operations. Screen recording must handle application crashes gracefully, automatically resuming after system restart. Encrypted data sync to cloud must occur within 60 seconds of capture, with automatic retry on network failure.

* **Transparency:** All cryptographic operations, data capture events, and RAG retrieval processes must be visualizable through the Data Flow Visualization interface, enabling users to verify that personalization doesn't compromise privacy.

* **Cross-Platform Compatibility:** The Electron-based application must run smoothly on Windows, macOS, and Linux desktop environments with consistent functionality across all platforms.

---
# User Interface Requirements

[Insert wireframes or UI mockups of your application. Ensure the visuals reflect screen transitions, user inputs, and how the system handles both successful and failure cases.]

* **[Page/Screen Name]:** [Briefly describe the functionality of this page, what a user can do, and what inputs are allowed.]
    * 
* **[Page/Screen Name]:** [Briefly describe the functionality of this page, what a user can do, and what inputs are allowed.]
    *