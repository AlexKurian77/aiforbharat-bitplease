# Gamified CS Learning Platform - Design Document

## 1. Architecture Overview

### 1.1 System Architecture Decision

**Chosen Approach:** Monolithic Node.js backend

**Rationale:**
- **Team velocity:** Single codebase means faster iteration for MVP with small team
- **Simplified deployment:** One service to deploy, monitor, and debug
- **Shared transactions:** Battle creation + participant records happen atomically
- **Lower operational overhead:** No service mesh, API gateway, or distributed tracing needed yet
- **Cost efficiency:** Single server instance can handle 1K concurrent users target

**When to migrate to microservices:**
- User base exceeds 10K concurrent users
- Team grows beyond 5 backend engineers
- Battle service becomes bottleneck (separate first)
- Need independent scaling of matchmaking vs content delivery

### 1.2 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Client Layer                             │
│  React Native (iOS/Android/Web) + Redux + Socket.io Client  │
└────────────┬────────────────────────────────────────────────┘
             │
             │ HTTPS/WSS
             │
┌────────────▼────────────────────────────────────────────────┐
│                   Load Balancer (nginx)                      │
└────────────┬────────────────────────────────────────────────┘
             │
             │
┌────────────▼────────────────────────────────────────────────┐
│              Node.js Monolith (Express + Socket.io)         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │   Auth   │  │ Campaign │  │ Battles  │  │  Social  │   │
│  │  Module  │  │  Module  │  │  Module  │  │  Module  │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │         Bot Simulation Service (Internal)            │  │
│  └──────────────────────────────────────────────────────┘  │
└────────┬─────────────────────────────────┬─────────────────┘
         │                                 │
         │                                 │
┌────────▼────────┐              ┌────────▼────────┐
│   PostgreSQL    │              │      Redis      │
│  (Primary Data) │              │ (Cache/Queues)  │
└─────────────────┘              └─────────────────┘
```

### 1.3 Technology Stack

| Component | Technology | Justification |
|-----------|-----------|---------------|
| Backend Runtime | Node.js 20 LTS | Non-blocking I/O ideal for WebSocket connections |
| Web Framework | Express.js 4.x | Mature, lightweight, extensive middleware ecosystem |
| Real-time | Socket.io 4.x | Automatic fallback to long-polling, room support |
| Database | PostgreSQL 15 | ACID compliance for battles, JSON support for flexible schemas |
| Cache/Queue | Redis 7.x | Sub-millisecond latency for leaderboards, native sorted sets |
| ORM | Prisma 5.x | Type-safe queries, automatic migrations, excellent DX |
| Auth | jsonwebtoken + bcrypt | Industry standard, no external dependencies |
| Frontend | React Native 0.73 | Code sharing across iOS/Android/Web |
| State Management | Redux Toolkit | Predictable state, DevTools, RTK Query for API caching |
| Testing | Jest + Supertest | Built-in with Node.js, good WebSocket testing support |

---

## 2. Data Models

### 2.1 PostgreSQL Schema


#### 2.1.1 Users Table

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  username VARCHAR(30) UNIQUE NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  oauth_provider VARCHAR(20), -- 'google', 'github', null
  oauth_id VARCHAR(255),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  
  CONSTRAINT username_format CHECK (username ~ '^[a-zA-Z0-9_]{3,30}$'),
  CONSTRAINT email_format CHECK (email ~ '^[^@]+@[^@]+\.[^@]+$')
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_oauth ON users(oauth_provider, oauth_id) WHERE oauth_provider IS NOT NULL;
```

#### 2.1.2 Profiles Table

```sql
CREATE TABLE profiles (
  user_id UUID PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
  xp INTEGER DEFAULT 0 NOT NULL,
  level INTEGER DEFAULT 1 NOT NULL,
  current_streak INTEGER DEFAULT 0 NOT NULL,
  longest_streak INTEGER DEFAULT 0 NOT NULL,
  last_active_date DATE DEFAULT CURRENT_DATE,
  avatar VARCHAR(50) DEFAULT 'default_1',
  notification_time TIME DEFAULT '19:00:00',
  notification_enabled BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  
  CONSTRAINT xp_positive CHECK (xp >= 0),
  CONSTRAINT level_range CHECK (level BETWEEN 1 AND 50),
  CONSTRAINT streak_positive CHECK (current_streak >= 0)
);

CREATE INDEX idx_profiles_xp ON profiles(xp DESC); -- For leaderboards
CREATE INDEX idx_profiles_last_active ON profiles(last_active_date); -- For streak cleanup job
```

#### 2.1.3 Tracks Table

```sql
CREATE TABLE tracks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(100) NOT NULL,
  slug VARCHAR(100) UNIQUE NOT NULL,
  description TEXT,
  difficulty VARCHAR(20) NOT NULL, -- 'beginner', 'intermediate', 'advanced'
  icon VARCHAR(50),
  order_index INTEGER NOT NULL,
  is_published BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW(),
  
  CONSTRAINT difficulty_values CHECK (difficulty IN ('beginner', 'intermediate', 'advanced'))
);

CREATE INDEX idx_tracks_published ON tracks(is_published, order_index);
```

#### 2.1.4 Lessons Table

```sql
CREATE TABLE lessons (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  track_id UUID NOT NULL REFERENCES tracks(id) ON DELETE CASCADE,
  title VARCHAR(200) NOT NULL,
  slug VARCHAR(200) NOT NULL,
  content JSONB NOT NULL, -- Structured lesson content
  order_index INTEGER NOT NULL,
  estimated_minutes INTEGER DEFAULT 5,
  xp_reward INTEGER DEFAULT 50,
  is_published BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  
  CONSTRAINT xp_reward_positive CHECK (xp_reward > 0),
  UNIQUE(track_id, slug)
);

CREATE INDEX idx_lessons_track ON lessons(track_id, order_index);
CREATE INDEX idx_lessons_published ON lessons(is_published);
```


#### 2.1.5 Quiz Questions Table

```sql
CREATE TABLE quiz_questions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  lesson_id UUID REFERENCES lessons(id) ON DELETE CASCADE,
  question TEXT NOT NULL,
  options JSONB NOT NULL, -- Array of 4 options
  correct_answer INTEGER NOT NULL, -- Index 0-3
  explanation TEXT,
  difficulty VARCHAR(20) DEFAULT 'medium',
  topic_tags TEXT[], -- For battle question selection
  created_at TIMESTAMP DEFAULT NOW(),
  
  CONSTRAINT correct_answer_range CHECK (correct_answer BETWEEN 0 AND 3),
  CONSTRAINT difficulty_values CHECK (difficulty IN ('easy', 'medium', 'hard'))
);

CREATE INDEX idx_quiz_questions_lesson ON quiz_questions(lesson_id);
CREATE INDEX idx_quiz_questions_difficulty ON quiz_questions(difficulty);
CREATE INDEX idx_quiz_questions_tags ON quiz_questions USING GIN(topic_tags); -- For battle matchmaking
```

#### 2.1.6 Campaign Progress Table

```sql
CREATE TABLE campaign_progress (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  lesson_id UUID NOT NULL REFERENCES lessons(id) ON DELETE CASCADE,
  completed BOOLEAN DEFAULT FALSE,
  score INTEGER, -- Percentage 0-100
  time_spent_seconds INTEGER,
  completed_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW(),
  
  CONSTRAINT score_range CHECK (score IS NULL OR (score BETWEEN 0 AND 100)),
  UNIQUE(user_id, lesson_id)
);

CREATE INDEX idx_campaign_progress_user ON campaign_progress(user_id, completed);
CREATE INDEX idx_campaign_progress_lesson ON campaign_progress(lesson_id);
```

#### 2.1.7 Spaced Repetition Queue Table

```sql
CREATE TABLE spaced_repetition_queue (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  question_id UUID NOT NULL REFERENCES quiz_questions(id) ON DELETE CASCADE,
  interval_days INTEGER DEFAULT 1, -- 1, 3, 7
  next_review_date DATE NOT NULL,
  times_reviewed INTEGER DEFAULT 0,
  times_correct INTEGER DEFAULT 0,
  last_reviewed_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW(),
  
  CONSTRAINT interval_values CHECK (interval_days IN (1, 3, 7)),
  UNIQUE(user_id, question_id)
);

CREATE INDEX idx_spaced_repetition_due ON spaced_repetition_queue(user_id, next_review_date) 
  WHERE next_review_date <= CURRENT_DATE; -- For fetching due reviews
```

#### 2.1.8 Battles Table

```sql
CREATE TABLE battles (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  mode VARCHAR(20) NOT NULL, -- '1v1', '2v2'
  status VARCHAR(20) DEFAULT 'active', -- 'active', 'completed', 'abandoned'
  winner_team INTEGER, -- 1 or 2 (for 2v2), null for 1v1
  questions JSONB NOT NULL, -- Array of question IDs
  started_at TIMESTAMP DEFAULT NOW(),
  ended_at TIMESTAMP,
  
  CONSTRAINT mode_values CHECK (mode IN ('1v1', '2v2')),
  CONSTRAINT status_values CHECK (status IN ('active', 'completed', 'abandoned')),
  CONSTRAINT winner_team_range CHECK (winner_team IS NULL OR winner_team IN (1, 2))
);

CREATE INDEX idx_battles_status ON battles(status, started_at DESC);
CREATE INDEX idx_battles_ended ON battles(ended_at DESC) WHERE ended_at IS NOT NULL;
```


#### 2.1.9 Battle Participants Table

```sql
CREATE TABLE battle_participants (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  battle_id UUID NOT NULL REFERENCES battles(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id) ON DELETE SET NULL, -- Null if bot
  is_bot BOOLEAN DEFAULT FALSE,
  bot_difficulty VARCHAR(20), -- 'easy', 'medium', 'hard'
  team INTEGER, -- 1 or 2 (for 2v2), null for 1v1
  answers JSONB, -- Array of {questionId, answer, timeMs, correct}
  score INTEGER DEFAULT 0,
  xp_earned INTEGER DEFAULT 0,
  joined_at TIMESTAMP DEFAULT NOW(),
  
  CONSTRAINT bot_difficulty_values CHECK (bot_difficulty IS NULL OR bot_difficulty IN ('easy', 'medium', 'hard')),
  CONSTRAINT team_range CHECK (team IS NULL OR team IN (1, 2)),
  CONSTRAINT score_positive CHECK (score >= 0)
);

CREATE INDEX idx_battle_participants_battle ON battle_participants(battle_id);
CREATE INDEX idx_battle_participants_user ON battle_participants(user_id) WHERE user_id IS NOT NULL;
CREATE INDEX idx_battle_participants_user_recent ON battle_participants(user_id, joined_at DESC) 
  WHERE user_id IS NOT NULL; -- For battle history
```

#### 2.1.10 Friendships Table

