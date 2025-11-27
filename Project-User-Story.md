This document serves as the official archive for all completed user stories in the **Clone** project. Its purpose is to provide a historical record of requirements, acceptance criteria, and their implementation status.

## Persona

> Sam is an undergraduate student who wants a personalized AI assistant that understands his daily digital activities, allowing him to receive more helpful support based on his computer usage history.

---

## Table of Contents

* [Epic 1: User Account Management](#epic-1-user-account-management)
* [Epic 2: Core Chat Experience](#epic-2-core-chat-experience)
* [Epic 3: Chat Memory & Context Recall](#epic-3-chat-memory--context-recall)
* [Epic 4: Screen Recording & Visual Memory](#epic-4-screen-recording--visual-memory)
* [Epic 5: Chat Session Management](#epic-5-chat-session-management)

---

## Epic 1: User Account Management

*Stories related to user registration, authentication, and session persistence.*

### Story 1.1: User Registration

**As a** new user,  
**I want** to create an account with my email, username, and password,  
**so that** I can have my own personalized AI assistant with my data saved securely.

### Story 1.2: User Login

**As a** registered user,  
**I want** to log in with my email and password,  
**so that** I can access my personalized AI assistant and continue where I left off.

### Story 1.3: Session Persistence

**As a** returning user,  
**I want** my login session to persist after closing the app,  
**so that** I don't have to log in every time I open Clone.

### Story 1.4: User Logout

**As a** logged-in user,  
**I want** to securely log out of my account,  
**so that** I can protect my data when using shared devices.

---

## Epic 2: Core Chat Experience

*Stories focused on the primary interaction with the AI assistant.*

### Story 2.1: Start a New Conversation

**As a** logged-in user,  
**I want** to start a new chat conversation,  
**so that** I can ask the AI assistant questions and get help with my tasks.

### Story 2.2: Send Messages and Receive Responses

**As a** user in a chat session,  
**I want** to send messages and receive streaming AI responses,  
**so that** I can have a natural, real-time conversation with the assistant.

### Story 2.3: Stop Response Generation

**As a** user waiting for an AI response,  
**I want** to stop the response generation at any time,  
**so that** I can interrupt long responses or ask a different question.

### Story 2.4: Auto-Generated Chat Titles

**As a** user who starts new conversations,  
**I want** the chat title to be automatically generated based on the conversation,  
**so that** I can easily identify my chats without manually naming them.

### Story 2.5: Multiline Message Input

**As a** user composing a message,  
**I want** to write multiline messages using Shift+Enter,  
**so that** I can format longer or more complex questions.

### Story 2.6: Markdown Rendering in Responses

**As a** user receiving AI responses,  
**I want** responses to render with proper Markdown formatting (code blocks, lists, headers),  
**so that** I can read technical content and code more easily.

---

## Epic 3: Chat Memory & Context Recall

*Stories related to the AI remembering information across conversations.*

### Story 3.1: Within-Session Context

**As a** user in a chat session,  
**I want** the AI to remember what I said earlier in the conversation,  
**so that** I can have a coherent dialogue without repeating myself.

### Story 3.2: Cross-Session Memory Retrieval

**As a** user with multiple past conversations,  
**I want** the AI to recall information from my previous sessions,  
**so that** it understands my preferences and context over time.

### Story 3.3: Secure Memory Storage

**As a** privacy-conscious user,  
**I want** my conversation memories to be encrypted end-to-end,  
**so that** my personal data remains private and secure.

### Story 3.4: Memory Search Feedback

**As a** user asking contextual questions,  
**I want** to see status indicators when the AI searches my memories,  
**so that** I understand what the AI is doing behind the scenes.

---

## Epic 4: Screen Recording & Visual Memory

*Stories related to capturing and recalling screen activity for context-aware assistance.*

### Story 4.1: Start and Stop Screen Recording

**As a** user who wants personalized assistance,  
**I want** to record my screen activities with a simple Start/Stop button,  
**so that** the AI can understand what I'm working on.

### Story 4.2: Recording Permission Control

**As a** privacy-aware user,  
**I want** to grant or deny screen recording permission explicitly,  
**so that** I have full control over what gets captured.

### Story 4.3: Visual Memory Retrieval

**As a** user who has recorded screen activities,  
**I want** to retrieve relevant screen recordings when asking questions,  
**so that** the AI can provide context-aware responses based on what I was doing.

### Story 4.4: Video Selection for Context

**As a** user with multiple screen recordings,  
**I want** to select which recordings to use for my query (up to 3),  
**so that** I can control which visual context the AI uses.

### Story 4.5: Video Preview

**As a** user selecting screen recordings,  
**I want** to preview videos before selecting them,  
**so that** I can verify which recording contains the relevant content.

### Story 4.6: Video Search Toggle

**As a** user who sometimes wants faster responses,  
**I want** to enable or disable video search,  
**so that** I can choose between faster responses or more context-aware assistance.

---

## Epic 5: Chat Session Management

*Stories related to organizing and managing conversations.*

### Story 5.1: View Chat History

**As a** returning user,  
**I want** to see a list of my previous chat sessions in the sidebar,  
**so that** I can find and continue past conversations.

### Story 5.2: Switch Between Sessions

**As a** user with multiple conversations,  
**I want** to switch between different chat sessions,  
**so that** I can work on multiple topics without losing context.

### Story 5.3: Delete Chat Sessions

**As a** user who wants to clean up,  
**I want** to delete chat sessions I no longer need,  
**so that** I can keep my chat history organized.

### Story 5.4: Session Sync Across Devices

**As a** user with multiple devices,  
**I want** my chat sessions to sync across devices,  
**so that** I can continue conversations from any device.

---

## Summary

| Epic | Stories |
|------|---------|
| 1. User Account Management | 4 |
| 2. Core Chat Experience | 6 |
| 3. Chat Memory & Context Recall | 4 |
| 4. Screen Recording & Visual Memory | 6 |
| 5. Chat Session Management | 4 |
| **Total** | **24 User Stories** |