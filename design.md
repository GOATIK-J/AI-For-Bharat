# Design Document: BharatSeva AI

## Overview

BharatSeva AI is a serverless, voice-first conversational AI platform built on AWS infrastructure. The system leverages WhatsApp as the primary interface, eliminating the need for custom mobile applications and reducing barriers to entry for low-literacy, rural users.

The architecture follows a microservices pattern with event-driven processing, enabling horizontal scalability and fault tolerance. The design prioritizes low latency, minimal bandwidth consumption, and multi-language support through integration with Bhashini API for Indian regional languages.

Key design principles:
- **Serverless-first**: Minimize operational overhead and enable automatic scaling
- **Asynchronous processing**: Decouple components for resilience and performance
- **Stateful conversations**: Maintain user context across interactions
- **Language-agnostic core**: Separate language processing from business logic
- **Security by default**: Encrypt data at rest and in transit

## Architecture

### High-Level Architecture

```mermaid
graph TB
    User[User on WhatsApp] -->|Voice/Text Message| WA[WhatsApp Business API]
    WA -->|Webhook| APIGW[API Gateway]
    APIGW -->|Invoke| Orchestrator[Orchestrator Lambda]
    
    Orchestrator -->|Store Audio| S3[S3 Bucket]
    Orchestrator -->|Transcribe| STT[Speech-to-Text Lambda]
    STT -->|Bhashini API| Bhashini[Bhashini Service]
    
    STT -->|Translated Text| NLU[Intent Extraction Lambda]
    NLU -->|Bedrock API| Bedrock[Amazon Bedrock]
    
    NLU -->|Query| Matcher[Scheme Matcher Lambda]
    Matcher -->|Read| DDB[(DynamoDB)]
    
    Matcher -->|Response| Generator[Response Generator Lambda]
    Generator -->|Bedrock API| Bedrock
    
    Generator -->|Translate| TTS[Text-to-Speech Lambda]
    TTS -->|Bhashini API| Bhashini
    TTS -->|Store Audio| S3
    
    TTS -->|Send| WA
    
    Orchestrator -.->|Session Data| DDB
    NLU -.->|User Profile| DDB
    Matcher -.->|Scheme Data| DDB
```

### Component Architecture

The system consists of six primary Lambda functions orchestrated through API Gateway:

1. **Orchestrator Lambda**: Entry point for all WhatsApp messages, routes requests to appropriate handlers
2. **Speech-to-Text Lambda**: Transcribes voice notes and translates to English
3. **Intent Extraction Lambda**: Extracts user intent and demographic information using LLM
4. **Scheme Matcher Lambda**: Queries scheme database and ranks eligible programs
5. **Response Generator Lambda**: Formulates user-friendly responses with document checklists
6. **Text-to-Speech Lambda**: Translates responses and converts to voice notes

### Data Flow

**Voice Input Flow:**
1. User sends voice note via WhatsApp
2. WhatsApp Business API forwards message to API Gateway webhook
3. Orchestrator Lambda receives request, stores audio in S3, creates/updates session
4. Speech-to-Text Lambda downloads audio, calls Bhashini for transcription and translation
5. Intent Extraction Lambda processes English text with Bedrock to extract intent and user profile
6. Scheme Matcher Lambda queries DynamoDB for eligible schemes based on user profile
7. Response Generator Lambda creates structured response with Bedrock
8. Text-to-Speech Lambda translates response and generates voice note via Bhashini
9. Orchestrator Lambda sends voice note and text back to user via WhatsApp API

**Text Input Flow:**
1. User sends text message via WhatsApp
2. Flow follows steps 2-3 from voice flow
3. Skip Speech-to-Text Lambda, proceed directly to Intent Extraction Lambda
4. Continue with steps 5-9 from voice flow

## Components and Interfaces

### 1. API Gateway

**Purpose**: HTTP endpoint for WhatsApp webhook integration

**Configuration**:
- REST API with POST endpoint `/webhook`
- Request validation for WhatsApp signature verification
- Integration with Orchestrator Lambda (proxy integration)
- Rate limiting: 1000 requests per second per user
- CORS disabled (server-to-server communication only)

**Interface**:
```typescript
// Incoming webhook payload from WhatsApp
interface WhatsAppWebhookRequest {
  object: string;
  entry: Array<{
    id: string;
    changes: Array<{
      value: {
        messaging_product: string;
        metadata: {
          display_phone_number: string;
          phone_number_id: string;
        };
        messages?: Array<{
          from: string;
          id: string;
          timestamp: string;
          type: 'text' | 'audio';
          text?: { body: string };
          audio?: { id: string; mime_type: string };
        }>;
      };
    }>;
  }>;
}
```

### 2. Orchestrator Lambda

