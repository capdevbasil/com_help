# Design Document: Communication Coach

## Overview

The Communication Coach is a cross-platform mobile application (iOS and Android) built with Flutter that helps users improve spoken and written communication skills through daily practice sessions. Each day, the app presents a topic prompt. Users respond via speech recording or text input. The system analyzes responses for pronunciation and grammar errors, delivers structured feedback, calculates a session score, and tracks progress over time.

The system is composed of five core components: a Topic Generator for daily prompts, a Speech Analyzer for pronunciation evaluation, a Grammar Analyzer for grammar checking via the LanguageTool API, a Feedback Engine for compiling and scoring results, and a Session Repository for local persistence and progress tracking.

### Key Design Decisions

- **Flutter cross-platform app**: Single Dart codebase targeting iOS and Android. Uses Riverpod for state management — it provides compile-time safety, better testability (no BuildContext dependency for reading providers), and built-in support for async state.
- **SQLite via sqflite**: All data persisted locally on-device using `sqflite`. No cloud backend required. This keeps the app simple, offline-first by default, and avoids external infrastructure costs.
- **Speech-to-Text**: Use the `speech_to_text` Flutter package for on-device audio capture and transcription. This leverages platform-native speech recognition (Apple Speech / Google Speech) without requiring a separate cloud STT service.
- **Pronunciation Analysis**: Compare the transcript against expected phonetic representations using a local phonetic distance algorithm. A lightweight approach using Dart string similarity and phoneme mapping rather than full acoustic modeling.
- **Grammar Analysis**: Integrate the LanguageTool API via HTTP from Dart. This provides categorized error detection out of the box without building a custom NLP engine.
- **Property-Based Testing**: Use `glados` (a Dart property-based testing library) alongside Flutter's built-in `test` package for unit tests.

## Architecture

```mermaid
graph TD
    subgraph FlutterApp [Flutter Mobile App]
        subgraph UI [UI Layer - Screens]
            PracticeScreen[Practice Screen]
            HistoryScreen[History Screen]
            ProgressScreen[Progress Screen]
        end

        subgraph StateManagement [State Management - Riverpod Providers]
            TopicNotifier[Topic Notifier]
            SessionNotifier[Session Notifier]
            ProgressNotifier[Progress Notifier]
        end

        subgraph Services [Service Layer]
            TopicGen[Topic Generator Service]
            SpeechAnalyzer[Speech Analyzer Service]
            GrammarAnalyzer[Grammar Analyzer Service]
            FeedbackEngine[Feedback Engine]
            ScoreCalculator[Score Calculator]
        end

        subgraph Repositories [Repository Layer]
            TopicRepo[Topic Repository]
            SessionRepo[Session Repository]
        end

        subgraph Data [Data Layer]
            DB[(SQLite Database)]
        end
    end

    subgraph External [External Services]
        SpeechSDK[Platform Speech Recognition]
        GrammarAPI[LanguageTool API]
    end

    PracticeScreen --> TopicNotifier
    PracticeScreen --> SessionNotifier
    HistoryScreen --> SessionNotifier
    ProgressScreen --> ProgressNotifier

    TopicNotifier --> TopicGen
    SessionNotifier --> SpeechAnalyzer
    SessionNotifier --> GrammarAnalyzer
    SessionNotifier --> FeedbackEngine
    SessionNotifier --> SessionRepo
    ProgressNotifier --> SessionRepo

    TopicGen --> TopicRepo
    TopicRepo --> DB
    SessionRepo --> DB

    SpeechAnalyzer --> SpeechSDK
    GrammarAnalyzer --> GrammarAPI
    FeedbackEngine --> ScoreCalculator
```

### Request Flow

```mermaid
sequenceDiagram
    participant U as User
    participant S as Screen
    participant N as Notifier
    participant Svc as Service
    participant STT as speech_to_text
    participant GA as LanguageTool API
    participant DB as SQLite

    U->>S: Open app
    S->>N: Request today's topic
    N->>Svc: getTodayTopic()
    Svc->>DB: Query user_daily_topics for today
    DB-->>Svc: Topic (or none)
    Svc-->>N: DailyTopic
    N-->>S: Display topic

    U->>S: Record speech / Type text
    S->>N: Submit response

    alt Speech Input
        N->>STT: Start listening
        STT-->>N: Transcript
        N->>Svc: Analyze pronunciation
    end

    N->>GA: Send text for grammar check
    GA-->>N: Grammar errors

    N->>Svc: Compile feedback & calculate score
    N->>DB: Insert session record
    N-->>S: Feedback summary + score
```


