# Design Document: Civic AI Platform

## Overview

The Civic AI Platform is a full-stack web application designed to bridge the information gap between rural Indian communities and government services, employment opportunities, and skill development programs. The platform combines conversational AI with structured information delivery to serve users with varying levels of digital literacy.

The system architecture follows a modern three-tier pattern:
- **Frontend**: React/Next.js application providing responsive UI with voice and text interfaces
- **Backend**: Node.js/Express/TypeScript API handling business logic, authentication, and AI orchestration
- **Data Layer**: MongoDB for persistent storage, Redis for caching and queue management

Key design principles:
- **Accessibility First**: Voice interfaces, multi-language support, and low-literacy-friendly UI
- **Context Awareness**: AI maintains conversation history and user profiles for personalized guidance
- **Scalability**: Asynchronous processing, horizontal scaling capability, and efficient data access patterns
- **Security**: Role-based access control, encrypted credentials, and privacy-preserving data sharing

## Architecture

### System Architecture Diagram

```mermaid
graph TB
    subgraph "Client Layer"
        Web[Web Browser]
        Voice[Voice Interface]
    end
    
    subgraph "Frontend - Next.js/React"
        Pages[Pages/Routes]
        Components[UI Components]
        StateManagement[State Management]
        VoiceClient[Voice Client SDK]
    end
    
    subgraph "Backend - Node.js/Express/TypeScript"
        API[REST API Layer]
        Auth[Authentication Service]
        AIOrchestrator[AI Orchestration Service]
        SchemeService[Scheme Service]
        JobService[Job Marketplace Service]
        NotificationService[Notification Service]
        SkillService[Skill Guidance Service]
    end
    
    subgraph "AI Services"
        ConversationEngine[Conversation Engine]
        ContextManager[Context Manager]
        LanguageProcessor[Language Processor]
        VoiceSTT[Speech-to-Text]
        VoiceTTS[Text-to-Speech]
    end
    
    subgraph "Background Processing"
        BullMQ[BullMQ Queue Manager]
        EmailWorker[Email Worker]
        NotificationWorker[Notification Worker]
    end
    
    subgraph "Data Layer"
        MongoDB[(MongoDB)]
        Redis[(Redis Cache & Queue)]
    end
    
    subgraph "External Services"
        SMTP[SMTP Email Service]
        AIProvider[AI Model Provider]
    end
    
    Web --> Pages
    Voice --> VoiceClient
    Pages --> Components
    Components --> StateManagement
    VoiceClient --> API
    
    StateManagement --> API
    API --> Auth
    API --> AIOrchestrator
    API --> SchemeService
    API --> JobService
    API --> NotificationService
    API --> SkillService
    
    AIOrchestrator --> ConversationEngine
    AIOrchestrator --> ContextManager
    ConversationEngine --> LanguageProcessor
    ConversationEngine --> AIProvider
    VoiceClient --> VoiceSTT
    VoiceClient --> VoiceTTS
    
    NotificationService --> BullMQ
    BullMQ --> EmailWorker
    BullMQ --> NotificationWorker
    EmailWorker --> SMTP
    
    Auth --> MongoDB
    SchemeService --> MongoDB
    JobService --> MongoDB
    ContextManager --> MongoDB
    NotificationService --> MongoDB
    SkillService --> MongoDB
    
    Auth --> Redis
    AIOrchestrator --> Redis
    BullMQ --> Redis
```

### Technology Stack

**Frontend:**
- React 18+ for component-based UI
- Next.js 14+ for SSR, routing, and API routes
- TypeScript for type safety
- Tailwind CSS for responsive styling
- Web Speech API for voice input/output
- React Query for server state management
- Zustand for client state management

**Backend:**
- Node.js 20+ LTS runtime
- Express.js for REST API
- TypeScript for type-safe backend code
- JWT for authentication tokens
- bcrypt for password hashing
- Zod for request validation

**Database & Caching:**
- MongoDB 7+ for primary data storage
- Mongoose for ODM and schema validation
- Redis 7+ for caching and session storage
- Redis for BullMQ queue backend

**Background Processing:**
- BullMQ for job queue management
- Nodemailer for email delivery
- Cron jobs for scheduled tasks

**AI Integration:**
- OpenAI API or equivalent LLM provider
- Custom prompt engineering for scheme guidance
- Vector embeddings for semantic search (optional future enhancement)

**DevOps & Infrastructure:**
- Docker for containerization
- Environment-based configuration
- Logging with Winston or Pino
- Error tracking with Sentry (optional)

## Components and Interfaces

### Frontend Components

#### 1. Chat Interface Component
**Purpose**: Provides text and voice-based conversation with AI Assistant

**Props:**
```typescript
interface ChatInterfaceProps {
  userId: string;
  language: 'en' | 'hi';
  onLanguageChange: (lang: string) => void;
}
```

**State:**
- Current conversation messages
- Voice recording status
- AI response loading state
- Error states

**Key Features:**
- Message history display with timestamps
- Text input with send button
- Voice input button with recording indicator
- Voice output toggle
- Language selector
- Conversation context indicator

#### 2. Scheme Card Component
**Purpose**: Displays scheme information in directory and search results

