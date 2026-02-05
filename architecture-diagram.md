# Civic AI Platform - System Architecture

## High-Level Architecture Diagram

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web Browser]
        MOBILE[Mobile Browser]
    end

    subgraph "Frontend - Next.js/React"
        UI[UI Components]
        VOICE[Voice Interface]
        CHAT[Chat Interface]
        SCHEMES[Schemes Directory]
        JOBS[Job Marketplace]
        ADMIN_UI[Admin Dashboard]
    end

    subgraph "API Gateway Layer"
        GATEWAY[Express.js API Gateway]
        AUTH[JWT Auth Middleware]
        RATE[Rate Limiter]
    end

    subgraph "Backend Services - Node.js/TypeScript"
        AUTH_SVC[Auth Service]
        AI_SVC[AI Conversation Service]
        SCHEME_SVC[Schemes Service]
        JOB_SVC[Jobs Service]
        NOTIF_SVC[Notification Service]
        USER_SVC[User Service]
        SKILL_SVC[Skill Guidance Service]
    end

    subgraph "AI & ML Layer"
        AI_ENGINE[AI Conversation Engine]
        MEMORY[Context Memory Manager]
        NLP[Language Processing]
        VOICE_IN[Speech-to-Text]
        VOICE_OUT[Text-to-Speech]
        SKILL_AI[Skill Recommendation AI]
    end

    subgraph "Data Layer - MongoDB"
        USER_DB[(Users Collection)]
        CONV_DB[(Conversations Collection)]
        SCHEME_DB[(Schemes Collection)]
        JOB_DB[(Jobs Collection)]
        NOTIF_DB[(Notifications Collection)]
        PROFILE_DB[(User Profiles Collection)]
    end

    subgraph "Queue & Cache Layer"
        REDIS[(Redis Cache)]
        BULLMQ[BullMQ Job Queue]
        EMAIL_Q[Email Queue]
        NOTIF_Q[Notification Queue]
        HEAVY_Q[Heavy Tasks Queue]
    end

    subgraph "External Services"
        EMAIL[Nodemailer/SMTP]
        GOV_API[Government APIs]
        SMS[SMS Gateway]
        STORAGE[File Storage]
    end

    WEB --> UI
    MOBILE --> UI
    UI --> VOICE
    UI --> CHAT
    UI --> SCHEMES
    UI --> JOBS
    UI --> ADMIN_UI

    VOICE --> GATEWAY
    CHAT --> GATEWAY
    SCHEMES --> GATEWAY
    JOBS --> GATEWAY
    ADMIN_UI --> GATEWAY

    GATEWAY --> AUTH
    AUTH --> RATE

    RATE --> AUTH_SVC
    RATE --> AI_SVC
    RATE --> SCHEME_SVC
    RATE --> JOB_SVC
    RATE --> NOTIF_SVC
    RATE --> USER_SVC
    RATE --> SKILL_SVC

    AI_SVC --> AI_ENGINE
    AI_ENGINE --> MEMORY
    AI_ENGINE --> NLP
    AI_SVC --> VOICE_IN
    AI_SVC --> VOICE_OUT
    SKILL_SVC --> SKILL_AI

    AUTH_SVC --> USER_DB
    USER_SVC --> USER_DB
    USER_SVC --> PROFILE_DB
    AI_SVC --> CONV_DB
    AI_SVC --> REDIS
    SCHEME_SVC --> SCHEME_DB
    JOB_SVC --> JOB_DB
    NOTIF_SVC --> NOTIF_DB

    NOTIF_SVC --> BULLMQ
    BULLMQ --> EMAIL_Q
    BULLMQ --> NOTIF_Q
    BULLMQ --> HEAVY_Q

    EMAIL_Q --> EMAIL
    NOTIF_Q --> SMS
    SCHEME_SVC --> GOV_API
    USER_SVC --> STORAGE

    style AI_ENGINE fill:#ff9999
    style MEMORY fill:#ff9999
    style NLP fill:#ff9999
    style SKILL_AI fill:#ff9999
```

## Detailed Component Architecture

```mermaid
graph LR
    subgraph "AI Conversation Flow"
        INPUT[User Input: Text/Voice]
        LANG_DETECT[Language Detection]
        STT[Speech-to-Text]
        CONTEXT[Load Context & History]
        AI_PROCESS[AI Processing]
        RESPONSE[Generate Response]
        TTS[Text-to-Speech]
        SAVE[Save Conversation]
        OUTPUT[Output: Text/Voice]

        INPUT --> LANG_DETECT
        LANG_DETECT --> STT
        STT --> CONTEXT
        CONTEXT --> AI_PROCESS
        AI_PROCESS --> RESPONSE
        RESPONSE --> TTS
        RESPONSE --> SAVE
        TTS --> OUTPUT
        SAVE --> OUTPUT
    end