**Purpose**: Central coordinator for message processing and workflow management

**Responsibilities**:
- Validate incoming WhatsApp messages
- Manage user sessions in DynamoDB
- Route messages to appropriate processing lambdas
- Handle errors and implement retry logic
- Send responses back to WhatsApp API

**Interface**:
```typescript
interface OrchestratorInput {
  webhookPayload: WhatsAppWebhookRequest;
}

interface OrchestratorOutput {
  statusCode: number;
  body: string;
}

interface UserSession {
  userId: string;
  phoneNumber: string;
  language: string;
  conversationHistory: Array<{
    timestamp: number;
    role: 'user' | 'assistant';
    content: string;
  }>;
  userProfile: UserProfile;
  lastInteraction: number;
  sessionId: string;
}

interface UserProfile {
  age?: number;
  occupation?: string;
  location?: {
    state: string;
    district?: string;
  };
  income?: string;
  category?: string; // SC/ST/OBC/General
  gender?: string;
}
```

**Environment Variables**:
- `WHATSAPP_API_TOKEN`: Authentication token for WhatsApp Business API
- `WHATSAPP_PHONE_NUMBER_ID`: WhatsApp Business phone number ID
- `S3_BUCKET_NAME`: Bucket for audio file storage
- `DYNAMODB_SESSIONS_TABLE`: Table name for session storage
- `STT_LAMBDA_ARN`: ARN for Speech-to-Text Lambda
- `NLU_LAMBDA_ARN`: ARN for Intent Extraction Lambda

### 3. Speech-to-Text Lambda

**Purpose**: Convert voice notes to text and translate to English

**Responsibilities**:
- Download audio files from S3
- Call Bhashini API for speech-to-text transcription
- Detect source language automatically
- Translate transcribed text to English
- Handle audio format conversions if needed

**Interface**:
```typescript
interface STTInput {
  audioS3Key: string;
  userId: string;
  sessionId: string;
}

interface STTOutput {
  transcribedText: string;
  translatedText: string;
  detectedLanguage: string;
  confidence: number;
}

interface BhashiniSTTRequest {
  audio: string; // Base64 encoded audio
  sourceLanguage?: string; // Optional, auto-detect if not provided
  audioFormat: string; // 'wav', 'mp3', 'ogg'
}

interface BhashiniSTTResponse {
  transcript: string;
  language: string;
  confidence: number;
}

interface BhashiniTranslationRequest {
  text: string;
  sourceLanguage: string;
  targetLanguage: string;
}

interface BhashiniTranslationResponse {
  translatedText: string;
}
```

**Environment Variables**:
- `BHASHINI_API_KEY`: Authentication key for Bhashini API
- `BHASHINI_STT_ENDPOINT`: Bhashini speech-to-text endpoint
- `BHASHINI_TRANSLATION_ENDPOINT`: Bhashini translation endpoint
- `S3_BUCKET_NAME`: Bucket for audio file storage

### 4. Intent Extraction Lambda

**Purpose**: Extract user intent and demographic information using LLM

**Responsibilities**:
- Process English text with Amazon Bedrock
- Extract structured intent and entities
- Update user profile with new demographic information
- Identify missing required information
- Generate follow-up questions if needed

**Interface**:
```typescript
interface NLUInput {
  text: string;
  userId: string;
  sessionId: string;
  currentUserProfile: UserProfile;
  conversationHistory: Array<{ role: string; content: string }>;
}

interface NLUOutput {
  intent: Intent;
  updatedUserProfile: UserProfile;
  followUpQuestions: string[];
  readyForMatching: boolean;
}

interface Intent {
  type: 'scheme_inquiry' | 'document_checklist' | 'application_link' | 'general_question';
  schemeCategory?: string; // 'agriculture', 'education', 'health', etc.
  specificScheme?: string;
  entities: Record<string, any>;
}

interface BedrockRequest {
  modelId: string;
  messages: Array<{
    role: 'user' | 'assistant' | 'system';
    content: string;
  }>;
  inferenceConfig: {
    maxTokens: number;
    temperature: number;
  };
}
```

**Prompt Template**:
```
You are an AI assistant helping rural Indian citizens discover government schemes.

Extract the following information from the user's message:
1. Intent: What is the user trying to do?
2. Demographics: Age, occupation, location, income level, category
3. Specific scheme interest (if mentioned)

User Profile (existing):
{currentUserProfile}

User Message:
{userMessage}

Respond in JSON format:
{
  "intent": { "type": "...", "schemeCategory": "..." },
  "demographics": { "age": ..., "occupation": "...", ... },
  "followUpQuestions": ["..."],
  "readyForMatching": true/false
}
```

