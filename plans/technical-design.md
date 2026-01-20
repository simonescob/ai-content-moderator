# AI Content Moderation API - Technical Design

## Architecture Overview

The system will be built using **NestJS** following a modular architecture. It uses **PostgreSQL** for persistent storage, **Redis** for queueing and rate limiting, and **Prisma** as the ORM.

### System Diagram

```mermaid
graph TD
    User[User/Client] --> API[NestJS API Gateway]
    API --> Auth[Auth Module - JWT/RBAC]
    API --> RateLimit[Rate Limiter - Redis]
    
    API --> Submission[Submission Module]
    Submission --> DB[(PostgreSQL)]
    Submission --> Queue[BullMQ - Redis]
    
    Queue --> Worker[Moderation Worker]
    Worker --> AI[AI Service - Gemini/Claude]
    AI --> Worker
    Worker --> DB
    
    API --> Review[Review Module]
    Review --> DB
    
    API --> Analytics[Analytics Module]
    Analytics --> DB
```

## Module Breakdown

### 1. Auth Module
- **JWT Strategy**: Secure authentication.
- **RBAC**: Decorators for `@Roles(Role.ADMIN)`.
- **Throttler**: Redis-backed rate limiting per user tier (Free, Pro, Enterprise).

### 2. Submission Module
- **Endpoints**: `POST /submissions/text` and `POST /submissions/image`.
- **Validation**: Class-validator for DTOs.
- **Persistence**: Save initial status as `PENDING`.
- **Queueing**: Push job to BullMQ.

### 3. AI Integration (Service)
- **Gemini/Claude API**: Specialized service to handle prompts for toxicity, sentiment, and categorization.
- **Vision Support**: Multi-modal analysis for image URLs.
- **Retry Logic**: Exponential backoff for AI API calls.

### 4. Moderation Worker
- **BullMQ Processor**: Listens for submission jobs.
- **Workflow**:
    1. Fetch submission data.
    2. Call AI Service.
    3. Update DB with `COMPLETED` or `FLAGGED` status.
    4. Store confidence scores and categories.

### 5. Review & Analytics
- **Review**: `PATCH /submissions/:id/review` to allow moderators to override AI decisions.
- **Analytics**: Aggregated queries for dashboard statistics.

## Database Schema (Prisma)

```prisma
enum Role {
  USER
  MODERATOR
  ADMIN
}

enum ContentStatus {
  PENDING
  COMPLETED
  FLAGGED
  REJECTED
}

model User {
  id          String       @id @default(uuid())
  email       String       @unique
  password    String
  role        Role         @default(USER)
  submissions Submission[]
}

model Submission {
  id             String        @id @default(uuid())
  type           String        // 'text' | 'image'
  content        String        // Text or Image URL
  status         ContentStatus @default(PENDING)
  userId         String
  user           User          @relation(fields: [userId], references: [id])
  result         Json?         // AI results: { toxicity, sentiment, category, confidence }
  moderatorNote  String?
  createdAt      DateTime      @default(now())
  updatedAt      DateTime      @updatedAt
}
```

## Best Practices
- **Scalability**: Stateless API nodes, horizontal scaling via Redis queues.
- **Maintainability**: Clean Architecture, Dependency Injection, and SOLID principles.
- **Security**: Environment variables, password hashing (bcrypt), and CORS configuration.
