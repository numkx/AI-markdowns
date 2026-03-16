# AGENTS.md

## Purpose
This project is a web application with authentication, authorization, user management, and protected application routes.

The codebase must remain structured, secure, and predictable.  
Agents should preserve clear boundaries between frontend, backend, database, authentication, and authorization logic.

Do not weaken security, bypass validation, or mix unrelated layers unless explicitly instructed.

---

## Stack
Typical stack may include:

- frontend: TypeScript / JavaScript
- backend: TypeScript, Go, or Python
- database: PostgreSQL
- API style: REST
- auth: session-based auth or JWT-based auth
- password hashing: bcrypt or equivalent secure password hashing library

Possible frameworks depending on the project:
- React / Next.js / Vue / Angular
- Express / Fastify / NestJS
- Go net/http / Fiber / Gin
- FastAPI / Flask / Django

---

## Architecture

Typical application structure:

apps/
    web/
    api/

or

src/
    frontend/
    backend/
    db/

or

web/
api/
db/

Common logical layers:

- frontend: UI, routing, forms, session state
- backend routes/controllers: HTTP layer
- services: business logic
- auth: login, registration, token/session handling
- repositories/db: database access
- models/schema: typed contracts and validation

Keep these layers separated.

---

## Hard Rules

- Do not store plain text passwords.
- Passwords must be hashed using bcrypt or an equivalent secure algorithm.
- Do not implement custom cryptography.
- Authentication checks must happen before protected actions.
- Authorization checks must happen before privileged actions.
- Protected routes must not rely only on frontend checks.
- Backend must validate all external input.
- Do not trust client-supplied roles or permissions.
- Do not expose password hashes, secrets, tokens, or internal auth state in API responses.
- Do not bypass middleware or guards for protected endpoints.
- Do not change auth/session/token format unless explicitly instructed.
- PostgreSQL must be used for relational persistence.

---

## Data Schema

Typical database tables:

### Users
- `id` primary key
- `username`
- `email` unique
- `password_hash`
- `created_at`
- `updated_at`

### Roles
- `id` primary key
- `role_name`

Examples:
- `admin`
- `user`
- `moderator`

### User_Roles
- `user_id` foreign key to users
- `role_id` foreign key to roles

This table maps users to roles.

### Sessions or Tokens
- `id` primary key
- `user_id` foreign key
- `token` or `token_hash`
- `expires_at`
- optional metadata such as `created_at`, `revoked_at`, `ip_address`, `user_agent`

General schema rules:

- use `snake_case`
- every table should have a primary key
- foreign keys should be explicit
- frequently queried foreign keys should be indexed
- email should be unique where user identity depends on it
- never store raw passwords
- prefer token hashes over storing raw long-lived tokens when possible

---

## Common API Routes

Routes should usually be prefixed with `/api` or `/api/v1`.

