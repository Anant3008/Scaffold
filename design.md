# Design Document: AI Learning Companion

## Overview

The AI Learning Companion is a full-stack educational platform that combines structured learning content management with intelligent AI assistance, emotional support systems, and gamification mechanics. The system architecture follows a modular design with clear separation between data management, AI processing, user interface, and game mechanics.

The platform enables learners to progress through hierarchical topic structures while receiving personalized feedback, adaptive communication, and engaging quiz battles. The system tracks emotional state, learning patterns, and knowledge gaps to provide a tailored learning experience that maintains motivation and maximizes retention.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    UI[User Interface Layer]
    API[API Gateway]
    
    subgraph Core Services
        LM[Learning Manager]
        AI[AI Services]
        GM[Game Manager]
        EM[Emotion Manager]
    end
    
    subgraph Data Layer
        DB[(Database)]
        Cache[(Cache)]
    end
    
    UI --> API
    API --> LM
    API --> AI
    API --> GM
    API --> EM
    
    LM --> DB
    AI --> DB
    GM --> DB
    EM --> DB
    
    LM --> Cache
    GM --> Cache
```

### Component Responsibilities

**User Interface Layer**
- Topic navigation and mind-map visualization
- Content display (videos, PDFs, notes)
- Reflection and summary input forms
- Battle arena interface
- Dashboard and analytics visualization

**API Gateway**
- Request routing and validation
- Authentication and authorization
- Rate limiting
- Response formatting

**Learning Manager**
- Topic/subtopic/concept hierarchy management
- Progress tracking and statistics
- Note and flashcard management
- Content retrieval and organization

**AI Services**
- Summary validation and gap detection
- Content generation (flashcards, quizzes, explanations)
- Mood inference from reflection text
- Adaptive tone determination

**Game Manager**
- Battle session orchestration
- Score and XP calculation
- Power-up management
- Leaderboard maintenance
- Daily challenge generation

**Emotion Manager**
- Reflection data collection and storage
- Mood trend analysis
- Recovery mode activation
- Consistency tracking

**Database**
- Persistent storage for all entities
- Relational structure for hierarchy and relationships
- Indexed queries for performance

**Cache**
- Session data for active learners
- Frequently accessed topic structures
- Leaderboard snapshots

## Components and Interfaces

### Learning Manager Component

**Responsibilities:**
- Manage topic hierarchy (CRUD operations)
- Track learner progress through content
- Handle note-taking and tagging
- Generate and manage flashcards
- Coordinate with AI Services for content generation

**Key Interfaces:**

```typescript
interface LearningManager {
  // Topic Management
  createTopic(name: string, description: string): Topic
  getTopicHierarchy(topicId: string): TopicTree
  addSubtopic(topicId: string, subtopic: Subtopic): void
  addConcept(subtopicId: string, concept: Concept): void
  
  // Progress Tracking
  markSubtopicComplete(learnerId: string, subtopicId: string): void
  getProgress(learnerId: string, topicId: string): Progress
  
  // Notes and Flashcards
  createNote(learnerId: string, subtopicId: string, content: string, tags: string[]): Note
  searchNotesByTag(learnerId: string, tag: string): Note[]
  getFlashcards(subtopicId: string): Flashcard[]
  recordFlashcardReview(learnerId: string, flashcardId: string): void
}

interface Topic {
  id: string
  name: string
  description: string
  subtopics: Subtopic[]
  miniSkill: MiniSkill
}

interface Subtopic {
  id: string
  name: string
  concepts: Concept[]
  videos: VideoLink[]
  pdfs: PDFDocument[]
}

interface Concept {
  id: string
  name: string
  description: string
}

interface Progress {
  topicId: string
  completedSubtopics: string[]
  masteryPercentage: number
  weakConcepts: string[]
}
```

### AI Services Component

**Responsibilities:**
- Validate learner summaries for gaps and misunderstandings
- Generate flashcards from subtopic content
- Generate quiz questions for battles
- Infer mood from reflection text
- Determine adaptive tone based on learner state
- Provide concept explanations and breakdowns

**Key Interfaces:**

```typescript
interface AIServices {
  // Summary Validation
  validateSummary(summary: string, subtopicContent: SubtopicContent): ValidationResult
  
