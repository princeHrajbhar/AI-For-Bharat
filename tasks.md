# Implementation Plan: Civic AI Platform

## Overview

This implementation plan breaks down the civic-tech AI platform into incremental, testable steps. The approach follows a layered architecture: database models → backend services → API endpoints → frontend components → integration. Each major component includes property-based tests to validate correctness properties from the design document.

The implementation uses:
- **Frontend**: React, Next.js, TypeScript, Tailwind CSS
- **Backend**: Node.js, Express, TypeScript
- **Database**: MongoDB with Mongoose
- **Queue**: BullMQ with Redis
- **Testing**: Jest/Vitest with fast-check for property-based testing

## Tasks

- [ ] 1. Project Setup and Infrastructure
  - Initialize monorepo or separate frontend/backend projects
  - Configure TypeScript for both frontend and backend
  - Set up MongoDB connection with Mongoose
  - Set up Redis connection
  - Configure environment variables
  - Set up testing framework (Jest or Vitest) with fast-check
  - Configure ESLint and Prettier
  - _Requirements: 20.1, 20.2, 20.3, 20.4, 20.5_

- [ ] 2. Database Models and Schemas
  - [ ] 2.1 Create User model with Mongoose schema
    - Define User schema with profile, preferences, and role fields
    - Add indexes for email, role, location, createdAt
    - Implement password hashing with bcrypt in pre-save hook
    - _Requirements: 11.2, 17.1_
  
  - [ ]* 2.2 Write property test for password hashing
    - **Property 6: Password Hashing**
    - **Validates: Requirements 17.1**
  
  - [ ] 2.3 Create Conversation model with message history
    - Define Conversation schema with messages array and context object
    - Add indexes for userId, updatedAt, and compound index
    - _Requirements: 3.1, 12.1_
  
  - [ ] 2.4 Create Scheme model with multi-language support
    - Define Scheme schema with name, description in multiple languages
    - Add eligibility criteria structure
    - Add text indexes for search functionality
    - Add indexes for category, isActive, locations, createdAt
    - _Requirements: 6.1, 6.2_
  
  - [ ] 2.5 Create JobProfile, Invitation, CivicMessage, and Notification models
    - Define JobProfile schema with skills, experience, location
    - Define Invitation schema with status tracking
    - Define CivicMessage schema with multi-language content
    - Define Notification schema with TTL index
    - Add appropriate indexes for each model
    - _Requirements: 7.1, 7.3, 9.1, 9.2_

- [ ] 3. Authentication Service Implementation
  - [ ] 3.1 Implement user registration with validation
    - Create registration endpoint with Zod schema validation
    - Hash passwords using bcrypt
    - Generate JWT access and refresh tokens
    - Store user in database
    - _Requirements: 11.1, 11.2, 17.1_
  
  - [ ] 3.2 Implement login with JWT token generation
    - Validate credentials
    - Generate access token (short-lived) and refresh token (long-lived)
    - Store session in Redis
    - Return user profile with tokens
    - _Requirements: 11.1, 11.3_
  
  - [ ]* 3.3 Write property test for JWT token issuance
    - **Property 3: JWT Token Issuance**
    - **Validates: Requirements 11.3**
  
  - [ ] 3.4 Implement authentication middleware
    - Verify JWT tokens on protected routes
    - Extract user payload from token
    - Handle expired tokens
    - _Requirements: 11.1, 11.5_
  
  - [ ]* 3.5 Write property test for session expiration
    - **Property 5: Session Expiration Enforcement**
    - **Validates: Requirements 11.5**
  
  - [ ] 3.6 Implement role-based authorization middleware
    - Check user role against required role for endpoint
    - Return 403 for insufficient permissions
    - _Requirements: 11.4_
  
  - [ ]* 3.7 Write property test for role-based access control
    - **Property 4: Role-Based Access Control**
    - **Validates: Requirements 11.4**
  
  - [ ] 3.8 Implement token refresh endpoint
    - Validate refresh token
    - Issue new access token
    - _Requirements: 11.1_
  
  - [ ]* 3.9 Write property test for admin action logging
    - **Property 7: Admin Action Logging**
    - **Validates: Requirements 17.5**

- [ ] 4. Checkpoint - Authentication Complete
  - Ensure all authentication tests pass
  - Verify JWT generation and validation works
  - Test role-based access control
  - Ask the user if questions arise


