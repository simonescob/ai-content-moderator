# Kilo Code Guidelines - AI Content Moderator API

## 1. Project Structure & Modularity
- **Modular Design**: Every feature must reside in its own module under `src/modules/`.
- **Clean Architecture**: Keep business logic in services, controllers for request handling, and DTOs for data validation.
- **Common Logic**: Shared guards, decorators, and interceptors must stay in `src/common/`.

## 2. Coding Standards
- **TypeScript**: Strict typing is mandatory. Avoid `any` at all costs.
- **Naming Conventions**:
    - Files: `kebab-case.module.ts`, `kebab-case.controller.ts`.
    - Classes: `PascalCase`.
    - Functions/Variables: `camelCase`.
- **Validation**: Use `class-validator` and `class-transformer` for all incoming request payloads (DTOs).

## 3. Database & Persistence (Prisma)
- **Schema Management**: All schema changes must be documented in `prisma/schema.prisma`.
- **Migrations**: Always use `npx prisma migrate dev` for local development.
- **Repositories**: Use a Repository pattern or Prisma Service to abstract database calls from business logic.

## 4. Asynchronous Processing (BullMQ)
- **Background Jobs**: Any task involving external AI APIs (Gemini/Claude) MUST be processed asynchronously via BullMQ.
- **Error Handling**: Implement exponential backoff and retry strategies for AI service calls.
- **Logging**: Log significant job lifecycle events (start, success, failure).

## 5. Security & Performance
- **Authentication**: Use JWT for all protected routes.
- **Authorization**: Implement Role-Based Access Control (RBAC) using the `@Roles` decorator.
- **Rate Limiting**: Apply rate limiting via `@nestjs/throttler` based on user tiers.
- **Sensitive Data**: Never hardcode secrets. Use `.env` and `@nestjs/config`.

## 6. Testing
- **Unit Tests**: Every service should have corresponding `.spec.ts` files.
- **E2E Tests**: Critical paths (Submission -> Moderation -> Result) must be covered in `test/`.

## 7. Documentation
- **Swagger**: Annotate controllers with `@ApiTags` and `@ApiOperation` to maintain up-to-date API documentation at `/api`.
- **Comments**: Use JSDoc for complex logic explanations.
