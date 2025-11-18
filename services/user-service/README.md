# User Service - Design Document

---

## Service Overview

### Purpose
The User Service is responsible for managing user profiles, relationships (followers/following), and integrating with Clerk for authentication. It serves as the identity management layer for the MicroTweet platform.

### Responsibilities
- User profile management (CRUD operations)
- User profile retrieval and search
- Follow/unfollow relationships
- Integration with Clerk authentication
- User data validation and business logic
- Profile picture URL management (links to S3)

### Why This Service?
This service separates user identity concerns from other business logic, allowing:
- Independent scaling based on user traffic
- Clear separation of authentication (Clerk) vs. profile management
- Easier maintenance and testing
- Can be developed/deployed independently

---

## Technology Stack

### Core Technologies
- **Runtime**: Bun 1.0+ (Fast JavaScript/TypeScript runtime)
- **Language**: TypeScript 5.0+
- **Authentication**: Clerk (SaaS authentication platform)
- **Database**: AWS RDS PostgreSQL 15
- **ORM**: Drizzle ORM (TypeScript-first ORM for Bun)
- **Validation**: Zod (TypeScript schema validation)

### Why These Choices?
- **Bun**: Ultra-fast runtime, native TypeScript support, built-in testing
- **Clerk**: Production-ready auth, JWT verification, no need to build auth from scratch
- **PostgreSQL**: ACID compliance for user data, complex queries for relationships
- **Drizzle**: Type-safe queries, excellent Bun integration, migrations built-in
- **Zod**: Runtime type validation, auto-generate TypeScript types

---

## Architecture

### High-Level Architecture

```
          ┌────────────┐
          │   Client   │
          │(Web/Mobile)│
          └─────|──────┘
                │ HTTPS + JWT
                ▼
┌─────────────────────────────────┐
│          API Gateway            │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│  User Service (EKS Pod)         │
│  ┌───────────────────────────┐  │
│  │  Hono Web Server          │  │
│  │  - JWT Middleware (Clerk) │  │
│  │  - Request Validation     │  │
│  │  - Business Logic         │  │
│  └───────────┬───────────────┘  │
│              │                  │
│  ┌───────────▼───────────────┐  │
│  │       Drizzle ORM         │  │
│  └───────────┬───────────────┘  │
└──────────────┼──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│   AWS RDS PostgreSQL            │
│   - users table                 │
│   - follows table               │
└─────────────────────────────────┘

External Services:
┌─────────────────┐
│  Clerk Auth API │ ◄── JWT Verification
└─────────────────┘

┌─────────────────┐
│  media-upload   │ ◄── Profile pictures
└─────────────────┘
```

### Service Components

```typescript
user-service/
├── src/
│   ├── index.ts              # Entry point, Hono app initialization
│   ├── routes/
│   │   ├── users.ts          # User profile routes
│   │   ├── follows.ts        # Follow/unfollow routes
│   │   └── health.ts         # Health check endpoint
│   ├── middleware/
│   │   ├── auth.ts           # Clerk JWT verification
│   │   ├── validation.ts     # Request validation
│   │   └── errorHandler.ts   # Global error handling
│   ├── db/
│   │   ├── schema.ts         # Drizzle schema definitions
│   │   ├── migrations/       # SQL migrations
│   │   └── client.ts         # DB connection pool
│   ├── services/
│   │   ├── userService.ts    # Business logic
│   │   └── followService.ts  # Follow logic
│   ├── types/
│   │   ├── user.ts           # User type definitions
│   │   └── api.ts            # API request/response types
│   └── utils/
│       ├── logger.ts         # Structured logging
│       └── errors.ts         # Custom error classes
├── package.json
├── tsconfig.json
├── drizzle.config.ts
└── Dockerfile
```

---

## Database Schema

### Technology
- **Database**: PostgreSQL 15 on AWS RDS
- **ORM**: Drizzle ORM
- **Connection Pool**: pg (node-postgres)

### Tables

#### users table

| Column Name       | Data Type      | Constraints                    | Description                           |
|-------------------|----------------|--------------------------------|---------------------------------------|
| user_id           | UUID           | PRIMARY KEY, DEFAULT uuid_v4() | Unique user identifier                |
| clerk_id          | VARCHAR(100)   | NOT NULL, UNIQUE               | Clerk authentication ID               |
| username          | VARCHAR(30)    | NOT NULL, UNIQUE               | Unique username (3-30 chars)          |
| email             | VARCHAR(255)   | NOT NULL, UNIQUE               | User email address                    |
| display_name      | VARCHAR(50)    | NULL                           | User's display name                   |
| bio               | TEXT           | NULL, CHECK (LENGTH <= 160)    | User biography (max 160 chars)        |
| avatar_url        | TEXT           | NULL                           | S3 URL for profile picture            |
| followers_count   | INTEGER        | NOT NULL, DEFAULT 0            | Cached count of followers             |
| following_count   | INTEGER        | NOT NULL, DEFAULT 0            | Cached count of following             |
| created_at        | TIMESTAMP      | NOT NULL, DEFAULT NOW()        | Account creation timestamp            |
| updated_at        | TIMESTAMP      | NOT NULL, DEFAULT NOW()        | Last update timestamp                 |

---

#### follows table

| Column Name    | Data Type  | Constraints                                      | Description                      |
|----------------|------------|--------------------------------------------------|----------------------------------|
| follower_id    | UUID       | PRIMARY KEY, FOREIGN KEY → users(user_id)        | User who is following            |
| following_id   | UUID       | PRIMARY KEY, FOREIGN KEY → users(user_id)        | User being followed              |
| created_at     | TIMESTAMP  | NOT NULL, DEFAULT NOW()                          | When follow relationship created |

---

## Environment Variables


```env
# Server Configuration
PORT=3000
NODE_ENV=production

# Database
DATABASE_URL=postgresql://username:password@rds-endpoint:5432/microtweet
DATABASE_POOL_SIZE=20
DATABASE_SSL=true

# Clerk Authentication
CLERK_SECRET_KEY=sk_live_xxxxxxxxxxxxx
CLERK_PUBLISHABLE_KEY=pk_live_xxxxxxxxxxxxx
CLERK_WEBHOOK_SECRET=whsec_xxxxxxxxxxxxx

# Logging
LOG_LEVEL=info
LOG_FORMAT=json

# CORS
CORS_ORIGIN=https://microtweet.com,https://app.microtweet.com
CORS_CREDENTIALS=true

# Rate Limiting
RATE_LIMIT_WINDOW=15m
RATE_LIMIT_MAX_REQUESTS=100
```

---

### Key Dependencies Explained

- **hono**: Lightweight web framework optimized for Bun/Edge
- **@hono/zod-validator**: Request validation middleware
- **@clerk/backend**: Official Clerk SDK for backend JWT verification
- **drizzle-orm**: TypeScript ORM with excellent Bun support
- **postgres**: PostgreSQL client for Bun
- **zod**: Runtime type validation and schema validation
- **pino**: Fast JSON logger

---

**Document Version**: 1.0
**Last Updated**: November 18, 2025
**Author**: Laxman Patel
