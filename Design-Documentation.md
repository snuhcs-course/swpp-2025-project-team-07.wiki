### Document Revision History

| Version | Date       | Username     | Key Changes                               |
|---------|------------|--------------|-------------------------------------------|
| 1.0     | 2025-09-23 | leejoey0921  | Initial Draft.                            |
| 1.1     | 2025-10-02 | leejoey0921  | Add architecture overview.                |
| 1.2     | 2025-10-03 | YongHyeon02  | Add frontend design.                      |
| 1.3     | 2025-10-05 | leejoey0921  | Add CI/CD pipeline description.           |
| 1.4     | 2025-10-05 | thetist      | Add vector database design.               |
| 1.5     | 2025-10-05 | thetist      | Add sequence diagrams.                    |
---
# System Design

## 1. Architecture Overview

### 1.1. System Architecture Diagram

<img width="702" height="500" alt="SWPP-team7" src="https://github.com/user-attachments/assets/bcd7a387-7fe8-4771-8870-bd7780429383" />

Our system architecture consists of 3 following main components.
* **Frontend**: 
  * **Responsibilities**: User interface for application, serves multiple functionalities including chat, and text retrieval by utilizing on-device AI models. Also conducts screen recording and homomorphic encryption/decryption of personal data. Client of API Server, which it communicates over HTTP.
  * **Key Technologies**: Electron, llama.cpp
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
```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant FE as Frontend
    participant API as API Server
    participant RDB as RelationalDB

    %% ---------- Login ----------
    U->>FE: Enter email and password
    FE->>API: POST /auth/login (email, password)
    API->>RDB: Query user by email
    RDB-->>API: Return user record with password_hash
    API->>API: Verify password hash
    API-->>FE: Issue JWT cookie (success) or return 401 (failure)
    FE-->>U: Display main interface

    %% ---------- Logout ----------
    U->>FE: Click "Logout"
    FE->>API: POST /auth/logout
    API-->>FE: Clear JWT cookie
    FE-->>U: Redirect to sign-in screen
```

#### 1.2.2. Sync Screen Recording
```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant FE as Frontend
    participant API as API Server
    participant VDB as VectorDB

    %% ---------- Start Recording ----------
    U->>FE: Click "Start Recording"
    FE->>FE: Initialize recording session
    FE-->>U: Show recording indicator

    %% ---------- Continuous Capture & Upload Loop ----------
    loop Every 5 seconds during recording
        FE->>FE: Capture screen frames and user activity
        FE->>FE: Generate video embeddings from captured frames
        FE->>FE: Encrypt key vectors (HE) and values (AES)
        FE->>API: POST /collections/{id}/keys (HE-encrypted vectors, AES-encrypted values, metadata)
        API->>VDB: Insert key vectors, values, and metadata
        VDB-->>API: OK
        API-->>FE: Store complete
    end

    %% ---------- Stop Recording ----------
    U->>FE: Click "Stop Recording"
    FE->>FE: Terminate recording session
    FE-->>U: Show recording stopped confirmation
```

#### 1.2.3. Chat
```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant FE as Frontend
    participant API as API Server
    participant VDB as VectorDB

    %% ---------- Start Chat Query ----------
    U->>FE: Ask a question
    FE->>FE: Generate query embedding
    FE->>FE: Encrypt query vector (HE)
    FE->>API: Send HE-encrypted query to video and chat collections

    %% ---------- Parallel Search ----------
    par Search - Video Collection
        API->>VDB: Perform homomorphic search on video embeddings
        VDB-->>API: Return HE-encrypted similarity scores (video)
    and Search - Chat Collection
        API->>VDB: Perform homomorphic search on chat embeddings
        VDB-->>API: Return HE-encrypted similarity scores (chat)
    end
    API-->>FE: Return HE-encrypted similarity scores from both sources

    %% ---------- Decrypt and Rank per Source ----------
    FE->>FE: Decrypt similarity scores (video + chat)
    FE->>FE: Select top-k indices for each source (video + chat)

    %% ---------- Parallel PIR Retrieval ----------
    par Return - Video Collection
        FE->>API: Request top-k video memories via PIR
        API->>VDB: Top-k indices (video)
        VDB-->>API: Return AES-encrypted data and metadata (video)
        API-->>FE: Return AES-encrypted payloads (video)
    and Return - Chat Collection
        FE->>API: Request top-k chat memories via PIR
        API->>VDB: Top-k indices (chat)
        VDB-->>API: Return AES-encrypted data and metadata (chat)
        API-->>FE: Return AES-encrypted payloads (chat)
    end

    %% ---------- Decrypt and Respond ----------
    FE->>FE: Decrypt all retrieved payloads
    FE->>FE: Generate final response using video and chat context
    FE-->>U: Display personalized answer

    %% ---------- Save Current Chat ----------
    FE->>FE: Generate key embedding for new chat history
    FE->>FE: Encrypt key vector (HE) and value (AES)
    FE->>API: POST /collections/{id}/keys (HE-encrypted vectors, AES-encrypted values, metadata)
    API->>VDB: Insert key vectors, values, and metadata (chat)
    VDB-->>API: OK
    API-->>FE: Store complete
```

## 2.Frontend Design
### 2.1. High-Level Frontend Architecture
Process boundaries are strict by design:
* Main: privileged, OS access, key management, encryption/decryption, LLM process control.
* Preload: exposes a safe window.api surface (whitelist, input validation).
* Renderer: pure UI + lightweight business logic; never uses Node APIs directly.

### 2.2. Class Diagrams and Data Models
<div style="width:100%; overflow-x:auto;">
  <a href="https://github.com/user-attachments/assets/0443b79a-a957-4340-b315-6c67b12ca154">
    <img src="https://github.com/user-attachments/assets/0443b79a-a957-4340-b315-6c67b12ca154"
         width="1100" alt="Frontend Class Diagram">
  </a>
