# Architecture

## System Overview

Syndication is a macOS background process (launchd) that:
1. **Ingests** RSS feeds from configured sources
2. **Aggregates** articles and episodes
3. **Summarizes** with Claude AI on a schedule
4. **Publishes** curated feeds to `rss.dwk.io`
5. **Learns** from user feedback (thumbs up/down)

## Data Flow

```
[RSS Sources]
     ↓
[Feed Parser] → [Feed Manager] ← [Feedback]
     ↓
[Claude Summarizer]
     ↓
[Feed Publisher] → [API] → rss.dwk.io
     ↓
[User Feedback] → [Feedback Handler] → [Preferences Update]
```

## Core Modules

### 1. Feed Manager (`src/feed-manager.ts`)
Manages the feed collection stored in `data/feeds.yaml`.

**Responsibilities:**
- Parse and validate YAML feed configuration
- Track feed metadata (URL, frequency, topics, description)
- List, add, remove, and update feeds
- Handle errors gracefully

**Interface:**
```typescript
import { FeedManager } from './src/feed-manager.js';

const fm = new FeedManager('data/feeds.yaml');
await fm.load();
fm.addFeed({
  url: 'https://...',
  frequency: 'hourly',
  topics: ['tech', 'news'],
  description: '...',
});
await fm.save();
```

**YAML Schema:**
```yaml
feeds:
  - id: hnews-1
    url: https://news.ycombinator.com/rss
    frequency: hourly
    topics: [tech, startups]
    description: Hacker News

preferences:
  include_topics: [tech, business]
  exclude_topics: [opinion]
  feedback_preference: detailed
```

---

### 2. Feed Parser (`src/feed-parser.ts`)
Fetches and parses RSS/Atom feeds.

**Responsibilities:**
- Fetch feed XML from URL
- Parse HTML → structured article object
- Extract: title, description, link, pub_date, author
- Cache parsed feeds to avoid repeated fetches
- Handle network errors and malformed feeds

**Implementation note:** for quick, robust RSS parsing use the top-rated `rss-parser` npm package in the feed fetcher and generator scripts. The build-time script (`src/scripts/fetch-feeds.ts`) will use `rss-parser` to normalize feed entries and write static RSS XML to `public/news.xml` for Astro to serve.

**Interface:**
```typescript
import { FeedParser, type Article } from './src/feed-parser.js';

const parser = new FeedParser();
const articles: Article[] = await parser.fetch('https://...');
// Returns: [{ title, description, link, author, pubDate, source }, ...]
```

---

### 3. Claude Summarizer (`src/claude-summarizer.ts`)
Calls Claude API to summarize and curate content.

**Responsibilities:**
- Build summarization prompts from articles
- Call Claude API with appropriate model/tokens
- Format output as Markdown with sections
- Handle API rate limits and errors
- Log usage and tokens

**Interface:**
```typescript
import { ClaudeSummarizer, type NewsDigest } from './src/claude-summarizer.js';

const summarizer = new ClaudeSummarizer(apiKey);
const digest: NewsDigest = await summarizer.summarizeNews(articles, userPreferences);
// Returns: { markdown: '...', sections: [...], tokens: 1234 }
```

**Prompt Strategy:**
- Input: filtered articles that match user preferences
- Output: Markdown with:
  - Headline + date
  - Journalistic sections (politics, tech, business, etc.)
  - Each section has articles with source links
  - Optional "Must Read" section with key stories

---

### 4. Feed Publisher (`src/feed-publisher.ts`)
Generates RSS/JSON feeds and publishes to API.

**Responsibilities:**
- Convert Markdown digest → RSS XML
- Track published feed versions with timestamps
- Publish to `rss.dwk.io` via HTTP API
- Store local copies in `data/digests/`
- Handle API authentication (tokens)

**Interface:**
```typescript
import { FeedPublisher } from './src/feed-publisher.js';

const publisher = new FeedPublisher(apiToken, apiUrl);
const digest = { /* markdown digest */ };
await publisher.publish('news', digest); // POST to API
await publisher.saveLocal('data/digests/news/', digest);
```

**Output Formats:**
- RSS XML (standard RSS 2.0)
- JSON Feed (optional, for podcast feeds)

---

## Static Site & Feed Generation (Astro)

We use Astro to produce a small static site and to emit RSS feed files during the build. The feed generation workflow:

