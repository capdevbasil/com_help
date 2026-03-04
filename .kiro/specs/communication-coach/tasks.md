# Implementation Plan: Communication Coach

## Overview

Incremental implementation of the Communication Coach app: a Flutter/Dart cross-platform mobile application with SQLite (sqflite) local persistence and Riverpod state management. Tasks are ordered to build core models and database layer first, then services, then UI screens, wiring everything together at the end.

## Tasks

- [ ] 1. Set up project structure, core models, and exception types
  - [ ] 1.1 Create Flutter project and configure dependencies
    - Run `flutter create communication_coach`, configure `pubspec.yaml` with dependencies: `flutter_riverpod`, `sqflite`, `sqflite_common_ffi`, `path`, `speech_to_text`, `http`, `fl_chart`, `uuid`
    - Add dev dependencies: `glados`, `mockito`, `build_runner`
    - Set up directory structure: `lib/models/`, `lib/services/`, `lib/repositories/`, `lib/providers/`, `lib/screens/`, `lib/widgets/`, `lib/data/`, `test/`
    - _Requirements: N/A (infrastructure)_

  - [ ] 1.2 Define Dart model classes
    - Create `lib/models/daily_topic.dart` with `DailyTopic` class (id, text, category) with `toMap`/`fromMap` serialization
    - Create `lib/models/pronunciation_error.dart` with `PronunciationError` class (word, position, expectedPronunciation, userPronunciation) with `toMap`/`fromMap`
    - Create `lib/models/speech_analysis_result.dart` with `SpeechAnalysisResult` class (transcript, errors, totalWords)
    - Create `lib/models/grammar_error.dart` with `GrammarError` class and `GrammarErrorType` enum with `toMap`/`fromMap`
    - Create `lib/models/grammar_analysis_result.dart` with `GrammarAnalysisResult` class (errors, totalSegments)
    - Create `lib/models/feedback_summary.dart` with `FeedbackSummary` class (sessionId, pronunciationErrors, grammarErrors, score, message) with `toMap`/`fromMap`
    - Create `lib/models/practice_session.dart` with `PracticeSession` class and `InputType` enum with `toMap`/`fromMap`
    - _Requirements: 4.2, 4.3, 5.2, 5.3, 5.4, 6.1, 7.1_

  - [ ] 1.3 Create custom exception classes
    - Create `lib/exceptions.dart` with `TopicUnavailableException`, `NoSpeechDetectedException`, `TranscriptionFailedException`, `AnalysisTimeoutException`, `PersistenceException`
    - Each exception should implement `Exception` with a descriptive default message matching the error handling table in the design
    - _Requirements: 1.4, 2.3, 2.4, 4.4, 5.5_

  - [ ] 1.4 Implement DatabaseHelper with SQLite schema
    - Create `lib/data/database_helper.dart` with singleton `DatabaseHelper` class
    - Implement `_onCreate` to create all tables: `topics`, `user_daily_topics`, `practice_sessions`, `pronunciation_errors`, `grammar_errors`
    - Include indexes: `idx_sessions_created_at` on `practice_sessions(created_at DESC)`
    - Include constraints: UNIQUE on `user_daily_topics(assigned_date)`, CHECK on `practice_sessions(input_type)` and `practice_sessions(score)`
    - _Requirements: 7.1, 7.4_

- [ ] 2. Implement InputValidator and Topic Generator Service
  - [ ] 2.1 Implement InputValidator
    - Create `lib/services/input_validator.dart` with static `validateTextInput(String text)` and `validateTranscript(String transcript)` methods
    - `validateTextInput` returns error message if length < 10 or > 5000, null otherwise
    - `validateTranscript` returns error message if transcript is empty or whitespace-only, null otherwise
    - _Requirements: 3.2, 3.3, 2.3_

  - [ ] 2.2 Seed curated topic pool
    - Create `lib/data/topic_seed_data.dart` with a list of ≥30 curated `DailyTopic` instances covering diverse communication categories
    - Implement seeding logic in `DatabaseHelper._onCreate` to insert all topics into the `topics` table on first launch
    - _Requirements: 1.3_

  - [ ] 2.3 Implement TopicRepository
    - Create `lib/repositories/topic_repository.dart` with `TopicRepository` class
    - Implement `getTopicForDate(String date)` — queries `user_daily_topics` joined with `topics` for the given date
    - Implement `assignTopicForDate(String date)` — selects a random unassigned topic and inserts into `user_daily_topics`
    - Implement `getAllTopics()` — returns all topics from the pool
    - _Requirements: 1.1, 1.2_

  - [ ] 2.4 Implement TopicGeneratorService
    - Create `lib/services/topic_generator_service.dart` implementing the `TopicGeneratorService` abstract class
    - `getTodayTopic()` checks `TopicRepository.getTopicForDate(today)` first; if null, calls `assignTopicForDate(today)` and returns the assigned topic
    - Wraps database errors in `TopicUnavailableException`
    - _Requirements: 1.1, 1.2, 1.4_

  - [ ] 2.5 Write unit tests for InputValidator and TopicGeneratorService
    - Test `validateTextInput` with boundary values: 0, 9, 10, 5000, 5001 characters
    - Test `validateTranscript` with empty string, whitespace-only, and valid transcript
    - Test `getTodayTopic` returns same topic on repeated calls for same day (using in-memory SQLite via `sqflite_common_ffi`)
    - Test `getTodayTopic` assigns new topic on new day
    - Test `TopicUnavailableException` is thrown on database failure
    - _Requirements: 1.1, 1.2, 1.4, 3.2, 3.3_