## Components and Interfaces

### Topic Generator Service

Responsible for selecting and serving daily topics.

```dart
class DailyTopic {
  final String id;
  final String text;
  final String category;

  const DailyTopic({required this.id, required this.text, required this.category});

  Map<String, dynamic> toMap() => {'id': id, 'text': text, 'category': category};

  factory DailyTopic.fromMap(Map<String, dynamic> map) =>
      DailyTopic(id: map['id'] as String, text: map['text'] as String, category: map['category'] as String);
}

abstract class TopicGeneratorService {
  /// Returns today's topic. Assigns one if not yet assigned for today.
  Future<DailyTopic> getTodayTopic();
}
```

**Behavior:**
- On first visit of the day, selects a topic from the curated pool (≥30 topics) and inserts an assignment row into the `user_daily_topics` SQLite table with today's date.
- On subsequent visits the same day, queries the existing assignment and returns the same topic.
- If retrieval fails, throws a `TopicUnavailableException`.

### Speech Analyzer Service

Processes transcript text to detect pronunciation errors.

```dart
class PronunciationError {
  final String word;
  final int position;
  final String expectedPronunciation;
  final String userPronunciation;

  const PronunciationError({
    required this.word,
    required this.position,
    required this.expectedPronunciation,
    required this.userPronunciation,
  });
}

class SpeechAnalysisResult {
  final String transcript;
  final List<PronunciationError> errors;
  final int totalWords;

  const SpeechAnalysisResult({
    required this.transcript,
    required this.errors,
    required this.totalWords,
  });
}

abstract class SpeechAnalyzerService {
  Future<SpeechAnalysisResult> analyze(String transcript);
}
```

**Behavior:**
- Receives transcript from `speech_to_text` package (audio capture is handled at the UI/notifier layer).
- Compares each word's pronunciation against standard phoneme models.
- Returns identified errors with expected pronunciations.
- Throws `NoSpeechDetectedException` if transcript is empty.
- Must complete within 10 seconds.

### Grammar Analyzer Service

Processes text to detect grammar errors via the LanguageTool API.

```dart
enum GrammarErrorType {
  subjectVerbAgreement,
  tenseInconsistency,
  articleMisuse,
  punctuation,
  other,
}

class GrammarError {
  final String segment;
  final int startPosition;
  final int endPosition;
  final GrammarErrorType errorType;
  final String suggestion;

  const GrammarError({
    required this.segment,
    required this.startPosition,
    required this.endPosition,
    required this.errorType,
    required this.suggestion,
  });
}

class GrammarAnalysisResult {
  final List<GrammarError> errors;
  final int totalSegments;

  const GrammarAnalysisResult({required this.errors, required this.totalSegments});
}

abstract class GrammarAnalyzerService {
  Future<GrammarAnalysisResult> analyze(String text);
}
```

**Behavior:**
- Accepts text input (from typed response or transcript).
- Calls LanguageTool API via `http` package, maps JSON response to `GrammarAnalysisResult` with categorized `GrammarError` instances.
- Categorizes errors into defined `GrammarErrorType` values.
- Provides corrected suggestions for each error.
- Enforces 5-second timeout using `Future.timeout()`, throws `AnalysisTimeoutException` on timeout.

### Feedback Engine

Compiles analysis results into structured feedback and calculates scores.

```dart
class FeedbackSummary {
  final String sessionId;
  final List<PronunciationError> pronunciationErrors;
  final List<GrammarError> grammarErrors;
  final int score;
  final String message;

  const FeedbackSummary({
    required this.sessionId,
    required this.pronunciationErrors,
    required this.grammarErrors,
    required this.score,
    required this.message,
  });

  Map<String, dynamic> toMap() => {
    'sessionId': sessionId,
    'pronunciationErrorCount': pronunciationErrors.length,
    'grammarErrorCount': grammarErrors.length,
    'score': score,
    'message': message,
  };

  factory FeedbackSummary.fromMap(Map<String, dynamic> map, {
    List<PronunciationError> pronunciationErrors = const [],
    List<GrammarError> grammarErrors = const [],
  }) => FeedbackSummary(
    sessionId: map['sessionId'] as String,
    pronunciationErrors: pronunciationErrors,
    grammarErrors: grammarErrors,
    score: map['score'] as int,
    message: map['message'] as String,
  );
}

class FeedbackEngine {
  FeedbackSummary compileFeedback({
    required String sessionId,
    SpeechAnalysisResult? speechResult,
    required GrammarAnalysisResult grammarResult,
  });

  static int calculateScore(int totalElements, int errorCount);
}
```

