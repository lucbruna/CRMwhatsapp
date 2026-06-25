<div align="center">
  <h1>CRMwhatsapp</h1>
  <p><strong>Self-hostable CRM for WhatsApp Business — shared inbox, pipelines, broadcasts, and no-code automations.</strong></p>
  <p>
    <a href="https://nextjs.org"><img src="https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs" alt="Next.js 16"></a>
    <a href="https://supabase.com"><img src="https://img.shields.io/badge/Supabase-Postgres%20%2B%20Auth-3ecf8e?logo=supabase" alt="Supabase"></a>
    <a href="https://www.typescriptlang.org"><img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript" alt="TypeScript"></a>
    <a href="https://tailwindcss.com"><img src="https://img.shields.io/badge/Tailwind-v4-06B6D4?logo=tailwindcss" alt="Tailwind v4"></a>
    <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-violet" alt="License: MIT"></a>
  </p>
</div>

---

## Features

- **Shared Inbox** — Multiple agents working a single WhatsApp Business number with conversation assignment, status tracking, and notes.
- **Contacts & Tags** — Contact management with custom fields, CSV import, deduplication, and tag-based filtering.
- **Sales Pipelines** — Kanban-style deal management linked to conversations, with drag-and-drop stages.
- **Broadcasts** — Send Meta-approved message templates with delivery/read tracking and per-recipient variable substitution.
- **No-Code Automations** — Visual builder with triggers (inbound message, new contact, keyword, schedule), conditional branches, waits, and webhooks.
- **No-Code Flows** — Advanced visual workflow builder for complex conversation logic and multi-step sequences.
- **Real-Time Dashboard** — Response times, daily volume, pipeline value, and cross-module activity feed.
- **Team Accounts** — Role-based access (owner, admin, agent, viewer), invitation links, and account ownership transfer.
- **Public REST API** — Scoped, revocable API keys at `/api/v1` for building custom integrations.
- **Message Reactions** — Emoji reactions on messages with support for WhatsApp emojis.
- **Media Sharing** — Send and receive images, documents, audio, and video messages.
- **Security** — AES-256-GCM token encryption, RLS on every table, HMAC-verified webhooks, CSP headers, and rate limiting.

## Tech Stack