**Environment Variables**:
- `BEDROCK_MODEL_ID`: Model identifier (e.g., 'anthropic.claude-3-sonnet-20240229-v1:0')
- `DYNAMODB_SESSIONS_TABLE`: Table name for session storage

### 5. Scheme Matcher Lambda

**Purpose**: Query scheme database and rank eligible programs

**Responsibilities**:
- Query DynamoDB for schemes matching user profile
- Apply eligibility filters (age, location, occupation, etc.)
- Rank schemes by relevance score
- Return top 3 most relevant schemes
- Handle cases where no schemes match

**Interface**:
```typescript
interface MatcherInput {
  userProfile: UserProfile;
  intent: Intent;
  userId: string;
}

interface MatcherOutput {
  matchedSchemes: Scheme[];
  matchCount: number;
  alternativeSuggestions?: Scheme[];
}

interface Scheme {
  schemeId: string;
  name: string;
  nameTranslations: Record<string, string>; // language code -> translated name
  description: string;
  descriptionTranslations: Record<string, string>;
  category: string;
  eligibility: {
    minAge?: number;
    maxAge?: number;
    occupations?: string[];
    states?: string[];
    districts?: string[];
    incomeLimit?: number;
    categories?: string[]; // SC/ST/OBC/General
    gender?: string[];
  };
  benefits: string[];
  requiredDocuments: string[];
  applicationLink: string;
  validFrom: string;
  validUntil?: string;
  relevanceScore?: number; // Computed during matching
}
```

**Matching Algorithm**:
1. Filter schemes by hard eligibility criteria (age, location, occupation)
2. Calculate relevance score based on:
   - Exact occupation match: +10 points
   - Category match: +5 points
   - State match: +3 points
   - District match: +2 points
   - Intent category match: +8 points
3. Sort by relevance score descending
4. Return top 3 schemes

**Environment Variables**:
- `DYNAMODB_SCHEMES_TABLE`: Table name for scheme database
- `MAX_SCHEMES_RETURNED`: Maximum number of schemes to return (default: 3)

### 6. Response Generator Lambda

**Purpose**: Create user-friendly responses with document checklists

**Responsibilities**:
- Format scheme information for user consumption
- Generate document checklists
- Create step-by-step application guidance
- Use Bedrock to simplify technical language
- Structure response for voice and text delivery

**Interface**:
```typescript
interface GeneratorInput {
  matchedSchemes: Scheme[];
  intent: Intent;
  userProfile: UserProfile;
  language: string;
}

interface GeneratorOutput {
  responseText: string;
  structuredResponse: {
    schemes: Array<{
      name: string;
      description: string;
      benefits: string[];
      documentChecklist: string[];
      applicationLink: string;
    }>;
  };
}

interface BedrockSimplificationRequest {
  schemeInfo: Scheme;
  targetAudience: 'low-literacy rural user';
  language: 'simple English';
}
```

**Response Template**:
```
Based on your profile, here are {count} schemes you may be eligible for:

1. {scheme_name}
   - What it offers: {simplified_benefits}
   - Who can apply: {simplified_eligibility}
   
   Documents needed:
   1. {document_1}
   2. {document_2}
   ...
   
   Apply here: {application_link}

[Repeat for each scheme]

Would you like more details about any of these schemes?
```

**Environment Variables**:
- `BEDROCK_MODEL_ID`: Model identifier for text simplification

### 7. Text-to-Speech Lambda

**Purpose**: Translate responses and convert to voice notes

**Responsibilities**:
- Translate English response to user's regional language
- Convert text to speech using Bhashini API
- Split long responses into multiple voice notes (max 1 minute each)
- Store generated audio in S3
- Return S3 URLs for audio files

**Interface**:
```typescript
interface TTSInput {
  responseText: string;
  targetLanguage: string;
  userId: string;
  sessionId: string;
}

interface TTSOutput {
  audioS3Keys: string[];
  translatedText: string;
  audioUrls: string[];
}

interface BhashiniTTSRequest {
  text: string;
  targetLanguage: string;
  gender: 'male' | 'female';
  samplingRate: number;
}

interface BhashiniTTSResponse {
  audio: string; // Base64 encoded audio
  format: string;
}
```

**Environment Variables**:
- `BHASHINI_API_KEY`: Authentication key for Bhashini API
- `BHASHINI_TTS_ENDPOINT`: Bhashini text-to-speech endpoint
- `BHASHINI_TRANSLATION_ENDPOINT`: Bhashini translation endpoint
- `S3_BUCKET_NAME`: Bucket for audio file storage
- `MAX_AUDIO_DURATION_SECONDS`: Maximum duration per voice note (default: 60)

### 8. WhatsApp Business API Integration

**Purpose**: Send and receive messages via WhatsApp