```sql
CREATE TABLE friendships (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  requester_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  addressee_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  status VARCHAR(20) DEFAULT 'pending', -- 'pending', 'accepted', 'declined', 'blocked'
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  
  CONSTRAINT no_self_friend CHECK (requester_id != addressee_id),
  CONSTRAINT status_values CHECK (status IN ('pending', 'accepted', 'declined', 'blocked')),
  UNIQUE(requester_id, addressee_id)
);

CREATE INDEX idx_friendships_requester ON friendships(requester_id, status);
CREATE INDEX idx_friendships_addressee ON friendships(addressee_id, status);
CREATE INDEX idx_friendships_accepted ON friendships(requester_id, addressee_id) 
  WHERE status = 'accepted'; -- For friend lookups
```

#### 2.1.11 Challenges Table

```sql
CREATE TABLE challenges (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  challenger_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  challenged_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  battle_id UUID REFERENCES battles(id) ON DELETE SET NULL,
  status VARCHAR(20) DEFAULT 'pending', -- 'pending', 'accepted', 'declined', 'expired'
  expires_at TIMESTAMP DEFAULT (NOW() + INTERVAL '5 minutes'),
  created_at TIMESTAMP DEFAULT NOW(),
  
  CONSTRAINT status_values CHECK (status IN ('pending', 'accepted', 'declined', 'expired'))
);

CREATE INDEX idx_challenges_challenged ON challenges(challenged_id, status, expires_at);
CREATE INDEX idx_challenges_expired ON challenges(expires_at) WHERE status = 'pending'; -- For cleanup job
```

#### 2.1.12 Badges Table

```sql
CREATE TABLE badges (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(100) NOT NULL UNIQUE,
  description TEXT NOT NULL,
  icon VARCHAR(50) NOT NULL,
  criteria JSONB NOT NULL, -- {type: 'streak', value: 7}
  order_index INTEGER NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_badges_order ON badges(order_index);
```


#### 2.1.13 User Badges Table

```sql
CREATE TABLE user_badges (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  badge_id UUID NOT NULL REFERENCES badges(id) ON DELETE CASCADE,
  earned_at TIMESTAMP DEFAULT NOW(),
  
  UNIQUE(user_id, badge_id)
);

CREATE INDEX idx_user_badges_user ON user_badges(user_id, earned_at DESC);
```

#### 2.1.14 News Articles Table

```sql
CREATE TABLE news_articles (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title VARCHAR(300) NOT NULL,
  url VARCHAR(500) NOT NULL UNIQUE,
  source VARCHAR(100) NOT NULL, -- 'hackernews', 'devto', etc.
  published_at TIMESTAMP NOT NULL,
  related_topics TEXT[], -- For linking to lessons
  fetched_at TIMESTAMP DEFAULT NOW(),
  
  CONSTRAINT url_format CHECK (url ~ '^https?://')
);

CREATE INDEX idx_news_articles_published ON news_articles(published_at DESC);
CREATE INDEX idx_news_articles_topics ON news_articles USING GIN(related_topics);
```

#### 2.1.15 Activity Feed Table

```sql
CREATE TABLE activity_feed (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  activity_type VARCHAR(50) NOT NULL, -- 'battle_win', 'level_up', 'badge_earned'
  activity_data JSONB NOT NULL, -- Flexible data per activity type
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_activity_feed_user ON activity_feed(user_id, created_at DESC);
CREATE INDEX idx_activity_feed_recent ON activity_feed(created_at DESC) 
  WHERE created_at > NOW() - INTERVAL '24 hours'; -- For friend feed queries
```

> ⚠️ **Critical:** Run `CREATE EXTENSION IF NOT EXISTS "uuid-ossp";` before creating tables if using PostgreSQL < 13

### 2.2 Redis Data Structures

#### 2.2.1 Leaderboards (Sorted Sets)

```javascript
// Global leaderboard
ZADD leaderboard:global {xp} {userId}
ZREVRANGE leaderboard:global 0 99 WITHSCORES // Top 100
ZREVRANK leaderboard:global {userId} // User's rank

// Weekly leaderboard (auto-expires)
ZADD leaderboard:weekly:{weekNumber} {xp} {userId}
EXPIRE leaderboard:weekly:{weekNumber} 604800 // 7 days

// Friends leaderboard (computed on-demand, cached 5 min)
ZADD leaderboard:friends:{userId} {xp} {friendId}
EXPIRE leaderboard:friends:{userId} 300
```

#### 2.2.2 Online Users (Sets)

```javascript
// Track online users
SADD online:users {userId}
EXPIRE online:users:{userId} 60 // Heartbeat every 30s

// Check if user online
SISMEMBER online:users {userId}

// Get all online friends
SINTER online:users friends:{userId}
```


#### 2.2.3 Battle Queues (Lists)

```javascript
// Matchmaking queues by skill tier
LPUSH queue:1v1:tier1 {userId}:{timestamp}
LPUSH queue:1v1:tier2 {userId}:{timestamp}
LPUSH queue:2v2:tier1 {teamId}:{timestamp}

// Pop for matching (FIFO)
RPOP queue:1v1:tier1

// Queue length monitoring
LLEN queue:1v1:tier1

// Remove user from queue (if they cancel)
LREM queue:1v1:tier1 0 {userId}:{timestamp}
```

#### 2.2.4 Session Cache (Hashes)

```javascript
// User session data
HSET session:{sessionId} userId {userId}
HSET session:{sessionId} createdAt {timestamp}
HSET session:{sessionId} lastActive {timestamp}
EXPIRE session:{sessionId} 604800 // 7 days

// Battle room state (temporary)
HSET battle:{battleId} status "active"
HSET battle:{battleId} currentQuestion 2
HSET battle:{battleId} participants {JSON}
EXPIRE battle:{battleId} 600 // 10 minutes
```

#### 2.2.5 Rate Limiting (Strings)

```javascript
// General API rate limit
INCR ratelimit:{userId}:{minute}
EXPIRE ratelimit:{userId}:{minute} 60
GET ratelimit:{userId}:{minute} // Check if > 100

// Battle-specific rate limit
INCR ratelimit:battle:{userId}:{minute}
EXPIRE ratelimit:battle:{userId}:{minute} 60
GET ratelimit:battle:{userId}:{minute} // Check if > 10
```

### 2.3 JSON Schemas

#### 2.3.1 Lesson Content Structure

```json
{
  "version": "1.0",
  "sections": [
    {
      "type": "text",
      "content": "Arrays are fundamental data structures..."
    },
    {
      "type": "code",
      "language": "javascript",
      "code": "const arr = [1, 2, 3];",
      "caption": "Creating an array"
    },
    {
      "type": "callout",
      "style": "info",
      "content": "Arrays in JavaScript are zero-indexed"
    },
    {
      "type": "quiz",
      "questions": [
        {
          "id": "uuid-here",
          "question": "What is the time complexity of array access?",
          "options": ["O(1)", "O(n)", "O(log n)", "O(n²)"],
          "correctAnswer": 0,
          "explanation": "Array access is constant time because..."
        }
      ]
    }
  ],
  "metadata": {
    "estimatedMinutes": 7,
    "prerequisites": ["intro-to-programming"],
    "nextLesson": "array-methods"
  }
}
```


#### 2.3.2 Battle Participant Answer Structure

```json
{
  "answers": [
    {
      "questionId": "uuid-1",
      "selectedAnswer": 2,
      "timeMs": 4500,
      "correct": true,
      "timestamp": "2026-02-15T10:30:45Z"
    },
    {
      "questionId": "uuid-2",
      "selectedAnswer": 1,
      "timeMs": 8200,
      "correct": false,
      "timestamp": "2026-02-15T10:31:15Z"
    }
  ],
  "finalScore": 850,
  "accuracy": 0.6,
  "averageTimeMs": 6350
}
```

### 2.4 Business Logic Models

#### 2.4.1 XP and Leveling Formula

```javascript
// XP required for level N
function xpForLevel(level) {
  return level * 1000;
}

// Total XP required to reach level N
function totalXpForLevel(level) {
  return (level * (level - 1) * 1000) / 2;
}

// Calculate level from XP
function calculateLevel(xp) {
  // Solve: xp = (level * (level - 1) * 1000) / 2
  // Using quadratic formula
  const level = Math.floor((1 + Math.sqrt(1 + 8 * xp / 1000)) / 2);
  return Math.max(1, Math.min(level, 50)); // Clamp to 1-50
}

// XP rewards
const XP_REWARDS = {
  LESSON_COMPLETE: 50,
  LESSON_PERFECT: 100, // All quiz questions correct
  BATTLE_WIN: 100,
  BATTLE_LOSS: 50,
  DAILY_STREAK: 25, // Bonus per day
  REVIEW_CORRECT: 10
};
```

#### 2.4.2 Spaced Repetition Logic

```javascript
// Fixed interval system (simplified SM-2)
const INTERVALS = {
  FIRST_REVIEW: 1,    // 1 day
  SECOND_REVIEW: 3,   // 3 days
  THIRD_REVIEW: 7     // 7 days
};

function getNextReviewDate(timesReviewed, lastCorrect) {
  if (!lastCorrect) {
    // Reset to first interval if answered incorrectly
    return addDays(new Date(), INTERVALS.FIRST_REVIEW);
  }
  
  switch(timesReviewed) {
    case 0:
      return addDays(new Date(), INTERVALS.FIRST_REVIEW);
    case 1:
      return addDays(new Date(), INTERVALS.SECOND_REVIEW);
    case 2:
    default:
      return addDays(new Date(), INTERVALS.THIRD_REVIEW);
  }
}

// After 3 correct reviews, remove from queue
function shouldRemoveFromQueue(timesReviewed, timesCorrect) {
  return timesReviewed >= 3 && timesCorrect >= 3;
}
```

#### 2.4.3 Battle Scoring Algorithm

```javascript
function calculateBattleScore(answers) {
  let score = 0;
  
  answers.forEach(answer => {
    if (answer.correct) {
      // Base points for correct answer
      score += 100;
      
      // Speed bonus (max 50 points)
      const speedBonus = Math.max(0, 50 - Math.floor(answer.timeMs / 600));
      score += speedBonus;
    }
  });
  
  return score;
}

// Determine winner in 1v1
function determineWinner(participant1, participant2) {
  if (participant1.score > participant2.score) return participant1.id;
  if (participant2.score > participant1.score) return participant2.id;
  
  // Tiebreaker: faster average time
  const avg1 = participant1.answers.reduce((sum, a) => sum + a.timeMs, 0) / participant1.answers.length;
  const avg2 = participant2.answers.reduce((sum, a) => sum + a.timeMs, 0) / participant2.answers.length;
  
  return avg1 < avg2 ? participant1.id : participant2.id;
}
```


---

## 3. API Specification

### 3.1 RESTful Endpoints

#### 3.1.1 Authentication

```
POST   /api/v1/auth/register
POST   /api/v1/auth/login
POST   /api/v1/auth/refresh
POST   /api/v1/auth/logout
GET    /api/v1/auth/oauth/:provider
GET    /api/v1/auth/oauth/:provider/callback
```

**Example: Register**

