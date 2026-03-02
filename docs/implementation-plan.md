# Implementation Plan

## MVP: Feed Management (Phase 1)

### Goals
1. Import RSS feed URLs into a YAML config
2. Store feed metadata (frequency, topics, description)
3. Validate feeds and handle errors gracefully
4. Local storage only (no API publishing yet)

### Tasks
- [ ] **1.1** — Set up project structure (`src/`, `bin/`, `data/`, `dist/`)
- [ ] **1.2** — Create Feed YAML schema and validator
- [ ] **1.3** — Implement RSS feed parser (fetch + XML parsing)
- [ ] **1.4** — Build CLI for adding/listing feeds
- [ ] **1.5** — Add basic error handling and logging
- [ ] **1.6** — Test with sample feeds

### Output
- `data/feeds.yaml` — validated feed collection
- `dist/bin/cli.js` — compiled CLI to manage feeds
- Basic logging to `data/logs/`

---

## Phase 2: News Summarization

### Goals
1. Hourly fetch of configured news feeds
2. Claude API integration for summarization
3. Generate Markdown news digest
4. Prepare RSS feed output format

### Tasks
- [ ] **2.1** — Define TypeScript types for articles, digests, API responses
- [ ] **2.2** — Set up Claude API integration with types
- [ ] **2.3** — Implement feed fetcher (hourly task)
- [ ] **2.4** — Build summarization prompt and Claude call
- [ ] **2.5** — Generate Markdown digest with sections
- [ ] **2.6** — Create RSS XML from digest
- [ ] **2.7** — Store digests with timestamps in `data/digests/`
- [ ] **2.8** — Use Astro to build static site and emit RSS files
- [ ] **2.9** — Implement `src/scripts/fetch-feeds.ts` using `rss-parser` to write `public/news.xml`

### Output
- Hourly Markdown summaries in `data/digests/news/`
- RSS feed XML ready for publishing
- Digest structure: sections → articles → links back to source
- Compiled TypeScript in `dist/`
 - Static RSS files emitted to `public/` via Astro build
 - Feed generator script: `src/scripts/fetch-feeds.ts` (uses `rss-parser`)

---

## Phase 3: Publishing & API Integration

### Goals
1. Push generated feeds to rss.dwk.io via API
2. Set up API authentication (tokens)
3. Implement launchd daemon for hourly scheduling
4. Error recovery and monitoring

### Tasks
- [ ] **3.1** — Design API endpoint for feed publishing
- [ ] **3.2** — Implement publish function (HTTP POST with types)
- [ ] **3.3** — Add authentication (query parameter token)
- [ ] **3.4** — Create launchd plist for hourly scheduling
- [ ] **3.5** — Add retry logic and failure notifications
- [ ] **3.6** — Set up monitoring/alerting

### Output
- `dist/bin/daemon.js` — compiled main daemon entry point
- `com.dwk.syndication.plist` — launchd configuration
- Published feeds at `https://rss.dwk.io/news`

---

## Phase 4: Feedback & Refinement

### Goals
1. Track thumbs up/down interactions
2. Store feedback as Markdown logs
3. Update feed preferences based on feedback

### Tasks
- [ ] **4.1** — Design feedback Markdown schema
- [ ] **4.2** — Create Cloudflare Worker endpoint for feedback
- [ ] **4.3** — Store feedback logs in `data/feedback/`
- [ ] **4.4** — Implement feedback summary generation
- [ ] **4.5** — Refine Claude prompts based on feedback

### Output
- `data/feedback/*.md` — feedback logs by date
- Updated feed preferences in `data/feeds.yaml`
- Refined summarization based on user preferences

---

## Phase 5: Podcast Feed Curation

### Goals
1. Set up news podcast feed (daily, same order)
2. Build magazine podcast feed (timely + interesting)
3. Create short-form podcast feed

### Tasks
- [ ] **5.1** — Design podcast feed structure
- [ ] **5.2** — Map news articles to podcast episodes
- [ ] **5.3** — Implement magazine feed curation logic
- [ ] **5.4** — Generate short-form digest
- [ ] **5.5** — Publish podcast feeds

### Output
- News podcast feed: `https://rss.dwk.io/news-podcast`
- Magazine podcast feed: `https://rss.dwk.io/magazine`
- Short-form feed: `https://rss.dwk.io/short-form`

---

## Project Structure (Final)

```
.
├── .claude/
│   └── CLAUDE.md
├── bin/
│   ├── cli.ts
│   ├── daemon.ts
│   └── com.dwk.syndication.plist
├── src/
│   ├── feed-manager.ts
│   ├── feed-parser.ts
│   ├── claude-summarizer.ts
│   ├── feed-publisher.ts
│   ├── feedback-handler.ts
│   ├── types.ts
│   ├── utils.ts
│   └── scripts/
│       └── fetch-feeds.ts          ← Generates `public/news.xml` using `rss-parser`
├── dist/
│   ├── bin/
│   ├── src/
│   └── (compiled JavaScript)
├── public/
│   └── news.xml                   ← Generated RSS output (static)
├── data/
│   ├── feeds.yaml
│   ├── digests/
│   ├── feedback/
│   └── logs/
├── docs/
│   ├── implementation-plan.md
│   ├── architecture.md
│   └── api-spec.md
├── tsconfig.json
├── package.json
└── README.md
```

---

## Dependencies

```json
{
  "node-fetch": "^3.x",
  "xml2js": "^0.6.x",
  "js-yaml": "^4.x",
  "dotenv": "^16.x",
  "@types/node": "^20.x",
  "@types/js-yaml": "dev",
  "typescript": "^5.x",
  "tsx": "dev (for running .ts files directly)"
}
```

## Environment Setup
```bash
export CLAUDE_API_KEY=sk-...
export SYNDICATION_API_TOKEN=...
export SYNDICATION_API_URL=https://rss.dwk.io
```

---

## Timeline
- **Week 1**: Phase 1 (Feed Management)
- **Week 2**: Phase 2 (News Summarization)
- **Week 3**: Phase 3 (Publishing & Daemon)
- **Week 4+**: Phases 4–5 (Feedback, Podcasts)