**Implementation**: Using Meta's Cloud API (or Twilio as alternative)

**Outbound Message Interface**:
```typescript
interface WhatsAppSendMessageRequest {
  messaging_product: 'whatsapp';
  recipient_type: 'individual';
  to: string; // Phone number
  type: 'text' | 'audio';
  text?: {
    preview_url: boolean;
    body: string;
  };
  audio?: {
    link: string; // Public S3 URL
  };
}

interface WhatsAppSendMessageResponse {
  messaging_product: string;
  contacts: Array<{
    input: string;
    wa_id: string;
  }>;
  messages: Array<{
    id: string;
  }>;
}
```

## Data Models

### DynamoDB Tables

#### 1. Sessions Table

**Table Name**: `bharatseva-sessions`

**Primary Key**:
- Partition Key: `userId` (String) - Phone number with country code
- Sort Key: `sessionId` (String) - UUID for each session

**Attributes**:
```typescript
interface SessionRecord {
  userId: string; // PK
  sessionId: string; // SK
  phoneNumber: string;
  language: string;
  conversationHistory: Array<{
    timestamp: number;
    role: 'user' | 'assistant';
    content: string;
    messageType: 'text' | 'audio';
  }>;
  userProfile: {
    age?: number;
    occupation?: string;
    location?: {
      state: string;
      district?: string;
    };
    income?: string;
    category?: string;
    gender?: string;
  };
  lastInteraction: number; // Unix timestamp
  createdAt: number;
  expiresAt: number; // TTL attribute
  status: 'active' | 'expired' | 'archived';
}
```

**Indexes**:
- GSI: `phoneNumber-lastInteraction-index` for retrieving latest session by phone number

**TTL**: Enabled on `expiresAt` attribute (24 hours from last interaction)

#### 2. Schemes Table

**Table Name**: `bharatseva-schemes`

**Primary Key**:
- Partition Key: `schemeId` (String) - Unique identifier
- Sort Key: None (single-item table)

**Attributes**:
```typescript
interface SchemeRecord {
  schemeId: string; // PK
  name: string;
  nameTranslations: {
    hi: string; // Hindi
    ta: string; // Tamil
    te: string; // Telugu
    bn: string; // Bengali
    mr: string; // Marathi
    gu: string; // Gujarati
    kn: string; // Kannada
    ml: string; // Malayalam
    pa: string; // Punjabi
    or: string; // Odia
  };
  description: string;
  descriptionTranslations: Record<string, string>;
  category: string; // 'agriculture', 'education', 'health', 'housing', 'employment', 'social_welfare'
  eligibility: {
    minAge?: number;
    maxAge?: number;
    occupations?: string[];
    states?: string[];
    districts?: string[];
    incomeLimit?: number;
    categories?: string[];
    gender?: string[];
  };
  benefits: string[];
  benefitsTranslations: Record<string, string[]>;
  requiredDocuments: string[];
  requiredDocumentsTranslations: Record<string, string[]>;
  applicationLink: string;
  contactInfo: {
    phone?: string;
    email?: string;
    website?: string;
  };
  validFrom: string; // ISO date
  validUntil?: string; // ISO date
  lastUpdated: number;
  isActive: boolean;
}
```

**Indexes**:
- GSI: `category-index` (Partition: category, Sort: schemeId)
- GSI: `state-category-index` (Partition: state, Sort: category) - Requires denormalization

#### 3. User Profiles Table (Optional - for long-term storage)

**Table Name**: `bharatseva-user-profiles`

**Primary Key**:
- Partition Key: `userId` (String) - Phone number

**Attributes**:
```typescript
interface UserProfileRecord {
  userId: string; // PK
  phoneNumber: string;
  preferredLanguage: string;
  profile: UserProfile;
  queriedSchemes: string[]; // Array of schemeIds
  appliedSchemes?: string[];
  createdAt: number;
  lastUpdated: number;
  consentGiven: boolean;
}
```

### S3 Bucket Structure

**Bucket Name**: `bharatseva-audio-files`

**Folder Structure**:
```
/incoming/{userId}/{sessionId}/{messageId}.ogg
/outgoing/{userId}/{sessionId}/{responseId}.mp3
```

**Lifecycle Policy**:
- Delete objects older than 24 hours
- Transition to Glacier: Not applicable (short-lived data)

**Access Control**:
- Private bucket
- Lambda execution roles have read/write permissions
- Pre-signed URLs for WhatsApp API access (15-minute expiry)

## Correctness Properties


A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property Reflection

After analyzing all acceptance criteria, several properties can be consolidated to avoid redundancy:

