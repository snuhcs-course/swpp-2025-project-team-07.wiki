### Document Revision History

| Version | Date       | Username     | Key Changes                               |
|---------|------------|--------------|-------------------------------------------|
| 1.0     | 2025-09-23 | leejoey0921  | Initial Draft.                            |
| 1.1     | 2025-10-02 | leejoey0921  | Add architecture overview.                |
| 1.2     | 2025-10-03 | YongHyeon02  | Add frontend design.                      |

---
# System Design

## Architecture Overview
<img width="702" height="500" alt="SWPP-team7" src="https://github.com/user-attachments/assets/bcd7a387-7fe8-4771-8870-bd7780429383" />


* **Architectural Pattern:**
* **External Libraries:**
    * [Library Name 1]: [Brief description of its purpose]
    * [Library Name 2]: [Brief description of its purpose]

## Frontend Design
### 1. High-Level Frontend Architecture
Process boundaries are strict by design:
* Main: privileged, OS access, key management, encryption/decryption, LLM process control.
* Preload: exposes a safe window.api surface (whitelist, input validation).
* Renderer: pure UI + lightweight business logic; never uses Node APIs directly.

### 2. Class Diagrams and Data Models
<div style="width:100%; overflow-x:auto;">
  <a href="https://github.com/user-attachments/assets/0443b79a-a957-4340-b315-6c67b12ca154">
    <img src="https://github.com/user-attachments/assets/0443b79a-a957-4340-b315-6c67b12ca154"
         width="1100" alt="Frontend Class Diagram">
  </a>
</div>
<p><a href="https://github.com/user-attachments/assets/0443b79a-a957-4340-b315-6c67b12ca154">Open full size</a></p>


### 3. UI Composition

| Component                                                            | Path                               | Notes                                                |
|----------------------------------------------------------------------|------------------------------------|------------------------------------------------------|
| App                                                                  | `src/App.tsx`                      | Root composition & routing shell                     |
| AppContainer                                                         | `src/components/AppContainer.tsx`  | Layout + guards                                      |
| AuthFlow                                                             | `src/components/AuthFlow.tsx`      | Auth orchestration                                   |
| LoginForm / SignupForm / ForgotPasswordForm                          | `src/components/*.tsx`             | Forms + validation                                   |
| ChatInterface                                                        | `src/components/ChatInterface.tsx` | Chat page scaffold                                   |
| ChatHeader / ChatMessages / ChatInput / ChatSidebar / SettingsDialog | `src/components/*.tsx`             | Chat UI parts (header, stream, input, nav, settings) |

### 4. Services (Renderer)

| Service        | Path                        | Responsibility                                                                  |
|----------------|-----------------------------|---------------------------------------------------------------------------------|
| AuthService    | `src/services/auth.ts`      | Login/signup/reset; will migrate to `ApiClient`                                 |
| ApiClient      | `src/services/api.ts`       | Unified HTTP wrapper (auth header, retry/backoff, streaming)                    |
| LlmService     | `src/services/llm.ts`       | On-device LLM query abstraction (streaming) via Preload                         |
| RecorderService| `src/services/recorder.ts`  | Start/stop screen/mic capture; chunk production                                 |
| MemoryService  | `src/services/memory.ts`    | Text/video “memory” index/list/remove; decrypt & assemble for playback          |

### 5. State Models (Stores)

| Store          | Path                       | Core State / Actions                                          |
|----------------|----------------------------|---------------------------------------------------------------|
| ChatStore      | `src/stores/chat.ts`       | `threads`, `messagesByThread`, `activeThreadId`, `send(text)` |
| RecordingStore | `src/stores/recording.ts`  | `isRecording`, `chunks`, `start()`, `stop()`                  |
| MemoryStore    | `src/stores/memory.ts`     | `items`, `refresh()`, `delete(id)`                            |


## API Server Design
1. Class Diagrams
2. Database Models
3. Security Considerations
4. Performance Requirements
5. Deployment Specifications

### VectorDB Design
1. Class Diagrams
2. Database Models
3. Security Considerations
4. Performance Requirements
5. Deployment Specifications

---
# Testing Plan
## Unit Testing & Integration Testing
### Frontend
* **Frameworks Used:**
    * Unit Testing: [e.g., Jest, JUnit, NUnit]
    * Integration Testing: [e.g., Cypress, Postman, Selenium]
* **Coverage Goals:**
    * [Component 1 (e.g., Model)]: [e.g., 80% code coverage]
    * [Component 2 (e.g., View)]: [e.g., 70% code coverage]
    * [Component 3 (e.g., ViewModel)]: [e.g., 90% code coverage]

### API Server
* **Frameworks Used:**
    * Unit Testing: [e.g., Jest, JUnit, NUnit]
    * Integration Testing: [e.g., Cypress, Postman, Selenium]
* **Coverage Goals:**
    * [Component 1 (e.g., Model)]: [e.g., 80% code coverage]
    * [Component 2 (e.g., View)]: [e.g., 70% code coverage]
    * [Component 3 (e.g., ViewModel)]: [e.g., 90% code coverage]

### VectorDB
* **Frameworks Used:**
    * Unit Testing: [e.g., Jest, JUnit, NUnit]
    * Integration Testing: [e.g., Cypress, Postman, Selenium]
* **Coverage Goals:**
    * [Component 1 (e.g., Model)]: [e.g., 80% code coverage]
    * [Component 2 (e.g., View)]: [e.g., 70% code coverage]
    * [Component 3 (e.g., ViewModel)]: [e.g., 90% code coverage]
## Acceptance Testing

The following are the 5 user stories for User Acceptance Testing, which will not be modified after Iteration 3.

1.  [User Story 1: As a [type of user], I want to [goal], so that [reason].]
2.  [User Story 2: As a [type of user], I want to [goal], so that [reason].]
3.  [User Story 3: As a [type of user], I want to [goal], so that [reason].]
4.  [User Story 4: As a [type of user], I want to [goal], so that [reason].]
5.  [User Story 5: As a [type of user], I want to [goal], so that [reason].]