# AI Content Moderator API

<p align="center">
  <img src="https://nestjs.com/img/logo-small.svg" width="120" alt="NestJS Logo" />
</p>

<p align="center">
  A robust API for content moderation using AI, built with NestJS, Prisma, and BullMQ.
</p>

## Description

The AI Content Moderator API is a scalable, modular application designed to moderate text and image content using advanced AI models like Gemini and Claude. It supports asynchronous processing, JWT-based authentication with Role-Based Access Control (RBAC), rate limiting, and real-time analytics. The system ensures high performance and security for handling large volumes of content submissions.

## Features

- **Modular Architecture**: Clean separation of concerns with dedicated modules for authentication, submissions, AI processing, reviews, and analytics.
- **Asynchronous Processing**: Leverages BullMQ for background job processing of AI moderation tasks, ensuring non-blocking API responses.
- **AI Integration**: Supports multi-modal content analysis (text and images) with retry logic and exponential backoff for reliable AI service calls.
- **Authentication & Authorization**: JWT-based auth with RBAC for user roles (USER, MODERATOR, ADMIN).
- **Rate Limiting**: Redis-backed throttling based on user tiers (Free, Pro, Enterprise).
- **Database**: PostgreSQL with Prisma ORM for efficient data management.
- **Security**: Password hashing, CORS, Helmet for security headers, and environment-based configuration.
- **Testing**: Comprehensive unit and E2E tests.
- **Docker Support**: Easy deployment with Docker Compose for development and production environments.
- **Swagger Documentation**: Auto-generated API docs at `/api`.

## Installation

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- PostgreSQL
- Redis
- Docker (optional, for containerized setup)

### Local Setup

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd ai-content-moderator
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Set up environment variables**:
   Create a `.env` file in the root directory:
   ```
   DATABASE_URL="postgresql://user:password@localhost:5432/ai_content_moderator"
   REDIS_HOST=localhost
   REDIS_PORT=6379
   JWT_SECRET=your-jwt-secret
   PORT=8080
   NODE_ENV=development
   ```

4. **Set up the database**:
   ```bash
   npx prisma migrate dev
   npx prisma generate
   ```

5. **Run the application**:
   ```bash
   npm run start:dev
   ```
   The API will be available at `http://localhost:8080`.

### Docker Setup

For development:
```bash
npm run docker:dev:build
npm run docker:dev
```

For production:
```bash
npm run docker:prod:build
npm run docker:prod
```

## Usage

### API Endpoints

The API provides the following key endpoints:

- **Authentication**:
  - `POST /auth/login` - User login
  - `POST /auth/register` - User registration

- **Submissions**:
  - `POST /submissions/text` - Submit text for moderation
  - `POST /submissions/image` - Submit image URL for moderation
  - `GET /submissions/:id` - Get submission status and results
  - `PATCH /submissions/:id/review` - Manual review (Moderator/Admin only)

- **Analytics**:
  - `GET /analytics/summary` - Get moderation statistics

### Example Usage

**Submit Text for Moderation**:
```bash
curl -X POST http://localhost:8080/submissions/text \
  -H "Authorization: Bearer <jwt-token>" \
  -H "Content-Type: application/json" \
  -d '{"content": "This is some text to moderate."}'
```

**Response**:
```json
{
  "id": "uuid",
  "status": "PENDING",
  "createdAt": "2023-01-01T00:00:00.000Z"
}
```

**Get Moderation Result** (after processing):
```bash
curl -X GET http://localhost:8080/submissions/uuid \
  -H "Authorization: Bearer <jwt-token>"
```

**Response**:
```json
{
  "id": "uuid",
  "status": "COMPLETED",
  "result": {
    "toxicity": 0.1,
    "sentiment": "neutral",
    "category": "safe",
    "confidence": 0.95
  },
  "updatedAt": "2023-01-01T00:01:00.000Z"
}
```

### API Documentation

Full API documentation is available via Swagger at `http://localhost:8080/api` when the server is running.

## Testing

```bash
# Run unit tests
npm run test

# Run E2E tests
npm run test:e2e

# Run tests with coverage
npm run test:cov
```

## Contributing

We welcome contributions! Please follow these guidelines:

1. **Code Standards**: Use TypeScript with strict typing. Follow the naming conventions (kebab-case for files, PascalCase for classes, camelCase for functions/variables).
2. **Validation**: Use `class-validator` and `class-transformer` for all DTOs.
3. **Modularity**: Place new features in dedicated modules under `src/modules/`.
4. **Asynchronous Processing**: Any AI-related tasks must be processed asynchronously via BullMQ.
5. **Security**: Implement proper authentication and authorization. Never hardcode secrets.
6. **Testing**: Write unit tests for services and E2E tests for critical paths.
7. **Documentation**: Annotate controllers with `@ApiTags` and `@ApiOperation` for Swagger docs.

### Development Workflow

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Make your changes
4. Run tests: `npm run test`
5. Format code: `npm run format`
6. Lint code: `npm run lint`
7. Submit a pull request

## License

This project is unlicensed (UNLICENSED).

