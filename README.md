# Multi-Agent-Studio

`Multi-Agent-Studio` is a multi-agent workspace built with `Mastra + Next.js`.

## Overview

- Multi-agent workspace and experimentation environment
- Chat, workflows, tools, RAG, and admin surfaces
- Integrated frontend and backend for local debugging
- Adapted for local model gateway configuration

## Stack

- `Next.js 16`
- `React 19`
- `TypeScript`
- `Mastra`
- `Better Auth`
- `TanStack Query`

## Local Start

```bash
npm install
npm run dev
```

For the lightweight Mastra entry:

```bash
npm run dev:mastra
```

For the full Mastra entry:

```bash
npm run dev:mastra:full
```

## Environment

The project uses the root `.env`.

Recommended keys:

- `OPENAI_API_KEY`
- `OPENAI_BASE_URL`
- `GOOGLE_API_KEY`
- `GROQ_API_KEY`
- `PINECONE_API_KEY`

Unused services can stay empty until you wire them in.

## Directories

- `app/`: frontend pages and presentation layer
- `src/mastra/`: main Mastra configuration and agents
- `src/mastra-local/`: lightweight local entry
- `lib/`: shared logic and hooks
- `ui/`: interface components
- `RUN_MULTI_AGENT_STUDIO.md`: supplemental local run notes

## Repository

- Repository: `https://github.com/heizguang/Multi-Agent-Studio`
- Site placeholder: `https://heizguang.github.io/Multi-Agent-Studio`

## Before Push

These folders are ignored and should not be uploaded:

- `.agent`
- `.agents`
- `.github`
- `.kilocode`
- `.mastra`
- `.next`
- `.sisyphus`
- `.storybook`
- `.trunk`
- `.windsurf`

You can continue a second cleanup pass later for public docs, screenshots, and workflow examples.# Multi-Agent-Studio
# Multi-Agent-Studio
