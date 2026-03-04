# Implementation Plan: Communication Coach

## Overview

Incremental implementation of the Communication Coach app: a React + Node.js/TypeScript web application with PostgreSQL persistence. Tasks are ordered to build core interfaces first, then backend services, then frontend components, wiring everything together at the end.

## Tasks

- [ ] 1. Set up project structure, core interfaces, and error types
  - [ ] 1.1 Create project directory structure with `src/server`, `src/client`, `src/shared` folders and configure TypeScript, Jest, and fast-check
    - Initialize `tsconfig.json`, `jest.config.ts`, install dependencies (`express`, `pg`, `fast-check`, `jest`, `ts-jest`)
    - _Requirements: N/A (infrastructure)_

  - [ ] 1.2 Define shared TypeScript interfaces and types
    - Create `src/shared/types.ts` with `DailyTopic`, `PronunciationError`, `SpeechAnalysisResult`, `GrammarError`, `GrammarAnalysisResult`, `FeedbackSummary`, `PracticeSession`, and `InputValidator` interfaces as specified in the design
    - Define `inputType` as `'speech' | 'text'`
    - Define `errorType` union: `'subject-verb-agreement' | 'tense-inconsistency' | 'article-misuse' | 'punctuation' | 'other'`
    - _Requirements: 4.2, 4.3, 5.2, 5.3, 5.4, 6.1, 7.1_

  - [ ] 1.3 Create custom error classes
    - Create `src/shared/errors.ts` with `TopicUnavailableError`, `NoSpeechDetectedError`, `TranscriptionFailedError`, `AnalysisTimeoutError`, `PersistenceError`
    - Each error should extend `Error` with a descriptive default message matching the error handling table in the design
    - _Requirements: 1.4, 2.3, 2.4, 4.4, 5.5_

- [ ] 2. Implement input validation
  - [ ] 2.1 Implement the `InputValidator`
    - Create `src/server/validators/inputValidator.ts`
    - `validateTextInput(text)`: return error message if length < 10 or > 5000, else return null
    - `validateAudioInput(audio)`: return error message if buffer is empty, else return null
    - _Requirements: 3.2, 3.3, 2.3_

  - [ ]* 2.2 Write property test for text input validation boundaries
    - **Property 2: Text input validation boundaries**
    - **Validates: Requirements 3.2, 3.3**

  - [ ]* 2.3 Write unit tests for input validation
    - Test boundary values: 9, 10, 5000, 5001 characters
    - Test empty string and whitespace-only input
    - Test empty audio buffer
    - _Requirements: 3.2, 3.3, 2.3_

- [ ] 3. Implement Score Calculation and Feedback Engine
  - [ ] 3.1 Implement `calculateScore` function
    - Create `src/server/services/feedbackEngine.ts`
    - Implement `calculateScore(totalElements, errorCount)`: `Math.round(((totalElements - errorCount) / totalElements) * 100)`, clamped to [0, 100], default 100 when totalElements is 0
    - _Requirements: 8.1_

  - [ ]* 3.2 Write property test for score calculation
    - **Property 10: Score calculation correctness**
    - **Validates: Requirements 8.1**

  - [ ] 3.3 Implement `compileFeedback` function
    - In `src/server/services/feedbackEngine.ts`, implement `compileFeedback(sessionId, speechResult, grammarResult)`
    - Group pronunciation errors and grammar errors into separate fields
    - Calculate score using `calculateScore`
    - Set congratulatory message when no errors detected
    - _Requirements: 6.1, 6.2, 6.3, 6.4_

  - [ ]* 3.4 Write property test for feedback compilation
    - **Property 7: Feedback compilation preserves all errors with correct grouping**
    - **Validates: Requirements 6.1, 6.3**

  - [ ]* 3.5 Write unit tests for Feedback Engine
    - Test with no errors (expect congratulatory message)
    - Test with mixed pronunciation and grammar errors
    - Test score edge cases: 0 errors, all errors, 0 total elements
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 8.1_