Request:
```json
POST /api/v1/auth/register
{
  "username": "coder123",
  "email": "user@example.com",
  "password": "SecurePass123!"
}
```

Response (201):
```json
{
  "user": {
    "id": "uuid-here",
    "username": "coder123",
    "email": "user@example.com"
  },
  "tokens": {
    "accessToken": "eyJhbGc...",
    "refreshToken": "eyJhbGc...",
    "expiresIn": 604800
  }
}
```

#### 3.1.2 Profile

```
GET    /api/v1/profile
GET    /api/v1/profile/:userId
PATCH  /api/v1/profile
GET    /api/v1/profile/stats
GET    /api/v1/profile/badges
```

**Example: Get Profile**

Request:
```
GET /api/v1/profile/uuid-123
Authorization: Bearer eyJhbGc...
```

Response (200):
```json
{
  "user": {
    "id": "uuid-123",
    "username": "coder123",
    "avatar": "avatar_5"
  },
  "stats": {
    "xp": 5400,
    "level": 6,
    "currentStreak": 12,
    "longestStreak": 18,
    "battlesPlayed": 47,
    "battlesWon": 29,
    "winRate": 0.617
  },
  "badges": [
    {
      "id": "badge-1",
      "name": "Streak Master",
      "icon": "fire",
      "earnedAt": "2026-02-10T08:00:00Z"
    }
  ]
}
```

#### 3.1.3 Campaign

```
GET    /api/v1/tracks
GET    /api/v1/tracks/:trackId
GET    /api/v1/tracks/:trackId/lessons
GET    /api/v1/lessons/:lessonId
POST   /api/v1/lessons/:lessonId/complete
GET    /api/v1/progress
GET    /api/v1/reviews/due
POST   /api/v1/reviews/:questionId/answer
```

**Example: Complete Lesson**

Request:
```json
POST /api/v1/lessons/lesson-uuid/complete
Authorization: Bearer eyJhbGc...
{
  "answers": [
    {"questionId": "q1", "answer": 0, "timeMs": 5000},
    {"questionId": "q2", "answer": 2, "timeMs": 7500}
  ],
  "timeSpentSeconds": 420
}
```

Response (200):
```json
{
  "success": true,
  "score": 100,
  "xpEarned": 100,
  "newLevel": 6,
  "leveledUp": false,
  "incorrectQuestions": [],
  "nextLesson": {
    "id": "next-lesson-uuid",
    "title": "Array Methods"
  }
}
```


#### 3.1.4 Battles

```
POST   /api/v1/battles/queue
DELETE /api/v1/battles/queue
GET    /api/v1/battles/:battleId
GET    /api/v1/battles/history
POST   /api/v1/battles/:battleId/forfeit
```

**Example: Join Battle Queue**

Request:
```json
POST /api/v1/battles/queue
Authorization: Bearer eyJhbGc...
{
  "mode": "1v1",
  "difficulty": "medium"
}
```

Response (200):
```json
{
  "queueId": "queue-uuid",
  "position": 3,
  "estimatedWaitSeconds": 15,
  "status": "queued"
}
```

WebSocket event when matched:
```json
{
  "event": "battle.matched",
  "data": {
    "battleId": "battle-uuid",
    "opponent": {
      "id": "opponent-uuid",
      "username": "rival99",
      "level": 7
    },
    "questions": [
      {
        "id": "q1",
        "question": "What is the time complexity of binary search?",
        "options": ["O(1)", "O(log n)", "O(n)", "O(n²)"]
      }
    ]
  }
}
```

#### 3.1.5 Social

```
GET    /api/v1/friends
POST   /api/v1/friends/request
POST   /api/v1/friends/:friendshipId/accept
POST   /api/v1/friends/:friendshipId/decline
DELETE /api/v1/friends/:friendshipId
GET    /api/v1/friends/requests
GET    /api/v1/friends/search?q=username
POST   /api/v1/challenges
POST   /api/v1/challenges/:challengeId/accept
POST   /api/v1/challenges/:challengeId/decline
GET    /api/v1/activity/feed
```

**Example: Send Friend Request**

Request:
```json
POST /api/v1/friends/request
Authorization: Bearer eyJhbGc...
{
  "username": "rival99"
}
```

Response (201):
```json
{
  "friendship": {
    "id": "friendship-uuid",
    "requester": {
      "id": "your-uuid",
      "username": "coder123"
    },
    "addressee": {
      "id": "rival-uuid",
      "username": "rival99"
    },
    "status": "pending",
    "createdAt": "2026-02-15T10:30:00Z"
  }
}
```

#### 3.1.6 Leaderboards

```
GET    /api/v1/leaderboards/global?page=1&limit=100
GET    /api/v1/leaderboards/weekly
GET    /api/v1/leaderboards/friends
GET    /api/v1/leaderboards/rank
```

**Example: Global Leaderboard**

Request:
```
GET /api/v1/leaderboards/global?page=1&limit=50
Authorization: Bearer eyJhbGc...
```

Response (200):
```json
{
  "leaderboard": [
    {
      "rank": 1,
      "user": {
        "id": "top-user-uuid",
        "username": "codeMaster",
        "avatar": "avatar_10",
        "level": 42
      },
      "xp": 175000
    }
  ],
  "currentUser": {
    "rank": 247,
    "xp": 5400
  },
  "pagination": {
    "page": 1,
    "limit": 50,
    "total": 1523
  }
}
```


#### 3.1.7 News Feed

```
GET    /api/v1/news/feed?page=1&limit=10
GET    /api/v1/news/:articleId/related-lessons
```

**Example: News Feed**

Response (200):
```json
{
  "articles": [
    {
      "id": "article-uuid",
      "title": "React 19 Released with New Features",
      "url": "https://react.dev/blog/2026/react-19",
      "source": "React Blog",
      "publishedAt": "2026-02-14T09:00:00Z",
      "relatedTopics": ["react", "frontend", "javascript"],
      "relatedLessons": [
        {
          "id": "lesson-uuid",
          "title": "Introduction to React Hooks",
          "trackName": "Web Development"
        }
      ]
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 156
  }
}
```

#### 3.1.8 Admin (MVP - Basic)

```
POST   /api/v1/admin/lessons
PATCH  /api/v1/admin/lessons/:lessonId
DELETE /api/v1/admin/lessons/:lessonId
POST   /api/v1/admin/questions
POST   /api/v1/admin/badges
GET    /api/v1/admin/stats
```

### 3.2 WebSocket Specification

#### 3.2.1 Connection & Authentication

```javascript
// Client connects with JWT
const socket = io('wss://api.example.com', {
  auth: {
    token: 'eyJhbGc...'
  },
  transports: ['websocket', 'polling']
});

// Server validates and joins user to personal room
socket.on('connect', () => {
  console.log('Connected:', socket.id);
});
```

#### 3.2.2 Battle Namespace (`/battles`)

**Client → Server Events:**

```javascript
// Join battle room
socket.emit('battle:join', {
  battleId: 'battle-uuid'
});

// Submit answer
socket.emit('battle:answer', {
  battleId: 'battle-uuid',
  questionId: 'q1',
  answer: 2,
  timeMs: 5400
});

// Heartbeat (every 10s)
socket.emit('battle:heartbeat', {
  battleId: 'battle-uuid'
});
```

**Server → Client Events:**

```javascript
// Battle started
socket.on('battle:started', (data) => {
  // data: { battleId, participants, questions, startTime }
});

// Opponent answered (no answer revealed)
socket.on('battle:opponent_answered', (data) => {
  // data: { participantId, questionIndex }
});

// Real-time score update
socket.on('battle:score_update', (data) => {
  // data: { scores: [{participantId, score}] }
});

// Battle ended
socket.on('battle:ended', (data) => {
  // data: { winnerId, finalScores, answers, xpEarned }
});

// Opponent disconnected
socket.on('battle:opponent_disconnected', (data) => {
  // data: { participantId, timeoutSeconds: 30 }
});
```


#### 3.2.3 Social Namespace (`/social`)

**Server → Client Events:**

```javascript
// Friend request received
socket.on('social:friend_request', (data) => {
  // data: { friendshipId, requester: {id, username, avatar} }
});

// Friend request accepted
socket.on('social:friend_accepted', (data) => {
  // data: { friendshipId, friend: {id, username, avatar} }
});

// Challenge received
socket.on('social:challenge_received', (data) => {
  // data: { challengeId, challenger: {id, username, level}, expiresAt }
});

// Friend came online
socket.on('social:friend_online', (data) => {
  // data: { userId, username }
});

// Friend went offline
socket.on('social:friend_offline', (data) => {
  // data: { userId }
});
```

### 3.3 Error Response Format

All API errors follow this structure:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Username must be between 3 and 30 characters",
    "field": "username",
    "statusCode": 400
  }
}
```

**Error Codes:**
- `VALIDATION_ERROR` (400)
- `UNAUTHORIZED` (401)
- `FORBIDDEN` (403)
- `NOT_FOUND` (404)
- `RATE_LIMIT_EXCEEDED` (429)
- `INTERNAL_ERROR` (500)
- `SERVICE_UNAVAILABLE` (503)

---

## 4. Real-Time Matchmaking System

### 4.1 Matchmaking Algorithm

```javascript
// Runs every 5 seconds via cron job
async function processMatchmakingQueues() {
  const modes = ['1v1', '2v2'];
  const tiers = ['tier1', 'tier2', 'tier3']; // Based on level ranges
  
  for (const mode of modes) {
    for (const tier of tiers) {
      const queueKey = `queue:${mode}:${tier}`;
      const queueLength = await redis.llen(queueKey);
      
      if (mode === '1v1' && queueLength >= 2) {
        await matchPlayers1v1(queueKey);
      } else if (mode === '2v2' && queueLength >= 4) {
        await matchPlayers2v2(queueKey);
      }
    }
  }
  
  // Inject bots for long-waiting players
  await injectBotsForWaitingPlayers();
}

async function matchPlayers1v1(queueKey) {
  // Pop two players (FIFO)
  const player1Data = await redis.rpop(queueKey);
  const player2Data = await redis.rpop(queueKey);
  
  if (!player1Data || !player2Data) return;
  
  const [userId1, timestamp1] = player1Data.split(':');
  const [userId2, timestamp2] = player2Data.split(':');
  
  // Create battle
  const battle = await createBattle({
    mode: '1v1',
    participants: [
      { userId: userId1, isBot: false },
      { userId: userId2, isBot: false }
    ]
  });
  
  // Notify both players via WebSocket
  io.to(userId1).emit('battle:matched', {
    battleId: battle.id,
    opponent: await getUserProfile(userId2)
  });
  
  io.to(userId2).emit('battle:matched', {
    battleId: battle.id,
    opponent: await getUserProfile(userId1)
  });
}

