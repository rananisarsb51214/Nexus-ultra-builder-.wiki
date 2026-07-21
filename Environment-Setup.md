# Environment Setup

## Overview

This guide explains how to configure a local development environment for Nexus Ultra Builder. The goal is to provide a consistent, secure, and production-ready setup for all contributors.

---

# System Requirements

## Operating Systems

- Windows 11
- macOS (Latest Stable)
- Ubuntu 22.04+ (Recommended)
- Other modern Linux distributions

---

# Required Software

Install the latest stable versions of:

- Git
- Node.js (LTS)
- pnpm
- Docker Desktop
- PostgreSQL (Optional for local development)
- Visual Studio Code
- GitHub CLI (Optional)

---

# Recommended VS Code Extensions

- ESLint
- Prettier
- Tailwind CSS IntelliSense
- TypeScript and JavaScript Language Features
- GitLens
- Docker
- Prisma (if used)
- EditorConfig

---

# Clone Repository

```bash
git clone https://github.com/rananisarsb51214-web/Nexus-ultra-builder.git

cd Nexus-ultra-builder
```

---

# Install Dependencies

```bash
pnpm install
```

---

# Environment Variables

Create a local environment file.

```
.env.local
```

Example:

```env
NODE_ENV=development

NEXT_PUBLIC_APP_NAME=Nexus Ultra Builder

NEXT_PUBLIC_APP_URL=http://localhost:3000

DATABASE_URL=

DIRECT_URL=

SUPABASE_URL=

SUPABASE_ANON_KEY=

SUPABASE_SERVICE_ROLE_KEY=

OPENAI_API_KEY=

ANTHROPIC_API_KEY=

GOOGLE_API_KEY=

GITHUB_TOKEN=

VERCEL_TOKEN=

NEXTAUTH_SECRET=

NEXTAUTH_URL=http://localhost:3000
```

Never commit `.env.local` or any secrets to version control.

---

# Install Git Hooks (Optional)

```bash
pnpm prepare
```

---

# Run Development Server

```bash
pnpm dev
```

Application URL:

```
http://localhost:3000
```

---

# Build Project

```bash
pnpm build
```

---

# Start Production Server

```bash
pnpm start
```

---

# Lint Code

```bash
pnpm lint
```

---

# Type Check

```bash
pnpm typecheck
```

---

# Format Code

```bash
pnpm format
```

---

# Run Tests

Unit Tests

```bash
pnpm test
```

Integration Tests

```bash
pnpm test:integration
```

End-to-End Tests

```bash
pnpm test:e2e
```

---

# Docker

Build

```bash
docker compose build
```

Run

```bash
docker compose up
```

Stop

```bash
docker compose down
```

---

# Database Setup

Create database migrations.

```bash
pnpm db:migrate
```

Seed database.

```bash
pnpm db:seed
```

Reset database.

```bash
pnpm db:reset
```

> Replace these commands with the migration tooling actually used by the project (for example, Prisma, Drizzle, or Supabase CLI).

---

# Project Structure

```text
apps/
packages/
docs/
scripts/
database/
public/
tests/
```

---

# Development Workflow

1. Clone repository
2. Install dependencies
3. Configure `.env.local`
4. Start database (if required)
5. Run development server
6. Develop feature
7. Run linting
8. Run type checking
9. Run tests
10. Commit changes
11. Open Pull Request

---

# Security Checklist

- Never commit secrets.
- Use environment variables.
- Rotate API keys regularly.
- Enable MFA on GitHub.
- Review dependencies for vulnerabilities.
- Validate all user input.

---

# Troubleshooting

## Dependency Issues

```bash
pnpm install
```

## Clear Cache

```bash
pnpm store prune
```

## Reinstall Dependencies

```bash
rm -rf node_modules
pnpm install
```

---

# Best Practices

- Use the latest LTS version of Node.js.
- Keep dependencies updated.
- Run linting and tests before committing.
- Follow the Coding Standards.
- Document configuration changes.
- Use feature branches for new development.

---

# Related Pages

- [[Getting Started]]
- [[Project Overview]]
- [[Development Workflow]]
- [[Coding Standards]]
- [[Architecture]]
- [[Database]]
- [[Next.js]]
- [[TypeScript]]
- [[Deployment]]
- [[Contributing]]