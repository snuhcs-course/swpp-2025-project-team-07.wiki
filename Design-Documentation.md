### Document Revision History

| Version | Date       | Username     | Key Changes                               |
|---------|------------|--------------|-------------------------------------------|
| 1.0     | 2025-09-23 | leejoey0921  | Initial Draft.                            |
| 1.1     | 2025-10-02 | leejoey0921  | Add architecture overview.                |
| 1.2     | 2025-10-03 | YongHyeon02  | Add frontend design.                      |
| 1.3     | 2025-10-05 | leejoey0921  | Add CI/CD pipeline description.           |
| 1.4     | 2025-10-05 | cloneisme    | Add vector database design.               |
| 1.5     | 2025-10-05 | cloneisme    | Add sequence diagrams.                    |
| 1.6     | 2025-10-05 | leejoey0921  | Add server design.                        |
| 1.7     | 2025-10-05 | leejoey0921  | Add testing plan.                         |
| 1.8     | 2025-10-16 | leejoey0921  | Add HEXL to architecture diagram.         |
| 1.9     | 2025-10-19 | leejoey0921  | Add embedding extraction to frontend.     |
| 1.10    | 2025-10-23 | Jun-0913     | Add detailed testing plan.                |
| 1.11    | 2025-10-30 | leejoey0921  | Update api-server design doc.             |
| 1.12    | 2025-10-30 | YongHyeon02  | Add video embedding extraction to frontend.|
| 1.13    | 2025-10-30 | leejoey0921  | Update server testing frameworks.         |
| 1.14    | 2025-10-31 | Jun-0913     | Add frontend testing result.              |
| 1.15    | 2025-11-01 | Jun-0913     | Add API Server testing result.            |
| 1.16    | 2025-11-02 | Jun-0913     | Update Frontend design (2.6, 2.7)         |
| 1.17    | 2025-11-16 | leejoey0921  | Update Backend API docs                   |
| 1.18    | 2025-11-16 | YongHyeon02  | Update Frontend testing plan              |
| 1.19    | 2025-11-30 | YongHyeon02  | Update Frontend design (2.3, 2.4, 2.7)    |
| 1.20    | 2025-11-30 | leejoey0921  | Update all ERD diagrams                   |
| 1.21    | 2025-11-30 | leejoey0921  | Update all server API docs and testing    |
| 1.22    | 2025-11-30 | leejoey0921  | Update Frontend design                    |
| 1.23    | 2025-12-07 | leejoey0921  | Update Server test coverage               |
---
# System Design

## 1. Architecture Overview
### 1.1. System Architecture Diagram
<img width="1200" alt="SWPP-team7 - System Architecture (4)" src="https://github.com/user-attachments/assets/5fdcc153-de42-4e12-b144-595a72c7cb90" />

Our system architecture consists of 3 following main components.
* **Frontend**: 
  * **Responsibilities**: User interface for application, serves multiple functionalities including chat, and text retrieval by utilizing on-device AI models. Also conducts screen recording and homomorphic encryption/decryption of personal data. Client of API Server, which it communicates over HTTP.
  * **Key Technologies**: Electron, Gemma 3, Ollama, transformers.js
* **API Server**: 
  * **Responsibilities**: Serves as the single entrypoint into the backend launched in our AWS VPC. Serves the Frontend over HTTP using REST APIs. Performs user authentication using JWT cookies, and is the interface layer between the Frontend and the VectorDB.
  * **Key Technologies**: Django, Django REST Framework, Gunicorn, Swagger, django-storages, simple-jwt
    * django-storages is used to sync the Django app with our Amazon S3 bucket in order to store and sync static resources required for the project.
    * simple-jwt provides the authentication layer of our application using JWT tokens.