**Props:**
```typescript
interface SchemeCardProps {
  scheme: Scheme;
  onAskAI: (schemeId: string) => void;
  onViewDetails: (schemeId: string) => void;
}
```

**Displays:**
- Scheme name and category
- Brief description
- Eligibility summary
- Benefits overview
- "Ask AI" and "View Details" actions

#### 3. Job Profile Component
**Purpose**: Displays and edits user job profile

**Props:**
```typescript
interface JobProfileProps {
  profile: JobProfile;
  isEditing: boolean;
  onSave: (profile: JobProfile) => Promise<void>;
}
```

**Fields:**
- Skills (multi-select)
- Experience (years)
- Education level
- Location
- Preferred job types
- Contact preferences

#### 4. Admin Dashboard Component
**Purpose**: Provides admin interface for content management

**Sections:**
- Scheme management table
- Notification composer
- User analytics dashboard
- Message scheduling calendar

#### 5. Voice Interface Component
**Purpose**: Handles speech-to-text and text-to-speech

**Interface:**
```typescript
interface VoiceInterface {
  startRecording: () => Promise<void>;
  stopRecording: () => Promise<string>; // Returns transcribed text
  speak: (text: string, language: string) => Promise<void>;
  stopSpeaking: () => void;
  isSupported: () => boolean;
}
```

### Backend Services

#### 1. Authentication Service

**Interface:**
```typescript
interface AuthService {
  register(userData: RegisterDTO): Promise<AuthResponse>;
  login(credentials: LoginDTO): Promise<AuthResponse>;
  verifyToken(token: string): Promise<UserPayload>;
  refreshToken(refreshToken: string): Promise<AuthResponse>;
  logout(userId: string): Promise<void>;
}

interface RegisterDTO {
  email: string;
  password: string;
  name: string;
  phone: string;
  role: 'user' | 'employer' | 'admin';
  language: string;
}

interface LoginDTO {
  email: string;
  password: string;
}

interface AuthResponse {
  accessToken: string;
  refreshToken: string;
  user: UserProfile;
}

interface UserPayload {
  userId: string;
  role: string;
  email: string;
}
```

**Responsibilities:**
- User registration with password hashing
- JWT token generation and validation
- Session management with Redis
- Role-based access control
- Token refresh mechanism

#### 2. AI Orchestration Service

**Interface:**
```typescript
interface AIOrchestrationService {
  processMessage(
    userId: string,
    message: string,
    language: string
  ): Promise<AIResponse>;
  
  getConversationHistory(
    userId: string,
    limit?: number
  ): Promise<Conversation[]>;
  
  clearContext(userId: string): Promise<void>;
}

interface AIResponse {
  message: string;
  language: string;
  suggestedActions?: Action[];
  relatedSchemes?: string[];
  metadata: {
    tokensUsed: number;
    responseTime: number;
  };
}

interface Conversation {
  id: string;
  userId: string;
  messages: Message[];
  createdAt: Date;
  updatedAt: Date;
}

interface Message {
  role: 'user' | 'assistant';
  content: string;
  timestamp: Date;
  language: string;
}
```

**Responsibilities:**
- Route user messages to conversation engine
- Retrieve and inject conversation context
- Store conversation history
- Handle multi-language processing
- Manage AI provider API calls
- Implement rate limiting and error handling

#### 3. Conversation Engine

**Interface:**
```typescript
interface ConversationEngine {
  generateResponse(
    userMessage: string,
    context: ConversationContext,
    language: string
  ): Promise<string>;
  
  extractIntent(message: string): Promise<Intent>;
  
  buildPrompt(
    message: string,
    context: ConversationContext,
    schemes: Scheme[]
  ): string;
}

interface ConversationContext {
  userId: string;
  previousMessages: Message[];
  userProfile: UserProfile;
  relevantSchemes: Scheme[];
}

interface Intent {
  type: 'scheme_inquiry' | 'eligibility_check' | 'application_help' | 
        'job_search' | 'skill_guidance' | 'general_query';
  entities: Record<string, any>;
  confidence: number;
}
```

**Responsibilities:**
- Build context-aware prompts for AI model
- Extract user intent from messages
- Retrieve relevant schemes based on query
- Format AI responses for user consumption
- Handle multi-turn conversations
- Implement conversation memory management

#### 4. Scheme Service

**Interface:**
```typescript
interface SchemeService {
  createScheme(scheme: CreateSchemeDTO): Promise<Scheme>;
  updateScheme(id: string, updates: UpdateSchemeDTO): Promise<Scheme>;
  deleteScheme(id: string): Promise<void>;
  getScheme(id: string): Promise<Scheme>;
  listSchemes(filters: SchemeFilters): Promise<PaginatedSchemes>;
  searchSchemes(query: string, language: string): Promise<Scheme[]>;
  checkEligibility(schemeId: string, userProfile: UserProfile): Promise<EligibilityResult>;
  findMatchingSchemes(userProfile: UserProfile): Promise<Scheme[]>;
}

interface Scheme {
  id: string;
  name: Record<string, string>; // Multi-language names
  description: Record<string, string>;
  category: 'government' | 'private' | 'ngo' | 'skill_development';
  eligibilityCriteria: EligibilityCriteria;
  benefits: string[];
  requiredDocuments: string[];
  applicationProcess: ApplicationStep[];
  officialLinks: string[];
  createdAt: Date;
  updatedAt: Date;
}

interface EligibilityCriteria {
  minAge?: number;
  maxAge?: number;
  gender?: 'male' | 'female' | 'other' | 'any';
  incomeLimit?: number;
  location?: string[];
  occupation?: string[];
  education?: string[];
  customCriteria?: Record<string, any>;
}

interface ApplicationStep {
  stepNumber: number;
  description: Record<string, string>;
  tips?: Record<string, string>;
}

interface EligibilityResult {
  eligible: boolean;
  reasons: string[];
  missingCriteria?: string[];
  alternativeSchemes?: string[];
}
```

