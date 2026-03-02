# CLAUDE.md — Syndication Project

## Overview
Background process that runs on macOS via launchd to aggregate, summarize, and publish RSS feeds.

## Architecture Decisions
- **Daemon**: launchd plist (native macOS scheduling)
- **Storage**: YAML files for feed configs + Markdown for content
- **Publishing**: Push generated feeds to rss.dwk.io API endpoint
- **MVP Priority**: Feed management (import/save) first, then news summarization

## Tech Preferences
- **TypeScript** — strict mode, ES modules with `import/export`
- **Node.js 20+** with native APIs where possible
- **Vanilla code** — no frameworks, functional approach
- **Markdown** — for content generation and documentation
- **YAML** — for feed configs and preferences
- **Fetch API** — for HTTP calls and API interactions

## Development Approach
- `src/` — business logic (feed parsing, Claude integration, YAML management)
- `bin/` — CLI entry points and daemon scheduler
- `data/` — YAML configs, generated feeds, feedback logs
- TypeScript compilation to `dist/` before running
- Tests with Vitest when needed

## Key Modules (to Build)
1. **FeedManager** — import/parse/manage RSS feeds in YAML
2. **ClaudeSummarizer** — hourly news digest summarization
3. **FeedPublisher** — generate RSS/JSON and publish to API
4. **FeedbackHandler** — track thumbs up/down via Markdown logs
5. **FeedParser** — fetch and parse RSS/Atom feeds

## Coding Style
- Be concise. Functional over fancy.
- Use proper TypeScript types; avoid `any` where possible.
- Fix nearby issues opportunistically (dead code, formatting).
- Use async/await for I/O.
- Keep modules focused and testable.
- Compile in strict mode with noImplicitAny enabled.

## Git Workflow
- Conventional commits: `feat:`, `fix:`, `docs:`, `refactor:`, etc.
- Keep commits atomic and descriptive.