- Properties about translation consistency (1.3, 2.4, 5.4, 7.1) can be combined into a single comprehensive property about maintaining language consistency throughout the user journey
- Properties about data completeness (4.4, 5.2, 11.1, 11.4) can be consolidated into properties about schema validation
- Properties about error handling (1.4, 12.1, 12.2, 12.3) share common patterns and can be grouped
- Properties about session management (10.1, 10.3, 10.5) overlap and can be combined

### Core Properties

**Property 1: Translation Workflow Consistency**

*For any* transcribed text in a regional language, the system should translate it to English before processing, and all responses should be translated back to the same regional language detected in the user's input.

**Validates: Requirements 1.3, 2.4, 5.4, 7.1**

**Property 2: Audio Duration Handling**

*For any* voice note exceeding 2 minutes in duration, the system should process only the first 2 minutes and include a notification message in the response.

**Validates: Requirements 1.5**

**Property 3: Unsupported Language Fallback**

*For any* language code not in the supported set of 10 regional languages, the system should respond in Hindi with an error message indicating the limitation.

**Validates: Requirements 2.5**

**Property 4: Intent Extraction Completeness**

*For any* user query text, the intent extraction function should return a structured intent object containing at least the intent type field.

**Validates: Requirements 3.1**

**Property 5: Demographic Data Extraction**

*For any* user message containing demographic keywords (age, occupation, location, income, category, gender), the system should extract and store those attributes in the user profile.

**Validates: Requirements 3.2**

**Property 6: Incomplete Profile Follow-up**

*For any* user profile missing required fields for scheme matching (occupation or location), the system should generate at least one follow-up question requesting the missing information.

**Validates: Requirements 3.3**

**Property 7: Session Context Retention**

*For any* active user session, information extracted from previous messages should be retrievable in subsequent message processing within the same session.

**Validates: Requirements 3.4, 10.3**

**Property 8: Contradictory Information Resolution**

*For any* user profile field, when a new value is provided that contradicts an existing value, the system should update to the new value and generate a confirmation message.

**Validates: Requirements 3.5**

**Property 9: Complete Profile Triggers Matching**

*For any* user profile containing both occupation and location fields, the scheme matching function should be invoked and return a list of schemes.

**Validates: Requirements 4.1**

**Property 10: Scheme Ranking and Limiting**

*For any* set of matching schemes greater than 3, the system should rank them by relevance score and return only the top 3 schemes.

**Validates: Requirements 4.2**

**Property 11: No-Match Alternative Suggestions**

*For any* user profile that produces zero exact scheme matches, the system should return at least one alternative suggestion with an explanation of eligibility gaps.

**Validates: Requirements 4.3**

**Property 12: Scheme Response Completeness**

*For any* recommended scheme in the response, the scheme object should contain name, description, benefits, and eligibility criteria fields.

**Validates: Requirements 4.4**

**Property 13: Geographic Filtering**

*For any* user profile with a specified state, the returned schemes should only include those where the eligibility.states array is empty or contains the user's state.

**Validates: Requirements 4.5**

**Property 14: Document Checklist Generation**

*For any* scheme with a non-empty requiredDocuments array, when a user expresses interest, the system should generate a document checklist containing all items from that array.

**Validates: Requirements 5.1, 5.2**

**Property 15: Checklist Formatting**

*For any* generated document checklist, the output string should match a numbered list pattern (e.g., "1. ", "2. ", etc.).

**Validates: Requirements 5.3**

**Property 16: Application Link Inclusion**

*For any* scheme in a response where the user has requested application information, the response should include the applicationLink field from the scheme record.

**Validates: Requirements 6.1**

**Property 17: Application Link Validity**

*For any* scheme record in the database, the applicationLink field should contain a valid URL starting with "https://".

**Validates: Requirements 6.2**

**Property 18: Application Link Instructions**

*For any* response containing an application link, the response text should also contain instruction keywords (e.g., "click", "visit", "apply").

**Validates: Requirements 6.3**

**Property 19: Missing Link Fallback**

*For any* scheme with an empty or invalid applicationLink, the response should include the contactInfo field with at least one contact method (phone, email, or website).

**Validates: Requirements 6.4**

**Property 20: Link Validation Before Sending**

*For any* application link in a response, the link validation function should be called and return true before the response is sent to the user.

**Validates: Requirements 6.5**

**Property 21: Long Response Splitting**

*For any* response text that would generate audio longer than 60 seconds, the system should split it into multiple text chunks, each generating audio under 60 seconds.

**Validates: Requirements 7.3**

**Property 22: Dual Format Response**

*For any* voice response sent to a user, the system should also send a corresponding text message with the same content.

**Validates: Requirements 7.4**

**Property 23: First Message Welcome**

*For any* new user session (where conversationHistory is empty), the first response should include a welcome message explaining service usage.