- [ ] 4. Checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 5. Implement Topic Generator
  - [ ] 5.1 Create topics seed data
    - Create `src/server/data/topics.ts` with a curated pool of at least 30 distinct topics, each with `id`, `text`, and `category`
    - _Requirements: 1.3_

  - [ ] 5.2 Implement `TopicGeneratorService`
    - Create `src/server/services/topicGenerator.ts`
    - `getTodayTopic(userId)`: check if user already has a topic assigned for today's date; if yes, return it; if no, assign one from the pool and persist the assignment
    - Throw `TopicUnavailableError` on failure
    - _Requirements: 1.1, 1.2, 1.4_

  - [ ]* 5.3 Write property test for topic assignment idempotence
    - **Property 1: Topic assignment idempotence**
    - **Validates: Requirements 1.2**

  - [ ]* 5.4 Write unit tests for Topic Generator
    - Verify new topic assigned on first visit of the day
    - Verify same topic returned on repeat visit same day
    - Verify error handling when retrieval fails
    - _Requirements: 1.1, 1.2, 1.4_

- [ ] 6. Implement Grammar Analyzer
  - [ ] 6.1 Implement `GrammarAnalyzerService`
    - Create `src/server/services/grammarAnalyzer.ts`
    - `analyze(text)`: call LanguageTool API, map response to `GrammarAnalysisResult` with categorized errors and suggestions
    - Enforce 5-second timeout, throw `AnalysisTimeoutError` on timeout
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5_

  - [ ]* 6.2 Write property test for grammar error completeness
    - **Property 5: Grammar error completeness**
    - **Validates: Requirements 5.2, 5.3, 5.4**

  - [ ]* 6.3 Write property test for grammar analyzer contract
    - **Property 6: Grammar analyzer returns result for all text**
    - **Validates: Requirements 5.1**

  - [ ]* 6.4 Write unit tests for Grammar Analyzer
    - Test with text containing known grammar errors
    - Test with grammatically correct text (expect empty errors)
    - Test timeout handling
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5_

- [ ] 7. Implement Speech Analyzer
  - [ ] 7.1 Implement `SpeechAnalyzerService`
    - Create `src/server/services/speechAnalyzer.ts`
    - `analyze(audioBuffer)`: send audio to STT service, get transcript, compare pronunciation against phoneme models, return `SpeechAnalysisResult`
    - Throw `NoSpeechDetectedError` if no speech detected
    - Throw `TranscriptionFailedError` if STT fails
    - Enforce 10-second timeout, throw `AnalysisTimeoutError` on timeout
    - _Requirements: 2.2, 2.3, 2.4, 4.1, 4.2, 4.3, 4.4_

  - [ ]* 7.2 Write property test for pronunciation error completeness
    - **Property 4: Pronunciation error completeness**
    - **Validates: Requirements 4.2, 4.3**

  - [ ]* 7.3 Write property test for speech analysis transcript production
    - **Property 3: Speech analysis produces transcript**
    - **Validates: Requirements 2.2**

  - [ ]* 7.4 Write unit tests for Speech Analyzer
    - Test successful analysis with mock STT
    - Test NoSpeechDetectedError for empty audio
    - Test TranscriptionFailedError for STT failure
    - _Requirements: 2.2, 2.3, 2.4, 4.1, 4.2, 4.3_

- [ ] 8. Checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 9. Implement Session Store and database layer
  - [ ] 9.1 Create database schema and migration
    - Create `src/server/db/migrations/001_initial_schema.sql` with tables: `users`, `topics`, `user_daily_topics`, `practice_sessions` as defined in the design ERD
    - Add unique constraint on `(user_id, assigned_date)` for `user_daily_topics`
    - _Requirements: 7.1, 7.4_

  - [ ] 9.2 Implement `SessionStoreService`
    - Create `src/server/services/sessionStore.ts`
    - `save(session)`: persist session to `practice_sessions` table
    - `getHistory(userId, limit, offset)`: return sessions ordered by date descending
    - `getSession(sessionId)`: return single session or null
    - `getScores(userId, fromDate, toDate)`: return score array for date range
    - `getAverageScore(userId, days)`: calculate average score over last N days
    - _Requirements: 7.1, 7.2, 7.3, 7.4, 8.2, 8.3_

  - [ ]* 9.3 Write property test for session storage round trip
    - **Property 8: Session storage round trip**
    - **Validates: Requirements 7.1, 7.3**

  - [ ]* 9.4 Write property test for history ordering
    - **Property 9: History ordering**
    - **Validates: Requirements 7.2**

  - [ ]* 9.5 Write property test for average score correctness
    - **Property 11: Average score correctness**
    - **Validates: Requirements 8.3**

  - [ ]* 9.6 Write unit tests for Session Store
    - Test save and retrieve by ID
    - Test history ordering with known dates
    - Test average score for 7-day and 30-day windows
    - _Requirements: 7.1, 7.2, 7.3, 8.3_