  // Content Generation
  generateFlashcards(subtopicContent: SubtopicContent): Flashcard[]
  generateQuizQuestions(topicId: string, difficulty: number): Question[]
  generateConceptExplanation(conceptId: string, learnerLevel: string): string
  improveSummary(summary: string, gaps: string[]): string[]
  
  // Emotional Intelligence
  inferMood(reflectionText: string): MoodScore
  determineAdaptiveTone(learnerState: LearnerState): ToneSettings
}

interface ValidationResult {
  missingConcepts: string[]
  shallowExplanations: string[]
  misunderstandings: string[]
  encouragingFeedback: string
  reviewQuestions: Question[]
}

interface LearnerState {
  recentReflectionRatings: number[]
  noteClarityScore: number
  consistencyStreak: number
  daysSinceLastActivity: number
}

interface ToneSettings {
  encouragementLevel: 'high' | 'medium' | 'low'
  explanationComplexity: 'simple' | 'moderate' | 'detailed'
  pacing: 'slow' | 'normal' | 'fast'
  includeMotivationalNudges: boolean
}
```

### Game Manager Component

**Responsibilities:**
- Orchestrate battle sessions
- Calculate scores and award XP
- Manage power-ups and their effects
- Maintain leaderboards
- Generate daily challenges
- Track mini skill unlocks and progress

**Key Interfaces:**

```typescript
interface GameManager {
  // Battle Management
  startBattle(learnerId: string, topicId: string, mode: BattleMode): BattleSession
  submitAnswer(sessionId: string, questionId: string, answer: string): AnswerResult
  usePowerUp(sessionId: string, powerUpType: PowerUpType): void
  endBattle(sessionId: string): BattleResult
  
  // Leaderboard
  getLeaderboard(scope: 'global' | 'friends', limit: number): LeaderboardEntry[]
  updateLeaderboard(learnerId: string, score: number): void
  
  // Challenges
  getDailyChallenge(): Challenge
  challengeFriend(learnerId: string, friendId: string, topicId: string): Challenge
  
  // Mini Skills
  unlockMiniSkill(learnerId: string, skillId: string): void
  getMiniSkillProgress(learnerId: string): MiniSkillProgress[]
}

interface BattleSession {
  id: string
  learnerId: string
  topicId: string
  questions: Question[]
  currentQuestionIndex: number
  score: number
  powerUps: PowerUp[]
  startTime: Date
  endTime?: Date
}

interface BattleResult {
  finalScore: number
  xpAwarded: number
  correctAnswers: number
  totalQuestions: number
  rank: number
}

type PowerUpType = 'freeze' | 'bonus_points' | 'time_extension' | 'skip_question'
```

### Emotion Manager Component

**Responsibilities:**
- Collect and store daily reflections
- Analyze emotional trends over time
- Detect burnout signals
- Activate and manage recovery mode
- Generate consistency summaries

**Key Interfaces:**

```typescript
interface EmotionManager {
  // Reflection Management
  recordReflection(learnerId: string, rating: number, text?: string): Reflection
  getReflectionTrends(learnerId: string, days: number): TrendData
  generateWeeklySummary(learnerId: string): ConsistencySummary
  
  // Recovery Mode
  checkRecoveryMode(learnerId: string): boolean
  activateRecoveryMode(learnerId: string): RecoverySession
  completeRecoverySession(learnerId: string): void
  
  // State Analysis
  detectBurnout(learnerId: string): boolean
  getEmotionalState(learnerId: string): EmotionalState
}

interface Reflection {
  id: string
  learnerId: string
  date: Date
  productivityRating: number
  text?: string
  inferredMood: MoodScore
}

interface RecoverySession {
  welcomeMessage: string
  progressRecap: ProgressSummary
  lighterMode: boolean
  reEntryQuiz: Question[]
}