- [ ] 3. Implement Speech Analyzer and Grammar Analyzer Services
  - [ ] 3.1 Implement SpeechAnalyzerService
    - Create `lib/services/speech_analyzer_service.dart` implementing the `SpeechAnalyzerService` abstract class
    - Implement pronunciation comparison using phonetic distance (e.g., Soundex or Metaphone algorithm in Dart)
    - Return `SpeechAnalysisResult` with detected `PronunciationError` instances
    - Throw `NoSpeechDetectedException` for empty transcripts
    - Enforce 10-second timeout via `Future.timeout()`
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 2.3_

  - [ ] 3.2 Implement GrammarAnalyzerService
    - Create `lib/services/grammar_analyzer_service.dart` implementing the `GrammarAnalyzerService` abstract class
    - Make HTTP POST to LanguageTool API (`https://api.languagetool.org/v2/check`) using the `http` package
    - Parse JSON response and map matches to `GrammarError` instances with appropriate `GrammarErrorType` categorization
    - Map LanguageTool rule categories to `GrammarErrorType` enum values
    - Enforce 5-second timeout via `Future.timeout()`, throw `AnalysisTimeoutException` on timeout
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5_

  - [ ] 3.3 Write unit tests for Speech and Grammar Analyzers
    - Test `SpeechAnalyzerService.analyze` with valid transcript returns non-empty result
    - Test `SpeechAnalyzerService.analyze` with empty transcript throws `NoSpeechDetectedException`
    - Test `GrammarAnalyzerService.analyze` with mocked HTTP client returns parsed errors
    - Test `GrammarAnalyzerService.analyze` timeout throws `AnalysisTimeoutException`
    - Test `GrammarErrorType` categorization mapping from LanguageTool categories
    - _Requirements: 2.2, 2.3, 4.2, 4.3, 5.1, 5.2, 5.3, 5.4_

- [ ] 4. Implement Feedback Engine and Score Calculation
  - [ ] 4.1 Implement FeedbackEngine with calculateScore
    - Create `lib/services/feedback_engine.dart`
    - Implement `calculateScore(int totalElements, int errorCount)`: `((totalElements - errorCount) / totalElements * 100).round()`, clamped to [0, 100], default 100 when totalElements is 0
    - Implement `compileFeedback(sessionId, speechResult, grammarResult)`: group pronunciation and grammar errors, calculate score, set congratulatory message when no errors
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 8.1_

  - [ ] 4.2 Write unit tests for Feedback Engine
    - Test with no errors (expect congratulatory message and score 100)
    - Test with mixed pronunciation and grammar errors
    - Test score edge cases: 0 errors, all errors, 0 total elements
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 8.1_

- [ ] 5. Checkpoint - Ensure all tests pass
  - Run `flutter test` and ensure all tests pass. Ask the user if questions arise.

- [ ] 6. Implement Session Repository
  - [ ] 6.1 Implement SessionRepository
    - Create `lib/repositories/session_repository.dart`
    - `save(session)`: insert into `practice_sessions`, `pronunciation_errors`, and `grammar_errors` tables in a transaction
    - `getHistory({limit, offset})`: query sessions ordered by `created_at DESC` with pagination
    - `getSession(sessionId)`: query single session with joined error records
    - `getScores(fromDate, toDate)`: return list of scores for date range
    - `getAverageScore(days)`: calculate average score over last N days
    - _Requirements: 7.1, 7.2, 7.3, 7.4, 8.2, 8.3_

  - [ ] 6.2 Write unit tests for Session Repository
    - Test save and retrieve by ID using in-memory SQLite (`sqflite_common_ffi`)
    - Test history ordering with known dates
    - Test average score for 7-day and 30-day windows
    - Test getScores returns correct scores for date range
    - _Requirements: 7.1, 7.2, 7.3, 8.3_

- [ ] 7. Implement Riverpod Providers
  - [ ] 7.1 Create Riverpod providers for all services and repositories
    - Create `lib/providers/providers.dart`
    - Define providers for `DatabaseHelper`, `TopicRepository`, `SessionRepository`, `TopicGeneratorService`, `SpeechAnalyzerService`, `GrammarAnalyzerService`, `FeedbackEngine`, `InputValidator`
    - Create `TopicNotifier` (StateNotifier) for managing daily topic state
    - Create `SessionNotifier` (StateNotifier) for managing practice session submission flow
    - Create `ProgressNotifier` (StateNotifier) for managing score/history data
    - _Requirements: 1.1, 7.2, 8.2_

- [ ] 8. Checkpoint - Ensure all tests pass
  - Run `flutter test` and ensure all tests pass. Ask the user if questions arise.