**Responsibilities:**
- CRUD operations for schemes
- Multi-language content management
- Eligibility checking logic
- Scheme search and filtering
- Matching schemes to user profiles
- Notifying users of new matching schemes

#### 5. Job Marketplace Service

**Interface:**
```typescript
interface JobMarketplaceService {
  createJobProfile(profile: CreateJobProfileDTO): Promise<JobProfile>;
  updateJobProfile(userId: string, updates: UpdateJobProfileDTO): Promise<JobProfile>;
  searchProfiles(criteria: SearchCriteria): Promise<JobProfile[]>;
  sendInvitation(fromUserId: string, toUserId: string, message: string): Promise<Invitation>;
  respondToInvitation(invitationId: string, accept: boolean): Promise<void>;
  getInvitations(userId: string): Promise<Invitation[]>;
  shareContactDetails(invitationId: string): Promise<ContactDetails>;
}

interface JobProfile {
  userId: string;
  skills: string[];
  experience: number; // years
  education: string;
  location: string;
  preferredJobTypes: string[];
  availability: 'immediate' | 'within_month' | 'flexible';
  bio: Record<string, string>;
  isVisible: boolean;
}

interface Invitation {
  id: string;
  fromUserId: string;
  toUserId: string;
  message: string;
  status: 'pending' | 'accepted' | 'rejected';
  createdAt: Date;
}

interface ContactDetails {
  name: string;
  email: string;
  phone: string;
}
```

**Responsibilities:**
- Job profile management
- Profile search with filters
- Invitation workflow
- Privacy-preserving contact sharing
- Match scoring (optional enhancement)

#### 6. Skill Guidance Service

**Interface:**
```typescript
interface SkillGuidanceService {
  analyzeProfile(userProfile: UserProfile): Promise<SkillAnalysis>;
  recommendSkills(analysis: SkillAnalysis): Promise<SkillRecommendation[]>;
  findTrainingPrograms(skill: string, location: string): Promise<TrainingProgram[]>;
  getCareerPath(skill: string): Promise<CareerPath>;
}

interface SkillAnalysis {
  currentSkills: string[];
  education: string;
  interests: string[];
  location: string;
  localDemand: Record<string, number>; // skill -> demand score
}

interface SkillRecommendation {
  skill: string;
  relevanceScore: number;
  demandScore: number;
  learningDifficulty: 'easy' | 'moderate' | 'hard';
  timeToLearn: string;
  averageSalary?: number;
  reasoning: Record<string, string>;
}

interface TrainingProgram {
  name: string;
  provider: string;
  cost: number; // 0 for free
  duration: string;
  mode: 'online' | 'offline' | 'hybrid';
  location?: string;
  link: string;
  certification: boolean;
}

interface CareerPath {
  skill: string;
  entryLevel: JobRole;
  midLevel: JobRole;
  seniorLevel: JobRole;
  timeline: string;
}

interface JobRole {
  title: string;
  responsibilities: string[];
  averageSalary: number;
  requiredExperience: number;
}
```

**Responsibilities:**
- Analyze user profiles for skill gaps
- Recommend skills based on local demand
- Find training programs (free and paid)
- Provide career progression guidance
- Update recommendations based on market changes

#### 7. Notification Service

**Interface:**
```typescript
interface NotificationService {
  createCivicMessage(message: CreateCivicMessageDTO): Promise<CivicMessage>;
  scheduleCivicMessage(message: CivicMessage, scheduleTime: Date): Promise<void>;
  sendNotification(userId: string, notification: Notification): Promise<void>;
  sendBulkNotifications(userIds: string[], notification: Notification): Promise<void>;
  getUserNotifications(userId: string): Promise<Notification[]>;
  markAsRead(notificationId: string): Promise<void>;
}

interface CivicMessage {
  id: string;
  title: Record<string, string>;
  content: Record<string, string>;
  category: 'civic_sense' | 'government_update' | 'awareness';
  targetAudience: TargetAudience;
  deliveryChannels: ('in_app' | 'email')[];
  scheduledFor?: Date;
  createdBy: string;
  createdAt: Date;
}

interface TargetAudience {
  locations?: string[];
  languages?: string[];
  ageRange?: { min: number; max: number };
  allUsers?: boolean;
}

interface Notification {
  id: string;
  userId: string;
  title: string;
  content: string;
  type: 'scheme_match' | 'job_invitation' | 'civic_message' | 'system';
  read: boolean;
  createdAt: Date;
}
```