interface EmotionalState {
  currentMood: MoodScore
  trendDirection: 'improving' | 'stable' | 'declining'
  burnoutRisk: 'low' | 'medium' | 'high'
  consistencyStreak: number
}
```

### Review Engine Component

**Responsibilities:**
- Generate personalized review questions based on gaps
- Implement spaced repetition scheduling
- Track gap resolution progress
- Prioritize review content

**Key Interfaces:**

```typescript
interface ReviewEngine {
  // Review Generation
  generateReviewSession(learnerId: string): ReviewSession
  prioritizeGaps(gaps: ConceptGap[]): ConceptGap[]
  
  // Spaced Repetition
  scheduleNextReview(learnerId: string, conceptId: string, performance: number): Date
  getDueReviews(learnerId: string): ReviewItem[]
  
  // Gap Tracking
  recordGapResolution(learnerId: string, gapId: string, resolved: boolean): void
  getActiveGaps(learnerId: string): ConceptGap[]
}

interface ReviewSession {
  questions: Question[]
  targetGaps: ConceptGap[]
  estimatedDuration: number
}

interface ConceptGap {
  id: string
  conceptId: string
  gapType: 'missing' | 'shallow' | 'misunderstood'
  severity: number
  detectedDate: Date
  reviewCount: number
}
```

## Data Models

### Core Entities

```typescript
// Learning Hierarchy
interface Topic {
  id: string
  name: string
  description: string
  createdAt: Date
  updatedAt: Date
}

interface Subtopic {
  id: string
  topicId: string
  name: string
  description: string
  orderIndex: number
}

interface Concept {
  id: string
  subtopicId: string
  name: string
  description: string
  orderIndex: number
}

// Learning Content
interface VideoLink {
  id: string
  subtopicId: string
  title: string
  url: string
  duration: number
}

interface PDFDocument {
  id: string
  subtopicId: string
  title: string
  fileUrl: string
  pageCount: number
}

interface Note {
  id: string
  learnerId: string
  subtopicId: string
  content: string
  tags: string[]
  createdAt: Date
  updatedAt: Date
}

interface Flashcard {
  id: string
  subtopicId: string
  front: string
  back: string
  autoGenerated: boolean
  createdAt: Date
}

// Progress Tracking
interface LearnerProgress {
  id: string
  learnerId: string
  subtopicId: string
  completedAt?: Date
  masteryScore: number
  lastReviewedAt?: Date
}

interface FlashcardReview {
  id: string
  learnerId: string
  flashcardId: string
  reviewedAt: Date
  difficulty: number
}

// Reflections and Mood
interface DailyReflection {
  id: string
  learnerId: string
  date: Date
  productivityRating: number
  reflectionText?: string
  inferredMood: number
  createdAt: Date
}

// Battle System
interface Battle {
  id: string
  learnerId: string
  topicId: string
  mode: 'solo' | 'daily_challenge' | 'friend_challenge'
  score: number
  xpAwarded: number
  startedAt: Date
  completedAt?: Date
}

interface BattleAnswer {
  id: string
  battleId: string
  questionId: string
  answer: string
  correct: boolean
  timeSpent: number
}

interface LeaderboardEntry {
  learnerId: string
  learnerName: string
  totalScore: number
  totalXP: number
  rank: number
}

// Mini Skills
interface MiniSkill {
  id: string
  name: string
  category: 'puzzle' | 'strategy' | 'speed' | 'memory' | 'creative'
  duration: number
  contentUrl: string
}

interface MiniSkillUnlock {
  id: string
  learnerId: string
  miniSkillId: string
  unlockedAt: Date
  completed: boolean
}