**Behavior:**
- Groups errors into pronunciation and grammar sections.
- Each error includes original text/word, error type, and suggestion.
- Calculates score as `((totalElements - errorCount) / totalElements * 100).round()`, clamped to [0, 100].
- When no errors are detected, sets message to a congratulatory string.
- When `totalElements` is 0, score defaults to 100.
- Must return feedback within 2 seconds of analysis completion.

### Session Repository

Persists practice sessions to SQLite and provides history/progress queries.

```dart
enum InputType { speech, text }

class PracticeSession {
  final String id;
  final String topicId;
  final DateTime date;
  final InputType inputType;
  final String userResponse;
  final FeedbackSummary feedback;
  final int score;

  const PracticeSession({
    required this.id,
    required this.topicId,
    required this.date,
    required this.inputType,
    required this.userResponse,
    required this.feedback,
    required this.score,
  });

  Map<String, dynamic> toMap();
  factory PracticeSession.fromMap(Map<String, dynamic> map);
}

abstract class SessionRepository {
  Future<void> save(PracticeSession session);
  Future<List<PracticeSession>> getHistory({int? limit, int? offset});
  Future<PracticeSession?> getSession(String sessionId);
  Future<List<int>> getScores(DateTime fromDate, DateTime toDate);
  Future<double> getAverageScore(int days);
}
```

**Behavior:**
- Stores complete session data in the `practice_sessions` SQLite table.
- History is ordered by date descending (most recent first).
- Retains data for at least 90 days.
- Supports querying scores over time ranges for progress charts.
- Supports average score calculation for 7-day and 30-day windows.

### Input Validation

```dart
class InputValidator {
  /// Validates text input length (10-5000 chars). Returns error message or null.
  static String? validateTextInput(String text);

  /// Validates that transcript is non-empty. Returns error message or null.
  static String? validateTranscript(String transcript);
}
```

### Database Helper

```dart
class DatabaseHelper {
  static const String _databaseName = 'communication_coach.db';
  static const int _databaseVersion = 1;

  Future<Database> get database;

  Future<void> _onCreate(Database db, int version);
}
```

**Behavior:**
- Singleton pattern for database access.
- Creates all tables on first launch via `_onCreate`.
- Provides the `Database` instance to repositories.


## Data Models

### SQLite Schema

```mermaid
erDiagram
    TOPICS {
        TEXT id PK
        TEXT text
        TEXT category
    }

    USER_DAILY_TOPICS {
        INTEGER rowid PK
        TEXT topic_id FK
        TEXT assigned_date UK
    }

    PRACTICE_SESSIONS {
        TEXT id PK
        TEXT topic_id FK
        TEXT created_at
        TEXT input_type
        TEXT user_response
        INTEGER score
        TEXT feedback_json
    }

    PRONUNCIATION_ERRORS {
        INTEGER rowid PK
        TEXT session_id FK
        TEXT word
        INTEGER position
        TEXT expected_pronunciation
        TEXT user_pronunciation
    }

    GRAMMAR_ERRORS {
        INTEGER rowid PK
        TEXT session_id FK
        TEXT segment
        INTEGER start_position
        INTEGER end_position
        TEXT error_type
        TEXT suggestion
    }

    TOPICS ||--o{ USER_DAILY_TOPICS : assigned_as
    TOPICS ||--o{ PRACTICE_SESSIONS : references
    PRACTICE_SESSIONS ||--o{ PRONUNCIATION_ERRORS : has
    PRACTICE_SESSIONS ||--o{ GRAMMAR_ERRORS : has
```

### Table Definitions

**`topics`**
```sql
CREATE TABLE topics (
  id TEXT PRIMARY KEY,
  text TEXT NOT NULL,
  category TEXT NOT NULL
);
```
Seeded on first launch with ≥30 curated topics.

