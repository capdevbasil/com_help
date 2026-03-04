# Design Document: Communication Coach

## Overview

The Communication Coach is a web application that helps users improve spoken and written communication skills through daily practice sessions. Each day, the app presents a topic prompt. Users respond via speech recording or text input. The system analyzes responses for pronunciation and grammar errors, delivers structured feedback, calculates a session score, and tracks progress over time.

The system is composed of five core components: a Topic Generator for daily prompts, a Speech Analyzer for pronunciation evaluation, a Grammar Analyzer for grammar checking, a Feedback Engine for compiling and scoring results, and a Session History store for persistence and progress tracking.

### Key Design Decisions

- **Web-based SPA**: React frontend with a Node.js/TypeScript backend. This enables cross-platform access and leverages the Web Speech API for audio capture.
- **Speech-to-Text**: Use the browser's Web Speech API (`SpeechRecognition`) for transcription, with a server-side fallback (e.g., a cloud STT service) for reliability.
- **Pronunciation Analysis**: Server-side comparison of user audio against phoneme models. A lightweight approach uses phonetic distance (e.g., comparing IPA transcriptions) rather than full acoustic modeling.
- **Grammar Analysis**: Integrate an existing NLP grammar-checking library (e.g., LanguageTool API) rather than building from scratch. This provides categorized error detection out of the box.
- **Persistence**: Use a relational database (PostgreSQL) for session history, scores, and topic management. This supports the 90-day retention requirement and efficient querying for progress charts.
- **Property-Based Testing**: Use `fast-check` for TypeScript property-based tests alongside Jest for unit tests.

## Architecture

```mermaid
graph TD
    subgraph Frontend [React SPA]
        UI[UI Layer]
        AudioCapture[Audio Capture Module]
        TextInput[Text Input Module]
        HistoryView[History View]
        ProgressView[Progress View]
    end

    subgraph Backend [Node.js API Server]
        TopicGen[Topic Generator]
        SpeechAnalyzer[Speech Analyzer]
        GrammarAnalyzer[Grammar Analyzer]
        FeedbackEngine[Feedback Engine]
        SessionStore[Session Store]
        ScoreCalculator[Score Calculator]
    end

    subgraph External [External Services]
        STT[Speech-to-Text Service]
        GrammarAPI[Grammar Check API]
        DB[(PostgreSQL)]
    end

    UI --> TopicGen
    AudioCapture --> SpeechAnalyzer
    TextInput --> GrammarAnalyzer
    SpeechAnalyzer --> STT
    SpeechAnalyzer --> FeedbackEngine
    GrammarAnalyzer --> GrammarAPI
    GrammarAnalyzer --> FeedbackEngine
    FeedbackEngine --> ScoreCalculator
    FeedbackEngine --> SessionStore
    SessionStore --> DB
    HistoryView --> SessionStore
    ProgressView --> SessionStore
```

### Request Flow

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Frontend
    participant API as API Server
    participant STT as STT Service
    participant GA as Grammar API
    participant DB as Database

    U->>FE: Open app
    FE->>API: GET /topics/today
    API->>DB: Check today's topic for user
    DB-->>API: Topic (or none)
    API-->>FE: Daily Topic

    U->>FE: Record speech / Type text
    FE->>API: POST /sessions (audio or text)

    alt Speech Input
        API->>STT: Send audio
        STT-->>API: Transcript
        API->>API: Pronunciation analysis
    end

    API->>GA: Send text for grammar check
    GA-->>API: Grammar errors

    API->>API: Compile feedback & calculate score
    API->>DB: Store session results
    API-->>FE: Feedback summary + score
```

## Components and Interfaces

### Topic Generator

Responsible for selecting and serving daily topics.

```typescript
interface DailyTopic {
  id: string;
  text: string;
  category: string;
}