async function injectBotsForWaitingPlayers() {
  const modes = ['1v1'];
  const tiers = ['tier1', 'tier2', 'tier3'];
  const BOT_WAIT_THRESHOLD = 15; // seconds
  
  for (const mode of modes) {
    for (const tier of tiers) {
      const queueKey = `queue:${mode}:${tier}`;
      const players = await redis.lrange(queueKey, 0, -1);
      
      for (const playerData of players) {
        const [userId, timestamp] = playerData.split(':');
        const waitTime = (Date.now() - parseInt(timestamp)) / 1000;
        
        if (waitTime >= BOT_WAIT_THRESHOLD) {
          // Remove from queue
          await redis.lrem(queueKey, 0, playerData);
          
          // Match with bot
          const botDifficulty = selectBotDifficulty(tier);
          const battle = await createBattle({
            mode: '1v1',
            participants: [
              { userId, isBot: false },
              { isBot: true, botDifficulty }
            ]
          });
          
          io.to(userId).emit('battle:matched', {
            battleId: battle.id,
            opponent: {
              id: null,
              username: generateBotName(),
              level: calculateBotLevel(botDifficulty),
              isBot: true
            }
          });
          
          // Start bot simulation
          startBotSimulation(battle.id, botDifficulty);
        }
      }
    }
  }
}
```


### 4.2 Bot Selection Strategy

```javascript
// Map tier to bot difficulty
function selectBotDifficulty(tier) {
  const mapping = {
    'tier1': 'easy',    // Levels 1-15
    'tier2': 'medium',  // Levels 16-35
    'tier3': 'hard'     // Levels 36-50
  };
  return mapping[tier] || 'medium';
}

// Bot accuracy by difficulty
const BOT_ACCURACY = {
  'easy': 0.60,    // 60% correct answers
  'medium': 0.75,  // 75% correct answers
  'hard': 0.90     // 90% correct answers
};

// Bot response time ranges (milliseconds)
const BOT_RESPONSE_TIME = {
  'easy': { min: 5000, max: 12000 },   // 5-12 seconds
  'medium': { min: 3000, max: 8000 },  // 3-8 seconds
  'hard': { min: 2000, max: 5000 }     // 2-5 seconds
};

async function startBotSimulation(battleId, difficulty) {
  const battle = await getBattle(battleId);
  const accuracy = BOT_ACCURACY[difficulty];
  const timeRange = BOT_RESPONSE_TIME[difficulty];
  
  for (let i = 0; i < battle.questions.length; i++) {
    const question = battle.questions[i];
    
    // Simulate thinking time
    const thinkTime = randomInt(timeRange.min, timeRange.max);
    await sleep(thinkTime);
    
    // Determine if bot answers correctly
    const isCorrect = Math.random() < accuracy;
    const answer = isCorrect 
      ? question.correctAnswer 
      : randomWrongAnswer(question.correctAnswer, 4);
    
    // Submit bot answer
    await submitBattleAnswer({
      battleId,
      participantId: battle.botParticipantId,
      questionId: question.id,
      answer,
      timeMs: thinkTime
    });
    
    // Emit to human opponent
    io.to(battle.humanUserId).emit('battle:opponent_answered', {
      questionIndex: i
    });
  }
}

function randomWrongAnswer(correctAnswer, totalOptions) {
  const wrongOptions = Array.from({length: totalOptions}, (_, i) => i)
    .filter(i => i !== correctAnswer);
  return wrongOptions[Math.floor(Math.random() * wrongOptions.length)];
}

// Bot name generation
const BOT_NAMES = [
  'CodeBot', 'AlgoMaster', 'ByteWarrior', 'SyntaxNinja', 
  'DebugDemon', 'LoopLegend', 'ArrayAce', 'StackSage'
];

function generateBotName() {
  const name = BOT_NAMES[Math.floor(Math.random() * BOT_NAMES.length)];
  const number = Math.floor(Math.random() * 999);
  return `${name}${number}`;
}

function calculateBotLevel(difficulty) {
  const ranges = {
    'easy': [5, 15],
    'medium': [20, 30],
    'hard': [35, 45]
  };
  const [min, max] = ranges[difficulty];
  return randomInt(min, max);
}
```

### 4.3 Battle State Synchronization

> ⚠️ **Critical:** Battle state must be consistent between WebSocket and HTTP fallback

```javascript
// Battle state stored in both Redis (fast) and PostgreSQL (persistent)
class BattleStateManager {
  async updateBattleState(battleId, updates) {
    // Update Redis (immediate)
    await redis.hmset(`battle:${battleId}`, updates);
    
    // Queue PostgreSQL update (async)
    await battleUpdateQueue.add({
      battleId,
      updates,
      timestamp: Date.now()
    });
  }
  
  async getBattleState(battleId) {
    // Try Redis first
    const cached = await redis.hgetall(`battle:${battleId}`);
    if (cached && Object.keys(cached).length > 0) {
      return cached;
    }
    
    // Fallback to PostgreSQL
    const battle = await db.battles.findUnique({
      where: { id: battleId },
      include: { participants: true }
    });
    
    // Repopulate Redis
    if (battle) {
      await redis.hmset(`battle:${battleId}`, battle);
      await redis.expire(`battle:${battleId}`, 600);
    }
    
    return battle;
  }
  
  // HTTP fallback endpoint for WebSocket failures
  async handleHttpAnswer(req, res) {
    const { battleId, questionId, answer, timeMs } = req.body;
    
    // Process answer (same logic as WebSocket)
    const result = await this.submitAnswer({
      battleId,
      userId: req.user.id,
      questionId,
      answer,
      timeMs
    });
    
    // Return current battle state
    const state = await this.getBattleState(battleId);
    res.json({ success: true, state });
  }
}
```


---

## 5. Frontend Architecture

### 5.1 React Native Project Structure

```
/src
  /components
    /common
      Button.tsx
      Card.tsx
      Avatar.tsx
      ProgressBar.tsx
      Badge.tsx
    /campaign
      LessonCard.tsx
      QuizQuestion.tsx
      ReviewQueue.tsx
    /battle
      BattleArena.tsx
      QuestionTimer.tsx
      ScoreDisplay.tsx
      OpponentCard.tsx
    /social
      FriendList.tsx
      FriendRequest.tsx
      ActivityFeedItem.tsx
    /leaderboard
      LeaderboardRow.tsx
      RankBadge.tsx
  
  /screens
    /auth
      LoginScreen.tsx
      RegisterScreen.tsx
      OnboardingScreen.tsx
    /campaign
      HomeScreen.tsx
      TrackListScreen.tsx
      LessonScreen.tsx
      ReviewScreen.tsx
    /battle
      BattleQueueScreen.tsx
      BattleScreen.tsx
      BattleResultsScreen.tsx
    /social
      FriendsScreen.tsx
      ProfileScreen.tsx
      LeaderboardScreen.tsx
    /news
      NewsFeedScreen.tsx
  
  /services
    api.ts              // Axios instance with interceptors
    socket.ts           // Socket.io client wrapper
    auth.ts             // Auth helpers (token management)
    notifications.ts    // Push notification setup
  
  /store
    /slices
      authSlice.ts
      profileSlice.ts
      campaignSlice.ts
      battleSlice.ts
      socialSlice.ts
      leaderboardSlice.ts
    store.ts            // Redux store configuration
  
  /hooks
    useAuth.ts
    useBattle.ts
    useSocket.ts
    useAnimation.ts
  
  /utils
    constants.ts
    validators.ts
    formatters.ts
  
  /types
    api.types.ts
    battle.types.ts
    user.types.ts
  
  /assets
    /images
    /animations        // Lottie files
    /fonts
  
  App.tsx
  navigation.tsx
```

### 5.2 State Management Strategy

**Redux Slices (Global State):**
- `authSlice`: User authentication, tokens, session
- `profileSlice`: User profile, XP, level, badges
- `campaignSlice`: Track progress, lesson completion
- `battleSlice`: Active battle state, queue status
- `socialSlice`: Friends list, online status
- `leaderboardSlice`: Cached leaderboard data

**Local useState (Component State):**
- Form inputs (login, registration)
- UI toggles (modals, dropdowns)
- Animation states
- Temporary quiz answers before submission
- Timer countdowns

**Rationale:** Redux for data that needs to be shared across screens or persisted. Local state for ephemeral UI concerns.


### 5.3 Animation Specifications

**Duolingo-Style Animations:**

```typescript
// Confetti on lesson complete
import LottieView from 'lottie-react-native';

function LessonCompleteAnimation() {
  return (
    <LottieView
      source={require('./assets/animations/confetti.json')}
      autoPlay
      loop={false}
      style={{ width: '100%', height: 300 }}
      onAnimationFinish={() => {
        // Navigate to next screen
      }}
    />
  );
}

// Shake animation on wrong answer
import { Animated } from 'react-native';

function useShakeAnimation() {
  const shakeAnim = useRef(new Animated.Value(0)).current;
  
  const shake = () => {
    Animated.sequence([
      Animated.timing(shakeAnim, { toValue: 10, duration: 50, useNativeDriver: true }),
      Animated.timing(shakeAnim, { toValue: -10, duration: 50, useNativeDriver: true }),
      Animated.timing(shakeAnim, { toValue: 10, duration: 50, useNativeDriver: true }),
      Animated.timing(shakeAnim, { toValue: 0, duration: 50, useNativeDriver: true })
    ]).start();
  };
  
  return { shakeAnim, shake };
}

// Count-up XP gain animation
function XPCountUp({ from, to, duration = 1000 }) {
  const [displayValue, setDisplayValue] = useState(from);
  
  useEffect(() => {
    const startTime = Date.now();
    const timer = setInterval(() => {
      const elapsed = Date.now() - startTime;
      const progress = Math.min(elapsed / duration, 1);
      const current = Math.floor(from + (to - from) * progress);
      setDisplayValue(current);
      
      if (progress === 1) clearInterval(timer);
    }, 16); // ~60fps
    
    return () => clearInterval(timer);
  }, [from, to, duration]);
  
  return <Text style={styles.xpText}>+{displayValue} XP</Text>;
}

// Level up animation
function LevelUpAnimation({ newLevel }) {
  const scaleAnim = useRef(new Animated.Value(0)).current;
  const fadeAnim = useRef(new Animated.Value(0)).current;
  
  useEffect(() => {
    Animated.parallel([
      Animated.spring(scaleAnim, {
        toValue: 1,
        friction: 4,
        useNativeDriver: true
      }),
      Animated.timing(fadeAnim, {
        toValue: 1,
        duration: 300,
        useNativeDriver: true
      })
    ]).start();
  }, []);
  
  return (
    <Animated.View style={{
      transform: [{ scale: scaleAnim }],
      opacity: fadeAnim
    }}>
      <Text style={styles.levelUpText}>Level {newLevel}!</Text>
      <LottieView source={require('./assets/animations/level-up.json')} />
    </Animated.View>
  );
}
```

### 5.4 WebSocket Integration

```typescript
// services/socket.ts
import io, { Socket } from 'socket.io-client';
import { store } from '../store/store';
import { battleActions } from '../store/slices/battleSlice';

class SocketService {
  private socket: Socket | null = null;
  