**Validates: Requirements 8.3**

**Property 24: Multi-Format Input Support**

*For any* incoming WhatsApp message, whether type is "text" or "audio", the system should process it and generate a response.

**Validates: Requirements 8.4**

**Property 25: Message Retry Logic**

*For any* failed message send operation, the system should retry up to 3 times before marking the operation as failed.

**Validates: Requirements 8.5, 12.5**

**Property 26: Network Error Handling**

*For any* network error during voice note processing, the system should handle the exception gracefully and return an error response rather than crashing.

**Validates: Requirements 9.4**

**Property 27: Audio File Size Limit**

*For any* generated voice note, the file size should not exceed 500KB.

**Validates: Requirements 9.5**

**Property 28: Session Creation**

*For any* incoming message from a phone number with no active session, the system should create a new session record in DynamoDB.

**Validates: Requirements 10.1**

**Property 29: Session TTL Configuration**

*For any* newly created or updated session, the expiresAt field should be set to 24 hours from the current timestamp.

**Validates: Requirements 10.2**

**Property 30: Session Expiry Archival**

*For any* session where the current time exceeds expiresAt, the session status should be updated to "archived".

**Validates: Requirements 10.4**

**Property 31: Returning User Profile Retrieval**

*For any* user who has sent messages before, the system should query for and load their most recent user profile when processing a new message.

**Validates: Requirements 10.5**

**Property 32: Scheme Schema Validation**

*For any* scheme record in the database, it should contain all required fields: schemeId, name, description, category, eligibility, benefits, requiredDocuments, and applicationLink.

**Validates: Requirements 11.1, 11.4**

**Property 33: New Scheme Availability**

*For any* scheme record inserted into the database, a query for schemes matching that record's category should include the new scheme in results.

**Validates: Requirements 11.3**

**Property 34: Multi-Attribute Querying**

*For any* scheme query with filters for location, occupation, age, and income, the returned schemes should match all provided filter criteria.

**Validates: Requirements 11.5**

**Property 35: Transcription Error Handling**

*For any* transcription operation that returns an error or empty result, the system should generate a response asking the user to retry or send a text message.

**Validates: Requirements 12.1**

**Property 36: Translation Service Fallback**

*For any* translation operation that fails or times out, the system should generate a response in English with an apology message.

**Validates: Requirements 12.2**

**Property 37: No-Match Guidance**

*For any* scheme matching operation that returns zero results, the response should include general guidance text and contact information for government offices.

**Validates: Requirements 12.3**

**Property 38: Error Logging**

*For any* exception or error caught during processing, the system should write a log entry containing the error message, timestamp, and context information.

**Validates: Requirements 12.4**

**Property 39: Third-Party Data Protection**

*For any* API call to external services (Bhashini, Bedrock), the request payload should not include user PII fields (phone number, name) unless the user has provided explicit consent.

**Validates: Requirements 13.2**

**Property 40: Data Deletion Completeness**

*For any* user deletion request, all records in the sessions table and user profiles table matching the userId should be removed.

**Validates: Requirements 13.5**

**Property 41: Resource Prioritization**

*For any* processing queue with both new requests and active session continuations, active sessions should be processed before new requests when resources are constrained.

**Validates: Requirements 14.5**

**Property 42: Interaction Logging Completeness**

*For any* user interaction processed, a log entry should be created containing timestamp, userId, language, and intent type fields.

**Validates: Requirements 15.1**

**Property 43: Metrics Recording**

*For any* completed request, the system should record metrics including processing duration and component-level latencies.

**Validates: Requirements 15.2**

**Property 44: Error Alerting**

*For any* error with severity level "critical" or "high", the system should trigger an alert notification to administrators.

**Validates: Requirements 15.3**

**Property 45: Analytics Data Anonymization**

*For any* data exported to analytics systems, PII fields (phoneNumber, exact location) should be removed or hashed.

**Validates: Requirements 15.5**

## Error Handling

### Error Categories

1. **Input Validation Errors**
   - Invalid phone number format
   - Corrupted audio files
   - Unsupported message types
   - Response: User-friendly error message in user's language

2. **External Service Errors**
   - Bhashini API timeout or failure
   - Bedrock API rate limiting
   - WhatsApp API unavailability
   - Response: Fallback to degraded service or retry with exponential backoff

3. **Data Errors**
   - Scheme not found in database
   - Session data corruption
   - Invalid scheme data format
   - Response: Log error, return generic guidance to user

4. **System Errors**
   - Lambda timeout
   - DynamoDB throttling
   - S3 access denied
   - Response: Retry with exponential backoff, alert administrators

### Error Response Format

