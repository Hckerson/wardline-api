# Wardline

API

*Wardline API: the hospital management backend for appointments, clinical records and role-based staff access.*

Wardline API is a NestJS service over PostgreSQL (Prisma) that runs the core of a hospital platform: patients book, cancel and reschedule appointments with doctors, doctors issue prescriptions and write clinical records, and nurses and doctors read patient records, all behind session-based authentication with role checks. The data model is broader than the endpoints: it also covers billing, nurses, audit logs and geo data, which have schema models but no API yet.

## Features

- **Appointments with slot holds**: patients book a doctor at a time inside a transaction that places a short-lived hold, so two bookings cannot claim the same slot; cancel and reschedule are supported, and doctors can cancel or end an appointment.
- **Prescriptions and clinical records**: doctors issue medications and create records against an appointment; patients file medical records.
- **Record access by role**: nurses and doctors list a patient's records or fetch a single one.
- **Doctor directory and departments**: list and filter doctors, look one up by id; admins create departments and list admins.
- **Role-based access control**: a global guard enforces `ADMIN`, `DOCTOR`, `NURSE` and `PATIENT` roles per route.
- **Authentication**: local email and password, GitHub and Google OAuth, email verification, password reset links, and TOTP two-factor setup with QR codes.
- **Session security**: Redis-backed `express-session` cookies (httpOnly, secure in production), a device fingerprint stored on the session, login-alert emails, and rate limiting on auth routes.
- **Email notifications**: doctors are emailed when appointments are booked or cancelled (Gmail via Nodemailer).

## Stack

- NestJS 11 on Express 5, TypeScript
- PostgreSQL with Prisma 6
- Redis for sessions (`connect-redis`)
- Passport (local, GitHub, Google), Speakeasy and `qrcode` for TOTP
- Nodemailer, Winston logging, `@nestjs/throttler`
- Swagger via `@nestjs/swagger`
- Jest and Supertest

## Getting started

Prerequisites: Node.js 20+, pnpm, PostgreSQL and Redis.

```bash
pnpm install          # also runs prisma generate
# create .env with the variables in the Environment table (no example file is committed)
pnpm prisma migrate deploy
pnpm start:dev
```

The server listens on `PORT` (default `3000`) and `HOST` (default `0.0.0.0`). Swagger UI is served at `http://localhost:3000/api`.

## Environment

| Name | Purpose |
| --- | --- |
| `PORT` | HTTP port |
| `HOST` | Bind address |
| `NODE_ENV` | Enables secure cookies in `production` |
| `BASE_URL` | Public base URL used in verification links |
| `DATABASE_URL` | PostgreSQL connection string |
| `REDIS_USERNAME` | Redis user for the session store |
| `REDIS_PASSWORD` | Redis password |
| `REDIS_HOST` | Redis host |
| `REDIS_PORT` | Redis port |
| `COOKIE_SECRET` | Session and token signing secret (required) |
| `GITHUB_CLIENT_ID` | GitHub OAuth client id |
| `GITHUB_CLIENT_SECRET` | GitHub OAuth client secret |
| `GITHUB_CALLBACK_URL` | GitHub OAuth callback |
| `GOOGLE_CLIENT_ID` | Google OAuth client id |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret |
| `GOOGLE_CALLBACK_URL` | Google OAuth callback |
| `AUTHORIZATION_URL` | OAuth authorization endpoint for the Google strategy |
| `TOKEN_URL` | OAuth token endpoint for the Google strategy |
| `APP_USERNAME` | Gmail account used to send email |
| `APP_PASSWORD` | Gmail app password |
| `SENDER_EMAIL` | From address on outgoing email |
| `IP_API_KEY` | IP geolocation API key (provider present, not yet wired in) |

## Scripts

| Script | Purpose |
| --- | --- |
| `pnpm start` | Start the server |
| `pnpm start:dev` | Start with SWC and watch mode |
| `pnpm start:debug` | Start in debug and watch mode |
| `pnpm start:prod` | Run the compiled build from `dist/` |
| `pnpm build` | Compile with the Nest CLI |
| `pnpm prisma:generate` | Generate the Prisma client |
| `pnpm lint` | ESLint with autofix |
| `pnpm format` | Prettier over `src` and `test` |
| `pnpm test` | Unit tests |
| `pnpm test:watch` | Unit tests in watch mode |
| `pnpm test:cov` | Unit tests with coverage |
| `pnpm test:debug` | Unit tests under the Node inspector |
| `pnpm test:e2e` | End-to-end tests |