### Authentication
- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/logout`

Optional routes:
- `POST /api/auth/refresh`
- `POST /api/auth/forgot-password`
- `POST /api/auth/reset-password`

### User Resource
- `GET /api/users/me`
- `PUT /api/users/me`

Optional admin routes:
- `GET /api/users`
- `GET /api/users/:id`
- `PUT /api/users/:id`
- `DELETE /api/users/:id`

### Example App Logic
- `GET /api/posts`
- `POST /api/posts`
- `PUT /api/posts/:id`
- `DELETE /api/posts/:id`

General API rules:

- use clear REST-style route naming
- use correct HTTP verbs
- validate request body, params, and query inputs
- protected write operations must require authentication
- privileged operations must require authorization

---

## Authentication and Security Structure

Authentication rules:

- user registration must validate required fields
- passwords must be hashed before storage
- login must verify credentials securely
- sessions/tokens must have expiration behavior
- logout must invalidate session/token according to project design

Authorization rules:

- use RBAC or explicit permission checks
- backend must enforce role checks
- frontend role checks are only for UX and must not be the only protection
- admin-only routes must require explicit admin authorization
- sensitive actions should verify ownership or permission scope

Security rules:

- use secure cookies if cookie auth is used
- use HTTP-only cookies where applicable
- protect against common web vulnerabilities
- do not leak whether a username/email exists unless product requirements explicitly allow it
- avoid verbose auth error details that help attackers
- rate limiting should be considered for login and registration endpoints
- validate and sanitize external input at boundaries

---

## Frontend Routing

Typical SPA routes:

- `/`
- `/login`
- `/register`
- `/dashboard`
- `/admin`

Routing rules:

- public pages can be accessed without auth
- protected pages must require authenticated state
- role-restricted pages must require the correct role
- frontend redirects should improve UX but never replace backend authorization
- session state should be derived from validated backend auth state

---

## Architectural Flow

Typical protected request flow:

1. user requests a page or action
2. frontend checks whether auth state exists
3. protected API request is sent with session cookie or token
4. backend validates session/token
5. backend loads user identity and permissions
6. backend validates input
7. backend performs authorization check
8. backend queries or modifies the database
9. backend returns JSON response or an appropriate error

Common auth-related responses:

- `401 Unauthorized` for missing or invalid authentication
- `403 Forbidden` for authenticated users without permission
- `400 Bad Request` for invalid input
- `404 Not Found` when the resource does not exist
- `409 Conflict` for unique constraint or duplicate resource issues

---

## Preferred Patterns

- keep route handlers/controllers thin
- place business logic in services
- place database access in repositories or db modules
- validate input at the request boundary
- use typed request/response models where possible
- use explicit auth middleware or guards
- centralize permission checks when practical
- keep frontend auth state predictable and minimal
- use dedicated DTOs or schemas instead of passing raw database rows directly to the UI

---

## Avoid

- storing plain text passwords
- trusting frontend-only authorization
- placing business logic directly in route handlers
- embedding raw SQL or ORM logic all over the app
- returning inconsistent response shapes
- exposing internal auth details in errors
- mixing session logic and unrelated app logic in one file
- using `is_admin` everywhere when proper roles/permissions exist
- directly trusting client-provided user IDs for sensitive actions
- long-lived insecure tokens without expiration or revocation strategy

---

## Validation

Before finalizing auth or user-management changes:

- run backend tests
- run frontend tests if auth UI changed
- run database migrations locally
- verify protected routes
- verify role-restricted routes
- verify registration, login, logout, and profile flows
- verify invalid credentials and expired session behavior

Typical commands depend on the stack.

Examples:
- `npm test`
- `pnpm test`
- `pytest`
- `go test ./...`
- `npm run build`
- `pnpm tsc --noEmit`
- migration command for the project

---

## Edit Scope

Safe to modify for normal work:

- auth service logic
- user service logic
- route/controller wiring
- frontend auth pages
- validation schemas
- tests
- new migrations

Be cautious when modifying:

- password hashing logic
- token/session issuance and validation
- authorization middleware
- role mapping logic
- database schema for users, roles, and sessions
- shared API response contracts
- environment variable names and secret handling

---

## Output Expectations

When proposing changes:

1. preserve authentication and authorization boundaries
2. keep backend enforcement explicit
3. use migrations for schema changes
4. explain security impact if auth behavior changes
5. keep diffs narrow and local
6. add or update tests when behavior changes

---

## Task Patterns

### Add registration
1. define request validation
2. validate username/email/password rules
3. hash password
4. insert user record
5. assign default role if applicable
6. create session/token if product flow requires auto-login
7. return safe user response
8. add tests

### Add login
1. validate input
2. load user by email or username
3. verify password hash
4. create session/token
5. return safe auth response
6. add tests for success and failure cases

### Add protected route
1. define route
2. require auth middleware
3. validate request input
4. load current user context
5. perform service logic
6. return typed/safe response
7. add tests for unauthorized and authorized access

### Add admin-only route
1. define route
2. require auth middleware
3. require admin role or permission
4. validate request input
5. perform service logic
6. return safe response
7. add tests for unauthorized, forbidden, and allowed cases

### Add a user profile update flow
1. validate allowed fields
2. authenticate current user
3. ensure only permitted fields are editable
4. update user record safely
5. return sanitized profile response
6. add tests

### Add a session/token table
1. create migration
2. define expiration behavior
3. define revocation or invalidation behavior
4. ensure lookup path is indexed
5. update auth flow to use it
6. add tests

---

## Examples

### Good Changes
- add a migration for a `sessions` table
- add `GET /api/users/me` with auth middleware
- add role checks for `/admin`
- return sanitized user objects without password hashes
- move auth logic out of controllers into services

### Bad Changes
- storing passwords in plain text
- trusting frontend route protection as the only security layer
- returning password hashes in API responses
- checking admin access only in the UI
- mixing auth, database, and business logic in one oversized route file