// Questions
interface Question {
  id: string
  topicId: string
  text: string
  options: string[]
  correctAnswer: string
  difficulty: number
  explanation: string
}
```

### Database Schema Relationships

```mermaid
erDiagram
    LEARNER ||--o{ LEARNER_PROGRESS : has
    LEARNER ||--o{ NOTE : writes
    LEARNER ||--o{ DAILY_REFLECTION : records
    LEARNER ||--o{ BATTLE : participates
    LEARNER ||--o{ MINI_SKILL_UNLOCK : unlocks
    
    TOPIC ||--o{ SUBTOPIC : contains
    TOPIC ||--o{ QUESTION : has
    TOPIC ||--o{ BATTLE : uses
    
    SUBTOPIC ||--o{ CONCEPT : contains
    SUBTOPIC ||--o{ VIDEO_LINK : has
    SUBTOPIC ||--o{ PDF_DOCUMENT : has
    SUBTOPIC ||--o{ FLASHCARD : has
    SUBTOPIC ||--o{ NOTE : references
    SUBTOPIC ||--o{ LEARNER_PROGRESS : tracks
    
    FLASHCARD ||--o{ FLASHCARD_REVIEW : reviewed_in
    
    BATTLE ||--o{ BATTLE_ANSWER : contains
    
    QUESTION ||--o{ BATTLE_ANSWER : answered_in
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Content Retrieval Completeness

*For any* topic, subtopic, or content type (videos, PDFs, concepts), retrieving associated content should return all items that belong to that parent entity without omissions or duplicates.

**Validates: Requirements 1.2, 1.3, 2.1, 2.2**

### Property 2: Navigation Consistency

*For any* node in the topic hierarchy (topic, subtopic, or concept), selecting that node should display the content corresponding to that specific node's ID.

**Validates: Requirements 1.5**

### Property 3: Progress Persistence

*For any* subtopic marked as complete by a learner, querying that learner's progress should show the subtopic as completed with a timestamp.

**Validates: Requirements 1.6**

### Property 4: Progress Percentage Accuracy

*For any* learner and subtopic, the displayed progress percentage should equal (completed concepts / total concepts) × 100.

**Validates: Requirements 1.7**

### Property 5: Tag-Based Note Retrieval

*For any* tag and learner, searching notes by that tag should return exactly the set of notes that contain that tag, no more and no less.

**Validates: Requirements 2.6**

### Property 6: Note Creation with Tags

*For any* note created with a set of tags, retrieving that note should return it with exactly those tags attached.

**Validates: Requirements 2.4**

### Property 7: Summary Validation Completeness

*For any* learner summary and subtopic content, the AI validator should analyze and report on all three dimensions: missing concepts, shallow explanations, and misunderstandings.

**Validates: Requirements 3.2, 3.3, 3.4**

### Property 8: Encouraging Feedback Universality

*For any* summary submitted (regardless of quality), the AI validator's feedback should contain encouraging language with positive sentiment.

**Validates: Requirements 3.5**

### Property 9: Gap Storage and Retrieval

*For any* detected concept gaps, storing them should make them retrievable in the learner's active gaps list.

**Validates: Requirements 3.6**

### Property 10: Gap-Based Question Generation

*For any* set of concept gaps, the content generator should produce at least one review question per gap.

**Validates: Requirements 3.7**

### Property 11: Automatic Flashcard Generation

*For any* subtopic containing at least one concept, the content generator should create at least one flashcard for that subtopic.

**Validates: Requirements 4.1**

### Property 12: Flashcard Review Recording

*For any* flashcard reviewed by a learner, a review record with a timestamp should be created and retrievable.

**Validates: Requirements 4.3**

### Property 13: Manual Flashcard Creation

*For any* learner-created flashcard, it should be stored and retrievable with the same front and back content.

**Validates: Requirements 4.4**

### Property 14: Gap-Driven Review Generation

*For any* learner with stored concept gaps, generating a review session should produce questions that target those specific gaps.

**Validates: Requirements 5.1, 5.3**

### Property 15: Gap Severity Prioritization

*For any* set of concept gaps with different severity scores, the generated review questions should be ordered with higher severity gaps appearing first.

**Validates: Requirements 5.2**

### Property 16: Incorrect Answer Explanation

*For any* incorrect answer in a review session, the system should generate and provide a guided explanation for that concept.

**Validates: Requirements 5.4**

### Property 17: Spaced Repetition Scheduling

*For any* concept reviewed with a performance score, the next review date should be scheduled according to spaced repetition principles (higher performance = longer interval).

**Validates: Requirements 5.5**

### Property 18: Gap Resolution Tracking

*For any* concept gap addressed in a review session, the system should update the gap's review count and resolution status.

**Validates: Requirements 5.6**

### Property 19: Mood Inference from Text

*For any* reflection text provided, the reflection analyzer should produce a mood score (numerical value representing emotional state).

**Validates: Requirements 6.3**

### Property 20: Reflection Persistence with Timestamps

*For any* reflection recorded (rating and optional text), it should be stored with a timestamp and retrievable by learner and date.

**Validates: Requirements 6.4, 6.7**

### Property 21: Emotional Trend Calculation

*For any* series of reflections over time, the trend calculation should accurately represent the direction (improving/stable/declining) based on rating changes.

**Validates: Requirements 6.5**

### Property 22: Weekly Consistency Summary

*For any* learner at the end of a week, a consistency summary should be generated showing the number of days active and reflection patterns.

**Validates: Requirements 6.6**

### Property 23: Inactivity-Triggered Recovery Mode

*For any* learner inactive for more than 7 days, checking their status should activate recovery mode.

**Validates: Requirements 7.1**

### Property 24: Recovery Mode Progress Recap

*For any* learner entering recovery mode, the recovery session should include a progress recap containing their completed topics and subtopics.

**Validates: Requirements 7.3**

### Property 25: Lighter Session Quiz Generation

*For any* learner selecting lighter session mode in recovery, the generated quiz should have fewer questions and lower difficulty than standard sessions.

**Validates: Requirements 7.5**

### Property 26: Topic Reset Preserves History

*For any* topic reset by a learner, historical progress statistics (completion dates, scores) should remain unchanged in the database.

**Validates: Requirements 7.6**

### Property 27: Recovery Mode Deactivation

*For any* learner completing a recovery session, their recovery mode status should be set to inactive.

**Validates: Requirements 7.7**

### Property 28: Battle Question Topic Consistency

*For any* battle started with a specific topic, all questions in that battle should belong to that topic.

**Validates: Requirements 8.2**

### Property 29: Battle Score Persistence

*For any* completed battle, the final score should be stored and retrievable in the learner's battle history.

**Validates: Requirements 8.3**

### Property 30: XP Award Calculation

*For any* battle result, the XP awarded should be calculated based on score, with higher scores yielding more XP.

**Validates: Requirements 8.4**

### Property 31: Power-Up Effect Application

*For any* power-up used during a battle, the corresponding effect (freeze timer, bonus points, time extension, skip question) should be immediately applied to the battle state.

**Validates: Requirements 8.6**

### Property 32: Leaderboard Ordering

*For any* leaderboard query, the returned entries should be ordered by total score in descending order.

**Validates: Requirements 8.7**

### Property 33: Friend Challenge Creation

*For any* friend challenge initiated, a challenge record should be created linking the challenger, friend, and topic.

**Validates: Requirements 8.8**

### Property 34: Daily Challenge Generation

*For any* day, a daily challenge should be generated with questions and special reward multipliers.

**Validates: Requirements 8.9**

### Property 35: Topic-MiniSkill Linkage

*For any* topic in the system, it should be linked to at least one mini skill.

**Validates: Requirements 9.1**

### Property 36: Topic Completion Unlocks Mini Skill

*For any* topic completed by a learner, a mini skill unlock record should be created for that learner.

**Validates: Requirements 9.2**

### Property 37: Mini Skill Unlock Tracking

*For any* mini skill unlocked by a learner, it should appear in their unlocked mini skills list.

**Validates: Requirements 9.5**

### Property 38: Burnout-Adapted Tone

*For any* learner with detected burnout signals, all generated communications should use encouraging tone, simplified language, and include motivational content.

**Validates: Requirements 10.5, 10.6, 10.7, 10.8**

### Property 39: Subtopic Creation Triggers Flashcard Generation

*For any* newly created subtopic with content, flashcards should be automatically generated from that content.

**Validates: Requirements 11.1**

### Property 40: Battle Initiation Triggers Question Generation

*For any* battle initiate