- [ ] 5. Scheme Service Implementation
  - [ ] 5.1 Implement CRUD operations for schemes
    - Create scheme with multi-language content
    - Update scheme with validation
    - Delete scheme (soft delete by setting isActive=false)
    - Get scheme by ID
    - List schemes with pagination and filters
    - _Requirements: 6.1, 6.2, 10.1_
  
  - [ ] 5.2 Implement scheme search functionality
    - Use MongoDB text search on name and description
    - Support language-specific search
    - Filter by category, location, eligibility
    - _Requirements: 6.3_
  
  - [ ]* 5.3 Write property test for scheme search accuracy
    - **Property 22: Scheme Search and Filter**
    - **Validates: Requirements 6.3**
  
  - [ ] 5.4 Implement eligibility checking logic
    - Check age, gender, income, location, occupation, education
    - Evaluate custom eligibility rules
    - Return eligibility result with reasons
    - _Requirements: 4.1, 4.3, 4.5_
  
  - [ ] 5.5 Implement scheme matching for user profiles
    - Find all schemes matching user's profile
    - Rank by relevance
    - _Requirements: 5.1_
  
  - [ ]* 5.6 Write property test for new scheme matching
    - **Property 18: New Scheme Matching**
    - **Validates: Requirements 5.1**
  
  - [ ]* 5.7 Write property test for scheme display completeness
    - **Property 21: Scheme Display Completeness**
    - **Validates: Requirements 6.2**

- [ ] 6. Conversation and Context Management
  - [ ] 6.1 Implement conversation storage service
    - Create new conversation for user
    - Append messages to existing conversation
    - Retrieve conversation history
    - Store extracted context information
    - _Requirements: 3.1, 12.1_
  
  - [ ]* 6.2 Write property test for conversation storage
    - **Property 8: Conversation Storage**
    - **Validates: Requirements 3.1, 12.1**
  
  - [ ] 6.3 Implement context manager
    - Extract user information from messages (location, age, etc.)
    - Store in conversation context
    - Retrieve context for AI prompt building
    - _Requirements: 3.4_
  
  - [ ]* 6.4 Write property test for user information extraction
    - **Property 11: User Information Extraction**
    - **Validates: Requirements 3.4**
  
  - [ ] 6.5 Implement conversation history retrieval
    - Get all conversations for user
    - Order chronologically
    - Support pagination
    - _Requirements: 12.2, 12.3_
  
  - [ ]* 6.6 Write property test for conversation history display
    - **Property 13: Conversation History Display**
    - **Validates: Requirements 12.2, 12.3**
  
  - [ ]* 6.7 Write property test for context persistence round-trip
    - **Property 10: Context Persistence Round-Trip**
    - **Validates: Requirements 3.3, 12.4**

- [ ] 7. AI Orchestration Service
  - [ ] 7.1 Set up AI provider integration (OpenAI or equivalent)
    - Configure API client with credentials
    - Implement rate limiting
    - Add error handling and retries
    - _Requirements: 3.2, 4.1_
  
  - [ ] 7.2 Implement prompt builder
    - Build system prompt with scheme information
    - Inject conversation context
    - Include user profile information
    - Format for multi-language support
    - _Requirements: 3.2, 3.5_
  
  - [ ] 7.3 Implement conversation engine
    - Send prompt to AI provider
    - Parse and format response
    - Extract intent from user message
    - Handle AI errors with fallback responses
    - _Requirements: 3.2, 4.1_
  
  - [ ]* 7.4 Write property test for AI language consistency
    - **Property 2: AI Language Consistency**
    - **Validates: Requirements 1.5**
  
  - [ ] 7.5 Implement AI orchestration service
    - Process user message through conversation engine
    - Store message and response in conversation
    - Update context with extracted information
    - Log all interactions
    - _Requirements: 3.1, 3.2, 18.4_
  
  - [ ]* 7.6 Write property test for context utilization
    - **Property 9: Context Utilization in Follow-ups**
    - **Validates: Requirements 3.2**
  
  - [ ]* 7.7 Write property test for context-based personalization
    - **Property 12: Context-Based Personalization**
    - **Validates: Requirements 3.5**
  
  - [ ]* 7.8 Write property test for AI interaction logging
    - **Property 14: AI Interaction Logging**
    - **Validates: Requirements 18.4**
  
  - [ ] 7.9 Implement scheme-specific AI responses
    - Retrieve scheme details when user asks about specific scheme
    - Format eligibility, benefits, documents, steps in response
    - Provide application link for eligible users
    - Suggest alternatives for ineligible users
    - _Requirements: 4.1, 4.3, 4.5_
  
  - [ ]* 7.10 Write property test for scheme inquiry completeness
    - **Property 15: Scheme Inquiry Completeness**
    - **Validates: Requirements 4.1**
  
  - [ ]* 7.11 Write property test for eligible user guidance
    - **Property 16: Eligible User Guidance**
    - **Validates: Requirements 4.3**
  
  - [ ]* 7.12 Write property test for ineligible user alternatives
    - **Property 17: Ineligible User Alternatives**
    - **Validates: Requirements 4.5**
  
  - [ ]* 7.13 Write property test for AI response verification
    - **Property 24: AI Response Verification**
    - **Validates: Requirements 18.1**
  
  - [ ]* 7.14 Write property test for AI scope limitation
    - **Property 25: AI Scope Limitation**
    - **Validates: Requirements 18.3**

- [ ] 8. Checkpoint - Core AI Functionality Complete
  - Ensure all AI and conversation tests pass
  - Test end-to-end conversation flow
  - Verify context persistence works
  - Ask the user if questions arise