```typescript
interface ErrorResponse {
  success: false;
  errorCode: string;
  errorMessage: string;
  userMessage: string; // Translated to user's language
  retryable: boolean;
  timestamp: number;
}
```

### Retry Strategy

- **Transient errors**: Exponential backoff (1s, 2s, 4s)
- **Rate limiting**: Exponential backoff with jitter
- **Network errors**: 3 retries with 2-second intervals
- **Non-retryable errors**: Immediate failure with user notification

### Fallback Mechanisms

1. **Translation failure**: Respond in English or Hindi
2. **TTS failure**: Send text-only response
3. **Scheme matching failure**: Provide general government helpline numbers
4. **Session retrieval failure**: Create new session and ask user to repeat information

## Testing Strategy

### Unit Testing

Unit tests will validate specific examples, edge cases, and error conditions for individual functions and components. Focus areas include:

- Input validation functions (phone number format, audio file validation)
- Data transformation functions (scheme ranking, profile merging)
- Error handling paths (API failures, invalid data)
- Edge cases (empty profiles, zero matches, maximum length inputs)

**Testing Framework**: Jest (for TypeScript/Node.js Lambda functions)

**Example Unit Tests**:
- Test that invalid phone numbers are rejected
- Test that empty scheme arrays return appropriate messages
- Test that session TTL is calculated correctly
- Test that audio files over 500KB are rejected

### Property-Based Testing

Property-based tests will verify universal properties across all inputs using randomized test data generation. Each property test will run a minimum of 100 iterations to ensure comprehensive coverage.

**Testing Framework**: fast-check (for TypeScript/Node.js)

**Test Configuration**:
- Minimum 100 iterations per property test
- Each test tagged with: **Feature: bharatseva-ai, Property {N}: {property_text}**
- Generators for: user profiles, schemes, messages, sessions, audio metadata

**Example Property Tests**:
- **Property 1**: For any transcribed regional language text, verify translation to English occurs
- **Property 10**: For any set of >3 matching schemes, verify only top 3 are returned
- **Property 27**: For any generated audio file, verify size ≤ 500KB
- **Property 32**: For any scheme in database, verify all required fields are present

**Generator Examples**:
```typescript
// Generator for user profiles
const userProfileArbitrary = fc.record({
  age: fc.option(fc.integer({ min: 18, max: 100 })),
  occupation: fc.option(fc.constantFrom('farmer', 'student', 'worker', 'business')),
  location: fc.option(fc.record({
    state: fc.constantFrom('Maharashtra', 'Tamil Nadu', 'Karnataka', 'Gujarat'),
    district: fc.option(fc.string())
  })),
  income: fc.option(fc.constantFrom('below-2lakh', '2-5lakh', 'above-5lakh')),
  category: fc.option(fc.constantFrom('SC', 'ST', 'OBC', 'General')),
  gender: fc.option(fc.constantFrom('male', 'female', 'other'))
});

// Generator for schemes
const schemeArbitrary = fc.record({
  schemeId: fc.uuid(),
  name: fc.string({ minLength: 5, maxLength: 100 }),
  description: fc.string({ minLength: 20, maxLength: 500 }),
  category: fc.constantFrom('agriculture', 'education', 'health', 'housing'),
  eligibility: fc.record({
    minAge: fc.option(fc.integer({ min: 18, max: 60 })),
    maxAge: fc.option(fc.integer({ min: 18, max: 100 })),
    occupations: fc.option(fc.array(fc.string())),
    states: fc.option(fc.array(fc.string()))
  }),
  benefits: fc.array(fc.string(), { minLength: 1, maxLength: 5 }),
  requiredDocuments: fc.array(fc.string(), { minLength: 1, maxLength: 10 }),
  applicationLink: fc.webUrl()
});
```

### Integration Testing

Integration tests will validate end-to-end flows and component interactions:

- WhatsApp webhook → Orchestrator → STT → NLU → Matcher → Generator → TTS → WhatsApp
- DynamoDB session creation and retrieval
- S3 audio file upload and download
- Bhashini API integration (with mocked responses in CI/CD)
- Bedrock API integration (with mocked responses in CI/CD)

**Testing Approach**:
- Use LocalStack for local AWS service emulation
- Mock external APIs (Bhashini, Bedrock) with realistic response data
- Test happy paths and error scenarios
- Validate data consistency across components

### Load Testing

Load tests will validate system performance under realistic and peak loads:

- Simulate 1,000 concurrent users sending messages
- Measure end-to-end latency (target: <10 seconds)
- Monitor Lambda cold start impact
- Verify DynamoDB auto-scaling behavior
- Test S3 throughput for audio file operations

**Tools**: Artillery or AWS Distributed Load Testing solution

### Security Testing

Security tests will validate data protection and access controls:

