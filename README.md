![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![SvelteKit](https://img.shields.io/badge/SvelteKit-FF3E00?logo=svelte&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?logo=fastify&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?logo=socket.io&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)

# HELEC

**Helpful E-commerce Live Engine for Customers**

A real-time AI-powered customer support chat agent for e-commerce stores. Users ask questions about products, shipping, returns, and payments. The AI responds with context-aware answers using conversation history.

[Live Demo](https://helec-frontend.vercel.app) | [Backend API](https://helec-backend.onrender.com)

![HELEC](images/hero.png)

![Architecture](images/architecture.png)

> Backend runs on Render free tier. First request after 15 minutes of inactivity takes 30 to 60 seconds to wake up. After that, responses are instant.

## What It Does

A floating chat widget sits in the bottom-right corner. Click it to start a conversation. The AI knows about products, shipping policies (free over $50), 30-day returns, warranty terms, and payment options (cards, PayPal, Apple Pay, Google Pay, Klarna). It remembers what you said earlier in the conversation.

Messages sync in real-time via WebSocket. Sessions persist across page refreshes using localStorage. The conversation history is stored in PostgreSQL.

## Architecture

```
packages/
  frontend/     SvelteKit 2.0 + Svelte 5 + TailwindCSS + DaisyUI
  backend/      Fastify 5.6 + Socket.IO + Prisma + Groq
  shared/       Shared TypeScript types
```

pnpm monorepo managed by Turbo. Docker Compose for local PostgreSQL.

### Frontend

| Tech | Purpose |
|------|---------|
| SvelteKit 2.0 (Svelte 5) | UI framework, 40% smaller bundle than React |
| TailwindCSS + DaisyUI | Styling and component library |
| Socket.IO Client | Real-time WebSocket communication |
| Vite 6.0 | Build tool |
| Vercel | Hosting |

Chat widget features: floating bubble, typing indicators, auto-scroll, session persistence, conversation reset, error toasts, mobile responsive.

### Backend

| Tech | Purpose |
|------|---------|
| Fastify 5.6 | Web framework, 2x faster than Express |
| Socket.IO 4.8 | WebSocket server |
| Prisma 6 | ORM with PostgreSQL |
| Groq SDK | LLM API (llama-3.3-70b) |
| Zod 4 | Input validation |
| Docker Compose | Local database |

### Database

```sql
Conversation (id, createdAt, updatedAt)
  └── Message (id, conversationId, content, senderType, createdAt)
```

Cascade delete on conversation removal.

### REST API

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | /api/chat/message | Send message, get AI response. Creates conversation if none exists. |
| GET | /api/chat/conversation/:id | Retrieve full conversation history. |
| GET | /health | Server status. |
| GET | /health/db | Database connectivity check. |

### Socket.IO Events

**Client sends:** join_conversation, send_message, typing

**Server sends:** new_message, typing, error, user_joined, user_left

### AI Configuration

| Setting | Value |
|---------|-------|
| Model | Groq llama-3.3-70b-versatile |
| Temperature | 0.7 |
| Max Tokens | 600 |
| Context | Last 10 messages loaded from database |
| System Prompt | 300+ lines covering products, shipping, returns, payments |

## Why These Choices

**Fastify over Express.** Fastify handles requests at 2x the throughput of Express. It has built-in TypeScript support and a modern plugin architecture.

**SvelteKit over React.** SvelteKit produces a 40% smaller bundle. No virtual DOM overhead. Svelte 5 runes provide clean reactivity with less boilerplate.

**Groq over OpenAI.** Groq runs inference at 10x the speed of OpenAI (100+ tokens per second). The free tier is generous. Quality is comparable for customer support conversations.

**pnpm over npm.** Faster installs due to content-addressable storage. Strict dependency resolution prevents phantom dependencies. Disk efficient across monorepo packages.

**Prisma over raw SQL.** Type-safe queries generated from the schema. Automatic TypeScript types. Migration system tracks schema changes.

## Getting Started

```bash
git clone https://github.com/harsh01369/helec.git
cd helec
pnpm install
cp packages/backend/.env.example packages/backend/.env
# Add your GROQ_API_KEY to .env
docker compose up -d
cd packages/backend && npx prisma migrate dev && cd ../..
pnpm dev
# Frontend: http://localhost:5173
# Backend: http://localhost:3000
```

**Prerequisites:** Node.js 20+, pnpm, Docker, a [Groq API key](https://console.groq.com/) (free).

## Tech Stack

| Layer | Technologies |
|-------|-------------|
| Frontend | SvelteKit, Svelte 5, TypeScript, TailwindCSS, DaisyUI, Socket.IO Client, Vite |
| Backend | Fastify, TypeScript, Socket.IO, Prisma, PostgreSQL, Groq AI, Zod |
| Infrastructure | pnpm, Turbo, Docker Compose, Vercel, Render |