- [ ] 10. Implement API routes
  - [ ] 10.1 Create Express API server and route handlers
    - Create `src/server/app.ts` with Express setup
    - `GET /api/topics/today` — calls TopicGeneratorService, returns daily topic
    - `POST /api/sessions` — accepts audio or text input, runs validation, invokes Speech/Grammar Analyzer, compiles feedback via FeedbackEngine, saves via SessionStore, returns FeedbackSummary
    - `GET /api/sessions` — returns session history for user (paginated)
    - `GET /api/sessions/:id` — returns single session with full feedback
    - `GET /api/progress` — returns scores over time and average scores (7-day, 30-day)
    - Wire error classes to appropriate HTTP status codes (400, 404, 500, 503)
    - _Requirements: 1.1, 1.4, 2.1, 3.1, 6.5, 7.2, 7.3, 8.2, 8.3_

  - [ ]* 10.2 Write unit tests for API routes
    - Test each endpoint with mocked services
    - Test error responses for validation failures and service errors
    - _Requirements: 1.4, 2.3, 2.4, 3.3_

- [ ] 11. Checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 12. Implement React frontend components
  - [ ] 12.1 Create the main App shell and routing
    - Create `src/client/App.tsx` with React Router setup
    - Routes: `/` (daily topic + practice), `/history` (session history), `/progress` (progress chart)
    - _Requirements: 1.1, 7.2, 8.2_

  - [ ] 12.2 Implement Daily Topic and Practice Session page
    - Create `src/client/pages/PracticePage.tsx`
    - Fetch and display today's topic from `GET /api/topics/today`
    - Show error message if topic unavailable
    - Include record button for audio capture using Web Speech API (`SpeechRecognition`)
    - Include text input field with character count and validation (10-5000 chars)
    - Submit response via `POST /api/sessions`
    - Display loading state during analysis
    - _Requirements: 1.1, 1.4, 2.1, 2.3, 2.4, 3.1, 3.2, 3.3_

  - [ ] 12.3 Implement Feedback Display component
    - Create `src/client/components/FeedbackDisplay.tsx`
    - Display feedback summary with pronunciation errors and grammar errors in separate sections
    - Each error shows original word/segment, error type, and suggested correction
    - Display congratulatory message when no errors found
    - Display session score
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 8.1_

  - [ ] 12.4 Implement History page
    - Create `src/client/pages/HistoryPage.tsx`
    - Fetch and display list of past sessions from `GET /api/sessions`, ordered by date descending
    - Allow selecting a session to view full feedback via `GET /api/sessions/:id`
    - _Requirements: 7.2, 7.3_

  - [ ] 12.5 Implement Progress page
    - Create `src/client/pages/ProgressPage.tsx`
    - Fetch scores from `GET /api/progress`
    - Display visual chart of scores over time (use a charting library like recharts)
    - Display average score for last 7 days and last 30 days
    - _Requirements: 8.2, 8.3_

- [ ] 13. Wire frontend to backend and final integration
  - [ ] 13.1 Create API client module
    - Create `src/client/api/client.ts` with typed fetch wrappers for all API endpoints
    - Handle error responses and map to user-facing error messages
    - _Requirements: 1.4, 2.3, 2.4, 3.3_

  - [ ] 13.2 Connect all pages to the API client
    - Wire PracticePage, HistoryPage, and ProgressPage to use the API client
    - Ensure error states are displayed per the error handling table in the design
    - _Requirements: 1.4, 2.3, 2.4, 3.3, 6.5_

  - [ ]* 13.3 Write integration tests for end-to-end flows
    - Test full practice session flow: fetch topic → submit response → receive feedback
    - Test history retrieval and session detail viewing
    - Test progress data retrieval
    - _Requirements: 1.1, 2.1, 3.1, 6.1, 7.2, 8.2_

- [ ] 14. Final checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation
- Property tests validate universal correctness properties from the design document using fast-check
- Unit tests validate specific examples and edge cases using Jest