- [ ] 9. Implement Flutter UI Screens
  - [ ] 9.1 Create main App shell and routing
    - Create `lib/main.dart` with `ProviderScope` wrapping `MaterialApp`
    - Set up routes: `/` (Practice), `/history` (History), `/progress` (Progress)
    - Add bottom navigation bar for switching between screens
    - _Requirements: 1.1, 7.2, 8.2_

  - [ ] 9.2 Implement Practice Screen
    - Create `lib/screens/practice_screen.dart`
    - Fetch and display today's topic via `TopicNotifier`
    - Show error message if topic unavailable
    - Include record button that uses `speech_to_text` package for audio capture and transcription
    - Include text input field with character count and validation (10-5000 chars)
    - Submit button triggers analysis flow via `SessionNotifier`
    - Display loading indicator during analysis
    - Show `FeedbackDisplay` widget after analysis completes
    - _Requirements: 1.1, 1.4, 2.1, 2.3, 2.4, 3.1, 3.2, 3.3_

  - [ ] 9.3 Implement FeedbackDisplay widget
    - Create `lib/widgets/feedback_display.dart`
    - Display feedback summary with pronunciation errors and grammar errors in separate sections
    - Each error shows original word/segment, error type, and suggested correction
    - Display congratulatory message when no errors found
    - Display session score prominently
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 8.1_

  - [ ] 9.4 Implement History Screen
    - Create `lib/screens/history_screen.dart`
    - Fetch and display list of past sessions via `SessionNotifier`, ordered by date descending
    - Allow tapping a session to view full feedback detail
    - _Requirements: 7.2, 7.3_

  - [ ] 9.5 Implement Progress Screen
    - Create `lib/screens/progress_screen.dart`
    - Fetch scores via `ProgressNotifier`
    - Display visual chart of scores over time using `fl_chart`
    - Display average score for last 7 days and last 30 days
    - _Requirements: 8.2, 8.3_

- [ ] 10. Checkpoint - Ensure all tests pass
  - Run `flutter test` and ensure all tests pass. Ask the user if questions arise.

- [ ]* 11. Write property-based tests
  - [ ]* 11.1 Write property test for text input validation boundaries
    - **Property 2: Text input validation boundaries**
    - Use `glados` to generate arbitrary strings and verify acceptance/rejection based on length
    - **Validates: Requirements 3.2, 3.3**

  - [ ]* 11.2 Write property test for score calculation correctness
    - **Property 10: Score calculation correctness**
    - Use `glados` to generate (totalElements, errorCount) pairs and verify formula
    - **Validates: Requirements 8.1**

  - [ ]* 11.3 Write property test for feedback compilation
    - **Property 7: Feedback compilation preserves all errors with correct grouping**
    - Generate arbitrary lists of pronunciation and grammar errors, verify they appear in correct fields
    - **Validates: Requirements 6.1, 6.3**

  - [ ]* 11.4 Write property test for topic assignment idempotence
    - **Property 1: Topic assignment idempotence**
    - Call getTodayTopic multiple times for same date, verify same result
    - **Validates: Requirements 1.2**

  - [ ]* 11.5 Write property test for pronunciation error completeness
    - **Property 4: Pronunciation error completeness**
    - Generate arbitrary SpeechAnalysisResult, verify all errors have non-empty word and expectedPronunciation
    - **Validates: Requirements 4.2, 4.3**

  - [ ]* 11.6 Write property test for grammar error completeness
    - **Property 5: Grammar error completeness**
    - Generate arbitrary GrammarAnalysisResult, verify all errors have non-empty segment, valid errorType, and non-empty suggestion
    - **Validates: Requirements 5.2, 5.3, 5.4**

  - [ ]* 11.7 Write property test for grammar analyzer contract
    - **Property 6: Grammar analyzer returns result for all text**
    - Generate arbitrary valid-length strings, verify analyzer returns result without throwing
    - **Validates: Requirements 5.1**

  - [ ]* 11.8 Write property test for speech analysis transcript production
    - **Property 3: Speech analysis produces transcript**
    - Generate arbitrary non-empty transcripts, verify result has non-empty transcript and totalWords > 0
    - **Validates: Requirements 2.2**

  - [ ]* 11.9 Write property test for session storage round trip
    - **Property 8: Session storage round trip**
    - Generate arbitrary PracticeSession, save and retrieve, verify equality
    - **Validates: Requirements 7.1, 7.3**

  - [ ]* 11.10 Write property test for history ordering
    - **Property 9: History ordering**
    - Generate arbitrary sessions with different dates, verify history returns descending order
    - **Validates: Requirements 7.2**

  - [ ]* 11.11 Write property test for average score correctness
    - **Property 11: Average score correctness**
    - Generate arbitrary lists of scores in [0, 100], verify average equals arithmetic mean
    - **Validates: Requirements 8.3**

- [ ] 12. Final checkpoint - Ensure all tests pass
  - Run `flutter test` and ensure all tests pass. Ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation
- Property tests validate universal correctness properties from the design document using glados
- Unit tests validate specific examples and edge cases using flutter_test
- SQLite tests use sqflite_common_ffi with in-memory databases (no device required)