```

## Database Schema Architecture

```mermaid
erDiagram
    USERS ||--o{ CONVERSATIONS : has
    USERS ||--o{ JOB_PROFILES : creates
    USERS ||--o{ NOTIFICATIONS : receives
    USERS {
        ObjectId _id
        string email
        string phone
        string passwordHash
        string role
        string preferredLanguage
        object location
        datetime createdAt
        datetime lastLogin
    }

    CONVERSATIONS ||--o{ MESSAGES : contains
    CONVERSATIONS {
        ObjectId _id
        ObjectId userId
        string sessionId
        array messages
        object context
        datetime createdAt
        datetime updatedAt
    }

    MESSAGES {
        string role
        string content
        string language
        boolean isVoice
        datetime timestamp
    }

    SCHEMES ||--o{ SCHEME_APPLICATIONS : has
    SCHEMES {
        ObjectId _id
        string name
        string nameHindi
        string category
        array eligibility
        array documents
        string applicationLink
        object benefits
        datetime launchDate
        boolean isActive
    }

    JOB_PROFILES {
        ObjectId _id
        ObjectId userId
        array skills
        string experience
        object location
        string education
        boolean isActive
        datetime createdAt
    }

    NOTIFICATIONS {
        ObjectId _id
        ObjectId userId
        string type
        string title
        string message
        string language
        boolean isRead
        datetime scheduledAt
        datetime sentAt
    }

    SCHEME_APPLICATIONS {
        ObjectId _id
        ObjectId userId
        ObjectId schemeId
        string status
        datetime appliedAt
    }
```

## Authentication & Authorization Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant API Gateway
    participant Auth Service
    participant Database
    participant Redis

    User->>Frontend: Login Request
    Frontend->>API Gateway: POST /auth/login
    API Gateway->>Auth Service: Validate Credentials
    Auth Service->>Database: Query User
    Database-->>Auth Service: User Data
    Auth Service->>Auth Service: Verify Password
    Auth Service->>Auth Service: Generate JWT Token
    Auth Service->>Redis: Store Session
    Auth Service-->>API Gateway: JWT Token
    API Gateway-->>Frontend: Token + User Info
    Frontend->>Frontend: Store Token
    Frontend-->>User: Login Success

    Note over User,Redis: Subsequent Requests

    User->>Frontend: Access Protected Resource
    Frontend->>API Gateway: Request + JWT Token
    API Gateway->>API Gateway: Verify JWT
    API Gateway->>Redis: Check Session
    Redis-->>API Gateway: Session Valid
    API Gateway->>Auth Service: Authorize Request
    Auth Service-->>API Gateway: Authorized
    API Gateway-->>Frontend: Resource Data
    Frontend-->>User: Display Data
```

## AI Conversation Flow with Memory

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant AI Service
    participant Memory Manager
    participant AI Engine
    participant Database
    participant Redis Cache

    User->>Frontend: Send Message (Text/Voice)
    Frontend->>AI Service: POST /chat/message
    AI Service->>Memory Manager: Load User Context
    Memory Manager->>Redis Cache: Get Recent Context
    Redis Cache-->>Memory Manager: Cached Context
    Memory Manager->>Database: Get Conversation History
    Database-->>Memory Manager: Historical Messages
    Memory Manager-->>AI Service: Complete Context

    AI Service->>AI Engine: Process with Context
    AI Engine->>AI Engine: Analyze Intent
    AI Engine->>AI Engine: Generate Response
    AI Engine-->>AI Service: AI Response

    AI Service->>Database: Save Message & Response
    AI Service->>Redis Cache: Update Context Cache
    AI Service-->>Frontend: Response (Text/Voice)
    Frontend-->>User: Display/Play Response
```

## Notification System Architecture

```mermaid
graph TB
    subgraph "Admin Panel"
        ADMIN[Admin Creates Notification]
        SCHEDULE[Schedule/Send Now]
        TARGET[Target Audience Selection]
    end

    subgraph "Notification Service"
        NOTIF_API[Notification API]
        VALIDATOR[Validate & Process]
        QUEUE_MGR[Queue Manager]
    end

    subgraph "BullMQ Job Processing"
        EMAIL_WORKER[Email Worker]
        SMS_WORKER[SMS Worker]
        PUSH_WORKER[Push Notification Worker]
    end

    subgraph "External Services"
        SMTP[SMTP Server]
        SMS_GW[SMS Gateway]
        PUSH_SVC[Push Service]
    end

    subgraph "Database"
        NOTIF_LOG[(Notification Logs)]
        USER_PREFS[(User Preferences)]
    end

    ADMIN --> SCHEDULE
    SCHEDULE --> TARGET
    TARGET --> NOTIF_API
    NOTIF_API --> VALIDATOR
    VALIDATOR --> QUEUE_MGR
    QUEUE_MGR --> EMAIL_WORKER
    QUEUE_MGR --> SMS_WORKER
    QUEUE_MGR --> PUSH_WORKER

    EMAIL_WORKER --> SMTP
    SMS_WORKER --> SMS_GW
    PUSH_WORKER --> PUSH_SVC

    EMAIL_WORKER --> NOTIF_LOG
    SMS_WORKER --> NOTIF_LOG
    PUSH_WORKER --> NOTIF_LOG

    VALIDATOR --> USER_PREFS
```

## Job Marketplace Flow

```mermaid
sequenceDiagram
    participant JobSeeker
    participant Employer
    participant Frontend
    participant Job Service
    participant Database
    participant Notification Service

    JobSeeker->>Frontend: Create Profile
    Frontend->>Job Service: POST /profiles
    Job Service->>Database: Save Profile
    Database-->>Job Service: Profile Created
    Job Service-->>Frontend: Success
    Frontend-->>JobSeeker: Profile Active

    Employer->>Frontend: Search Profiles
    Frontend->>Job Service: GET /profiles/search
    Job Service->>Database: Query Profiles
    Database-->>Job Service: Matching Profiles
    Job Service-->>Frontend: Profile List
    Frontend-->>Employer: Display Results

    Employer->>Frontend: Send Invitation
    Frontend->>Job Service: POST /invitations
    Job Service->>Database: Create Invitation
    Job Service->>Notification Service: Notify Job Seeker
    Notification Service-->>JobSeeker: Email/SMS Alert
    Database-->>Job Service: Invitation Saved
    Job Service-->>Frontend: Invitation Sent

    JobSeeker->>Frontend: Accept Invitation
    Frontend->>Job Service: PUT /invitations/accept
    Job Service->>Database: Update Status
    Job Service->>Notification Service: Share Contact Details
    Notification Service-->>Employer: Contact Info
    Notification Service-->>JobSeeker: Employer Contact
    Job Service-->>Frontend: Connection Established
```

## Deployment Architecture

```mermaid
graph TB
    subgraph "Load Balancer"
        LB[Nginx/Load Balancer]
    end

    subgraph "Application Servers"
        APP1[Node.js Instance 1]
        APP2[Node.js Instance 2]
        APP3[Node.js Instance 3]
    end

    subgraph "Database Cluster"
        MONGO_PRIMARY[(MongoDB Primary)]
        MONGO_SECONDARY1[(MongoDB Secondary 1)]
        MONGO_SECONDARY2[(MongoDB Secondary 2)]
    end

    subgraph "Cache & Queue"
        REDIS_MASTER[(Redis Master)]
        REDIS_REPLICA[(Redis Replica)]
    end

    subgraph "Static Assets"
        CDN[CDN/CloudFront]
        S3[S3/Object Storage]
    end

    subgraph "Monitoring"
        LOGS[Log Aggregation]
        METRICS[Metrics/Monitoring]
        ALERTS[Alert System]
    end

    LB --> APP1
    LB --> APP2
    LB --> APP3

    APP1 --> MONGO_PRIMARY
    APP2 --> MONGO_PRIMARY
    APP3 --> MONGO_PRIMARY

    MONGO_PRIMARY --> MONGO_SECONDARY1
    MONGO_PRIMARY --> MONGO_SECONDARY2

    APP1 --> REDIS_MASTER
    APP2 --> REDIS_MASTER
    APP3 --> REDIS_MASTER

    REDIS_MASTER --> REDIS_REPLICA

    APP1 --> S3
    APP2 --> S3
    APP3 --> S3

    S3 --> CDN

    APP1 --> LOGS
    APP2 --> LOGS
    APP3 --> LOGS

    LOGS --> METRICS
    METRICS --> ALERTS
```

## Technology Stack Summary

### Frontend
- **Framework**: Next.js 14+ (React 18+)
- **UI Library**: Tailwind CSS + shadcn/ui
- **State Management**: Zustand/Redux Toolkit
- **Voice**: Web Speech API / Third-party SDK
- **HTTP Client**: Axios/Fetch

### Backend
- **Runtime**: Node.js 20+
- **Framework**: Express.js
- **Language**: TypeScript
- **Authentication**: JWT + bcrypt
- **Validation**: Zod/Joi

### Database & Cache
- **Primary DB**: MongoDB 7+
- **Cache**: Redis 7+
- **Queue**: BullMQ

### AI & ML
- **AI Engine**: OpenAI API / Custom LLM
- **NLP**: Language detection libraries
- **Voice**: Google Cloud Speech / Azure Speech

### DevOps
- **Containerization**: Docker
- **Orchestration**: Kubernetes (optional)
- **CI/CD**: GitHub Actions
- **Monitoring**: Prometheus + Grafana
- **Logging**: Winston + ELK Stack