- [ ] 9. Job Marketplace Service
  - [ ] 9.1 Implement job profile CRUD operations
    - Create job profile for user
    - Update profile with skills, experience, location
    - Get profile by user ID
    - Toggle profile visibility
    - _Requirements: 7.1_
  
  - [ ]* 9.2 Write property test for job profile creation
    - **Property 26: Job Profile Creation**
    - **Validates: Requirements 7.1**
  
  - [ ] 9.3 Implement profile search functionality
    - Search by skills (array contains)
    - Filter by location, experience range
    - Only return visible profiles
    - _Requirements: 7.2_
  
  - [ ]* 9.4 Write property test for profile search accuracy
    - **Property 27: Profile Search Accuracy**
    - **Validates: Requirements 7.2**
  
  - [ ] 9.5 Implement invitation workflow
    - Create invitation from employer to candidate
    - Update invitation status (accept/reject)
    - Get invitations for user (sent and received)
    - _Requirements: 7.3_
  
  - [ ]* 9.6 Write property test for invitation creation
    - **Property 28: Invitation Creation**
    - **Validates: Requirements 7.3**
  
  - [ ] 9.7 Implement contact sharing logic
    - Check mutual acceptance before sharing
    - Return contact details only after both parties accept
    - Track which users have shared contact
    - _Requirements: 7.4, 17.3_
  
  - [ ]* 9.8 Write property test for privacy-preserving contact sharing
    - **Property 29: Privacy-Preserving Contact Sharing**
    - **Validates: Requirements 7.4, 17.3**

- [ ] 10. Skill Guidance Service
  - [ ] 10.1 Implement profile analysis
    - Extract education, interests, location from user profile
    - Calculate skill gaps
    - Assess local market demand (mock data initially)
    - _Requirements: 8.1_
  
  - [ ]* 10.2 Write property test for skill analysis
    - **Property 30: Skill Analysis for Unskilled Users**
    - **Validates: Requirements 8.1**
  
  - [ ] 10.3 Implement skill recommendation engine
    - Rank skills by relevance and demand
    - Calculate learning difficulty and time estimates
    - Include reasoning for each recommendation
    - _Requirements: 8.2_
  
  - [ ]* 10.4 Write property test for demand-based recommendations
    - **Property 31: Demand-Based Skill Recommendations**
    - **Validates: Requirements 8.2**
  
  - [ ] 10.5 Implement training program finder
    - Search for programs by skill
    - Filter by location and cost (free/paid)
    - Return program details with links
    - _Requirements: 8.3_
  
  - [ ]* 10.6 Write property test for training program suggestions
    - **Property 32: Training Program Suggestions**
    - **Validates: Requirements 8.3**
  
  - [ ] 10.7 Implement career path generator
    - Define career progression for each skill
    - Include entry, mid, and senior level roles
    - Provide salary estimates and timelines
    - _Requirements: 8.4_
  
  - [ ]* 10.8 Write property test for career path provision
    - **Property 33: Career Path Provision**
    - **Validates: Requirements 8.4**
  
  - [ ]* 10.9 Write property test for dynamic recommendation updates
    - **Property 34: Dynamic Recommendation Updates**
    - **Validates: Requirements 8.5**

