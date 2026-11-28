# TaskFlow API

REST API for a project and task management app, built with Express, TypeScript, Prisma and PostgreSQL.
The current version covers the data model and authentication.

## Stack

- Node.js, Express 5, TypeScript
- PostgreSQL (Supabase) + Prisma ORM
- JWT authentication, bcrypt password hashing, Zod validation

## What's implemented

- Database schema: users, projects, project members (roles: OWNER / ADMIN / MEMBER), tasks (status, priority, due date, assignee) + seed data
- `POST /auth/register` – create an account (validated input, hashed password)
- `POST /auth/login` – log in, returns a JWT (15 min)
- `requireAuth` middleware – protects routes with `Authorization: Bearer <token>`
- `GET /auth/me` – returns the logged-in user (protected)
- `GET /health` – health check

## Run locally

```bash
cd api
npm install
cp .env.example .env        # fill in DATABASE_URL and JWT_SECRET
npx prisma migrate dev      # create tables
npx prisma db seed          # sample data
npm run dev                 # starts on http://localhost:3000
```

## Example

```bash
# register
curl -X POST http://localhost:3000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"secret123","name":"User"}'

# log in
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"secret123"}'

# use the token
curl http://localhost:3000/auth/me \
  -H "Authorization: Bearer <token>"
```

## Roadmap

- Refresh tokens in httpOnly cookies + logout
- Projects and Tasks CRUD endpoints with role-based access
- Tests (Vitest + Supertest)
- Deployment