**Responsibilities:**
- Create and schedule civic messages
- Target notifications to user segments
- Queue email delivery via BullMQ
- Manage in-app notifications
- Track delivery and read status
- Handle user notification preferences

## Data Models

### User Model

```typescript
interface User {
  _id: ObjectId;
  email: string;
  passwordHash: string;
  name: string;
  phone: string;
  role: 'user' | 'employer' | 'admin';
  language: 'en' | 'hi';
  profile: {
    age?: number;
    gender?: string;
    location?: string;
    occupation?: string;
    education?: string;
    familySize?: number;
    income?: number;
    interests?: string[];
  };
  preferences: {
    emailNotifications: boolean;
    pushNotifications: boolean;
    schemeUpdates: boolean;
  };
  createdAt: Date;
  updatedAt: Date;
  lastLoginAt?: Date;
}
```

**Indexes:**
- `email` (unique)
- `role`
- `profile.location`
- `createdAt`

### Conversation Model

```typescript
interface ConversationDocument {
  _id: ObjectId;
  userId: ObjectId;
  messages: {
    role: 'user' | 'assistant';
    content: string;
    language: string;
    timestamp: Date;
    metadata?: {
      intent?: string;
      relatedSchemes?: ObjectId[];
    };
  }[];
  context: {
    extractedInfo: Record<string, any>; // Eligibility info extracted from conversation
    lastIntent?: string;
    activeSchemeId?: ObjectId;
  };
  createdAt: Date;
  updatedAt: Date;
}
```