  connect(token: string) {
    this.socket = io(process.env.API_URL, {
      auth: { token },
      transports: ['websocket', 'polling']
    });
    
    this.setupListeners();
  }
  
  private setupListeners() {
    if (!this.socket) return;
    
    // Battle events
    this.socket.on('battle:matched', (data) => {
      store.dispatch(battleActions.setMatchedBattle(data));
    });
    
    this.socket.on('battle:started', (data) => {
      store.dispatch(battleActions.startBattle(data));
    });
    
    this.socket.on('battle:opponent_answered', (data) => {
      store.dispatch(battleActions.opponentAnswered(data));
    });
    
    this.socket.on('battle:ended', (data) => {
      store.dispatch(battleActions.endBattle(data));
    });
    
    // Social events
    this.socket.on('social:friend_request', (data) => {
      // Show notification
      showNotification('Friend Request', `${data.requester.username} wants to be friends`);
    });
    
    // Connection events
    this.socket.on('connect', () => {
      console.log('Socket connected');
    });
    
    this.socket.on('disconnect', () => {
      console.log('Socket disconnected');
      // Attempt reconnection
    });
  }
  
  joinBattleRoom(battleId: string) {
    this.socket?.emit('battle:join', { battleId });
  }
  
  submitAnswer(battleId: string, questionId: string, answer: number, timeMs: number) {
    this.socket?.emit('battle:answer', {
      battleId,
      questionId,
      answer,
      timeMs
    });
  }
  
  disconnect() {
    this.socket?.disconnect();
    this.socket = null;
  }
}

export default new SocketService();
```


---

## 6. Design System

### 6.1 Color Palette

```typescript
export const colors = {
  // Primary (Duolingo-inspired blue)
  primary: '#1CB0F6',
  primaryDark: '#1899D6',
  primaryLight: '#4FC3F7',
  
  // Success (green)
  success: '#58CC02',
  successDark: '#4CAF00',
  successLight: '#7ED321',
  
  // Error (red)
  error: '#FF4B4B',
  errorDark: '#E53935',
  errorLight: '#FF6B6B',
  
  // Accent (yellow/gold)
  accent: '#FFC800',
  accentDark: '#FFB300',
  accentLight: '#FFD54F',
  
  // Neutrals
  background: '#FFFFFF',
  backgroundSecondary: '#F7F7F7',
  surface: '#FFFFFF',
  border: '#E5E5E5',
  
  // Text
  textPrimary: '#3C3C3C',
  textSecondary: '#777777',
  textDisabled: '#AFAFAF',
  textInverse: '#FFFFFF',
  
  // Battle-specific
  battleBlue: '#1CB0F6',
  battleRed: '#FF4B4B',
  
  // XP/Level
  xpGold: '#FFC800',
  levelPurple: '#CE82FF'
};
```

### 6.2 Typography

```typescript
// Font families
export const fonts = {
  primary: 'Nunito',      // Headings, buttons
  secondary: 'Poppins',   // Body text
  mono: 'FiraCode'        // Code snippets
};

// Font sizes (using 8px base scale)
export const fontSizes = {
  xs: 12,
  sm: 14,
  base: 16,
  lg: 18,
  xl: 20,
  '2xl': 24,
  '3xl': 30,
  '4xl': 36
};

// Font weights
export const fontWeights = {
  regular: '400',
  medium: '600',
  bold: '700',
  extrabold: '800'
};

// Line heights
export const lineHeights = {
  tight: 1.2,
  normal: 1.5,
  relaxed: 1.75
};
```

### 6.3 Spacing System

```typescript
// 24px vertical rhythm
export const spacing = {
  xs: 4,
  sm: 8,
  md: 16,
  lg: 24,    // Base vertical rhythm
  xl: 32,
  '2xl': 48,
  '3xl': 64
};

// Component-specific spacing
export const componentSpacing = {
  cardPadding: 16,
  screenPadding: 24,
  sectionGap: 24,
  itemGap: 12,
  buttonHeight: 48,
  inputHeight: 48
};
```


### 6.4 Screen Wireframes (ASCII)

#### Home Screen

```
┌─────────────────────────────────────┐
│  ☰  CodeBattle      🔔  👤          │ Header
├─────────────────────────────────────┤
│                                     │
│  ┌───────────────────────────────┐ │
│  │  👋 Welcome back, coder123!   │ │
│  │  Level 6  ████████░░  5400 XP │ │
│  │  🔥 12 day streak              │ │
│  └───────────────────────────────┘ │ Profile Card
│                                     │
│  Continue Learning                  │
│  ┌───────────────────────────────┐ │
│  │  📚 Arrays & Strings          │ │
│  │  Lesson 5 of 12               │ │
│  │  ████████████░░░░  67%        │ │
│  └───────────────────────────────┘ │ Current Track
│                                     │
│  ┌─────────────┐  ┌─────────────┐ │
│  │  ⚔️ Battle  │  │  📖 Review  │ │
│  │  Queue Now  │  │  5 Due      │ │
│  └─────────────┘  └─────────────┘ │ Quick Actions
│                                     │
│  Daily Challenge                    │
│  ┌───────────────────────────────┐ │
│  │  Win 3 battles today          │ │
│  │  Progress: 1/3  🏆            │ │
│  └───────────────────────────────┘ │
│                                     │
│  Friends Activity                   │
│  • rival99 reached Level 10        │
│  • alice_codes won a battle         │
│                                     │
└─────────────────────────────────────┘
│  🏠  ⚔️  👥  📰  👤              │ Bottom Nav
└─────────────────────────────────────┘
```

#### Battle Arena Screen

```
┌─────────────────────────────────────┐
│  ← Battle                           │ Header
├─────────────────────────────────────┤
│                                     │
│  ┌──────────┐        ┌──────────┐  │
│  │ coder123 │        │ rival99  │  │
│  │ Level 6  │        │ Level 7  │  │
│  │ 450 pts  │        │ 520 pts  │  │
│  └──────────┘        └──────────┘  │ Players
│                                     │
│  Question 3 of 5          ⏱️ 0:24  │ Progress
│                                     │
│  ┌───────────────────────────────┐ │
│  │                               │ │
│  │  What is the time complexity  │ │
│  │  of binary search?            │ │
│  │                               │ │
│  └───────────────────────────────┘ │ Question
│                                     │
│  ┌───────────────────────────────┐ │
│  │  A) O(1)                      │ │
│  ├───────────────────────────────┤ │
│  │  B) O(log n)                  │ │ ← Selected
│  ├───────────────────────────────┤ │
│  │  C) O(n)                      │ │
│  ├───────────────────────────────┤ │
│  │  D) O(n²)                     │ │
│  └───────────────────────────────┘ │ Options
│                                     │
│  ┌───────────────────────────────┐ │
│  │      Submit Answer            │ │
│  └───────────────────────────────┘ │ Submit Button
│                                     │
└─────────────────────────────────────┘
```

#### Profile Screen

```
┌─────────────────────────────────────┐
│  ← Profile                    ⚙️    │ Header
├─────────────────────────────────────┤
│                                     │
│         ┌─────────┐                 │
│         │  👤     │                 │
│         │ Avatar  │                 │
│         └─────────┘                 │
│                                     │
│         coder123                    │
│         Level 6                     │
│                                     │
│  ┌─────────────────────────────┐   │
│  │  5400 XP  │  🔥 12  │  47   │   │
│  │           │  Streak │ Battles│  │
│  └─────────────────────────────┘   │ Stats
│                                     │
│  Badges (8/10)                      │
│  ┌───┐ ┌───┐ ┌───┐ ┌───┐          │
│  │🏆 │ │🔥 │ │⚔️ │ │📚 │          │
│  └───┘ └───┘ └───┘ └───┘          │
│  ┌───┐ ┌───┐ ┌───┐ ┌───┐          │
│  │👥 │ │🎯 │ │💯 │ │🌟 │          │
│  └───┘ └───┘ └───┘ └───┘          │ Badges
│                                     │
│  Battle Record                      │
│  ┌─────────────────────────────┐   │
│  │  Wins: 29  │  Losses: 18    │   │
│  │  Win Rate: 61.7%            │   │
│  └─────────────────────────────┘   │
│                                     │
│  Recent Activity                    │
│  • Won battle vs rival99            │
│  • Completed "Array Methods"        │
│  • Earned "Streak Master" badge     │
│                                     │
└─────────────────────────────────────┘
│  🏠  ⚔️  👥  📰  👤              │ Bottom Nav
└─────────────────────────────────────┘
```


---

## 7. Security

### 7.1 Anti-Cheat Measures

#### 7.1.1 Tab Visibility Detection

```typescript
// Client-side detection
import { AppState } from 'react-native';

function useBattleAntiCheat(battleId: string) {
  const [tabSwitches, setTabSwitches] = useState(0);
  const appState = useRef(AppState.currentState);
  
  useEffect(() => {
    const subscription = AppState.addEventListener('change', nextAppState => {
      if (appState.current === 'active' && nextAppState.match(/inactive|background/)) {
        // User switched away
        const newCount = tabSwitches + 1;
        setTabSwitches(newCount);
        
        // Report to server
        api.post(`/battles/${battleId}/tab-switch`, { count: newCount });
        
        if (newCount === 1) {
          Alert.alert('Warning', 'Tab switching detected. One more will forfeit the battle.');
        } else if (newCount >= 2) {
          Alert.alert('Battle Forfeited', 'You switched tabs too many times.');
          // Auto-forfeit
          api.post(`/battles/${battleId}/forfeit`, { reason: 'tab_switch' });
        }
      }
      appState.current = nextAppState;
    });
    
    return () => subscription.remove();
  }, [tabSwitches, battleId]);
}

// Server-side logging
async function logTabSwitch(battleId: string, userId: string) {
  await db.battleEvents.create({
    data: {
      battleId,
      userId,
      eventType: 'tab_switch',
      timestamp: new Date()
    }
  });
  
  // Check if should auto-forfeit
  const switchCount = await db.battleEvents.count({
    where: {
      battleId,
      userId,
      eventType: 'tab_switch'
    }
  });
  
  if (switchCount >= 2) {
    await forfeitBattle(battleId, userId, 'tab_switch');
  }
}
```

#### 7.1.2 Answer Timing Analysis

```javascript
// Server-side validation
function validateAnswerTiming(answers) {
  const suspiciousAnswers = [];
  
  for (const answer of answers) {
    // Flag if too fast (< 2 seconds)
    if (answer.timeMs < 2000) {
      suspiciousAnswers.push({
        questionId: answer.questionId,
        reason: 'too_fast',
        timeMs: answer.timeMs
      });
    }
    
    // Flag if consistently fast and correct (possible bot)
    if (answer.timeMs < 3000 && answer.correct) {
      suspiciousAnswers.push({
        questionId: answer.questionId,
        reason: 'suspiciously_fast_correct',
        timeMs: answer.timeMs
      });
    }
  }
  
  // If >50% of answers are suspicious, flag for review
  if (suspiciousAnswers.length > answers.length * 0.5) {
    await flagUserForReview(userId, 'suspicious_timing', suspiciousAnswers);
  }
  
  return suspiciousAnswers;
}
```

#### 7.1.3 Server-Side Answer Validation

```javascript
// CRITICAL: Never trust client-submitted correctness
async function submitBattleAnswer(battleId, userId, questionId, answer, timeMs) {
  // Fetch correct answer from database
  const question = await db.quizQuestions.findUnique({
    where: { id: questionId }
  });
  
  // Server determines correctness
  const isCorrect = answer === question.correctAnswer;
  
  // Validate timing
  if (timeMs < 0 || timeMs > 30000) {
    throw new Error('Invalid answer timing');
  }
  
  // Store answer
  await db.battleAnswers.create({
    data: {
      battleId,
      userId,
      questionId,
      selectedAnswer: answer,
      correctAnswer: question.correctAnswer,
      isCorrect,
      timeMs,
      timestamp: new Date()
    }
  });
  
  return { isCorrect, timeMs };
}
```


### 7.2 Rate Limiting

```javascript
// Express middleware using Redis
import rateLimit from 'express-rate-limit';
import RedisStore from 'rate-limit-redis';