interface TopicGeneratorService {
  /** Returns today's topic for the given user. Assigns one if not yet assigned. */
  getTodayTopic(userId: string): Promise<DailyTopic>;
}
```

**Behavior:**
- On first visit of the day, selects a topic from the curated pool (≥30 topics) and associates it with the user + date.
- On subsequent visits the same day, returns the already-assigned topic.
- If retrieval fails, throws a `TopicUnavailableError`.

### Speech Analyzer

Processes audio input to detect pronunciation errors.

```typescript
interface PronunciationError {
  word: string;
  position: number;
  expectedPronunciation: string;
  userPronunciation: string;
}

interface SpeechAnalysisResult {
  transcript: string;
  errors: PronunciationError[];
  totalWords: number;
}

interface SpeechAnalyzerService {
  analyze(audioBuffer: Buffer): Promise<SpeechAnalysisResult>;
}
```

**Behavior:**
- Converts audio to transcript via STT.
- Compares each word's pronunciation against standard phoneme models.
- Returns identified errors with expected pronunciations.
- Throws `NoSpeechDetectedError` if audio contains no recognizable speech.
- Throws `TranscriptionFailedError` if STT conversion fails.
- Must complete within 10 seconds.

### Grammar Analyzer

Processes text to detect grammar errors.

```typescript
interface GrammarError {
  segment: string;
  position: { start: number; end: number };
  errorType: 'subject-verb-agreement' | 'tense-inconsistency' | 'article-misuse' | 'punctuation' | 'other';
  suggestion: string;
}

interface GrammarAnalysisResult {
  errors: GrammarError[];
  totalSegments: number;
}

interface GrammarAnalyzerService {
  analyze(text: string): Promise<GrammarAnalysisResult>;
}
```

**Behavior:**
- Accepts text input (from typed response or transcript).
- Detects grammar errors and categorizes them.
- Provides corrected suggestions for each error.
- Must complete within 5 seconds.

### Feedback Engine

Compiles analysis results into structured feedback and calculates scores.

```typescript
interface FeedbackSummary {
  sessionId: string;
  pronunciationErrors: PronunciationError[];
  grammarErrors: GrammarError[];
  score: number;
  message: string;
}

interface FeedbackEngineService {
  compileFeedback(
    sessionId: string,
    speechResult: SpeechAnalysisResult | null,
    grammarResult: GrammarAnalysisResult
  ): FeedbackSummary;

  calculateScore(
    totalElements: number,
    errorCount: number
  ): number;
}
```

**Behavior:**
- Groups errors into pronunciation and grammar sections.
- Each error includes original text/word, error type, and suggestion.
- Calculates score as `Math.round(((totalElements - errorCount) / totalElements) * 100)`, clamped to [0, 100].
- When no errors are detected, sets message to a congratulatory string.
- Must return feedback within 2 seconds of analysis completion.

### Session Store

Persists practice sessions and provides history/progress queries.

```typescript
interface PracticeSession {
  id: string;
  userId: string;
  topicId: string;
  date: Date;
  inputType: 'speech' | 'text';
  userResponse: string;
  feedback: FeedbackSummary;
  score: number;
}

interface SessionStoreService {
  save(session: PracticeSession): Promise<void>;
  getHistory(userId: string, limit?: number, offset?: number): Promise<PracticeSession[]>;
  getSession(sessionId: string): Promise<PracticeSession | null>;
  getScores(userId: string, fromDate: Date, toDate: Date): Promise<number[]>;
  getAverageScore(userId: string, days: number): Promise<number>;
}
```

**Behavior:**
- Stores complete session data including topic, response, feedback, and score.
- History is ordered by date descending (most recent first).
- Retains data for at least 90 days.
- Supports querying scores over time ranges for progress charts.
- Supports average score calculation for 7-day and 30-day windows.

### Input Validation

```typescript
interface InputValidator {
  /** Validates text input length (10-5000 chars). Returns error message or null. */
  validateTextInput(text: string): string | null;