</div>
<p><a href="https://github.com/user-attachments/assets/0443b79a-a957-4340-b315-6c67b12ca154">Open full size</a></p>


### 2.3. UI Composition

| Component                                                            | Path                               | Notes                                                |
|----------------------------------------------------------------------|------------------------------------|------------------------------------------------------|
| App                                                                  | `src/App.tsx`                      | Root composition & routing shell                     |
| AppContainer                                                         | `src/components/AppContainer.tsx`  | Layout + guards                                      |
| AuthFlow                                                             | `src/components/AuthFlow.tsx`      | Auth orchestration                                   |
| LoginForm / SignupForm / ForgotPasswordForm                          | `src/components/*.tsx`             | Forms + validation                                   |
| ChatInterface                                                        | `src/components/ChatInterface.tsx` | Chat page scaffold                                   |
| ChatHeader / ChatMessages / ChatInput / ChatSidebar / SettingsDialog | `src/components/*.tsx`             | Chat UI parts (header, stream, input, nav, settings) |

### 2.4. Services (Renderer)

| Service        | Path                        | Responsibility                                                                  |
|----------------|-----------------------------|---------------------------------------------------------------------------------|
| AuthService    | `src/services/auth.ts`      | Login/signup/reset; will migrate to `ApiClient`                                 |
| ApiClient      | `src/services/api.ts`       | Unified HTTP wrapper (auth header, retry/backoff, streaming)                    |
| LlmService     | `src/services/llm.ts`       | On-device LLM query abstraction (streaming) via Preload                         |
| RecorderService| `src/services/recorder.ts`  | Start/stop screen/mic capture; chunk production                                 |
| MemoryService  | `src/services/memory.ts`    | Text/video “memory” index/list/remove; decrypt & assemble for playback          |

### 2.5. State Models (Stores)

| Store          | Path                       | Core State / Actions                                          |
|----------------|----------------------------|---------------------------------------------------------------|
| ChatStore      | `src/stores/chat.ts`       | `threads`, `messagesByThread`, `activeThreadId`, `send(text)` |
| RecordingStore | `src/stores/recording.ts`  | `isRecording`, `chunks`, `start()`, `stop()`                  |
| MemoryStore    | `src/stores/memory.ts`     | `items`, `refresh()`, `delete(id)`                            |

### 2.6. Local LLM Integration

The application integrates an on-device LLM ([Gemma-3-12B-IT](https://huggingface.co/google/gemma-3-12b-it-qat-q4_0-gguf))
running via node-llama-cpp in the Main process for
privacy-preserving AI assistance.

#### Architecture
- **Main Process**: Hosts LLMManager and model lifecycle
- **Preload**: Exposes safe IPC bridge (`window.llmAPI`)
- **Renderer**: LLMService singleton consumes streamed responses

#### Key Components
| Component      | Path                          | Responsibility|
|----------------|-------------------------------|----------------------------------------------------------|
| LLMManager     | `src/llm/manager.ts`          | Model loading, session management, inference execution   |
| ModelDownloader| `src/llm/downloader.ts`       | Downloads Gemma-3-12B-IT (Q4_0, ~7.5GB) to userData      |
| LLMService     | `src/services/llm.ts`         | Renderer-side singleton API (streaming, session control) |


## 3. API Server Design
3.1. Class Diagrams
3.2. Database Models
3.3. Security Considerations
3.4. Performance Requirements
3.5. Deployment Specifications
* The server process runs in a Docker container, hosted in an EC2 instance in our AWS VPC.
  * There are no strict requirements for the specifications of the host EC2 instance, and for cost-efficiency we are using the `t3.micro` instance type, which is eligible for Free Tier.
  * `t3.micro`: 2 vCPUs, 1.0 GiB Memory, 5 Gbps Network Bandwidth
* Since it serves clients running the Frontend, it's located in a public subnet and exposes a public IP via the AWS IGW (Internet Gatweway).
* For data storage, it connects to an RDS instance running MySQL in our AWS VPC.
* For static data storage, it uses an S3 bucket. Static files are uploaded automatically using the `python manage.py collectstatic` command in the CI/CD workflow.
  * This requires the `django-storages` and `boto3` libraries.

## 4. VectorDB Design

### 4.1. Class Diagrams

(TBD)

### 4.2. Database Models

```mermaid
erDiagram
    USER {
        bigint id PK
        string name
    }

    COLLECTION {
        bigint id PK
        bigint user_id FK
        string name
        string modality
        string type
        int    dim
        string metric
    }

    KEY_VECTOR {
        bigint id PK
        bigint collection_id FK
        vector embedding
        bigint value_id FK
        bigint metadata_id FK
        datetime created_at
    }

    QUERY_VECTOR {
        bigint id PK
        bigint collection_id FK
        vector embedding
        datetime created_at
    }

    VALUE {
        bigint id PK
        string payload_type
        text   text_body
        string uri_or_ref
        datetime updated_at
    }

    METADATA {
        bigint id PK
        json   attrs_json
        datetime updated_at
    }

    USER ||--o{ COLLECTION : has
    COLLECTION ||--o{ KEY_VECTOR : contains
    COLLECTION ||--o{ QUERY_VECTOR : queries
    VALUE ||--o{ KEY_VECTOR : "payload for"
    METADATA ||--o{ KEY_VECTOR : "describes"
```

- Each user can have multiple collections.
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

<img width="727" height="250" alt="SWPP-team7 - Page 2" src="https://github.com/user-attachments/assets/0306758b-3188-446a-b45c-6c5671617ed7" />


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