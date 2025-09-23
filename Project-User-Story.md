This document serves as the official archive for all completed user stories in the **Clone** project. Its purpose is to provide a historical record of requirements, acceptance criteria, and their implementation status.

## Table of Contents

* **Epics**
    * [Epic 1: User Account & Profile Management](#epic-1-user-account--profile-management)
    * [Epic 2: Core Chat Experience](#epic-2-core-chat-experience)
    * [Epic 3: Chat History & Management](#epic-3-chat-history--management)
    * [Epic 4: Privacy & Security](#epic-4-privacy--security)
    * [Epic 5: Advanced Features & Interactions](#epic-5-advanced-features--interactions)


## Epic 1: User Account & Profile Management

*Stories related to user authentication, profiles, and personal settings.*

### Story 1.1: Secure Sign-up and Login

**As a** new user,
**I want** to sign up and log in securely,
**so that** I can use Private GPT with my own encrypted data.

**User Acceptance Criteria:**
* **Scenario:** Successful user registration
    * **Given** I am on the registration page,
    * **When** I enter a valid email and a strong password,
    * **Then** my account is created and I am logged in.

### Story 1.2: View Profile and Preferences

**As a** user,
**I want** to view my profile and preferences,
**so that** I can ensure the AI model and UI align with my needs.

### Story 1.3: Edit Profile and Preferences

**As a** user,
**I want** to edit my profile and preferences,
**so that** I can adjust the AI model and UI to suit my needs.


## Epic 2: Core Chat Experience

*Stories focused on the primary interaction with the LLM assistant.*

### Story 2.1: Start a Chat and Get Fast Responses

**As a** user,
**I want** to start a chat and see responses quickly,
**so that** I can use the LLM like a normal assistant.

**User Acceptance Criteria:**
* **Scenario:** Seamlessly initiate a conversation
    * **Given** I am on the main chat screen,
    * **When** I type a message in the chat box and press enter,
    * **Then** my message appears in the chat history and the LLM begins processing.
* **Scenario:** Receive a timely response
    * **Given** I have sent a message to the LLM,
    * **When** the LLM has processed my query,
    * **Then** I should see a response appear in the chat within a few seconds.

### Story 2.2: Maintain Conversation Context

**As a** user,
**I want** the LLM to maintain context throughout the chat session,
**so that** I can have a coherent and continuous conversation without needing to repeat previous information.

### Story 2.3: Get Accurate and Relevant Responses

**As a** user,
**I want** the LLM to provide accurate and relevant responses to my queries,
**so that** I can rely on it for useful information and assistance in real-time.


## Epic 3: Chat History & Management

*Stories related to managing and navigating past conversations.*

### Story 3.1: View Paginated Chat List

**As a** returning user,
**I want** a paginated chat list with last-message preview,
**so that** I can find the right thread quickly.

### Story 3.2: Rename Chats with Auto-Suggestions

**As a** chat owner,
**I want** inline rename with auto-suggested titles,
**so that** I don’t have to type long names.

### Story 3.3: Delete Chats with Confirmation and Undo

**As a** cautious user,
**I want** delete with confirmation and a few second undo,
**so that** I can recover from mistakes.


## Epic 4: Privacy & Security

*Stories focused on user privacy, data consent, and encryption.*

### Story 4.1: Clear Consent UI for Data Recording

**As a** privacy-conscious user,
**I want** a clear consent UI and persistent notification,
**so that** I know exactly what’s being recorded and can stop anytime.

### Story 4.2: On-Device Encryption

**As a** user,
**I want** my captured content to be embedded on-device and sent as HE-encrypted vectors,
**so that** the server never sees plaintext.


## Epic 5: Advanced Features & Interactions

*Stories that provide enhanced ways of interacting with the user's data.*

### Story 5.1: Natural Language Search of Past Content

**As a** user,
**I want** to retrieve information about my past actions or previously viewed screens using natural language queries based on my recorded content.

### Story 5.2: Contextual Suggested Replies# 

**As a** user,
**I want** suggested replies to recent messages shown on my screen without providing the context,
**so that** I can respond quickly.