**`user_daily_topics`**
```sql
CREATE TABLE user_daily_topics (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  topic_id TEXT NOT NULL REFERENCES topics(id),
  assigned_date TEXT NOT NULL UNIQUE
);
```
`assigned_date` stored as ISO 8601 date string (`YYYY-MM-DD`). UNIQUE constraint ensures one topic per day.

**`practice_sessions`**
```sql
CREATE TABLE practice_sessions (
  id TEXT PRIMARY KEY,
  topic_id TEXT NOT NULL REFERENCES topics(id),
  created_at TEXT NOT NULL,
  input_type TEXT NOT NULL CHECK(input_type IN ('speech', 'text')),
  user_response TEXT NOT NULL,
  score INTEGER NOT NULL CHECK(score >= 0 AND score <= 100),
  feedback_json TEXT NOT NULL
);
CREATE INDEX idx_sessions_created_at ON practice_sessions(created_at DESC);
```
`created_at` stored as ISO 8601 datetime string. `feedback_json` stores the serialized `FeedbackSummary` (message, error counts).

**`pronunciation_errors`**
```sql
CREATE TABLE pronunciation_errors (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  session_id TEXT NOT NULL REFERENCES practice_sessions(id),
  word TEXT NOT NULL,
  position INTEGER NOT NULL,
  expected_pronunciation TEXT NOT NULL,
  user_pronunciation TEXT NOT NULL
);
```

**`grammar_errors`**
```sql
CREATE TABLE grammar_errors (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  session_id TEXT NOT NULL REFERENCES practice_sessions(id),
  segment TEXT NOT NULL,
  start_position INTEGER NOT NULL,
  end_position INTEGER NOT NULL,
  error_type TEXT NOT NULL,
  suggestion TEXT NOT NULL
);
```

### Key Entities

| Entity | Description |
|---|---|
| `DailyTopic` | A curated communication prompt. Pool of ≥30 topics seeded into SQLite on first launch. |
| `UserDailyTopic` | Maps a calendar date to an assigned topic. UNIQUE constraint on `assigned_date` ensures one topic per day. |
| `PracticeSession` | A completed practice attempt. Stores input type, response text, feedback summary, and score. |
| `PronunciationError` | A detected pronunciation error linked to a session. |
| `GrammarError` | A detected grammar error linked to a session. |

### Score Calculation

```
score = ((totalElements - errorCount) / totalElements * 100).round()
```

Where:
- `totalElements` = total words analyzed (pronunciation) + total segments analyzed (grammar)
- `errorCount` = pronunciation errors + grammar errors
- Score is clamped to the range [0, 100]
- If `totalElements` is 0, score defaults to 100 (no errors possible)


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Topic assignment idempotence

*For any* calendar date, calling `getTodayTopic` multiple times on the same day should always return the same `DailyTopic`.

**Validates: Requirements 1.2**

### Property 2: Text input validation boundaries

*For any* string, the text input validator should accept it if and only if its length is between 10 and 5000 characters (inclusive). Strings shorter than 10 characters should be rejected with a validation error message, and strings longer than 5000 characters should be rejected.

**Validates: Requirements 3.2, 3.3**

### Property 3: Speech analysis produces transcript

*For any* valid transcript containing recognizable speech (non-empty string), the Speech Analyzer should return a `SpeechAnalysisResult` with a non-empty transcript string and a `totalWords` count greater than zero.

**Validates: Requirements 2.2**

### Property 4: Pronunciation error completeness

*For any* `SpeechAnalysisResult`, every `PronunciationError` in the errors list must have a non-empty `word` field and a non-empty `expectedPronunciation` field.

**Validates: Requirements 4.2, 4.3**

### Property 5: Grammar error completeness

*For any* `GrammarAnalysisResult`, every `GrammarError` in the errors list must have a non-empty `segment`, an `errorType` that is one of the defined `GrammarErrorType` enum values, and a non-empty `suggestion`.

**Validates: Requirements 5.2, 5.3, 5.4**

### Property 6: Grammar analyzer contract

*For any* non-empty text string within the valid length range (10–5000 characters), the Grammar Analyzer should return a `GrammarAnalysisResult` (possibly with zero errors) without throwing an exception.

**Validates: Requirements 5.1**

### Property 7: Feedback compilation preserves all errors with correct grouping

*For any* set of pronunciation errors and grammar errors passed to the Feedback Engine, the resulting `FeedbackSummary` should contain exactly the same pronunciation errors in its `pronunciationErrors` field and exactly the same grammar errors in its `grammarErrors` field, with no errors lost or misplaced between sections.