  /** Validates audio buffer is non-empty. Returns error message or null. */
  validateAudioInput(audio: Buffer): string | null;
}
```

## Data Models

### Database Schema

```mermaid
erDiagram
    USERS {
        uuid id PK
        string name
        timestamp created_at
    }

    TOPICS {
        uuid id PK
        string text
        string category
    }

    USER_DAILY_TOPICS {
        uuid id PK
        uuid user_id FK
        uuid topic_id FK
        date assigned_date
    }

    PRACTICE_SESSIONS {
        uuid id PK
        uuid user_id FK
        uuid topic_id FK
        timestamp created_at
        string input_type
        text user_response
        jsonb feedback
        integer score
    }

    USERS ||--o{ USER_DAILY_TOPICS : has
    TOPICS ||--o{ USER_DAILY_TOPICS : assigned_to
    USERS ||--o{ PRACTICE_SESSIONS : completes
    TOPICS ||--o{ PRACTICE_SESSIONS : references
```

### Key Entities

| Entity | Description |
|---|---|
| `User` | A registered user of the application |
| `Topic` | A curated communication prompt. Pool of ≥30 topics. |
| `UserDailyTopic` | Maps a user to their assigned topic for a specific calendar date. Unique constraint on `(user_id, assigned_date)`. |
| `PracticeSession` | A completed practice attempt. Stores input type, response text, feedback JSON, and score. |

### Score Calculation

```
score = round(((totalElements - errorCount) / totalElements) * 100)
```

Where:
- `totalElements` = total words analyzed (pronunciation) + total segments analyzed (grammar)
- `errorCount` = pronunciation errors + grammar errors
- Score is clamped to the range [0, 100]
- If `totalElements` is 0, score defaults to 100 (no errors possible)


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Topic assignment idempotence

*For any* user and any calendar date, calling `getTodayTopic` multiple times on the same day should always return the same `DailyTopic`.

**Validates: Requirements 1.2**

### Property 2: Text input validation boundaries

*For any* string, the text input validator should accept it if and only if its length is between 10 and 5000 characters (inclusive). Strings shorter than 10 characters should be rejected with a validation error message, and strings longer than 5000 characters should be rejected.

**Validates: Requirements 3.2, 3.3**

### Property 3: Speech analysis produces transcript

*For any* valid audio buffer containing recognizable speech, the Speech Analyzer should return a `SpeechAnalysisResult` with a non-empty transcript string.

**Validates: Requirements 2.2**

### Property 4: Pronunciation error completeness

*For any* `SpeechAnalysisResult`, every `PronunciationError` in the errors list must have a non-empty `word` field and a non-empty `expectedPronunciation` field.

**Validates: Requirements 4.2, 4.3**

### Property 5: Grammar error completeness

*For any* `GrammarAnalysisResult`, every `GrammarError` in the errors list must have a non-empty `segment`, an `errorType` that is one of the defined categories (`subject-verb-agreement`, `tense-inconsistency`, `article-misuse`, `punctuation`, `other`), and a non-empty `suggestion`.

**Validates: Requirements 5.2, 5.3, 5.4**

### Property 6: Grammar analyzer returns result for all text

*For any* non-empty text string within the valid length range, the Grammar Analyzer should return a `GrammarAnalysisResult` (possibly with zero errors) without throwing.

**Validates: Requirements 5.1**

### Property 7: Feedback compilation preserves all errors with correct grouping

*For any* set of pronunciation errors and grammar errors passed to the Feedback Engine, the resulting `FeedbackSummary` should contain exactly the same pronunciation errors in its `pronunciationErrors` field and exactly the same grammar errors in its `grammarErrors` field, with no errors lost or misplaced between sections.

**Validates: Requirements 6.1, 6.3**

### Property 8: Session storage round trip

*For any* valid `PracticeSession`, saving it to the Session Store and then retrieving it by ID should return a session with identical `topicId`, `userResponse`, `feedback`, and `score`.

**Validates: Requirements 7.1, 7.3**

### Property 9: History ordering

*For any* set of practice sessions belonging to a user, retrieving the session history should return them ordered by date descending (most recent first).

**Validates: Requirements 7.2**

### Property 10: Score calculation correctness

*For any* non-negative integers `totalElements` and `errorCount` where `errorCount <= totalElements`, `calculateScore(totalElements, errorCount)` should return `Math.round(((totalElements - errorCount) / totalElements) * 100)`, and the result must be in the range [0, 100]. When `totalElements` is 0, the score should be 100.

**Validates: Requirements 8.1**

### Property 11: Average score correctness

*For any* non-empty list of integer scores (each in [0, 100]), the `getAverageScore` function should return a value equal to the arithmetic mean of those scores, rounded to the nearest integer.

**Validates: Requirements 8.3**

## Error Handling

| Scenario | Error Type | User-Facing Behavior |
|---|---|---|
| Topic retrieval fails | `TopicUnavailableError` | Display message: "Topic is temporarily unavailable. Please try again." (Req 1.4) |
| Audio contains no speech | `NoSpeechDetectedError` | Display message: "No speech was detected. Please try recording again." (Req 2.3) |
| STT conversion fails | `TranscriptionFailedError` | Display error message and show re-record button. (Req 2.4) |
| Text input too short (<10 chars) | Validation error | Display inline message: "Please provide a longer response (at least 10 characters)." (Req 3.3) |
| Text input too long (>5000 chars) | Validation error | Display inline message: "Response is too long (maximum 5000 characters)." (Req 3.2) |
| Speech analysis timeout (>10s) | `AnalysisTimeoutError` | Display message: "Analysis is taking too long. Please try again." (Req 4.4) |
| Grammar analysis timeout (>5s) | `AnalysisTimeoutError` | Display message: "Analysis is taking too long. Please try again." (Req 5.5) |
| Session save fails | `PersistenceError` | Display message: "Could not save your session. Please try again." |

### Error Design Principles

- All errors surfaced to the user should be actionable (tell them what to do next).
- External service failures (STT, Grammar API) should be caught and wrapped in domain-specific error types.
- Timeouts are enforced at the service layer with configurable thresholds.
- Validation errors are returned synchronously before any async processing begins.

## Testing Strategy

### Unit Tests

Unit tests cover specific examples, edge cases, and error conditions:

- **Topic Generator**: Verify a new topic is assigned on first visit; verify same topic on repeat visit same day; verify error handling when pool is empty.
- **Input Validation**: Test boundary values (9, 10, 5000, 5001 characters); test empty string; test whitespace-only input.
- **Score Calculation**: Test score with 0 errors (expect 100); test score with all errors (expect 0); test score with 0 total elements (expect 100).
- **Feedback Engine**: Test with no errors (expect congratulatory message); test with mixed pronunciation and grammar errors.
- **Session Store**: Test save and retrieve; test history ordering with known dates; test 90-day retention boundary.
- **Error Handling**: Test each error scenario produces the correct error type and message.

### Property-Based Tests

Property-based tests use `fast-check` (TypeScript) with a minimum of 100 iterations per test. Each test references its design document property.

| Test | Property | Min Iterations |
|---|---|---|
| Topic idempotence | Feature: communication-coach, Property 1: Topic assignment idempotence | 100 |
| Text validation boundaries | Feature: communication-coach, Property 2: Text input validation boundaries | 100 |
| Speech transcript production | Feature: communication-coach, Property 3: Speech analysis produces transcript | 100 |
| Pronunciation error structure | Feature: communication-coach, Property 4: Pronunciation error completeness | 100 |
| Grammar error structure | Feature: communication-coach, Property 5: Grammar error completeness | 100 |
| Grammar analyzer contract | Feature: communication-coach, Property 6: Grammar analyzer returns result for all text | 100 |
| Feedback compilation | Feature: communication-coach, Property 7: Feedback compilation preserves all errors with correct grouping | 100 |
| Session round trip | Feature: communication-coach, Property 8: Session storage round trip | 100 |
| History ordering | Feature: communication-coach, Property 9: History ordering | 100 |
| Score calculation | Feature: communication-coach, Property 10: Score calculation correctness | 100 |
| Average score | Feature: communication-coach, Property 11: Average score correctness | 100 |

### Testing Libraries

- **Unit Testing**: Jest
- **Property-Based Testing**: fast-check
- **Configuration**: Each property test must run a minimum of 100 iterations
- **Tagging**: Each property test must include a comment referencing its design property in the format: `Feature: communication-coach, Property {number}: {property_text}`
- **Rule**: Each correctness property must be implemented by a single property-based test