- Verify encryption at rest (DynamoDB, S3)
- Verify encryption in transit (HTTPS, TLS)
- Test IAM role permissions (principle of least privilege)
- Validate input sanitization (prevent injection attacks)
- Test data deletion completeness

### Monitoring and Observability

**CloudWatch Metrics**:
- Lambda invocation count, duration, errors
- DynamoDB read/write capacity usage
- S3 request count and latency
- API Gateway request count and latency

**CloudWatch Logs**:
- Structured JSON logs from all Lambda functions
- Log levels: DEBUG, INFO, WARN, ERROR, CRITICAL
- Correlation IDs for tracing requests across components

**CloudWatch Alarms**:
- Lambda error rate > 5%
- API Gateway 5xx errors > 1%
- DynamoDB throttling events
- S3 4xx/5xx errors

**X-Ray Tracing**:
- Enable X-Ray for all Lambda functions
- Trace end-to-end request flows
- Identify performance bottlenecks

## Deployment Architecture

### Infrastructure as Code

**Tool**: AWS CDK (TypeScript)

**Stack Structure**:
- `NetworkStack`: VPC, subnets (if needed for future enhancements)
- `StorageStack`: DynamoDB tables, S3 buckets
- `ComputeStack`: Lambda functions, IAM roles
- `APIStack`: API Gateway, WhatsApp webhook configuration
- `MonitoringStack`: CloudWatch dashboards, alarms

### CI/CD Pipeline

**Tool**: GitHub Actions or AWS CodePipeline

**Pipeline Stages**:
1. **Build**: Install dependencies, compile TypeScript
2. **Unit Tests**: Run Jest tests
3. **Property Tests**: Run fast-check tests (100 iterations)
4. **Integration Tests**: Run tests against LocalStack
5. **Security Scan**: Run SAST tools (e.g., Snyk)
6. **Deploy to Staging**: Deploy to staging environment
7. **Smoke Tests**: Run basic end-to-end tests in staging
8. **Deploy to Production**: Deploy to production with blue/green deployment
9. **Post-Deployment Tests**: Validate production deployment

### Environment Configuration

**Environments**:
- **Development**: Local development with LocalStack
- **Staging**: AWS environment with test data
- **Production**: AWS environment with real user data

**Configuration Management**:
- Environment variables stored in AWS Systems Manager Parameter Store
- Secrets (API keys) stored in AWS Secrets Manager
- Configuration loaded at Lambda cold start

### Rollback Strategy

- Use Lambda versioning and aliases
- Blue/green deployment with API Gateway stages
- Automated rollback on CloudWatch alarm triggers
- Manual rollback capability via CDK/CloudFormation

## Cost Optimization

### Estimated Monthly Costs (10,000 active users)

**Assumptions**:
- Average 10 messages per user per month
- 50% voice messages, 50% text messages
- Average voice message: 30 seconds

**Cost Breakdown**:
- **Lambda**: ~$50 (100,000 invocations, 512MB memory, 5s avg duration)
- **DynamoDB**: ~$25 (on-demand pricing, 200,000 read/write requests)
- **S3**: ~$5 (100GB storage, 100,000 requests, 24-hour lifecycle)
- **API Gateway**: ~$10 (100,000 requests)
- **Bedrock**: ~$100 (100,000 requests, Claude Sonnet model)
- **Bhashini**: Free (government-provided API)
- **WhatsApp Business API**: ~$50 (conversation-based pricing)
- **Data Transfer**: ~$10

**Total**: ~$250/month for 10,000 users (~$0.025 per user)

### Cost Optimization Strategies

1. **Lambda**: Use ARM64 architecture (Graviton2) for 20% cost savings
2. **DynamoDB**: Use on-demand pricing initially, switch to provisioned capacity at scale
3. **S3**: Aggressive lifecycle policies (delete after 24 hours)
4. **Bedrock**: Cache common responses, use smaller models for simple tasks
5. **API Gateway**: Consider HTTP API instead of REST API for lower costs
6. **CloudWatch**: Set log retention to 7 days for non-critical logs

## Future Enhancements

1. **Multi-Modal Support**: Add image support for document uploads
2. **Scheme Application Tracking**: Allow users to track application status
3. **Personalized Recommendations**: Use ML to improve scheme matching
4. **Offline Support**: SMS fallback for areas without internet
5. **Regional Language Expansion**: Add more Indian languages
6. **Voice Biometrics**: Secure authentication using voice
7. **Chatbot Personality**: Add regional cultural context to responses
8. **Integration with DigiLocker**: Auto-fetch user documents
9. **Scheme Alerts**: Proactive notifications for new relevant schemes
10. **Community Features**: Connect users with similar scheme interests