**Validates: Requirements 6.1, 6.3**

### Property 8: Session storage round trip

*For any* valid `PracticeSession`, saving it to the Session Repository and then retrieving it by ID should return a session with identical `topicId`, `userResponse`, `score`, and feedback data.

**Validates: Requirements 7.1, 7.3**

### Property 9: History ordering

*For any* set of practice sessions, retrieving the session history should return them ordered by date descending (most recent first).

**Validates: Requirements 7.2**

### Property 10: Score calculation correctness

*For any* non-negative integers `totalElements` and `errorCount` where `errorCount <= totalElements`, `calculateScore(totalElements, errorCount)` should return `((totalElements - errorCount) / totalElements * 100).round()`, and the result must be in the range [0, 100]. When `totalElements` is 0, the score should be 100.

**Validates: Requirements 8.1**

### Property 11: Average score correctness

*For any* non-empty list of integer scores (each in [0, 100]), the average score calculation should return a value equal to the arithmetic mean of those scores.

**Validates: Requirements 8.3**


## Error Handling

| Scenario | Exception Type | User-Facing Behavior |
|---|---|---|
| Topic retrieval fails | `TopicUnavailableException` | Display message: "Topic is temporarily unavailable. Please try again." (Req 1.4) |
| Audio contains no speech | `NoSpeechDetectedException` | Display message: "No speech was detected. Please try recording again." (Req 2.3) |
| STT conversion fails | `TranscriptionFailedException` | Display error message and show re-record button. (Req 2.4) |
| Text input too short (<10 chars) | Validation error | Display inline message: "Please provide a longer response (at least 10 characters)." (Req 3.3) |
| Text input too long (>5000 chars) | Validation error | Display inline message: "Response is too long (maximum 5000 characters)." (Req 3.2) |
| Speech analysis timeout (>10s) | `AnalysisTimeoutException` | Display message: "Analysis is taking too long. Please try again." (Req 4.4) |
| Grammar analysis timeout (>5s) | `AnalysisTimeoutException` | Display message: "Analysis is taking too long. Please try again." (Req 5.5) |
| Session save fails | `PersistenceException` | Display message: "Could not save your session. Please try again." |
| SQLite database error | `PersistenceException` | Display message: "A storage error occurred. Please restart the app." |

### Error Design Principles

- All errors surfaced to the user should be actionable (tell them what to do next).
- External service failures (speech_to_text, LanguageTool API) should be caught and wrapped in domain-specific exception types.
- Timeouts are enforced at the service layer using `Future.timeout()` with configurable durations.
- Validation errors are returned synchronously before any async processing begins.
- SQLite operations are wrapped in try/catch blocks; failures throw `PersistenceException`.

## Testing Strategy

### Unit Tests

Unit tests cover specific examples, edge cases, and error conditions using Flutter's built-in `test` package:

- **Topic Generator**: Verify a new topic is assigned on first visit; verify same topic on repeat visit same day; verify error handling when retrieval fails.
- **Input Validation**: Test boundary values (9, 10, 5000, 5001 characters); test empty string; test whitespace-only input.
- **Score Calculation**: Test score with 0 errors (expect 100); test score with all errors (expect 0); test score with 0 total elements (expect 100).
- **Feedback Engine**: Test with no errors (expect congratulatory message); test with mixed pronunciation and grammar errors.
- **Session Repository**: Test save and retrieve using an in-memory SQLite database; test history ordering with known dates; test 90-day retention boundary.
- **Error Handling**: Test each error scenario produces the correct exception type and message.

### Property-Based Tests

Property-based tests use `glados` (Dart property-based testing library) with a minimum of 100 iterations per test. Each test references its design document property.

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

- **Unit Testing**: `flutter_test` / `test` (Dart built-in)
- **Property-Based Testing**: `glados` (Dart PBT library)
- **Mocking**: `mockito` with `build_runner` for generating mock classes
- **SQLite Testing**: Use `sqflite_common_ffi` with in-memory databases for repository tests (no device required)
- **Configuration**: Each property test must run a minimum of 100 iterations
- **Tagging**: Each property test must include a comment referencing its design property in the format: `Feature: communication-coach, Property {number}: {property_text}`
- **Rule**: Each correctness property must be implemented by a single property-based test