* **VectorDB**:
  * **Responsibilities**: Stores homomorphically encrypted user data (both text and video embeddings) in collections. Performs computations for storing or searching and retrieving encrypted data. Has a Django REST API layer to interface with API Server.
  * **Key Technologies**: Django, Gunicorn, Swagger, HEXL
    * [HEXL](https://github.com/IntelLabs/hexl) is a library to accelerate homomorphic encryption operations.  

In addition, there are the following auxillary components:
* Relational Database: MySQL database hosted on Amazon RDS
* Static File Storage: Amazon S3 bucket for serving static resources such as user profile photos or HTML/CSS files

### 1.2. Sequence Diagrams

#### 1.2.1. Login & Logout
<img width="1000" alt="Untitled diagram _ Mermaid Chart-2025-10-05-112047" src="https://github.com/user-attachments/assets/5dbaff9e-d6a0-4ba5-89dc-767810753c3a" />

#### 1.2.2. Screen Recording
<img alt="Untitled diagram _ Mermaid Chart-2025-10-05-114734" src="https://github.com/user-attachments/assets/862a5b29-df9b-478e-afc8-db446cacb42c" style="max-width:100%; height:auto; display:block; margin:0 auto;" />

#### 1.2.3. Chat
<img width="1000" alt="Private-GPT Sequence-2025-11-30-123702" src="https://github.com/user-attachments/assets/25fa10d9-445d-4a02-9819-504c27c7e4ac" />

## 2.Frontend Design

### 2.1. High-Level Frontend Architecture
Process boundaries are strict by design:
* Main: privileged, OS access, key management, encryption/decryption, LLM process control.
* Preload: exposes a safe window.api surface (whitelist, input validation).
* Renderer: pure UI + lightweight business logic; never uses Node APIs directly.

### 2.2. Class Diagrams and Data Models
#### 2.2.1 User & Auth
<img width="1000" alt="Private-GPT Sequence-2025-11-30-132623" src="https://github.com/user-attachments/assets/b088e266-3613-4129-864f-949a54cda039" />

#### 2.2.2 Chat
<img width="1200" alt="Private-GPT Sequence-2025-11-30-132756" src="https://github.com/user-attachments/assets/c7ad52a2-887f-4613-b268-36ac329d73e7" />


### 2.3. UI Composition

| Component                                                            | Path                               | Notes                                                                |
|----------------------------------------------------------------------|------------------------------------|----------------------------------------------------------------------|
| App                                                                  | `src/App.tsx`                      | Root React component                                                 |
| AppContainer                                                         | `src/components/AppContainer.tsx`  | Manages auth state; renders AuthFlow or ChatInterface               |
| AuthFlow                                                             | `src/components/AuthFlow.tsx`      | Auth orchestration (login/signup/forgot-password state machine)     |
| LoginForm / SignupForm / ForgotPasswordForm                          | `src/components/*.tsx`             | Auth forms with validation and API integration                       |
| ChatInterface                                                        | `src/components/ChatInterface.tsx` | Main chat orchestrator; manages RAG flow, sessions, LLM streaming, video selection |
| ChatSidebar                                                          | `src/components/ChatSidebar.tsx`   | Session list navigation with new/delete actions                      |
| ChatHeader                                                           | `src/components/ChatHeader.tsx`    | Session title display, sidebar toggle, user menu with sign out      |
| ChatMessages                                                         | `src/components/ChatMessages.tsx`  | Message list with auto-scroll; renders MarkdownMessage components   |
| ChatInput                                                            | `src/components/ChatInput.tsx`     | Message input with video RAG toggle and stop button                 |
| ChatStatusIndicators                                                 | `src/components/ChatStatusIndicators.tsx` | RAG phase indicators, retrieval metrics, video grid toggle  |
| VideoCandidateGrid                                                   | `src/components/VideoCandidateGrid.tsx` | Displays retrieved screen recordings with selection (max 3)    |
| VideoPlayerModal                                                     | `src/components/VideoPlayerModal.tsx` | Modal for playing selected videos with sequence support         |
| MarkdownMessage                                                      | `src/components/MarkdownMessage.tsx` | Renders markdown content with syntax highlighting                 |
| ModelDownloadDialog                                                  | `src/components/ModelDownloadDialog.tsx` | LLM model download UI with progress tracking                  |
| SettingsDialog                                                       | `src/components/SettingsDialog.tsx` | User settings configuration modal                                   |
| OnboardingTooltip                                                    | `src/components/OnboardingTooltip.tsx` | Guided walkthrough using react-joyride                         |

### 2.4. Services (Renderer)

| Service        | Path                        | Responsibility                                                                  |
|----------------|-----------------------------|---------------------------------------------------------------------------------|
| AuthService    | `src/services/auth.ts`      | Login/signup/logout/token refresh; localStorage token management; password reset |
| ApiRequest     | `src/utils/apiRequest.ts`   | Unified HTTP wrapper with auth headers, token refresh, and error handling      |
| ChatService    | `src/services/chat.ts`      | Chat session and message CRUD operations with automatic encryption/decryption   |
| LLMService     | `src/services/llm.ts`       | Singleton service for LLM communication via IPC; handles streaming, sessions, title generation |
| CollectionService | `src/services/collection.ts` | VectorDB interface for RAG; manages chat embeddings and screen recording vectors |
| EmbeddingService | `src/services/embedding.ts` | Singleton service for text/video embeddings (DRAGON query/context, CLIP video) |
| MemoryService  | `src/services/memory.ts`    | Message bundling with sliding window; stores conversation embeddings in VectorDB |
| ProcessingStatusService | `src/services/processing-status.ts` | Event-driven service tracking RAG pipeline phases (understanding, searching, processing, generating) |
| QueryTransformationService | `src/services/query-transformation.ts` | Transforms vague queries into specific search keywords using LLM with confidence scoring |
| RecorderProvider | `src/recording/provider.tsx` | React context provider managing screen recording state and lifecycle |

### 2.5. State Management

The application uses React's built-in state management with hooks and context providers instead of dedicated state management libraries.

| State Management Pattern | Location | Managed State |
|--------------------------|----------|---------------|
| Component Local State (useState) | `src/components/ChatInterface.tsx` | Sessions, messages, current session, sidebar state, video candidates, run state |
| Component Local State (useState) | `src/components/AuthFlow.tsx` | Auth state (login/signup/forgot-password), form data, loading states |
| Context Provider | `src/recording/provider.tsx` | Recording state, video chunks, embedding queue |
| Service Singletons | `src/services/llm.ts`, `src/services/embedding.ts` | LLM sessions, active streams, model availability |
| Event Emitter Pattern | `src/services/processing-status.ts` | RAG pipeline phase events, retrieval metrics |
| localStorage | `src/services/auth.ts` | Auth tokens, user data (encrypted chat data stored server-side) |


### 2.6. Local LLM Integration
The application integrates an on-device LLM (Gemma 3 4B) running via Ollama in the Main process for privacy-preserving AI assistance with multimodal support.

#### Architecture
- **Main Process**: Hosts OllamaManager, ElectronOllama server for managing Ollama lifecycle
- **Preload**: Exposes safe IPC bridge (`window.llmAPI`) for renderer-to-main communication
- **Renderer**: LLMService singleton consumes streamed responses and manages client-side sessions

#### Key Components
| Component        | Path                          | Responsibility                                              |
|------------------|-------------------------------|-------------------------------------------------------------|
| OllamaManager    | `src/llm/ollama-manager.ts`   | Chat interface to Ollama, session/system prompts, streaming, multimodal (images) support |
| ElectronOllama   | `electron-ollama` (npm)       | Manages embedded Ollama server lifecycle, binary downloads, and server process |
| LLMService       | `src/services/llm.ts`         | Renderer-side singleton API; IPC bridge for streaming, sessions, title generation |
| VideoFrameExtractor | `src/utils/video-frame-extractor.ts` | Extracts frames from videos using FFmpeg for multimodal input (base64 encoding) |

#### Model Details
- **LLM**: Gemma 3 4B (`gemma3:4b` via Ollama)
- **Features**: Multimodal support (text + base64 images), streaming responses, per-session system prompts
- **Context Size**: 128k tokens
- **Host**: Local Ollama server at `http://localhost:11434`

### 2.7. Embedding Extraction
We use dual embedding systems for different data types: DRAGON encoders for text chat embeddings and CLIP for video frame embeddings.

#### Text Embeddings (DRAGON)
DRAGON (Dense Retrieval Augmented Generation Optimization Network) uses separate query and context encoders running via `@xenova/transformers` with ONNX Runtime in Node.js environment (Main process). Returns 768-dimensional embeddings.

#### Video Embeddings (CLIP)
CLIP ViT-B/32 model runs in a dedicated browser worker window using `onnxruntime-web` for frame-level video embeddings with WebGPU acceleration support. Returns 512-dimensional embeddings.

#### Key Components
| Component                | Path                                  | Responsibility                                           |
|--------------------------|---------------------------------------|----------------------------------------------------------|
| EmbeddingService         | `src/services/embedding.ts`           | Renderer-side singleton API for DRAGON query/context and CLIP video embeddings via IPC |
| EmbeddingManager         | `src/llm/embedding.ts`                | Main process manager for DRAGON query/context encoders using ONNX Runtime Node.js |
| ClipVideoEmbedder        | `src/embedding/ClipVideoEmbedder.ts`  | Manages CLIP ViT-B/32 model for video frame embeddings in renderer |
| VideoFrameSampler        | `src/embedding/video-sampler.ts`      | Uniformly samples frames from video blobs (center-crop) at 1 FPS |
| ONNXWebConfig            | `src/embedding/ort.ts`                | Configures onnxruntime-web with WASM paths and WebGPU settings |
| ModelDownloader          | `src/utils/downloader.ts`             | Downloads DRAGON models (~832MB total) from S3 to userData directory |
| VideoFrameExtractor      | `src/utils/video-frame-extractor.ts`  | Main process FFmpeg frame extraction at configurable FPS |

#### Model Details
| Model                    | Size      | Purpose                           | Runtime Environment    |
|--------------------------|-----------|-----------------------------------|------------------------|
| DRAGON Query Encoder     | ~416 MB   | Query text embeddings (768-dim)   | Node.js (Main Process) |
| DRAGON Context Encoder   | ~416 MB   | Context text embeddings (768-dim) | Node.js (Main Process) |
| CLIP ViT-B/32           | ~578 MB   | Video frame embeddings (512-dim)  | Browser Worker (WebGPU/WASM) |

#### Architecture Notes
- **Text Embeddings**: Run in Main process via `@xenova/transformers` with onnxruntime-node backend
- **Micro-Chunking**: Screen recordings are split into **0.5-second micro-chunks** to capture granular activity.
- **Frame Extraction**: A single representative frame is extracted from each 0.5s chunk.
- **Segment-Based Set Strategy (Max Pooling)**:
    - 6 consecutive micro-chunks are grouped into a **Video Set** (covering a 3-second window).
    - **Max Pooling Retrieval**: Retrieval is performed at the micro-chunk level. When searching, the system identifies the micro-chunk with the highest similarity score (Max Pooling) and retrieves its corresponding Video Set. This ensures the most relevant moment triggers the retrieval of the surrounding context.
- **Runtime**: Video embedding runs in a separate browser worker window for parallel processing with WebGPU support.

## 3. API Server Design

### 3.1. Class Diagrams
<img width="1000" alt="Private-GPT Sequence-2025-11-30-131402" src="https://github.com/user-attachments/assets/72ac46f4-7d47-4bbd-b78f-2ee32f645cf8" />


* The API Server's operation revolves around the `User` class. As we follow the standard MVT architecture, we have the `User` model and multiple `Views` for signup, login, logout, and retrieving the user profile. We do not have any `Templates` as our application only responds with JSON data.
* Each user owns JWT tokens for authentication, and Collections that contain metadata for querying the VectorDB.

### 3.2. Database Models
<img width="1000" alt="Private-GPT Sequence-2025-11-30-124804" src="https://github.com/user-attachments/assets/69ed6f11-8a95-44f1-94cb-4e2ec9e1e551" />


### 3.3. API Specifications
http://ec2-3-35-36-43.ap-northeast-2.compute.amazonaws.com:8000/swagger/

#### Security
**Bearer**  

|apiKey|*API Key*|
|---|---|
|Name|Authorization|
|In|header|

---

### AUTH

#### POST /auth/login/

Description: Login with email and password

Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| data | body |  | Yes | [UserLogin](#UserLogin) |

Responses

| Code | Description |
| ---- | ----------- |
| 200 | Login successful |
| 400 | Invalid credentials |

---

#### POST /auth/logout/

Description: Logout user by blacklisting refresh token

Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| data | body | Refresh token to blacklist | Yes | object |

Responses

| Code | Description |
| ---- | ----------- |
| 200 | Logout successful |
| 400 | Bad Request |

Security

| Security Schema | Scopes |
| --- | --- |
| Bearer | |

---

#### POST /auth/password-reset-confirm/

Description: Confirm password reset with OTP

Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| data | body |  | Yes | [PasswordResetConfirm](#PasswordResetConfirm) |

Responses

| Code | Description |
| ---- | ----------- |
| 200 | Password reset successful |
| 400 | Bad Request - Invalid email or OTP |

---

#### POST /auth/password-reset/

Description: Request a password reset OTP

Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| data | body |  | Yes | [PasswordResetRequest](#PasswordResetRequest) |

Responses

| Code | Description |
| ---- | ----------- |
| 200 | OTP sent if email exists |
| 400 | Bad Request |

---

#### POST /auth/refresh/

Description: Takes a refresh type JSON web token and returns an access type JSON web token if the refresh token is valid.

Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| data | body |  | Yes | [TokenRefresh](#TokenRefresh) |

Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 |  | [TokenRefresh](#TokenRefresh) |

---

#### POST /auth/signup/

Description: Register a new user

Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| data | body |  | Yes | [UserSignup](#UserSignup) |

Responses

| Code | Description |
| ---- | ----------- |
| 201 | User created successfully |
| 400 | Bad Request |

---

### CHAT

#### GET /chat/messages/{message_id}/

Description: Get a specific message by ID

Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| message_id | path |  | Yes | string |

Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Message details | [ChatMessage](#ChatMessage) |
| 404 | Message not found |
| 401 | Unauthorized - Invalid or missing token |

Security

| Security Schema | Scopes |
| --- | --- |
| Bearer | |

---

#### DELETE /chat/messages/{message_id}/delete/

Description: Delete a message

Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| message_id | path |  | Yes | string |

Responses

| Code | Description |
| ---- | ----------- |
| 204 | Message deleted successfully |
| 404 | Message not found |
| 401 | Unauthorized - Invalid or missing token |

Security

| Security Schema | Scopes |
| --- | --- |
| Bearer | |

---

#### PATCH /chat/messages/{message_id}/update/

Description: Update a message (content only)

Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| data | body | New message content | Yes | object |
| message_id | path |  | Yes | string |

Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Message updated successfully | [ChatMessage](#ChatMessage) |
| 400 | Bad Request |
| 404 | Message not found |
| 401 | Unauthorized - Invalid or missing token |

Security

| Security Schema | Scopes |
| --- | --- |
| Bearer | |

---

#### GET /chat/sessions/

Description: List all chat sessions for the authenticated user. Sessions are ordered by the timestamp of the most recent message.

Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | List of chat sessions | array of [ChatSession](#ChatSession) |
| 401 | Unauthorized - Invalid or missing token |

Security

| Security Schema | Scopes |
| --- | --- |
| Bearer | |

---

#### POST /chat/sessions/create/

Description: Create a new chat session

Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| data | body | Session title | Yes | object |

Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | Session created successfully | [ChatSession](#ChatSession) |
| 400 | Bad Request |
| 401 | Unauthorized - Invalid or missing token |

Security

| Security Schema | Scopes |
| --- | --- |
| Bearer | |

---

#### GET /chat/sessions/{session_id}/

Description: Get a specific chat session with all messages

Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| session_id | path |  | Yes | string |

Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Session details | [ChatSessionDetail](#ChatSessionDetail) |
| 404 | Session not found |
| 401 | Unauthorized - Invalid or missing token |

Security

| Security Schema | Scopes |
| --- | --- |
| Bearer | |

---

#### DELETE /chat/sessions/{session_id}/delete/

Description: Delete a chat session and all its messages

Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| session_id | path |  | Yes | string |

Responses

| Code | Description |
| ---- | ----------- |
| 204 | Session deleted successfully |
| 404 | Session not found |
| 401 | Unauthorized - Invalid or missing token |

Security

| Security Schema | Scopes |
| --- | --- |
| Bearer | |

---

#### GET /chat/sessions/{session_id}/messages/

Description: List all messages in a session. Supports pagination (default 50 per page). Set page\_size=0 to disable pagination and fetch all messages. Messages are ordered in descending order by client-generated epoch timestamp.

Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| session_id | path |  | Yes | string |
| page | query | Page number | No | integer |
| page_size | query | Number of messages per page (set to 0 to disable pagination) | No | integer |

Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | List of messages | array of [ChatMessage](#ChatMessage) |
| 404 | Session not found |
| 401 | Unauthorized - Invalid or missing token |

Security

| Security Schema | Scopes |
| --- | --- |
| Bearer | |

---

#### POST /chat/sessions/{session_id}/messages/create/

Description: Create a new message in a session. Updates session.last\_message\_timestamp automatically.

Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| data | body |  | Yes | [ChatMessageCreate](#ChatMessageCreate) |
| session_id | path |  | Yes | string |

Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | Message created successfully | [ChatMessage](#ChatMessage) |
| 400 | Bad Request |
| 404 | Session not found |
| 401 | Unauthorized - Invalid or missing token |

Security

| Security Schema | Scopes |
| --- | --- |
| Bearer | |

---

#### PATCH /chat/sessions/{session_id}/update/

Description: Update a chat session (title only)

Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| data | body | New session title | Yes | object |
| session_id | path |  | Yes | string |

Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Session updated successfully | [ChatSession](#ChatSession) |
| 400 | Bad Request |
| 404 | Session not found |
| 401 | Unauthorized - Invalid or missing token |

Security

| Security Schema | Scopes |
| --- | --- |
| Bearer | |

---

### COLLECTIONS

#### POST /collections/clear/

Description: [DEBUG ONLY] Clear (drop and re-create) chat and/or screen collections for specified user. Collection will be created if it doesn't exist.

Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| data | body | Contains user\_id, clear\_chat, clear\_screen, and optional collection\_version | Yes | object |

Responses

| Code | Description |
| ---- | ----------- |
| 200 | Collections cleared successfully |
| 400 | Bad Request - Invalid parameters |
| 500 | Server Error - VectorDB operation failed |

---

#### POST /collections/insert/

Description: Insert data into collection in vectordb. Screen data entries can include optional 'video\_set\_id' field to group video chunks.

Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| data | body | Contains chat\_data, screen\_data, and optional collection\_version | Yes | object |

Responses

| Code | Description |
| ---- | ----------- |
| 201 | Data stored successfully |
| 400 | Bad Request - Both chat\_data and screen\_data are empty |
| 401 | Unauthorized - Invalid or missing token |
| 500 | Server Error - VectorDB operation failed |

Security

| Security Schema | Scopes |
| --- | --- |
| Bearer | |

---

#### POST /collections/query/

Description: Query documents by ID and return selected fields. Set 'query\_video\_sets' to return screen recordings grouped by video set.

Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| data | body | Contains document IDs, output fields, query\_video\_sets, and optional collection\_version | Yes | object |

Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Retrieved documents. When query\_video\_sets=true, screen\_results is a list of video sets. | object |
| 400 | Bad Request - No query parameters provided |
| 401 | Unauthorized - Invalid or missing token |
| 500 | Server Error - VectorDB operation failed |

Security

| Security Schema | Scopes |
| --- | --- |
| Bearer | |

---

#### POST /collections/search/

Description: Perform homomorphic search across collections. Returns HE-encrypted similarity scores.

Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| data | body | Contains chat\_data, screen\_data, and optional collection\_version | Yes | object |

Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Scores returned | object |
| 400 | Bad Request - Both chat\_data and screen\_data are empty |
| 401 | Unauthorized - Invalid or missing token |
| 500 | Server Error - VectorDB operation failed |

Security

| Security Schema | Scopes |
| --- | --- |
| Bearer | |

---

### USER

#### GET /user/profile/

Description: Get current user's profile information

Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | User profile retrieved successfully | [User](#User) |
| 401 | Unauthorized - Invalid or missing token |

Security

| Security Schema | Scopes |
| --- | --- |
| Bearer | |

---

### DEFINITIONS

#### UserLogin

| Field | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| email | string (email) | Yes | |
| password | string | Yes | |

---

#### PasswordResetConfirm

| Field | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| email | string (email) | Yes | |
| otp | string | Yes | |
| password | string | Yes | |

---

#### PasswordResetRequest

| Field | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| email | string (email) | Yes | |

---

#### TokenRefresh

| Field | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| refresh | string | Yes | |
| access | string | No (read-only) | |

---

#### UserSignup

| Field | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| email | string (email) | Yes | |
| username | string | Yes | |
| password | string | Yes | |
| password\_confirm | string | Yes | |

---

#### ChatMessage

| Field | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| id | integer | No (read-only) | |
| session | integer | Yes | |
| role | string (enum) | Yes | Role |
| content | string | Yes | |
| timestamp | integer | Yes | |
| created\_at | string (date-time) | No (read-only) | |

---

#### ChatSession

| Field | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| id | integer | No (read-only) | |
| title | string | Yes | |
| created\_at | string (date-time) | No (read-only) | |
| updated\_at | string (date-time) | No (read-only) | |
| last\_message\_timestamp | integer | No (read-only) | |
| message\_count | integer | No (read-only) | |

---

#### ChatSessionDetail

| Field | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| id | integer | No (read-only) | |
| title | string | Yes | |
| created\_at | string (date-time) | No (read-only) | |
| updated\_at | string (date-time) | No (read-only) | |
| last\_message\_timestamp | integer | No (read-only) | |
| messages | array of [ChatMessage](#ChatMessage) | No (read-only) | |

---

#### ChatMessageCreate

| Field | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| id | integer | No (read-only) | |
| role | string (enum) | Yes | Role |
| content | string | Yes | |
| timestamp | integer | Yes | |
| created\_at | string (date-time) | No (read-only) | |

---

#### User

| Field | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| id | integer | No (read-only) | |
| email | string (email) | Yes | |
| username | string | Yes | |
| date\_joined | string (date-time) | No (read-only) | |


### 3.4. Security Considerations
The Django server serves as the single entry point into our AWS VPC and is the only component exposed to public internet traffic through the Internet Gateway. Given this critical security boundary, we have implemented several layers of defense:

* Authentication & Authorization: We use JWT for stateless authentication, implemented via Django REST Framework Simple JWT. Access tokens have a 1-hour lifetime to minimize exposure window, while refresh tokens last 7 days with automatic rotation enabled. All refresh tokens are tracked in the database via the `OutstandingToken` model, and revoked tokens are immediately blacklisted to prevent reuse. User permissions are enforced through Django's built-in permission system integrated with JWT claims.

* Network Security: The EC2 instance resides within our VPC with security groups configured to allow only HTTPS (port 443) and HTTP (port 80) traffic from the internet. All internal VPC resources are isolated from direct internet access and can only be reached through the Django server's authenticated API endpoints. Database access is restricted to connections originating from the Django server's security group.

* Data Protection: User passwords are hashed using Django's default PBKDF2 algorithm with SHA256. Sensitive configuration including SECRET_KEY, database credentials, and AWS credentials are stored as environment variables and never committed to version control. All API responses sanitize sensitive fields (passwords are write-only in serializers).

* API Security: CORS is currently configured for development with CORS_ALLOW_ALL_ORIGINS = True but must be restricted to specific frontend origins in production. Django's CSRF protection is enabled for session-based requests, while JWT tokens provide protection for API endpoints. Rate limiting should be implemented before production deployment to prevent brute-force attacks on authentication endpoints.

### 3.5. Performance Requirements

Performance Requirements
- Response Latency: omitted as it is highly dependent on the VectorDB performance.

- Throughput:
  - Minimum 100 concurrent users without performance degradation
  - Support at least 1,000 requests per minute during normal operation
  - Peak load capacity of 5,000 requests per minute during high-traffic periods

- Database Performance:
  - Database queries should be optimized with appropriate indexing, particularly on frequently queried fields (User.email, Collection.user_id + collection_type composite index)
  - N+1 query problems must be avoided through Django ORM's select_related() and prefetch_related() where applicable
  - Database connection pooling configured to handle concurrent requests efficiently

- Resource Utilization:
  - Server memory usage should remain below 70% under normal load
  - CPU utilization should remain below 60% under normal load to allow headroom for traffic spikes

### 3.6. Deployment Specifications
* The server process runs in a Docker container, hosted in an EC2 instance in our AWS VPC.
  * There are no strict requirements for the specifications of the host EC2 instance, and for cost-efficiency we are using the `t3.micro` instance type, which is eligible for Free Tier.
  * `t3.micro`: 2 vCPUs, 1.0 GiB Memory, 5 Gbps Network Bandwidth
* Since it serves clients running the Frontend, it's located in a public subnet and exposes a public IP via the AWS IGW (Internet Gatweway).
* For data storage, it connects to an RDS instance running MySQL in our AWS VPC.
* For static data storage, it uses an S3 bucket. Static files are uploaded automatically using the `python manage.py collectstatic` command in the CI/CD workflow.
  * This requires the `django-storages` and `boto3` libraries.

## 4. VectorDB Design

### 4.1. Class Diagrams

<img alt="Screenshot 2025-10-05 at 10 07 16 PM" src="https://github.com/user-attachments/assets/51a73e66-7821-4f6e-90f7-3f7f97220688" style="max-width:100%; height:auto; display:block; margin:0 auto;" />

### 4.2. Database Models
<img width="1000" alt="Untitled diagram _ Mermaid Chart-2025-10-05-120508" src="https://github.com/user-attachments/assets/877d06b1-79c6-4eff-b288-04937f988221" />

- Each collection contains many key vectors and query vectors.
- Each key vector links to one value and one metadata record.
- The metadata table stores schema-free attributes in JSON format for filtering and retrieval.
- Timestamps such as created_at and updated_at are used for filtering and retrieval.

### 4.3. Security Considerations

- The vector database is assumed to operate under a **semi-honest** threat model.  
- It holds only the **evaluation key** and has no access to the encryption or decryption keys.  
- Only **authenticated users** are allowed to send queries through the API server, and each user can query **only their own collections**.  

### 4.4. Performance Requirements

- Retrieval operations consist of two main stages: **Search** and **Return**.  
- The **Search latency** must be less than or equal to **1.5 seconds** for a dataset containing **1 million entries**.  
- The **Return latency** must also be less than or equal to **1.5 seconds** for the same scale.  
- The ciphertext storage overhead for **key vectors** must not exceed **6 times** the size of the plaintext data.  
- The ciphertext storage overhead for **values** must not exceed **2 times** the size of the plaintext data.  

### 4.5. Deployment Specifications

- Because HEXL relies on **AVX (Advanced Vector Extensions)** for SIMD (Single Instruction, Multiple Data) optimization, the deployment instance must support AVX.  
- **Multi-threading** is essential for optimal performance, and the CPU must have enough cores to exceed the optimal thread count.  
- The **network bandwidth** should be at least **3 Gbps** to minimize the impact of latency on retrieval operations.
- The application is launched inside a Docker container hosted on an AWS EC2 instance. For cost reduction, our development box runs on a `r6i.large` instance with the following specs:
  - 2 vCPUs, 16 GiB Memory, 12.5 Gbps Network Bandwidth, 10 Gbps EBS Bandwidth, Supports AVX-512
- **Storage** is done in mounted **EBS** volumes. Currently the capacity is 22 GiB, which is the limit of our free plan.

---
## 5. CI/CD

<img width="1000" alt="SWPP-team7 - Page 2" src="https://github.com/user-attachments/assets/0306758b-3188-446a-b45c-6c5671617ed7" />

We utilize a simple Continuous Integration/Continuous Deployment (CI/CD) workflow centered around Github Actions, Docker, and AWS.
The pipeline is either triggered manually, or by a Pull Request (PR) targeting the `main` branch.

**CI**: Testing and Building:
* When triggered, a GitHub Action automatically runs unit tests and lint checks. ex) for the Django app: `python manage.py test`
* If the tests pass, the pipeline executes the Build phase: a new Docker image is built and pushed to the Amazon Elastic Container Registry (ECR).

**CD**: Zero-Touch Update:
* The GitHub Action establishes a secure SSH connection to the EC2 instance to run the Docker image.
* The deployment script on the EC2 host pulls the new Docker image from ECR, stops the old container, and starts a new one using the latest image.

---
# Testing Plan

## Unit Testing & Integration Testing

### Test Code Responsibility (Who)
* New Development (Iteration 3 onwards)
  * Individual Coders: Each developer is responsible for writing test code for their own implementations
  * Code Ownership: Test code must be submitted together with the feature code in the same PR

* Existing Codebase (up to Iteration 2)
  * Frontend: Jang Hyeongjun
  * API Server: Lee Junkyung
  * VectorDB: Kim Minchan

### Test Execution Schedule (When)
* Automated Testing
  * Trigger: Automated tests run whenever a Pull Request (PR) is created or updated
  * CI/CD Pipeline: All tests must pass before the PR can be merged
  * Coverage Check: Coverage reports are automatically generated and reviewed for each PR
* Manual Testing
  * Integration Testing: Postman tests run manually for API Server integration verification as needed
  * End-to-End Testing: Playwright tests may be run manually for comprehensive UI flow validation

### Frontend
* Frameworks Used:
  * Unit Testing: Vitest
  * Integration Testing: Playwright
* Testing Strategy:
  * **Hybrid Approach**: Combines unit/integration tests (Vitest + React Testing Library) with E2E tests (Playwright) for comprehensive coverage
  * **Test Update Strategy (Iteration 4-5)**: Due to significant code changes starting in **Iteration 4**, test code maintenance will be deferred. All related unit, integration, and E2E tests will be updated and stabilized in the **latter half of Iteration 5** after the core changes are complete.
  * **API Mocking**: MSW (Mock Service Worker) intercepts HTTP requests for isolated testing without real servers
  * **Overall Coverage Target**: 90%+
* Coverage Goals:
  * Main Process (main.ts)
    * Testing Goal: 80% coverage
    * Scope: Window management, app lifecycle, IPC handlers
    * Validated primarily through Playwright E2E tests
  * Renderer Process
    * UI Components (components/): 60% coverage
    * Services (services/): 70% coverage
    * Business Logic (llm/, recording/, utils/): 80% coverage
  * Preload Scripts (preload.ts)
    * Testing Goal: 90% coverage
    * Scope: IPC bridge, context bridge APIs
    * Highest coverage requirement due to security-critical role
* Test Execution Pipeline:
  * **Development**: Watch mode with hot reload, UI mode for visual debugging
  * **CI/CD**: Automated pipeline on GitHub Actions
    1. Install dependencies
    2. Run unit/integration tests with coverage validation
    3. Build production app
    4. Execute E2E tests on built application
    5. Upload coverage reports to Codecov
  * **Quality Gates**: 90% coverage threshold enforced, PR merge blocked on test failures
* Test Isolation:
  * Electron APIs auto-mocked in test setup
  * External APIs mocked via MSW with handler reset per test
  * Unit/Integration: happy-dom lightweight environment
  * E2E: Real Chromium + Electron environment
* Coverage Exclusions: Type definitions, test files, test utilities, external UI libraries
* Testing Results (Test Date: 10/31)
  <img width="1000" alt="Image" src="https://github.com/user-attachments/assets/b186e99d-8b4a-4051-9110-5ea9c6c7a31b" />
  * Code and files newly added in iteration 3 have not yet been reflected in the test results.

### API Server
* Frameworks Used:
(From `requirements.txt`)
```
factory-boy==3.3.3
Faker==37.3.0
pytest==8.3.4
pytest-django==4.9.0
pytest-cov==6.0.0
pytest-xdist==3.6.1
pytest-mock==3.14.0
pytest-env==1.1.5
pytest-randomly==3.16.0
responses==0.25.3
freezegun==1.5.1
coverage[toml]==7.6.9
model-bakery==1.19.5
```

* Coverage Goals:
  * Database Models: 80%
  * Views and Serializers: 90%
* Testing Results (Test Date: 12/07)

<img width="700" height="765" alt="Screenshot 2025-12-07 at 11 24 56 PM" src="https://github.com/user-attachments/assets/0a82b82f-52ca-49ce-b19c-c2a76639ee95" />



### VectorDB
* Frameworks Used:
  * Unit Testing: Pytest
  * Integration Testing: Pytest-Django (to test the DRF interface)
* Coverage Goals:
  * Encryption/Decryption Logic (HEXL Interfaces): 90%
  * Django Models and Views: 80%
  * Database Models (Key/Vector/Metadata): 90%
* Testing Results
  * We will test VectorDB code after implementing HE(Homomorphic Encryption). 

## Acceptance Testing

The following are the 5 core user stories for User Acceptance Testing (UAT). The full list of user stories can be found in our [Requirements & Specification](https://github.com/snuhcs-course/swpp-2025-project-team-07/wiki/Requirements-&-Specification) document.

- **On-Device Encryption Before Cloud Sync**: As a user, I want my captured screen content to be embedded on-device and encrypted homomorphically before cloud sync, so that the server never sees my plaintext data.

- **Natural Language Search of Past Screen Content**: As a user, I want to retrieve information about my past actions or previously viewed screens using natural language queries, so that I can instantly access information without remembering where or when I saw it.

- **Enable Screen Recording with Clear Consent**: As a privacy-conscious user, I want a clear consent UI and persistent notification when recording is active, so that I know exactly what's being captured and can stop anytime.

- **Start a Chat and Get Fast Responses**: As a user, I want to start a chat and see responses quickly, so that I can use the LLM like a normal assistant without frustrating delays.

- **Transparent Data Flow Visualization**: As a user, I want to visualize how my data flows through the system in real-time, so that I can trust that my sensitive information is being handled securely.