// General API rate limit: 100 requests per 15 minutes
const generalLimiter = rateLimit({
  store: new RedisStore({
    client: redis,
    prefix: 'ratelimit:general:'
  }),
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100,
  message: {
    error: {
      code: 'RATE_LIMIT_EXCEEDED',
      message: 'Too many requests, please try again later'
    }
  },
  standardHeaders: true,
  legacyHeaders: false
});

// Battle-specific rate limit: 10 battles per minute
const battleLimiter = rateLimit({
  store: new RedisStore({
    client: redis,
    prefix: 'ratelimit:battle:'
  }),
  windowMs: 60 * 1000, // 1 minute
  max: 10,
  message: {
    error: {
      code: 'BATTLE_RATE_LIMIT',
      message: 'Too many battle attempts, please wait'
    }
  }
});

// Friend request rate limit: 20 per hour
const friendRequestLimiter = rateLimit({
  store: new RedisStore({
    client: redis,
    prefix: 'ratelimit:friend:'
  }),
  windowMs: 60 * 60 * 1000, // 1 hour
  max: 20,
  skipSuccessfulRequests: false
});

// Apply to routes
app.use('/api/v1', generalLimiter);
app.use('/api/v1/battles/queue', battleLimiter);
app.use('/api/v1/friends/request', friendRequestLimiter);
```

### 7.3 Data Privacy

#### 7.3.1 Email Hashing for Privacy

```javascript
import crypto from 'crypto';

// Hash email for privacy-sensitive operations
function hashEmail(email) {
  return crypto
    .createHash('sha256')
    .update(email.toLowerCase().trim())
    .digest('hex');
}

// Use case: Friend search without exposing emails
async function searchUsersByEmail(searchEmail) {
  const emailHash = hashEmail(searchEmail);
  
  const user = await db.users.findFirst({
    where: { emailHash },
    select: {
      id: true,
      username: true,
      avatar: true,
      // Email NOT included
    }
  });
  
  return user;
}
```

#### 7.3.2 Battle History Anonymization

```javascript
// Anonymize opponent data after 30 days
async function anonymizeBattleHistory() {
  const thirtyDaysAgo = new Date(Date.now() - 30 * 24 * 60 * 60 * 1000);
  
  await db.battleParticipants.updateMany({
    where: {
      battle: {
        endedAt: {
          lt: thirtyDaysAgo
        }
      },
      isBot: false
    },
    data: {
      // Keep battle record but remove user link
      userId: null,
      anonymized: true
    }
  });
}

// Run daily via cron
cron.schedule('0 2 * * *', anonymizeBattleHistory); // 2 AM daily
```

#### 7.3.3 JWT Token Security

```javascript
import jwt from 'jsonwebtoken';

const JWT_SECRET = process.env.JWT_SECRET; // 256-bit random string
const JWT_REFRESH_SECRET = process.env.JWT_REFRESH_SECRET;

function generateTokens(userId) {
  const accessToken = jwt.sign(
    { userId, type: 'access' },
    JWT_SECRET,
    { expiresIn: '7d' }
  );
  
  const refreshToken = jwt.sign(
    { userId, type: 'refresh' },
    JWT_REFRESH_SECRET,
    { expiresIn: '30d' }
  );
  
  return { accessToken, refreshToken };
}

// Middleware to verify token
function authenticateToken(req, res, next) {
  const authHeader = req.headers['authorization'];
  const token = authHeader && authHeader.split(' ')[1];
  
  if (!token) {
    return res.status(401).json({
      error: { code: 'UNAUTHORIZED', message: 'No token provided' }
    });
  }
  
  jwt.verify(token, JWT_SECRET, (err, decoded) => {
    if (err) {
      return res.status(401).json({
        error: { code: 'UNAUTHORIZED', message: 'Invalid token' }
      });
    }
    
    req.user = { id: decoded.userId };
    next();
  });
}
```


---

## 8. Performance Optimization

### 8.1 Caching Strategy

#### 8.1.1 Redis TTL Configuration

```javascript
const CACHE_TTL = {
  // Static content (long cache)
  LESSON_CONTENT: 3600,        // 1 hour
  TRACK_LIST: 1800,            // 30 minutes
  BADGE_DEFINITIONS: 3600,     // 1 hour
  
  // Dynamic content (short cache)
  USER_PROFILE: 300,           // 5 minutes
  LEADERBOARD_GLOBAL: 60,      // 1 minute
  LEADERBOARD_FRIENDS: 300,    // 5 minutes
  NEWS_FEED: 600,              // 10 minutes
  
  // Real-time (very short cache)
  ONLINE_USERS: 30,            // 30 seconds
  BATTLE_QUEUE_STATUS: 5,      // 5 seconds
  
  // Session data
  USER_SESSION: 604800         // 7 days
};

// Cache wrapper function
async function getCached(key, ttl, fetchFn) {
  // Try cache first
  const cached = await redis.get(key);
  if (cached) {
    return JSON.parse(cached);
  }
  
  // Fetch from database
  const data = await fetchFn();
  
  // Store in cache
  await redis.setex(key, ttl, JSON.stringify(data));
  
  return data;
}

// Example usage
async function getLesson(lessonId) {
  return getCached(
    `lesson:${lessonId}`,
    CACHE_TTL.LESSON_CONTENT,
    () => db.lessons.findUnique({ where: { id: lessonId } })
  );
}
```

#### 8.1.2 CDN for Static Assets

```javascript
// CDN configuration (CloudFlare/CloudFront)
const CDN_CONFIG = {
  baseUrl: process.env.CDN_URL,
  paths: {
    avatars: '/assets/avatars',
    badges: '/assets/badges',
    animations: '/assets/animations',
    fonts: '/assets/fonts'
  },
  cacheControl: {
    avatars: 'public, max-age=31536000, immutable',     // 1 year
    badges: 'public, max-age=31536000, immutable',      // 1 year
    animations: 'public, max-age=2592000',              // 30 days
    fonts: 'public, max-age=31536000, immutable'        // 1 year
  }
};

function getCDNUrl(assetType, filename) {
  return `${CDN_CONFIG.baseUrl}${CDN_CONFIG.paths[assetType]}/${filename}`;
}

// Usage in API responses
function formatUserProfile(user) {
  return {
    ...user,
    avatarUrl: getCDNUrl('avatars', user.avatar)
  };
}
```

### 8.2 Database Query Optimization

#### 8.2.1 Critical Indexes

```sql
-- Leaderboard queries (most frequent)
CREATE INDEX idx_profiles_xp_desc ON profiles(xp DESC);

-- Battle history pagination
CREATE INDEX idx_battle_participants_user_date 
  ON battle_participants(user_id, joined_at DESC) 
  WHERE user_id IS NOT NULL;

-- Friend lookups (bidirectional)
CREATE INDEX idx_friendships_both_users 
  ON friendships(requester_id, addressee_id, status);

-- Spaced repetition due reviews
CREATE INDEX idx_spaced_repetition_due 
  ON spaced_repetition_queue(user_id, next_review_date) 
  WHERE next_review_date <= CURRENT_DATE;

-- Activity feed (last 24 hours only)
CREATE INDEX idx_activity_feed_recent 
  ON activity_feed(created_at DESC) 
  WHERE created_at > NOW() - INTERVAL '24 hours';
```

#### 8.2.2 Query Optimization Examples

```javascript
// BAD: N+1 query problem
async function getBattleHistory(userId) {
  const battles = await db.battleParticipants.findMany({
    where: { userId }
  });
  
  // N additional queries!
  for (const battle of battles) {
    battle.opponent = await db.users.findUnique({
      where: { id: battle.opponentId }
    });
  }
  
  return battles;
}

// GOOD: Single query with join
async function getBattleHistory(userId) {
  return db.battleParticipants.findMany({
    where: { userId },
    include: {
      battle: {
        include: {
          participants: {
            where: { userId: { not: userId } },
            include: { user: true }
          }
        }
      }
    },
    orderBy: { joinedAt: 'desc' },
    take: 20
  });
}
```


### 8.3 WebSocket Connection Pooling

```javascript
// Socket.io server configuration
import { Server } from 'socket.io';
import { createAdapter } from '@socket.io/redis-adapter';

const io = new Server(httpServer, {
  cors: {
    origin: process.env.ALLOWED_ORIGINS.split(','),
    credentials: true
  },
  // Connection pooling settings
  pingTimeout: 60000,
  pingInterval: 25000,
  upgradeTimeout: 10000,
  maxHttpBufferSize: 1e6, // 1MB
  // Redis adapter for horizontal scaling
  adapter: createAdapter(redis, redis.duplicate())
});

// Connection limits per user
const MAX_CONNECTIONS_PER_USER = 3; // Multiple devices allowed

io.use(async (socket, next) => {
  try {
    // Authenticate
    const token = socket.handshake.auth.token;
    const decoded = jwt.verify(token, JWT_SECRET);
    socket.userId = decoded.userId;
    
    // Check connection limit
    const userSockets = await io.in(`user:${socket.userId}`).fetchSockets();
    if (userSockets.length >= MAX_CONNECTIONS_PER_USER) {
      return next(new Error('Too many connections'));
    }
    
    // Join user room
    socket.join(`user:${socket.userId}`);
    
    next();
  } catch (err) {
    next(new Error('Authentication failed'));
  }
});

// Graceful disconnect handling
io.on('connection', (socket) => {
  console.log(`User ${socket.userId} connected`);
  
  socket.on('disconnect', (reason) => {
    console.log(`User ${socket.userId} disconnected: ${reason}`);
    
    // Clean up battle state if in active battle
    cleanupUserBattleState(socket.userId);
  });
});
```

### 8.4 Database Connection Pooling

```javascript
// Prisma configuration
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient({
  datasources: {
    db: {
      url: process.env.DATABASE_URL
    }
  },
  log: process.env.NODE_ENV === 'development' 
    ? ['query', 'error', 'warn'] 
    : ['error'],
  // Connection pool settings
  connection: {
    pool: {
      min: 2,
      max: 10,
      acquireTimeoutMillis: 30000,
      idleTimeoutMillis: 30000
    }
  }
});