- `src/scripts/fetch-feeds.ts` (TypeScript) — fetch configured feeds using `rss-parser`, summarize or format entries, and write `public/news.xml`.
- `package.json` build script runs the feed generator prior to `astro build` so the generated RSS is included in the published `dist/`/`public/` output.
- Optionally, Astro pages can render human-readable HTML digests that mirror the RSS content.

Benefits:
- Simple static hosting of feeds
- Deterministic build output integrated with the TypeScript toolchain
- Works well with `launchd` for scheduled regenerations and deployments

---

### 5. Feedback Handler (`src/feedback-handler.ts`)
Processes thumbs up/down votes and updates preferences.

**Responsibilities:**
- Receive feedback from Cloudflare Worker
- Parse feedback: article ID, reaction, comment
- Log feedback to Markdown files
- Generate preference summaries
- Suggest prompt refinements

**Interface:**
```typescript
import { FeedbackHandler, type Feedback } from './src/feedback-handler.js';

const handler = new FeedbackHandler('data/feedback/');
await handler.recordFeedback({
  articleId: '...',
  reaction: 'up' | 'down',
  comment: '...',
});
await handler.generateSummary();
```

**Feedback Storage** (`data/feedback/YYYY-MM-DD.md`):
```markdown
## 2026-02-28

### 👍 Liked
- Article: "Title" (source: hnews-1)
  Link: https://...

### 👎 Disliked
- Article: "Title" (source: reddit-news)
  Reason: Too speculative
  Link: https://...
```

---

### 6. Utils & Helpers (`src/utils.ts`)
- YAML read/write helpers
- Markdown generation utilities
- HTTP request wrapper (with retries)
- Logging setup
- Date/time formatting

---

## Scheduling: Launchd

**Entry point:** `bin/daemon.ts` (compiled to `dist/bin/daemon.js`)  
**Config:** `bin/com.dwk.syndication.plist`

The plist defines:
- Command: `node /path/to/dist/bin/daemon.js`
- Frequency: Every 3600 seconds (1 hour)
- Restart on failure
- Logging to `data/logs/daemon.log`

**Run the daemon:**
```bash
npm run build
launchctl load ~/Library/LaunchAgents/com.dwk.syndication.plist
```

---

## Error Handling & Recovery

1. **Network failures**: Retry with exponential backoff
2. **Malformed feeds**: Skip article, log warning, continue
3. **API failures**: Queue for next run, alert admin
4. **Rate limits**: Respect backoff headers, pause gracefully
5. **Disk errors**: write to fallback location, log critical

---

## Storage Layout

```
data/
├── feeds.yaml              ← Feed configs + user preferences
├── logs/
│   ├── daemon.log          ← launchd output & timing
│   ├── summarizer.log      ← API calls & token usage
│   └── errors.log          ← errors & retries
├── digests/
│   ├── news/
│   │   ├── 2026-02-28.md
│   │   └── 2026-02-27.md
│   └── magazine/
│       ├── 2026-02-28.md
│       └── ...
└── feedback/
    ├── 2026-02-28.md       ← Daily feedback log
    ├── 2026-02-27.md
    └── summary.md          ← Preferences update
```

---

## API Endpoints (rss.dwk.io)

### Publish Feed
```
POST /api/feeds/{feedType}
Authorization: Bearer {token}

Body:
{
  "title": "Daily News Digest",
  "description": "...",
  "rss": "<rss>...</rss>",
  "timestamp": "2026-02-28T12:00:00Z"
}

Response:
{
  "url": "https://rss.dwk.io/news",
  "updated": true
}
```

### Feedback Collection (Cloudflare Worker)
```
POST /feedback
{
  "feedId": "...",
  "articleId": "...",
  "reaction": "up|down",
  "comment": "optional",
  "timestamp": "..."
}
```

---

## Development Workflow

1. **Implement Phase 1** (Feed Manager + CLI)
   - Test with manual feed imports
   - Validate YAML schema

2. **Add Phase 2** (Summarization)
   - Test Claude integration locally
   - Validate digest output

3. **Implement Phase 3** (Publishing + Daemon)
   - Deploy API endpoint (or mock)
   - Install launchd plist
   - Monitor logs

4. **Iterate Phases 4–5** (Feedback, Podcasts)
   - Refine based on real usage
   - Optimize prompt engineering