- [ ] 11. Notification System and Background Jobs
  - [ ] 11.1 Set up BullMQ with Redis
    - Configure queue connection
    - Create email queue
    - Create notification queue
    - Set up queue monitoring
    - _Requirements: 13.1, 20.4, 20.5_
  
  - [ ] 11.2 Implement notification service
    - Create in-app notification
    - Get notifications for user
    - Mark notification as read
    - _Requirements: 9.1_
  
  - [ ] 11.3 Implement civic message creation
    - Create message with multi-language content
    - Define target audience criteria
    - Schedule message for future delivery
    - _Requirements: 9.2_
  
  - [ ] 11.4 Implement target audience calculation
    - Query users matching location, language, age criteria
    - Handle "all users" targeting
    - _Requirements: 9.3_
  
  - [ ]* 11.5 Write property test for targeted notification accuracy
    - **Property 36: Targeted Notification Accuracy**
    - **Validates: Requirements 9.3**
  
  - [ ] 11.6 Implement notification delivery
    - Create in-app notifications for targeted users
    - Enqueue email jobs for each user
    - Track delivery status
    - _Requirements: 9.1, 13.2_
  
  - [ ]* 11.7 Write property test for multi-channel delivery
    - **Property 35: Multi-Channel Notification Delivery**
    - **Validates: Requirements 9.1, 19.1**
  
  - [ ]* 11.8 Write property test for email queue processing
    - **Property 39: Email Queue Processing**
    - **Validates: Requirements 13.2, 13.3**
  
  - [ ] 11.9 Implement email worker with Nodemailer
    - Configure SMTP connection
    - Process email jobs from queue
    - Render email templates
    - Handle delivery failures
    - _Requirements: 13.3, 19.2_
  
  - [ ] 11.10 Implement email retry logic
    - Retry failed emails up to 3 times
    - Use exponential backoff
    - Mark as permanently failed after 3 attempts
    - _Requirements: 13.4, 19.3_
  
  - [ ]* 11.11 Write property test for email retry logic
    - **Property 40: Email Retry Logic**
    - **Validates: Requirements 13.4, 19.3**
  
  - [ ] 11.12 Implement notification preference handling
    - Check user preferences before sending
    - Always send critical notifications
    - Respect opt-out for non-critical
    - _Requirements: 9.5_
  
  - [ ]* 11.13 Write property test for critical notification override
    - **Property 38: Critical Notification Override**
    - **Validates: Requirements 9.5**
  
  - [ ] 11.14 Implement delivery tracking
    - Track sent, delivered, failed status
    - Track email opens (optional)
    - Store stats in civic message document
    - _Requirements: 9.4, 19.5_
  
  - [ ]* 11.15 Write property test for notification delivery tracking
    - **Property 37: Notification Delivery Tracking**
    - **Validates: Requirements 9.4, 19.5**
  
  - [ ] 11.16 Implement unsubscribe link in emails
    - Add unsubscribe link to non-critical emails
    - Handle unsubscribe requests
    - Update user preferences
    - _Requirements: 19.4_
  
  - [ ]* 11.17 Write property test for unsubscribe link presence
    - **Property 41: Unsubscribe Link Presence**
    - **Validates: Requirements 19.4**
  
  - [ ] 11.18 Implement scheme match notification trigger
    - When new scheme is created, find matching users
    - Create notifications for matched users
    - Respect notification preferences
    - _Requirements: 5.1, 5.2, 5.4_
  
  - [ ]* 11.19 Write property test for scheme match notifications
    - **Property 19: Scheme Match Notifications**
    - **Validates: Requirements 5.2**
  
  - [ ]* 11.20 Write property test for notification preference respect
    - **Property 20: Notification Preference Respect**
    - **Validates: Requirements 5.4**

- [ ] 12. Checkpoint - Backend Services Complete
  - Ensure all backend service tests pass
  - Test notification delivery end-to-end
  - Verify queue processing works
  - Ask the user if questions arise