// Graceful shutdown
process.on('SIGINT', async () => {
  await prisma.$disconnect();
  process.exit(0);
});
```

---

## 9. Content Pipeline

### 9.1 Lesson Creation Workflow

```javascript
// Admin panel API for lesson creation
async function createLesson(req, res) {
  const { trackId, title, content, questions } = req.body;
  
  // Validate admin role
  if (!req.user.isAdmin) {
    return res.status(403).json({ error: 'Forbidden' });
  }
  
  // Create lesson
  const lesson = await db.lessons.create({
    data: {
      trackId,
      title,
      slug: slugify(title),
      content: content, // JSONB structure
      orderIndex: await getNextOrderIndex(trackId),
      isPublished: false // Draft by default
    }
  });
  
  // Create associated quiz questions
  for (const q of questions) {
    await db.quizQuestions.create({
      data: {
        lessonId: lesson.id,
        question: q.question,
        options: q.options,
        correctAnswer: q.correctAnswer,
        explanation: q.explanation,
        difficulty: q.difficulty,
        topicTags: q.topicTags
      }
    });
  }
  
  res.json({ lesson });
}
```


### 9.2 Initial Content Seeding Plan

**Phase 1: Manual High-Quality Lessons (20-30 lessons)**

Focus areas:
- Data Structures: Arrays, Linked Lists, Stacks, Queues, Hash Tables (10 lessons)
- Algorithms: Sorting, Searching, Recursion, Dynamic Programming basics (10 lessons)
- Web Development: HTML/CSS basics, JavaScript fundamentals (10 lessons)

**Phase 2: GPT-4 Quiz Generation (500+ questions)**

```javascript
// Script to generate quiz questions using GPT-4
import OpenAI from 'openai';

const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

async function generateQuizQuestions(topic, difficulty, count = 10) {
  const prompt = `Generate ${count} multiple-choice quiz questions about ${topic} at ${difficulty} difficulty level.

Format each question as JSON:
{
  "question": "Question text",
  "options": ["Option A", "Option B", "Option C", "Option D"],
  "correctAnswer": 0,
  "explanation": "Why this answer is correct",
  "topicTags": ["tag1", "tag2"]
}

Requirements:
- Questions should test understanding, not just memorization
- Options should be plausible distractors
- Explanations should be educational
- Difficulty: ${difficulty} (easy: basic concepts, medium: application, hard: edge cases)`;

  const response = await openai.chat.completions.create({
    model: 'gpt-4',
    messages: [{ role: 'user', content: prompt }],
    temperature: 0.7
  });
  
  const questions = JSON.parse(response.choices[0].message.content);
  
  // Human review required before publishing
  return questions.map(q => ({ ...q, needsReview: true }));
}

// Usage
const questions = await generateQuizQuestions('Binary Search Trees', 'medium', 20);
```

**Phase 3: Community Contributions (Post-MVP)**

- User-submitted questions (moderated)
- Peer review system
- Quality scoring

> ⚠️ **Critical:** All GPT-generated content must be reviewed by a human expert before publishing

### 9.3 Content Quality Checklist

Before publishing a lesson:
- [ ] Technical accuracy verified by expert
- [ ] Code examples tested and working
- [ ] Quiz questions have clear correct answers
- [ ] Explanations are beginner-friendly
- [ ] Estimated time is accurate (test with 3+ users)
- [ ] No typos or grammatical errors
- [ ] Related topics tagged correctly
- [ ] Difficulty level appropriate

---

## 10. Deployment

### 10.1 CI/CD Pipeline (GitHub Actions)

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main, staging]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'
          
      - name: Install dependencies
        run: npm ci
        
      - name: Run tests
        run: npm test
        
      - name: Run linter
        run: npm run lint
        
  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Deploy to Railway
        if: github.ref == 'refs/heads/main'
        run: |
          npm install -g @railway/cli
          railway up --service backend
        env:
          RAILWAY_TOKEN: ${{ secrets.RAILWAY_TOKEN }}
          
      - name: Run database migrations
        run: |
          npx prisma migrate deploy
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
          
      - name: Health check
        run: |
          sleep 30
          curl -f https://api.example.com/health || exit 1
          
      - name: Notify deployment
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          text: 'Deployment completed'
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK }}
```


### 10.2 Environment Strategy

#### 10.2.1 Development (Local)

```yaml
# docker-compose.yml
version: '3.8'

services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: codebattle_dev
      POSTGRES_USER: dev
      POSTGRES_PASSWORD: devpass
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
      
  backend:
    build: .
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: development
      DATABASE_URL: postgresql://dev:devpass@postgres:5432/codebattle_dev
      REDIS_URL: redis://redis:6379
      JWT_SECRET: dev-secret-change-in-prod
    depends_on:
      - postgres
      - redis
    volumes:
      - ./src:/app/src
    command: npm run dev

volumes:
  postgres_data:
  redis_data:
```

**Setup:**
```bash
docker-compose up -d
npm run prisma:migrate
npm run seed
npm run dev
```

#### 10.2.2 Staging (Railway Preview)

- Automatic deployment on PR creation
- Isolated database per preview
- Environment variables from Railway secrets
- Accessible at: `https://codebattle-pr-{number}.up.railway.app`

**Configuration:**
```json
{
  "build": {
    "builder": "NIXPACKS"
  },
  "deploy": {
    "startCommand": "npm run start:prod",
    "healthcheckPath": "/health",
    "healthcheckTimeout": 100
  }
}
```

#### 10.2.3 Production (Zero-Downtime)

**Blue-Green Deployment Strategy:**

```javascript
// health-check.js
import express from 'express';

const app = express();

app.get('/health', async (req, res) => {
  try {
    // Check database connection
    await prisma.$queryRaw`SELECT 1`;
    
    // Check Redis connection
    await redis.ping();
    
    // Check critical services
    const checks = {
      database: 'healthy',
      redis: 'healthy',
      timestamp: new Date().toISOString()
    };
    
    res.json({ status: 'healthy', checks });
  } catch (error) {
    res.status(503).json({ 
      status: 'unhealthy', 
      error: error.message 
    });
  }
});

app.get('/ready', async (req, res) => {
  // Check if app is ready to receive traffic
  const isReady = await checkReadiness();
  
  if (isReady) {
    res.json({ status: 'ready' });
  } else {
    res.status(503).json({ status: 'not ready' });
  }
});
```

**Deployment Process:**
1. Deploy new version to "green" environment
2. Run database migrations (backward compatible)
3. Health check passes
4. Switch load balancer to "green"
5. Monitor for 5 minutes
6. If stable, decommission "blue"
7. If issues, rollback to "blue"


### 10.3 Environment Variables

```bash
# .env.example

# Application
NODE_ENV=production
PORT=3000
API_URL=https://api.example.com
WEB_URL=https://app.example.com

# Database
DATABASE_URL=postgresql://user:pass@host:5432/dbname
DATABASE_POOL_MIN=2
DATABASE_POOL_MAX=10

# Redis
REDIS_URL=redis://host:6379
REDIS_PASSWORD=

# Authentication
JWT_SECRET=                    # 256-bit random string
JWT_REFRESH_SECRET=            # 256-bit random string
JWT_EXPIRES_IN=7d
JWT_REFRESH_EXPIRES_IN=30d

# OAuth
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=

# External Services
OPENAI_API_KEY=                # For content generation
SENTRY_DSN=                    # Error tracking
POSTHOG_API_KEY=               # Analytics

# Push Notifications
FCM_SERVER_KEY=                # Firebase Cloud Messaging
APNS_KEY_ID=                   # Apple Push Notification Service
APNS_TEAM_ID=

# CDN
CDN_URL=https://cdn.example.com
CDN_ACCESS_KEY=
CDN_SECRET_KEY=

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000    # 15 minutes
RATE_LIMIT_MAX_REQUESTS=100

# Feature Flags
ENABLE_BATTLE_MODE=true
ENABLE_2V2_BATTLES=true
ENABLE_NEWS_FEED=true

# Monitoring
LOG_LEVEL=info                 # debug, info, warn, error
ENABLE_QUERY_LOGGING=false
```

---

## 11. Monitoring & Observability

### 11.1 PostHog Event Tracking

```typescript
// services/analytics.ts
import { PostHog } from 'posthog-node';

const posthog = new PostHog(
  process.env.POSTHOG_API_KEY,
  { host: 'https://app.posthog.com' }
);

// Key events to track
export const trackEvent = {
  // User lifecycle
  userRegistered: (userId: string, method: string) => {
    posthog.capture({
      distinctId: userId,
      event: 'user_registered',
      properties: { method } // 'email', 'google', 'github'
    });
  },
  
  // Campaign events
  lessonStarted: (userId: string, lessonId: string) => {
    posthog.capture({
      distinctId: userId,
      event: 'lesson_started',
      properties: { lessonId }
    });
  },
  
  lessonCompleted: (userId: string, lessonId: string, score: number, timeSeconds: number) => {
    posthog.capture({
      distinctId: userId,
      event: 'lesson_completed',
      properties: { lessonId, score, timeSeconds }
    });
  },
  
  // Battle events
  battleQueued: (userId: string, mode: string) => {
    posthog.capture({
      distinctId: userId,
      event: 'battle_queued',
      properties: { mode }
    });
  },
  
  battleStarted: (userId: string, battleId: string, opponentType: string) => {
    posthog.capture({
      distinctId: userId,
      event: 'battle_started',
      properties: { battleId, opponentType } // 'human', 'bot'
    });
  },
  
  battleCompleted: (userId: string, battleId: string, result: string, score: number) => {
    posthog.capture({
      distinctId: userId,
      event: 'battle_completed',
      properties: { battleId, result, score } // result: 'win', 'loss'
    });
  },
  
  // Social events
  friendAdded: (userId: string, friendId: string) => {
    posthog.capture({
      distinctId: userId,
      event: 'friend_added',
      properties: { friendId }
    });
  },
  
  // Retention events
  dailyActive: (userId: string, streakDays: number) => {
    posthog.capture({
      distinctId: userId,
      event: 'daily_active',
      properties: { streakDays }
    });
  },
  
  streakBroken: (userId: string, previousStreak: number) => {
    posthog.capture({
      distinctId: userId,
      event: 'streak_broken',
      properties: { previousStreak }
    });
  }
};

// Flush events on shutdown
process.on('SIGTERM', async () => {
  await posthog.shutdown();
});
```


### 11.2 Sentry Error Tracking

