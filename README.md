# Syndication

The ultimate RSS feed aggregator and curation system. A macOS background process that intelligently summarizes feeds with Claude, publishes curated content, and learns from user feedback.

## Feature Overview

### Core App
- Import RSS feed collections in standard formats
- Store feed configs as YAML with metadata (frequency, topics, tags)
- Publish curated feeds at `rss.dwk.io` with token-based authentication
- Track user feedback (thumbs up/down) via Cloudflare Workers
- Refine curation logic based on feedback (saved as Markdown)

### News Feed (Hourly)
- Fetch configured News feeds every hour
- Claude API processes articles into a 1-page Markdown digest
- Sections organized journalistically with source links
- "Must Read" section for critical articles with social media discussions
- Prepend to RSS feed, publish at `rss.dwk.io/news`

### Podcast Feeds
- **News Podcast** — daily, consistent order (saved to YAML)
- **Magazine Podcast** — curated timely + interesting episodes
- **Short-form Feed** — bite-sized content for limited time

## Implementation Plan

**See [docs/implementation-plan.md](docs/implementation-plan.md) for detailed 5-phase roadmap.**

### Quick Start (Development)

```bash
# Install dependencies
npm install

# Compile TypeScript
npm run build

# Test feed manager CLI
npm run cli add-feed https://news.feed.url

# Dry run hourly fetch
npm run fetch-once

# Start daemon (launchd will handle ongoing)
npm run start-daemon
```

### Architecture

- **Daemon type**: Native macOS launchd (scheduled hourly)
- **Language**: TypeScript 5+ (Node.js 20+) with ES modules
- **Storage**: YAML configs + Markdown content (git-friendly)
- **Publishing**: HTTP POST to `rss.dwk.io` API endpoint
- **State**: Feeds, digests, feedback stored locally in `data/`

### Phase 1: Feed Management (MVP)

- [ ] YAML feed schema and validator
- [ ] RSS feed parser
- [ ] CLI for managing feeds (`bin/syndication-cli.js`)
- [ ] Comprehensive logging to `data/logs/`

### Phase 2: News Summarization

- [ ] Claude API integration
- [ ] Hourly feed fetcher
- [ ] Markdown digest generation
- [ ] RSS XML output format

### Phase 3: Publishing & Daemon

- [ ] API authentication and publishing
- [ ] launchd plist configuration
- [ ] Retry logic and error handling
- [ ] Monitoring/alerting

### Phase 4: Feedback System

- [ ] Cloudflare Worker endpoint
- [ ] Markdown feedback logs
- [ ] Feedback-based refinement

### Phase 5: Podcast Curation

- [ ] News podcast feed (daily)
- [ ] Magazine podcast (timely/interesting)
- [ ] Short-form digest

## Tech Stack

- **TypeScript 5+** — strict mode with ES modules
- **Node.js 20+** — runtime
- **node-fetch** — HTTP requests
- **xml2js** — RSS/XML parsing
- **js-yaml** — YAML parsing/generation
- **Claude API** — content summarization
- **Cloudflare Workers** — feedback handling
- **launchd** — scheduling (macOS native)

## Project Directories

```
.claude/        → Development preferences
bin/            → Entry points (CLI, daemon, launchd plist)
src/            → Business logic modules
data/           → Feed configs, generated content, logs
docs/           → Architecture & implementation details
```

## Getting Started

1. **Read** [docs/implementation-plan.md](docs/implementation-plan.md) for phases
2. **Check** [.claude/CLAUDE.md](.claude/CLAUDE.md) for coding preferences
3. **Start Phase 1** — feed management CLI