# SpecDriven AI

A real-time, collaborative workspace for designing software systems. You describe a system in plain English, an AI agent draws it as an architecture diagram on a shared canvas, your team refines it together, and the app turns the final diagram into a Markdown technical spec.

**Live demo:** https://spec-driven-app-w-ith-a-iagents.vercel.app (sign up to try it)

I built it with [Claude Code](https://claude.com/claude-code) using spec-driven development. I chose the stack and wrote the context files the agent reads before every change. Each feature has its own spec, and a progress tracker records what was built and how it was checked.

## Features

- **Projects and sharing:** sign in, create projects and invite collaborators by email.
- **Shared canvas:** live cursors and presence, shapes, colours and labelled edges, with autosave.
- **Starter designs:** start from a ready-made microservices, CI/CD pipeline or event-driven layout.
- **AI architect:** describe a system and the agent adds nodes and edges to the shared canvas, where everyone sees them appear.
- **Spec generation:** turn the diagram into a Markdown technical spec, saved to the project, to preview or download.

## Stack

| Area | Tool |
|---|---|
| App | Next.js 16 (App Router), React 19, TypeScript |
| UI | Tailwind CSS 4, shadcn/ui, React Flow |
| Auth | Clerk |
| Real-time collaboration | Liveblocks |
| Database | PostgreSQL with Prisma 7 |
| Background AI jobs | Trigger.dev, Vercel AI SDK with Google Gemini |
| File storage | Vercel Blob (canvas snapshots and generated specs) |

## Run it locally

You need Node.js 20 or newer and accounts for Clerk, Liveblocks, Trigger.dev, Vercel Blob and Google AI Studio, plus a PostgreSQL database.

1. Install dependencies. This also generates the Prisma client.

   ```bash
   npm install
   ```

2. Create `.env.local` with these keys:

   ```bash
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
   CLERK_SECRET_KEY=
   NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
   NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
   DATABASE_URL=
   LIVEBLOCKS_SECRET_KEY=
   TRIGGER_SECRET_KEY=
   BLOB_READ_WRITE_TOKEN=
   GOOGLE_GENERATIVE_AI_API_KEY=
   ```

3. Create the database tables.

   ```bash
   npx prisma migrate dev
   ```

4. Start the app and the background worker in two terminals.

   ```bash
   npm run dev
   ```

   ```bash
   npm run dev:trigger
   ```

5. Open http://localhost:3000 and sign up.

## How it's built with AI agents

The agent never starts from a blank page. [`AGENTS.md`](AGENTS.md) tells it to read six context files, in order, before it writes code or makes an architecture decision:

| File | What it holds |
|---|---|
| [`context/project-overview.md`](context/project-overview.md) | Product, goals, features and scope |
| [`context/architecture-context.md`](context/architecture-context.md) | System boundaries, storage model and invariants |
| [`context/ui-context.md`](context/ui-context.md) | Theme, typography, canvas design and component conventions |
| [`context/code-standards.md`](context/code-standards.md) | Implementation rules |
| [`context/ai-workflow-rules.md`](context/ai-workflow-rules.md) | How to scope work, when to split it, what to do when a requirement is missing |
| [`context/progress-tracker.md`](context/progress-tracker.md) | What's done, how it was verified, open questions and next steps |

Each feature was built from its own spec in [`context/feature-specs/`](context/feature-specs/), from `01-design-system.md` to `29-spec-ui-integration.md`. The workflow rules keep each step small: one feature unit at a time, never UI and background-job changes in the same step, and no behaviour invented that the context files don't define. When the agent finds a gap, it adds an open question to the progress tracker before it continues.

To add a feature, write a new spec in `context/feature-specs/`, then ask your agent to implement it. It will read the context files first and update the progress tracker when it's done.

## Project layout

| Path | What it is |
|---|---|
| `app/` | Routes: sign-in, the editor, and API routes for projects, AI and Liveblocks auth |
| `components/editor/` | Canvas, toolbars, AI sidebar, dialogs |
| `components/ui/` | shadcn/ui components, kept unmodified |
| `lib/` | Data access, project permissions, storage and AI clients |
| `src/trigger/` | Background tasks: `design-agent` and `generate-spec` |
| `prisma/` | Schema (projects, collaborators, specs, task runs) and migrations |
| `context/` | The agent's context files and feature specs |