```typescript
// services/errorTracking.ts
import * as Sentry from '@sentry/node';
import { ProfilingIntegration } from '@sentry/profiling-node';

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: process.env.NODE_ENV === 'production' ? 0.1 : 1.0,
  profilesSampleRate: 0.1,
  integrations: [
    new ProfilingIntegration(),
  ],
  beforeSend(event, hint) {
    // Filter out sensitive data
    if (event.request) {
      delete event.request.cookies;
      delete event.request.headers?.authorization;
    }
    return event;
  }
});

// Express error handler
export function sentryErrorHandler(err, req, res, next) {
  Sentry.captureException(err, {
    user: req.user ? { id: req.user.id } : undefined,
    tags: {
      endpoint: req.path,
      method: req.method
    }
  });
  
  // Don't expose internal errors to client
  const statusCode = err.statusCode || 500;
  res.status(statusCode).json({
    error: {
      code: err.code || 'INTERNAL_ERROR',
      message: statusCode === 500 
        ? 'An unexpected error occurred' 
        : err.message
    }
  });
}
```

### 11.3 Database Slow Query Monitoring

```javascript
// Prisma middleware for slow query detection
prisma.$use(async (params, next) => {
  const before = Date.now();
  const result = await next(params);
  const after = Date.now();
  const duration = after - before;
  
  // Log slow queries (>100ms)
  if (duration > 100) {
    console.warn(`Slow query detected: ${params.model}.${params.action} took ${duration}ms`);
    
    // Send to monitoring
    Sentry.captureMessage('Slow database query', {
      level: 'warning',
      tags: {
        model: params.model,
        action: params.action,
        duration
      },
      extra: {
        args: params.args
      }
    });
  }
  
  return result;
});

// PostgreSQL slow query log configuration
// In postgresql.conf:
// log_min_duration_statement = 100  # Log queries slower than 100ms
// log_line_prefix = '%t [%p]: [%l-1] user=%u,db=%d,app=%a,client=%h '
```

### 11.4 Custom Metrics Dashboard

```javascript
// Metrics collection for monitoring dashboard
import { Counter, Histogram, Gauge } from 'prom-client';

// Battle metrics
const battleQueueTime = new Histogram({
  name: 'battle_queue_time_seconds',
  help: 'Time spent in battle queue',
  buckets: [5, 10, 15, 20, 30, 60]
});

const activeBattles = new Gauge({
  name: 'active_battles_total',
  help: 'Number of currently active battles'
});

const battleCompletions = new Counter({
  name: 'battle_completions_total',
  help: 'Total number of completed battles',
  labelNames: ['result'] // 'win', 'loss', 'forfeit'
});

// API metrics
const apiRequests = new Counter({
  name: 'api_requests_total',
  help: 'Total API requests',
  labelNames: ['method', 'endpoint', 'status']
});

const apiDuration = new Histogram({
  name: 'api_request_duration_seconds',
  help: 'API request duration',
  labelNames: ['method', 'endpoint'],
  buckets: [0.01, 0.05, 0.1, 0.2, 0.5, 1, 2]
});

// WebSocket metrics
const wsConnections = new Gauge({
  name: 'websocket_connections_total',
  help: 'Number of active WebSocket connections'
});

// Usage in middleware
app.use((req, res, next) => {
  const start = Date.now();
  
  res.on('finish', () => {
    const duration = (Date.now() - start) / 1000;
    
    apiRequests.inc({
      method: req.method,
      endpoint: req.route?.path || req.path,
      status: res.statusCode
    });
    
    apiDuration.observe({
      method: req.method,
      endpoint: req.route?.path || req.path
    }, duration);
  });
  
  next();
});

// Expose metrics endpoint
app.get('/metrics', async (req, res) => {
  res.set('Content-Type', register.contentType);
  res.end(await register.metrics());
});
```


---

## 12. Appendices

### 12.1 Technology Alternatives Considered

| Decision | Chosen | Alternatives Considered | Rationale |
|----------|--------|------------------------|-----------|
| Database | PostgreSQL | MongoDB, MySQL | Relational data (friends, battles), ACID compliance, JSON support |
| Cache | Redis | Memcached, DynamoDB | Sorted sets for leaderboards, pub/sub for WebSocket scaling |
| Backend | Node.js | Python (Django), Go | Non-blocking I/O for WebSockets, JavaScript ecosystem |
| ORM | Prisma | TypeORM, Sequelize | Type safety, migrations, excellent DX |
| Real-time | Socket.io | Native WebSocket, Pusher | Automatic fallback, room support, battle-tested |
| Frontend | React Native | Flutter, Native | Code sharing, large ecosystem, web support |
| State | Redux Toolkit | MobX, Zustand | DevTools, time-travel debugging, middleware |
| Hosting | Railway | Heroku, AWS, Vercel | Simple deployment, preview environments, cost-effective |

### 12.2 Open Questions & TBD Items

**Content:**
- [ ] Bot accuracy ranges need playtesting validation (currently 60/75/90%)
- [ ] Optimal spaced repetition intervals (using fixed 1/3/7 days, may need adjustment)
- [ ] XP reward balancing (battle vs lesson completion)

**Technical:**
- [ ] WebSocket scaling strategy beyond 10K users (Redis pub/sub tested?)
- [ ] Database sharding strategy if single PostgreSQL instance becomes bottleneck
- [ ] CDN provider selection (CloudFlare vs CloudFront vs Fastly)

**Product:**
- [ ] Notification timing optimization (currently 7 PM default, A/B test needed)
- [ ] Battle question difficulty matching algorithm (ELO-based vs level-based)
- [ ] Friend suggestion algorithm (mutual friends? similar level? battle history?)

**Business:**
- [ ] Monetization strategy post-MVP (premium tracks? cosmetics? ads?)
- [ ] Content moderation policy for user-generated content (post-MVP)
- [ ] GDPR compliance requirements for EU users

### 12.3 Success Metrics Thresholds

| Metric | Target | Warning | Critical |
|--------|--------|---------|----------|
| Day 7 Retention | >25% | <20% | <15% |
| API p95 Latency | <200ms | >250ms | >500ms |
| WebSocket Latency | <100ms | >150ms | >300ms |
| Battle Queue Time | <30s | >45s | >60s |
| Crash-Free Rate | >99% | <98% | <95% |
| Database CPU | <70% | >80% | >90% |
| Redis Memory | <80% | >90% | >95% |

### 12.4 Database Migration Strategy

```javascript
// Backward-compatible migration example
// migrations/20260215_add_team_battles.sql

-- Add new columns with defaults (non-breaking)
ALTER TABLE battles 
  ADD COLUMN mode VARCHAR(20) DEFAULT '1v1',
  ADD COLUMN winner_team INTEGER;

-- Add constraints after data migration
ALTER TABLE battles 
  ADD CONSTRAINT mode_values CHECK (mode IN ('1v1', '2v2'));

-- Create new table (non-breaking)
CREATE TABLE battle_teams (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  battle_id UUID NOT NULL REFERENCES battles(id),
  team_number INTEGER NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Backfill existing data
UPDATE battles SET mode = '1v1' WHERE mode IS NULL;

-- Add indexes after data is populated
CREATE INDEX idx_battles_mode ON battles(mode);
```

**Migration Checklist:**
- [ ] Test migration on staging database
- [ ] Verify backward compatibility (old code works with new schema)
- [ ] Estimate migration time (< 5 minutes for zero-downtime)
- [ ] Prepare rollback script
- [ ] Monitor database CPU/memory during migration
- [ ] Verify data integrity after migration


### 12.5 Glossary

- **1v1 Battle:** One-on-one competitive quiz match between two players
- **2v2 Battle:** Team-based competitive quiz match with two players per team
- **Bot Backfill:** Automatic injection of AI opponents when human matchmaking takes too long
- **Campaign Mode:** Single-player lesson progression system
- **ELO:** Rating system for skill-based matchmaking
- **Spaced Repetition:** Learning technique that resurfaces content at increasing intervals
- **Streak:** Consecutive days of user activity
- **Track:** Curated learning path focused on a specific topic
- **XP (Experience Points):** Points earned through lessons and battles, used for leveling

### 12.6 API Response Time Benchmarks

**Target Response Times (p95):**

| Endpoint Category | Target | Acceptable | Unacceptable |
|------------------|--------|------------|--------------|
| Authentication | <100ms | <200ms | >300ms |
| Profile Fetch | <50ms | <100ms | >200ms |
| Lesson Content | <100ms | <200ms | >400ms |
| Battle Queue | <50ms | <100ms | >200ms |
| Leaderboard | <100ms | <200ms | >400ms |
| Friend List | <50ms | <100ms | >200ms |
| News Feed | <200ms | <400ms | >600ms |

**WebSocket Event Latency:**

| Event Type | Target | Acceptable | Unacceptable |
|-----------|--------|------------|--------------|
| Battle Answer | <50ms | <100ms | >200ms |
| Score Update | <50ms | <100ms | >200ms |
| Opponent Action | <100ms | <200ms | >400ms |
| Friend Notification | <200ms | <500ms | >1000ms |

### 12.7 Scaling Roadmap

**Phase 1: MVP (0-1K concurrent users)**
- Single Node.js instance
- Single PostgreSQL instance
- Single Redis instance
- No CDN (static assets from backend)

**Phase 2: Growth (1K-5K concurrent users)**
- 2-3 Node.js instances behind load balancer
- PostgreSQL read replicas
- Redis cluster (3 nodes)
- CDN for static assets

**Phase 3: Scale (5K-10K concurrent users)**
- Auto-scaling Node.js instances (5-10)
- PostgreSQL primary + 2 read replicas
- Redis cluster (5 nodes) with sentinel
- Separate battle service (microservice extraction)
- Database connection pooling (PgBouncer)

**Phase 4: Enterprise (10K+ concurrent users)**
- Microservices architecture
- Database sharding by user ID
- Multi-region deployment
- Dedicated matchmaking service
- Message queue (RabbitMQ/Kafka) for async processing

### 12.8 Cost Estimates (Monthly)

**MVP Phase (1K concurrent users):**
- Hosting (Railway): $20-50
- PostgreSQL: $10-25
- Redis: $10-20
- CDN: $5-10
- Monitoring (Sentry + PostHog): $0 (free tier)
- **Total: ~$45-105/month**

**Growth Phase (5K concurrent users):**
- Hosting: $100-200
- PostgreSQL: $50-100
- Redis: $30-60
- CDN: $20-40
- Monitoring: $50-100
- **Total: ~$250-500/month**

**Scale Phase (10K concurrent users):**
- Hosting: $300-500
- PostgreSQL: $150-300
- Redis: $100-200
- CDN: $50-100
- Monitoring: $100-200
- **Total: ~$700-1300/month**

---

## 13. Document Metadata

**Version:** 1.0  
**Last Updated:** February 15, 2026  
**Authors:** Engineering Team  
**Status:** Approved for Implementation  
**Related Documents:**
- requirements.md (Product Requirements)
- api-spec.yaml (OpenAPI Specification)
- database-schema.sql (Complete SQL Schema)

**Change Log:**
- 2026-02-15: Initial design document created
- TBD: Updates based on technical spike findings

**Review Schedule:**
- Weekly during MVP development
- Bi-weekly after launch
- Major revisions require architecture review

---

**End of Design Document**