**Indexes:**
- `userId`
- `updatedAt` (for recent conversations)
- `userId, updatedAt` (compound for user's recent conversations)

### Scheme Model

```typescript
interface SchemeDocument {
  _id: ObjectId;
  name: {
    en: string;
    hi: string;
  };
  description: {
    en: string;
    hi: string;
  };
  category: 'government' | 'private' | 'ngo' | 'skill_development';
  eligibility: {
    minAge?: number;
    maxAge?: number;
    gender?: string;
    maxIncome?: number;
    locations?: string[];
    occupations?: string[];
    educationLevels?: string[];
    customRules?: {
      field: string;
      operator: 'eq' | 'gt' | 'lt' | 'in';
      value: any;
    }[];
  };
  benefits: {
    en: string[];
    hi: string[];
  };
  requiredDocuments: {
    en: string[];
    hi: string[];
  };
  applicationSteps: {
    stepNumber: number;
    description: {
      en: string;
      hi: string;
    };
    tips?: {
      en: string;
      hi: string;
    };
  }[];
  officialLinks: string[];
  isActive: boolean;
  createdAt: Date;
  updatedAt: Date;
  createdBy: ObjectId;
}
```

**Indexes:**
- `category`
- `isActive`
- `eligibility.locations`
- `createdAt`
- Text index on `name.en, name.hi, description.en, description.hi` for search

### Job Profile Model

```typescript
interface JobProfileDocument {
  _id: ObjectId;
  userId: ObjectId;
  skills: string[];
  experience: number;
  education: string;
  location: string;
  preferredJobTypes: string[];
  availability: 'immediate' | 'within_month' | 'flexible';
  bio: {
    en: string;
    hi: string;
  };
  isVisible: boolean;
  contactSharedWith: ObjectId[]; // Users who have mutual acceptance
  createdAt: Date;
  updatedAt: Date;
}
```

**Indexes:**
- `userId` (unique)
- `skills`
- `location`
- `isVisible`
- `skills, location` (compound for search)

### Invitation Model

```typescript
interface InvitationDocument {
  _id: ObjectId;
  fromUserId: ObjectId;
  toUserId: ObjectId;
  type: 'job_offer' | 'job_interest';
  message: string;
  status: 'pending' | 'accepted' | 'rejected';
  createdAt: Date;
  respondedAt?: Date;
}
```

**Indexes:**
- `toUserId, status`
- `fromUserId, status`
- `createdAt`

### Civic Message Model

```typescript
interface CivicMessageDocument {
  _id: ObjectId;
  title: {
    en: string;
    hi: string;
  };
  content: {
    en: string;
    hi: string;
  };
  category: 'civic_sense' | 'government_update' | 'awareness';
  targetAudience: {
    locations?: string[];
    languages?: string[];
    ageRange?: { min: number; max: number };
    allUsers?: boolean;
  };
  deliveryChannels: ('in_app' | 'email')[];
  scheduledFor?: Date;
  sentAt?: Date;
  status: 'draft' | 'scheduled' | 'sent' | 'failed';
  deliveryStats: {
    totalTargeted: number;
    delivered: number;
    failed: number;
    opened?: number;
  };
  createdBy: ObjectId;
  createdAt: Date;
  updatedAt: Date;
}
```

**Indexes:**
- `status`
- `scheduledFor`
- `createdAt`
- `createdBy`

### Notification Model

```typescript
interface NotificationDocument {
  _id: ObjectId;
  userId: ObjectId;
  title: string;
  content: string;
  type: 'scheme_match' | 'job_invitation' | 'civic_message' | 'system';
  relatedEntityId?: ObjectId; // Scheme ID, Invitation ID, etc.
  read: boolean;
  createdAt: Date;
  readAt?: Date;
}
```

**Indexes:**
- `userId, read`
- `userId, createdAt`
- `createdAt` (TTL index for auto-deletion after 90 days)

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property Reflection

After analyzing all acceptance criteria, I identified the following redundancies and consolidations:

**Consolidated Properties:**
- Properties 3.1 (store conversations) and 12.1 (store conversations) are identical - will combine
- Properties 3.3 (retrieve context on return) and 12.4 (continue with context) test the same round-trip behavior - will combine
- Properties 12.2 (chronological order) and 12.3 (display complete thread) can be combined into one comprehensive display property
- Properties 2.1 (speech-to-text) and 2.2 (text-to-speech) are both testing voice interface conversion - will keep separate as they test different directions
- Properties 13.2 (enqueue email) and 13.3 (process email) test the same email queuing workflow - will combine
- Properties 9.1 (deliver via channels) and 19.1 (send email notifications) overlap - will consolidate into notification delivery property
- Properties 17.3 (privacy in job marketplace) and 7.4 (mutual acceptance) are identical - will combine

**Properties to Keep Separate:**
- Language persistence (1.3) and context persistence (3.3) test different types of data
- Scheme display (6.2) and scheme inquiry response (4.1) test different interfaces
- Profile search (7.2) and scheme matching (5.1) use different algorithms
- All authentication properties (11.x) test distinct security behaviors

**Final Property Count:** Approximately 45 unique, non-redundant properties

### Correctness Properties

#### Authentication and Security Properties

**Property 1: Language Preference Persistence**
*For any* user and any language selection, if the user sets their language preference, logs out, and logs back in, the language preference should be preserved.
**Validates: Requirements 1.3**

**Property 2: AI Language Consistency**
*For any* user message in a selected language, the AI Assistant response should be in that same language.
**Validates: Requirements 1.5**

**Property 3: JWT Token Issuance**
*For any* successful authentication, the platform should issue a session token with a valid expiration time.
**Validates: Requirements 11.3**

**Property 4: Role-Based Access Control**
*For any* admin endpoint and any non-admin user, access attempts should be denied with appropriate error responses.
**Validates: Requirements 11.4**

**Property 5: Session Expiration Enforcement**
*For any* expired session token, all authenticated requests should be rejected until re-authentication.
**Validates: Requirements 11.5**

**Property 6: Password Hashing**
*For any* user registration or password change, the stored password should be hashed and never stored in plain text.
**Validates: Requirements 17.1**

**Property 7: Admin Action Logging**
*For any* admin action (create, update, delete operations), an audit log entry should be created with timestamp and admin identifier.
**Validates: Requirements 17.5**

#### Conversation and Context Properties

**Property 8: Conversation Storage**
*For any* user conversation with the AI Assistant, all messages should be stored and retrievable from the database.
**Validates: Requirements 3.1, 12.1**

**Property 9: Context Utilization in Follow-ups**
*For any* conversation with multiple messages, when the AI generates a response, it should have access to all previous messages in that conversation.
**Validates: Requirements 3.2**

**Property 10: Context Persistence Round-Trip**
*For any* user with conversation history, if they log out and log back in, their conversation context should be fully restored and usable.
**Validates: Requirements 3.3, 12.4**

**Property 11: User Information Extraction**
*For any* user-provided information in a conversation (location, age, occupation, etc.), that information should be stored in the conversation context.
**Validates: Requirements 3.4**

**Property 12: Context-Based Personalization**
*For any* user with stored context information, the AI should not re-ask for information that was previously provided and is still relevant.
**Validates: Requirements 3.5**

**Property 13: Conversation History Display**
*For any* user's conversation history, when displayed, all conversations should be ordered chronologically and all messages within each conversation should be complete and in order.
**Validates: Requirements 12.2, 12.3**

**Property 14: AI Interaction Logging**
*For any* AI Assistant interaction, a log entry should be created containing the user query, AI response, and metadata.
**Validates: Requirements 18.4**


#### Scheme Management Properties

**Property 15: Scheme Inquiry Completeness**
*For any* scheme inquiry by a user, the AI response should include eligibility criteria, benefits, required documents, and application steps from the scheme directory.
**Validates: Requirements 4.1**

**Property 16: Eligible User Guidance**
*For any* user who is eligible for a scheme, the AI response should include the official application link and step-by-step guidance.
**Validates: Requirements 4.3**

**Property 17: Ineligible User Alternatives**
*For any* user who is ineligible for a scheme, the AI response should explain the reasons for ineligibility and suggest alternative schemes.
**Validates: Requirements 4.5**

**Property 18: New Scheme Matching**
*For any* new scheme added to the directory, the platform should identify all users whose profiles match the eligibility criteria.
**Validates: Requirements 5.1**

**Property 19: Scheme Match Notifications**
*For any* user matched to a new scheme, a notification should be created and sent (unless user has opted out).
**Validates: Requirements 5.2**

**Property 20: Notification Preference Respect**
*For any* user who has opted out of scheme notifications, they should not receive scheme update notifications.
**Validates: Requirements 5.4**

**Property 21: Scheme Display Completeness**
*For any* scheme displayed in the directory, all required fields (eligibility, benefits, application process, documents, links) should be present.
**Validates: Requirements 6.2**

**Property 22: Scheme Search and Filter**
*For any* search query with filters (category, eligibility, benefits), the results should only include schemes matching all specified criteria.
**Validates: Requirements 6.3**

**Property 23: Scheme-AI Integration**
*For any* scheme selected by a user, the AI Assistant should be able to answer questions specifically about that scheme using its data.
**Validates: Requirements 6.5**

**Property 24: AI Response Verification**
*For any* scheme-related AI response, the information provided should be traceable to verified data in the Scheme Directory.
**Validates: Requirements 18.1**

**Property 25: AI Scope Limitation**
*For any* query requesting medical, legal, or financial advice beyond scheme eligibility, the AI should decline and redirect to appropriate resources.
**Validates: Requirements 18.3**

#### Job Marketplace Properties

**Property 26: Job Profile Creation**
*For any* valid job profile data (skills, experience, education, location), the platform should successfully create and store the profile.
**Validates: Requirements 7.1**

**Property 27: Profile Search Accuracy**
*For any* employer search with criteria (skills, location, experience), all returned profiles should match the specified criteria.
**Validates: Requirements 7.2**

**Property 28: Invitation Creation**
*For any* employer and candidate pair, the platform should allow creation of an invitation with a message.
**Validates: Requirements 7.3**

**Property 29: Privacy-Preserving Contact Sharing**
*For any* invitation without mutual acceptance, contact details should not be accessible to either party.
**Validates: Requirements 7.4, 17.3**

#### Skill Guidance Properties

**Property 30: Skill Analysis for Unskilled Users**
*For any* user indicating no skills, the Skill Agent should analyze their education, interests, and location to generate recommendations.
**Validates: Requirements 8.1**

**Property 31: Demand-Based Skill Recommendations**
*For any* user profile, the Skill Agent should return skill recommendations that include local market demand data.
**Validates: Requirements 8.2**

**Property 32: Training Program Suggestions**
*For any* skill recommendation, the Skill Agent should suggest both free and paid training programs.
**Validates: Requirements 8.3**

**Property 33: Career Path Provision**
*For any* recommended skill, the Skill Agent should provide career progression information.
**Validates: Requirements 8.4**

**Property 34: Dynamic Recommendation Updates**
*For any* change to a user's profile or local market conditions, skill recommendations should be recalculated to reflect the changes.
**Validates: Requirements 8.5**


#### Notification and Messaging Properties

**Property 35: Multi-Channel Notification Delivery**
*For any* civic message configured for multiple channels, the message should be delivered via both in-app notifications and email.
**Validates: Requirements 9.1, 19.1**

**Property 36: Targeted Notification Accuracy**
*For any* civic message with targeting criteria (location, language, age), only users matching all criteria should receive the notification.
**Validates: Requirements 9.3**

**Property 37: Notification Delivery Tracking**
*For any* sent notification, the delivery status (delivered, failed, opened) should be tracked and stored.
**Validates: Requirements 9.4, 19.5**

**Property 38: Critical Notification Override**
*For any* critical notification, it should be delivered to all targeted users regardless of their notification preferences.
**Validates: Requirements 9.5**

**Property 39: Email Queue Processing**
*For any* email send request, the email should be enqueued in the message queue and processed asynchronously.
**Validates: Requirements 13.2, 13.3**

**Property 40: Email Retry Logic**
*For any* failed email delivery, the platform should retry exactly 3 times with exponential backoff before marking as permanently failed.
**Validates: Requirements 13.4, 19.3**

**Property 41: Unsubscribe Link Presence**
*For any* non-critical email notification, an unsubscribe link should be present in the email content.
**Validates: Requirements 19.4**

#### Voice Interface Properties

**Property 42: Speech-to-Text Conversion**
*For any* valid audio input in a supported language, the voice interface should produce corresponding text output.
**Validates: Requirements 2.1**

**Property 43: Text-to-Speech Conversion**
*For any* text response from the AI Assistant, the voice interface should be able to generate corresponding audio output.
**Validates: Requirements 2.2**

#### User Interface and Accessibility Properties

**Property 44: Keyboard Navigation Completeness**
*For any* interactive element on the platform, it should be accessible and operable via keyboard navigation.
**Validates: Requirements 14.5**

**Property 45: WCAG Compliance**
*For any* page on the platform, automated accessibility testing should pass WCAG 2.1 Level AA standards.
**Validates: Requirements 14.4**

**Property 46: Icon-Label Pairing**
*For any* major action button or control, both a visual icon and text label should be present.
**Validates: Requirements 15.2**

**Property 47: Contextual Help Availability**
*For any* complex feature or form, contextual help tooltips should be available to users.
**Validates: Requirements 15.4**

**Property 48: Localized Error Messages**
*For any* error condition, the error message displayed should be in the user's selected language and provide actionable guidance.
**Validates: Requirements 15.5**

#### Data Management Properties

**Property 49: Account Deletion Completeness**
*For any* user account deletion request, all associated data (profile, conversations, notifications, job profiles) should be removed from the system.
**Validates: Requirements 17.4**

**Property 50: Analytics Accuracy**
*For any* platform activity (scheme views, AI usage, job marketplace interactions), the activity should be reflected in admin panel analytics.
**Validates: Requirements 10.4**

**Property 51: Queue Status Visibility**
*For any* background task queue state, the current status and any failed tasks should be visible in the admin panel.
**Validates: Requirements 13.5**

## Error Handling

### Error Categories and Strategies

#### 1. Authentication Errors
**Scenarios:**
- Invalid credentials
- Expired tokens
- Missing authentication headers
- Insufficient permissions

**Handling:**
- Return 401 Unauthorized for invalid/expired tokens
- Return 403 Forbidden for insufficient permissions
- Provide clear error messages indicating the issue
- Log authentication failures for security monitoring
- Implement rate limiting to prevent brute force attacks

#### 2. Validation Errors
**Scenarios:**
- Invalid input data format
- Missing required fields
- Data type mismatches
- Business rule violations (e.g., age out of range)

**Handling:**
- Return 400 Bad Request with detailed field-level errors
- Use Zod schemas for request validation
- Provide localized error messages
- Include field names and expected formats in error responses
- Validate on both client and server sides

#### 3. AI Service Errors
**Scenarios:**
- AI provider API failures
- Rate limit exceeded
- Timeout waiting for response
- Invalid or inappropriate AI responses

**Handling:**
- Implement retry logic with exponential backoff
- Provide fallback responses when AI is unavailable
- Cache common responses to reduce API calls
- Log all AI errors for monitoring
- Display user-friendly messages: "I'm having trouble right now, please try again"
- Implement circuit breaker pattern for repeated failures

#### 4. Database Errors
**Scenarios:**
- Connection failures
- Query timeouts
- Duplicate key violations
- Document not found

**Handling:**
- Return 500 Internal Server Error for connection issues
- Return 404 Not Found for missing documents
- Return 409 Conflict for duplicate key violations
- Implement connection pooling and retry logic
- Log all database errors with context
- Use transactions for multi-document operations

#### 5. External Service Errors
**Scenarios:**
- Email service failures
- Voice API unavailable
- Network timeouts

**Handling:**
- Queue failed operations for retry
- Implement circuit breaker for repeated failures
- Provide degraded functionality when possible
- Log all external service errors
- Display status indicators for service availability

#### 6. Business Logic Errors
**Scenarios:**
- User not eligible for scheme
- Invitation already exists
- Profile incomplete for job search
- Cannot delete scheme with active users

**Handling:**
- Return 422 Unprocessable Entity
- Provide detailed explanation of why operation failed
- Suggest corrective actions
- Maintain data consistency

### Error Response Format

All API errors follow a consistent format:

```typescript
interface ErrorResponse {
  error: {
    code: string; // Machine-readable error code
    message: string; // Human-readable message in user's language
    details?: Record<string, any>; // Additional context
    timestamp: string;
    requestId: string; // For tracking and support
  };
}
```

### Logging Strategy

**Log Levels:**
- ERROR: System failures, unhandled exceptions
- WARN: Recoverable errors, deprecated API usage
- INFO: Important business events (user registration, scheme creation)
- DEBUG: Detailed diagnostic information

**Logged Information:**
- Timestamp
- Request ID
- User ID (when available)
- Error type and message
- Stack trace (for exceptions)
- Request context (endpoint, method, parameters)


## Testing Strategy

### Dual Testing Approach

The platform requires both unit testing and property-based testing to ensure comprehensive correctness:

**Unit Tests** focus on:
- Specific examples demonstrating correct behavior
- Edge cases and boundary conditions
- Error handling scenarios
- Integration points between components
- UI component rendering and interactions

**Property-Based Tests** focus on:
- Universal properties that hold for all inputs
- Comprehensive input coverage through randomization
- Invariants that must be maintained
- Round-trip properties (serialization, context persistence)
- Security properties across all user roles

Both approaches are complementary and necessary. Unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across a wide input space.

### Property-Based Testing Configuration

**Library Selection:**
- **JavaScript/TypeScript**: Use `fast-check` library for property-based testing
- Integrates well with Jest or Vitest test frameworks
- Provides generators for common data types and custom domain objects

**Test Configuration:**
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: `// Feature: civic-ai-platform, Property {number}: {property_text}`

**Example Property Test Structure:**

```typescript
import fc from 'fast-check';

describe('Authentication Properties', () => {
  // Feature: civic-ai-platform, Property 3: JWT Token Issuance
  it('should issue valid JWT token for any successful authentication', async () => {
    await fc.assert(
      fc.asyncProperty(
        fc.record({
          email: fc.emailAddress(),
          password: fc.string({ minLength: 8 }),
          name: fc.string({ minLength: 1 }),
        }),
        async (userData) => {
          // Register user
          const user = await authService.register(userData);
          
          // Login
          const response = await authService.login({
            email: userData.email,
            password: userData.password,
          });
          
          // Verify token exists and has expiration
          expect(response.accessToken).toBeDefined();
          const decoded = jwt.decode(response.accessToken);
          expect(decoded.exp).toBeGreaterThan(Date.now() / 1000);
        }
      ),
      { numRuns: 100 }
    );
  });
});
```

### Unit Testing Strategy

**Test Organization:**
- Organize tests by service/component
- Use descriptive test names following "should [expected behavior] when [condition]" pattern
- Group related tests using `describe` blocks

**Coverage Targets:**
- Minimum 80% code coverage for business logic
- 100% coverage for authentication and security code
- Focus on critical paths and error handling

**Mocking Strategy:**
- Mock external services (AI provider, email service)
- Use in-memory MongoDB for database tests
- Mock Redis for cache and queue tests
- Use test fixtures for consistent test data

### Testing Scope by Component

#### Frontend Testing
**Unit Tests:**
- Component rendering with various props
- User interaction handling (clicks, form submissions)
- State management logic
- API call integration
- Voice interface activation/deactivation

**Property Tests:**
- Form validation across all input combinations
- Language switching preserves UI state
- Keyboard navigation reaches all interactive elements

**Tools:**
- Jest or Vitest for test runner
- React Testing Library for component tests
- fast-check for property tests
- Axe for accessibility testing

#### Backend API Testing
**Unit Tests:**
- Request validation with Zod schemas
- Authentication middleware
- Authorization checks
- Error response formatting
- API endpoint integration tests

**Property Tests:**
- All authentication properties (1, 3-7)
- Role-based access control across all admin endpoints
- Session expiration enforcement
- Input validation rejects invalid data

**Tools:**
- Jest or Vitest for test runner
- Supertest for API testing
- fast-check for property tests
- MongoDB Memory Server for database tests

#### AI Orchestration Testing
**Unit Tests:**
- Prompt building with various contexts
- Intent extraction examples
- Response formatting
- Error handling when AI unavailable
- Rate limiting behavior

**Property Tests:**
- Conversation storage (Property 8)
- Context utilization (Properties 9-12)
- Language consistency (Property 2)
- AI interaction logging (Property 14)
- Response verification (Property 24)

**Tools:**
- Mock AI provider responses
- Test with various conversation histories
- Verify context injection

#### Scheme Service Testing
**Unit Tests:**
- CRUD operations for schemes
- Eligibility checking with specific profiles
- Search and filter examples
- Multi-language content handling

**Property Tests:**
- Scheme inquiry completeness (Property 15)
- Eligible user guidance (Property 16)
- Ineligible user alternatives (Property 17)
- New scheme matching (Property 18)
- Scheme match notifications (Property 19)
- Search accuracy (Property 22)

**Tools:**
- Generate random schemes with fast-check
- Generate random user profiles
- Test eligibility logic exhaustively

#### Job Marketplace Testing
**Unit Tests:**
- Profile creation and updates
- Search with specific criteria
- Invitation workflow steps
- Contact sharing after mutual acceptance

**Property Tests:**
- Profile creation (Property 26)
- Search accuracy (Property 27)
- Invitation creation (Property 28)
- Privacy-preserving contact sharing (Property 29)

**Tools:**
- Generate random profiles and search criteria
- Test privacy guarantees across all invitation states

#### Notification System Testing
**Unit Tests:**
- Message creation and scheduling
- Target audience calculation examples
- Email template rendering
- Queue job creation

**Property Tests:**
- Multi-channel delivery (Property 35)
- Targeted notification accuracy (Property 36)
- Delivery tracking (Property 37)
- Critical notification override (Property 38)
- Email queue processing (Property 39)
- Email retry logic (Property 40)
- Unsubscribe link presence (Property 41)

**Tools:**
- Mock BullMQ queue
- Mock email service
- Generate random user segments and messages

#### Skill Guidance Testing
**Unit Tests:**
- Profile analysis examples
- Skill recommendation logic
- Training program search
- Career path generation

**Property Tests:**
- Skill analysis (Property 30)
- Demand-based recommendations (Property 31)
- Training program suggestions (Property 32)
- Career path provision (Property 33)
- Dynamic updates (Property 34)

**Tools:**
- Generate random user profiles
- Mock local demand data
- Test recommendation consistency

### Integration Testing

**End-to-End Flows:**
1. User registration → Profile creation → Scheme discovery → AI conversation
2. Employer search → Invitation → Mutual acceptance → Contact sharing
3. Admin creates scheme → Users matched → Notifications sent → Users receive
4. User conversation → Context stored → Logout → Login → Context restored

**Tools:**
- Playwright or Cypress for E2E tests
- Test against staging environment
- Use test data fixtures

### Performance Testing

**Load Testing:**
- Simulate 1000+ concurrent users
- Test API response times under load
- Monitor database query performance
- Test queue processing throughput

**Tools:**
- k6 or Artillery for load testing
- Monitor with application performance monitoring (APM)

### Security Testing

**Security Checks:**
- SQL injection attempts (though using MongoDB)
- XSS prevention in user inputs
- CSRF protection
- Rate limiting effectiveness
- JWT token tampering detection
- Role escalation attempts

**Tools:**
- OWASP ZAP for security scanning
- Manual penetration testing
- Automated security audits

### Continuous Integration

**CI Pipeline:**
1. Lint code (ESLint, Prettier)
2. Type checking (TypeScript)
3. Run unit tests
4. Run property-based tests (100 iterations each)
5. Run integration tests
6. Check code coverage
7. Build application
8. Run E2E tests (on PR to main)

**Quality Gates:**
- All tests must pass
- Code coverage ≥ 80%
- No TypeScript errors
- No high-severity security vulnerabilities