- [ ] 13. REST API Endpoints
  - [ ] 13.1 Create authentication endpoints
    - POST /api/auth/register
    - POST /api/auth/login
    - POST /api/auth/refresh
    - POST /api/auth/logout
    - Add request validation with Zod
    - _Requirements: 11.1, 11.2, 11.3_
  
  - [ ] 13.2 Create user profile endpoints
    - GET /api/users/me
    - PUT /api/users/me
    - DELETE /api/users/me (account deletion)
    - Add authentication middleware
    - _Requirements: 17.4_
  
  - [ ]* 13.3 Write property test for account deletion completeness
    - **Property 49: Account Deletion Completeness**
    - **Validates: Requirements 17.4**
  
  - [ ] 13.4 Create scheme endpoints
    - GET /api/schemes (public, with search and filters)
    - GET /api/schemes/:id (public)
    - POST /api/schemes (admin only)
    - PUT /api/schemes/:id (admin only)
    - DELETE /api/schemes/:id (admin only)
    - POST /api/schemes/:id/check-eligibility (authenticated)
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 10.1_
  
  - [ ] 13.5 Create AI chat endpoints
    - POST /api/chat/message (send message, get response)
    - GET /api/chat/conversations (get user's conversations)
    - GET /api/chat/conversations/:id (get specific conversation)
    - DELETE /api/chat/context (clear user context)
    - _Requirements: 3.1, 3.2, 12.2, 12.3_
  
  - [ ] 13.6 Create job marketplace endpoints
    - POST /api/jobs/profile (create/update job profile)
    - GET /api/jobs/profile (get own profile)
    - GET /api/jobs/search (search profiles, employer only)
    - POST /api/jobs/invitations (send invitation)
    - GET /api/jobs/invitations (get invitations)
    - PUT /api/jobs/invitations/:id (accept/reject)
    - GET /api/jobs/invitations/:id/contact (get contact after acceptance)
    - _Requirements: 7.1, 7.2, 7.3, 7.4, 7.5_
  
  - [ ] 13.7 Create skill guidance endpoints
    - POST /api/skills/analyze (analyze profile)
    - GET /api/skills/recommendations (get recommendations)
    - GET /api/skills/training/:skill (find training programs)
    - GET /api/skills/career-path/:skill (get career path)
    - _Requirements: 8.1, 8.2, 8.3, 8.4_
  
  - [ ] 13.8 Create notification endpoints
    - GET /api/notifications (get user notifications)
    - PUT /api/notifications/:id/read (mark as read)
    - PUT /api/notifications/preferences (update preferences)
    - _Requirements: 9.5_
  
  - [ ] 13.9 Create admin endpoints
    - GET /api/admin/users (list users with filters)
    - GET /api/admin/analytics (platform analytics)
    - POST /api/admin/civic-messages (create civic message)
    - GET /api/admin/civic-messages (list messages)
    - PUT /api/admin/civic-messages/:id (update message)
    - POST /api/admin/civic-messages/:id/send (send message)
    - GET /api/admin/queue-status (view queue status)
    - GET /api/admin/ai-logs (review AI interactions)
    - POST /api/admin/ai-logs/:id/flag (flag inappropriate response)
    - All require admin role
    - _Requirements: 10.1, 10.2, 10.3, 10.4, 10.5, 13.5, 18.5_
  
  - [ ]* 13.10 Write property test for analytics accuracy
    - **Property 50: Analytics Accuracy**
    - **Validates: Requirements 10.4**
  
  - [ ]* 13.11 Write property test for queue status visibility
    - **Property 51: Queue Status Visibility**
    - **Validates: Requirements 13.5**
  
  - [ ]* 13.12 Write integration tests for all API endpoints
    - Test authentication flows
    - Test authorization on protected routes
    - Test error responses
    - Test request validation

- [ ] 14. Frontend - Next.js Setup and Core Components
  - [ ] 14.1 Initialize Next.js project with TypeScript
    - Set up Next.js 14+ with App Router
    - Configure TypeScript
    - Set up Tailwind CSS
    - Configure environment variables
    - _Requirements: 20.1_
  
  - [ ] 14.2 Create authentication context and hooks
    - Implement AuthContext with login, logout, register
    - Store JWT tokens in httpOnly cookies or localStorage
    - Implement useAuth hook
    - Handle token refresh
    - _Requirements: 11.1_
  
  - [ ] 14.3 Create language context and hooks
    - Implement LanguageContext with language state
    - Implement useLanguage hook
    - Create language selector component
    - Persist language preference to backend
    - _Requirements: 1.2, 1.3_
  
  - [ ]* 14.4 Write property test for language preference persistence
    - **Property 1: Language Preference Persistence**
    - **Validates: Requirements 1.3**
  
  - [ ] 14.5 Create API client with axios or fetch
    - Configure base URL
    - Add authentication interceptor
    - Add error handling interceptor
    - Implement retry logic
    - _Requirements: 11.1_
  
  - [ ] 14.6 Create layout components
    - Header with navigation and language selector
    - Footer
    - Sidebar (for admin panel)
    - Main layout wrapper
    - _Requirements: 1.2, 14.1, 14.2, 14.3_
  
  - [ ] 14.7 Implement responsive design utilities
    - Configure Tailwind breakpoints
    - Create responsive container components
    - Test on mobile (320px-768px), tablet (768px-1024px), desktop (1024px+)
    - _Requirements: 14.1, 14.2, 14.3_

- [ ] 15. Frontend - Authentication Pages
  - [ ] 15.1 Create registration page
    - Form with email, password, name, phone, role, language
    - Client-side validation
    - Error handling and display
    - Redirect to login after success
    - _Requirements: 11.2_
  
  - [ ] 15.2 Create login page
    - Form with email and password
    - Remember me option
    - Error handling
    - Redirect to dashboard after success
    - _Requirements: 11.1_
  
  - [ ] 15.3 Create protected route wrapper
    - Check authentication status
    - Redirect to login if not authenticated
    - Check role for admin routes
    - _Requirements: 11.4_


- [ ] 16. Frontend - AI Chat Interface
  - [ ] 16.1 Create chat message components
    - UserMessage component with timestamp
    - AssistantMessage component with timestamp
    - Message list with auto-scroll
    - Loading indicator for AI response
    - _Requirements: 3.1, 12.2_
  
  - [ ] 16.2 Create chat input component
    - Text input with send button
    - Voice input button
    - Character counter (optional)
    - Disabled state while waiting for response
    - _Requirements: 2.1, 2.3_
  
  - [ ] 16.3 Implement voice interface
    - Use Web Speech API for speech-to-text
    - Use Web Speech API for text-to-speech
    - Visual feedback for recording status
    - Support Hindi and English
    - Handle browser compatibility
    - _Requirements: 2.1, 2.2, 2.3, 2.4_
  
  - [ ]* 16.4 Write property test for speech-to-text conversion
    - **Property 42: Speech-to-Text Conversion**
    - **Validates: Requirements 2.1**
  
  - [ ]* 16.5 Write property test for text-to-speech conversion
    - **Property 43: Text-to-Speech Conversion**
    - **Validates: Requirements 2.2**
  
  - [ ] 16.6 Create chat page with conversation history
    - Display list of past conversations in sidebar
    - Show current conversation messages
    - Integrate chat input and voice interface
    - Handle message sending and receiving
    - _Requirements: 3.1, 12.1, 12.2, 12.3_
  
  - [ ] 16.7 Implement conversation context restoration
    - Load conversation when user selects from history
    - Restore all messages
    - Allow continuing conversation
    - _Requirements: 12.4_
  
  - [ ] 16.8 Add suggested actions in AI responses
    - Display action buttons for scheme links
    - Display action buttons for eligibility checks
    - Handle action clicks
    - _Requirements: 4.1, 4.3_

- [ ] 17. Frontend - Scheme Directory
  - [ ] 17.1 Create scheme card component
    - Display scheme name, category, description
    - Show eligibility summary
    - Show benefits overview
    - "Ask AI" button
    - "View Details" button
    - _Requirements: 6.1, 6.2_
  
  - [ ] 17.2 Create scheme directory page
    - Grid/list of scheme cards
    - Search bar
    - Category filters
    - Eligibility filters
    - Pagination
    - _Requirements: 6.1, 6.3, 6.4_
  
  - [ ] 17.3 Create scheme detail page
    - Full scheme information display
    - Eligibility criteria section
    - Benefits section
    - Required documents section
    - Application steps section
    - Official links
    - "Ask AI about this scheme" button
    - _Requirements: 6.2, 6.5_
  
  - [ ] 17.4 Implement "Ask AI" integration
    - Open chat interface with scheme context
    - Pre-fill message about the scheme
    - _Requirements: 6.5_
  
  - [ ]* 17.5 Write property test for scheme-AI integration
    - **Property 23: Scheme-AI Integration**
    - **Validates: Requirements 6.5**

- [ ] 18. Frontend - Job Marketplace
  - [ ] 18.1 Create job profile form
    - Skills multi-select
    - Experience input
    - Education dropdown
    - Location input
    - Preferred job types
    - Bio text area (multi-language)
    - Visibility toggle
    - _Requirements: 7.1_
  
  - [ ] 18.2 Create job profile page
    - Display user's own profile
    - Edit mode toggle
    - Save changes
    - _Requirements: 7.1_
  
  - [ ] 18.3 Create profile search page (employer view)
    - Search filters (skills, location, experience)
    - Profile cards in results
    - "Send Invitation" button
    - _Requirements: 7.2_
  
  - [ ] 18.4 Create invitation modal
    - Message input
    - Send button
    - Confirmation
    - _Requirements: 7.3_
  
  - [ ] 18.5 Create invitations page
    - Tabs for received and sent invitations
    - Invitation cards with status
    - Accept/Reject buttons for received
    - View contact button (only after mutual acceptance)
    - _Requirements: 7.3, 7.4_
  
  - [ ] 18.6 Create contact details modal
    - Display name, email, phone
    - Only shown after mutual acceptance
    - _Requirements: 7.4_

- [ ] 19. Frontend - Skill Guidance
  - [ ] 19.1 Create skill analysis page
    - Form to input education, interests, location
    - "Analyze My Profile" button
    - Display analysis results
    - _Requirements: 8.1_
  
  - [ ] 19.2 Create skill recommendations display
    - List of recommended skills
    - Relevance and demand scores
    - Learning difficulty and time
    - Reasoning for each recommendation
    - "Find Training" button for each skill
    - "View Career Path" button for each skill
    - _Requirements: 8.2_
  
  - [ ] 19.3 Create training programs page
    - List of programs for selected skill
    - Filter by cost (free/paid)
    - Filter by mode (online/offline)
    - Program cards with details and links
    - _Requirements: 8.3_
  
  - [ ] 19.4 Create career path visualization
    - Display entry, mid, senior level roles
    - Show progression timeline
    - Display salary estimates
    - _Requirements: 8.4_

- [ ] 20. Frontend - Admin Panel
  - [ ] 20.1 Create admin dashboard page
    - Analytics cards (total users, schemes, conversations)
    - Recent activity feed
    - Quick actions
    - _Requirements: 10.3, 10.4_
  
  - [ ] 20.2 Create scheme management page
    - Table of all schemes
    - Create, edit, delete actions
    - Search and filter
    - _Requirements: 10.1_
  
  - [ ] 20.3 Create scheme form (create/edit)
    - Multi-language name and description inputs
    - Category selection
    - Eligibility criteria form
    - Benefits list input
    - Required documents list input
    - Application steps builder
    - Official links input
    - _Requirements: 10.1_
  
  - [ ] 20.4 Create civic message composer
    - Multi-language title and content inputs
    - Category selection
    - Target audience builder (location, language, age)
    - Delivery channels checkboxes
    - Schedule date/time picker
    - Preview
    - Send/Schedule button
    - _Requirements: 10.2_
  
  - [ ] 20.5 Create civic messages list page
    - Table of all messages
    - Status indicators (draft, scheduled, sent)
    - Delivery stats
    - Edit/Delete actions
    - _Requirements: 10.2_
  
  - [ ] 20.6 Create user management page
    - Table of all users
    - Search and filter by role, location
    - View user details
    - View user activity
    - _Requirements: 10.3_
  
  - [ ] 20.7 Create notification templates page
    - List of templates
    - Create/edit template form
    - Preview
    - _Requirements: 10.5_
  
  - [ ] 20.8 Create queue monitoring page
    - Display queue status
    - Show pending, active, completed, failed jobs
    - Retry failed jobs button
    - _Requirements: 13.5_
  
  - [ ] 20.9 Create AI logs review page
    - Table of AI interactions
    - Filter by date, user
    - View full conversation
    - Flag inappropriate response button
    - _Requirements: 18.5_

- [ ] 21. Checkpoint - Frontend Core Complete
  - Ensure all frontend components render correctly
  - Test responsive design on different screen sizes
  - Test authentication flows
  - Ask the user if questions arise


- [ ] 22. Accessibility and UI Polish
  - [ ] 22.1 Implement keyboard navigation
    - Ensure all interactive elements are keyboard accessible
    - Add focus indicators
    - Implement logical tab order
    - Add keyboard shortcuts for common actions
    - _Requirements: 14.5_
  
  - [ ]* 22.2 Write property test for keyboard navigation completeness
    - **Property 44: Keyboard Navigation Completeness**
    - **Validates: Requirements 14.5**
  
  - [ ] 22.3 Run accessibility audit
    - Use axe-core or similar tool
    - Fix WCAG 2.1 Level AA violations
    - Test with screen readers
    - _Requirements: 14.4_
  
  - [ ]* 22.4 Write property test for WCAG compliance
    - **Property 45: WCAG Compliance**
    - **Validates: Requirements 14.4**
  
  - [ ] 22.5 Add icons to all major actions
    - Use icon library (Heroicons, Lucide, etc.)
    - Ensure icons have text labels
    - Test icon visibility and clarity
    - _Requirements: 15.2_
  
  - [ ]* 22.6 Write property test for icon-label pairing
    - **Property 46: Icon-Label Pairing**
    - **Validates: Requirements 15.2**
  
  - [ ] 22.7 Add contextual help tooltips
    - Identify complex features
    - Add tooltip components
    - Ensure tooltips are accessible
    - _Requirements: 15.4_
  
  - [ ]* 22.8 Write property test for contextual help availability
    - **Property 47: Contextual Help Availability**
    - **Validates: Requirements 15.4**
  
  - [ ] 22.9 Implement localized error messages
    - Create error message translations
    - Ensure all error handlers use localized messages
    - Test error messages in both languages
    - _Requirements: 15.5_
  
  - [ ]* 22.10 Write property test for localized error messages
    - **Property 48: Localized Error Messages**
    - **Validates: Requirements 15.5**

- [ ] 23. Multi-Language Support Implementation
  - [ ] 23.1 Set up i18n library (next-intl or react-i18next)
    - Configure language files
    - Create translation files for English and Hindi
    - Set up language detection
    - _Requirements: 1.1, 1.2_
  
  - [ ] 23.2 Translate all UI text
    - Translate navigation, buttons, labels
    - Translate form placeholders and validation messages
    - Translate error messages
    - Translate help text and tooltips
    - _Requirements: 1.1, 1.5_
  
  - [ ] 23.3 Implement dynamic content translation
    - Fetch scheme content in user's language
    - Display AI responses in user's language
    - Handle fallback to English if translation missing
    - _Requirements: 1.5, 4.1_
  
  - [ ] 23.4 Test language switching
    - Verify all text updates when language changes
    - Verify language preference persists
    - Test with both languages
    - _Requirements: 1.3, 1.5_

- [ ] 24. Performance Optimization
  - [ ] 24.1 Implement caching strategy
    - Cache scheme directory in Redis
    - Cache user profiles in Redis
    - Set appropriate TTL values
    - Implement cache invalidation on updates
    - _Requirements: 16.3_
  
  - [ ] 24.2 Optimize database queries
    - Add indexes for frequently queried fields
    - Use projection to limit returned fields
    - Implement pagination for large result sets
    - Use aggregation pipelines for complex queries
    - _Requirements: 16.2_
  
  - [ ] 24.3 Implement API response caching
    - Cache public endpoints (scheme directory)
    - Use ETags for conditional requests
    - Implement stale-while-revalidate pattern
    - _Requirements: 16.3_
  
  - [ ] 24.4 Optimize frontend bundle size
    - Code splitting by route
    - Lazy load components
    - Optimize images
    - Remove unused dependencies
    - _Requirements: 14.1, 14.2, 14.3_
  
  - [ ] 24.5 Implement connection pooling
    - Configure MongoDB connection pool
    - Configure Redis connection pool
    - Set appropriate pool sizes
    - _Requirements: 16.5_

- [ ] 25. Security Hardening
  - [ ] 25.1 Implement rate limiting
    - Rate limit authentication endpoints
    - Rate limit AI chat endpoints
    - Rate limit public API endpoints
    - Use Redis for rate limit tracking
    - _Requirements: 11.1_
  
  - [ ] 25.2 Add input sanitization
    - Sanitize all user inputs
    - Prevent XSS attacks
    - Validate file uploads (if any)
    - _Requirements: 17.1_
  
  - [ ] 25.3 Implement CORS configuration
    - Configure allowed origins
    - Set appropriate headers
    - Handle preflight requests
    - _Requirements: 17.2_
  
  - [ ] 25.4 Add security headers
    - Content-Security-Policy
    - X-Frame-Options
    - X-Content-Type-Options
    - Strict-Transport-Security
    - _Requirements: 17.2_
  
  - [ ] 25.5 Implement audit logging
    - Log all admin actions
    - Log authentication events
    - Log data access and modifications
    - Store logs securely
    - _Requirements: 17.5_

- [ ] 26. Testing and Quality Assurance
  - [ ]* 26.1 Run all property-based tests
    - Execute all 51 property tests
    - Ensure 100+ iterations per test
    - Fix any failures
    - Verify all properties hold
  
  - [ ]* 26.2 Run all unit tests
    - Execute full test suite
    - Verify code coverage ≥ 80%
    - Fix any failures
  
  - [ ]* 26.3 Run integration tests
    - Test API endpoints end-to-end
    - Test authentication flows
    - Test notification delivery
    - Test queue processing
  
  - [ ]* 26.4 Run E2E tests
    - Test complete user journeys
    - Test admin workflows
    - Test across different browsers
    - Test on mobile devices
  
  - [ ]* 26.5 Perform accessibility testing
    - Run automated accessibility tests
    - Manual testing with screen readers
    - Keyboard navigation testing
    - Color contrast verification
  
  - [ ]* 26.6 Perform security testing
    - Test authentication and authorization
    - Test input validation
    - Test rate limiting
    - Check for common vulnerabilities

- [ ] 27. Deployment Preparation
  - [ ] 27.1 Create Docker configuration
    - Dockerfile for backend
    - Dockerfile for frontend
    - Docker Compose for local development
    - _Requirements: 16.1_
  
  - [ ] 27.2 Set up environment configuration
    - Create .env.example files
    - Document all environment variables
    - Set up different configs for dev/staging/prod
    - _Requirements: 20.1, 20.2, 20.3, 20.4, 20.5_
  
  - [ ] 27.3 Create deployment documentation
    - Installation instructions
    - Configuration guide
    - Deployment steps
    - Troubleshooting guide
  
  - [ ] 27.4 Set up monitoring and logging
    - Configure application logging
    - Set up error tracking (Sentry or similar)
    - Configure performance monitoring
    - Set up health check endpoints
  
  - [ ] 27.5 Create database migration scripts
    - Initial schema setup
    - Seed data for testing
    - Index creation scripts
    - Backup and restore procedures

- [ ] 28. Final Integration and Testing
  - [ ] 28.1 Test complete user journey
    - User registration → Profile setup → Scheme discovery → AI chat → Application guidance
    - Verify all features work together
    - Test in both languages
    - _Requirements: All_
  
  - [ ] 28.2 Test employer journey
    - Registration → Profile search → Send invitation → Mutual acceptance → Contact sharing
    - Verify privacy controls work
    - _Requirements: 7.1, 7.2, 7.3, 7.4_
  
  - [ ] 28.3 Test admin workflows
    - Create scheme → Users matched → Notifications sent
    - Create civic message → Schedule → Delivery
    - Monitor queue and logs
    - _Requirements: 10.1, 10.2, 10.3, 10.4, 10.5_
  
  - [ ] 28.4 Performance testing
    - Load test with 1000+ concurrent users
    - Monitor response times
    - Check database performance
    - Verify queue processing under load
    - _Requirements: 16.4_
  
  - [ ] 28.5 Final security audit
    - Review all authentication flows
    - Review all authorization checks
    - Review data privacy controls
    - Review audit logging
    - _Requirements: 17.1, 17.2, 17.3, 17.4, 17.5_

- [ ] 29. Documentation and Handoff
  - [ ] 29.1 Create user documentation
    - User guide for rural users (simple language)
    - Employer guide
    - FAQ section
    - Video tutorials (optional)
  
  - [ ] 29.2 Create admin documentation
    - Admin panel guide
    - Content management guide
    - Notification system guide
    - Troubleshooting guide
  
  - [ ] 29.3 Create developer documentation
    - API documentation
    - Architecture overview
    - Database schema documentation
    - Deployment guide
    - Contributing guide
  
  - [ ] 29.4 Create maintenance guide
    - Backup procedures
    - Update procedures
    - Monitoring and alerting setup
    - Common issues and solutions

- [ ] 30. Final Checkpoint - Platform Complete
  - Ensure all tests pass (unit, property, integration, E2E)
  - Verify all requirements are met
  - Confirm platform is production-ready
  - Ask the user if questions arise

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP delivery
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation throughout development
- Property tests validate universal correctness properties with 100+ iterations
- Unit tests validate specific examples, edge cases, and error conditions
- The implementation follows a bottom-up approach: models → services → API → frontend
- Multi-language support is built into the core architecture from the start
- Security and accessibility are integrated throughout, not added at the end