| Layer | Technology |
|---|---|
| **Framework** | [Next.js 16](https://nextjs.org) (App Router, React 19, Turbopack) |
| **Language** | [TypeScript](https://www.typescriptlang.org) |
| **Styling** | [Tailwind CSS v4](https://tailwindcss.com) |
| **UI Components** | [Radix UI](https://www.radix-ui.com) + [Tremor](https://tremor.so) |
| **Database** | [Supabase](https://supabase.com) (Postgres, Auth, Storage, Realtime) |
| **Charts** | [Recharts](https://recharts.org) |
| **Flow Builder** | [xyflow](https://xyflow.com) (React Flow) |
| **Drag & Drop** | [dnd-kit](https://dndkit.com) |
| **Testing** | [Vitest](https://vitest.dev) |
| **Linting** | [ESLint](https://eslint.org) + [Prettier](https://prettier.io) |

## Quick Start

### Prerequisites

- [Node.js](https://nodejs.org) >= 20
- [Supabase](https://supabase.com) project (free tier works)
- [Meta for Developers](https://developers.facebook.com) account (for WhatsApp Business API)

### Setup

```bash
# Clone the repository
git clone https://github.com/lucbruna/CRMwhatsapp.git
cd CRMwhatsapp

# Install dependencies
npm install

# Configure environment variables
cp .env.local.example .env.local
# Edit .env.local with your Supabase and Meta credentials

# Run database migrations
npm i -g supabase
supabase login
supabase link --project-ref <your-project-ref>
supabase db push

# Start development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). You'll be redirected to `/login` — create an account and get started.

### Available Scripts

| Script | Command | Description |
|---|---|---|
| `dev` | `next dev` | Start development server with Turbopack |
| `build` | `next build` | Production build |
| `start` | `next start` | Start production server |
| `lint` | `eslint` | Run linter |
| `typecheck` | `tsc --noEmit` | Type-check the codebase |
| `format` | `prettier --write .` | Format all files |
| `test` | `vitest run` | Run tests |
| `test:watch` | `vitest` | Run tests in watch mode |

## Environment Variables

See [`.env.local.example`](./.env.local.example) for a complete reference. Key variables:

| Variable | Required | Description |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | ✅ | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | ✅ | Supabase anonymous key |
| `SUPABASE_SERVICE_ROLE_KEY` | ✅ | Service role key (bypasses RLS) |
| `ENCRYPTION_KEY` | ✅ | 64-hex-char AES-256-GCM key for WhatsApp tokens |
| `META_APP_SECRET` | ✅ | Meta App Secret for webhook HMAC verification |
| `NEXT_PUBLIC_SITE_URL` | 🟡 | Canonical public URL (needed for background workers) |
| `META_APP_ID` | 🔵 | Meta App ID (needed for image-header templates) |
| `AUTOMATION_CRON_SECRET` | 🔵 | Secret for automation cron endpoint |

## Database

The project includes 26 migration files in [`supabase/migrations/`](./supabase/migrations/) covering the full schema:

- User profiles with avatar storage
- Contacts, tags (many-to-many), custom fields, notes
- Conversations and messages with rich content types
- WhatsApp configuration and message templates
- Sales pipelines with stages and deals
- Broadcasts with per-recipient tracking
- Automations and flows (no-code workflow engine)
- Account sharing, invitations, and member roles
- API keys with scoped permissions
- Realtime publication for conversations and messages

## WhatsApp Setup

1. Create a [Meta for Developers](https://developers.facebook.com) app
2. Set up WhatsApp Business API with a phone number
3. Configure the webhook endpoint: `https://your-domain.com/api/whatsapp/webhook`
4. Set the verify token (matching `verify_token` in your WhatsApp config)
5. Add environment variables to `.env.local`

> **Note**: WhatsApp message templates require Meta approval before they can be sent to customers.

## Project Structure

```
src/
├── app/                    # Next.js App Router pages and API routes
│   ├── (auth)/             # Login, signup, forgot password
│   ├── (dashboard)/         # Dashboard pages (inbox, contacts, pipelines, etc.)
│   ├── api/                # REST API routes
│   └── join/               # Invitation acceptance flow
├── components/
│   ├── ui/                 # Primitive UI components (Radix-based)
│   ├── layout/             # Header, sidebar, mode toggle
│   ├── inbox/              # Chat interface components
│   ├── pipelines/          # Kanban board components
│   ├── broadcasts/         # Broadcast creation wizard
│   ├── automations/        # Automation builder
│   ├── flows/              # Flow builder (visual workflow editor)
│   ├── contacts/           # Contact management
│   ├── dashboard/          # Dashboard widgets and charts
│   ├── settings/           # Settings panels
│   └── tremor/             # Chart components
├── hooks/                  # React hooks
├── lib/                    # Business logic and utilities
│   ├── supabase/           # Supabase client factories
│   ├── whatsapp/           # Meta API, encryption, templates
│   ├── automations/        # Automation engine
│   ├── flows/              # Flow engine
│   ├── auth/               # Auth, roles, account management
│   └── api/                # API utilities
└── types/                  # TypeScript type definitions
```

## Deployment

This application runs anywhere Node.js is supported:

- **VPS / Dedicated Server** — Build and start with `npm run build && npm start`
- **Vercel** — Connect your repository for automatic deployments
- **Railway / Render / Fly.io** — Standard Node.js deployment
- **Hostinger** — Managed Node.js hosting with one-click Git deploy

> Set environment variables through your hosting platform's dashboard. Never commit `.env.local` to the repository.

## API

The public REST API is available at `/api/v1` with scoped, revocable API keys:

```
GET  /api/v1/me          # Current user profile
GET  /api/v1/contacts    # List contacts (requires contacts:read scope)
POST /api/v1/contacts    # Create contact (requires contacts:write scope)
```

Full documentation: [`docs/public-api.md`](./docs/public-api.md)

## License

[MIT](./LICENSE) — free to use, modify, and deploy.

---

<p align="center">Built with ❤️ by <a href="https://github.com/lucbruna">lucbruna</a></p>
