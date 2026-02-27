# ContentForge

Multi-platform content automation engine that generates branded social media assets from a single data source and publishes across Instagram, Pinterest, Twitter/X, and Facebook on schedule. Built as a standalone Node.js system with a React 19 dashboard.

Built in 8 days. Source code is private. This repo documents the architecture, technical decisions, and implementation details.

[Parent Project: Bhairav Aaradhyaa](https://github.com/harsh01369/bhairav-aaradhya-showcase) · [Live Site](https://bhairavaaradhyaa.com)

![ContentForge](images/hero.png)

![Architecture](images/architecture.png)

## Metrics

| Metric | Value |
|--------|-------|
| Platforms | 4 (Instagram, Pinterest, Twitter/X, Facebook) |
| Instagram Card Types | 8 |
| Visual Themes | 4 (Classic, Cosmic, Puja-Scene, Shakti) |
| Pinterest Pin Types | 14 |
| Tweet Types | 7 |
| Story Carousel Slides | 7 per story |
| Dashboard Pages | 15 |
| Instagram Accounts Managed | 2 |
| Followers | 7,552 (primary account) |
| Monthly Organic Reach | 700K+ |

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   DATA SOURCE                            │
│   Frontend TSX files loaded via tsx runtime:              │
│   65 forms · 45 stotras · 35 stories · 23 articles      │
│   19 tattvas · 302 namavali names · 372 sahasranama      │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│            PLATFORM-SPECIFIC EXTRACTORS                   │
│                                                          │
│  extractors.js (309 lines)                               │
│    Namavali names split by danda (।), cleaned of ॐ/नमः   │
│    Sahasranama: 372 entries from Rudrayamala Tantra       │
│    Stotra verses, form mantras, story data                │
│                                                          │
│  pinterest-extractors.js (583 lines)                     │
│    Wisdom quotes, form spotlights, story morals,          │
│    ritual tips, benefits, infographics — 14 content types │
│    Emoji stripping via comprehensive Unicode regex         │
│                                                          │
│  twitter-extractors.js (583 lines)                       │
│    Tweets <220 chars, story hooks scored by impact,       │
│    article threads (7-8 tweets), quiz promos              │
│    Set-based dedup, 1-2 hashtag max                       │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│          IMAGE RENDERER + CAPTION GENERATORS              │
│                                                          │
│  Puppeteer 24 (headless Chrome):                         │
│    Shared browser instance across batch renders           │
│    2x device scale factor (retina)                        │
│    Waits for document.fonts.ready before screenshot       │
│    sharp post-processing (zlib level 9 PNG compression)   │
│    3 retries with exponential backoff                     │
│                                                          │
│  Caption generators per platform:                         │
│    Instagram: hook → content → CTA → 10-15 hashtags      │
│    Pinterest: SEO-rich, 500 chars max, board targeting    │
│    Twitter: 280 chars max, links in auto-reply only       │
│                                                          │
│  Content director (quality gate):                         │
│    Min font sizes: Sanskrit 40px, body 20px               │
│    Max text: Sanskrit ≤25 chars, translation ≤100 chars   │
│    Validates Devanagari encoding integrity                 │
│    Deity image sizing: 300-420px diameter circle           │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│                    TEMPLATES                              │
│                                                          │
│  Instagram (1080×1080 feed, 1080×1920 stories):          │
│    namavali-card.js — 4 divine names, deity circle        │
│    namavali-cosmic.js — cosmic theme variant               │
│    namavali-puja-scene.js — ritual context theme           │
│    namavali-shakti.js — divine feminine energy theme       │
│    namavali-sahasranama.js — 1000-name cards              │
│    story-carousel.js — 7-slide: cover→text→morals→CTA     │
│    stotra-verse.js — Sanskrit + transliteration            │
│    mantra-card.js — form mantras with meaning              │
│                                                          │
│  Pinterest (1000×1500, 1000×2100 long-form):             │
│    Wisdom quotes, form spotlights, story morals,          │
│    ritual tips, benefits lists, infographics,             │
│    character spotlights, practice guides, quiz promos     │
│                                                          │
│  Brand system: Poppins + Noto Serif + Noto Sans Devanag. │
│  Colors: deep purple gradient + gold (#d4a843) accents    │
│  Assets embedded as base64 data URIs for fast rendering   │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│              SCHEDULER + QUEUE                           │
│                                                          │
│  node-cron: checks every 2 minutes (*/2 * * * *)         │
│  Timezone: Asia/Kolkata (IST)                             │
│  Persistence: JSON file-based (no database)               │
│  Statuses: draft → queued → publishing → published/failed │
│  Retry: 3 attempts with backoff [1min, 5min, 15min]      │
│                                                          │
│  Rate limits (safe daily):                                │
│    Instagram:       2/day  (30 min spacing)               │
│    Instagram Writes: 2/day  (30 min spacing)              │
│    Pinterest:       9/day  (5 sec spacing)                │
│    Twitter:         4/day  (15 min spacing)               │
│    Facebook:        3/day  (20 min spacing)               │
│                                                          │
│  Day weights: Sun-Tue 1.2x, Wed-Fri 1.0x, Sat 0.7x      │
│                                                          │
│  Default schedule (IST):                                  │
│    Pinterest:  05:00, 17:30, 21:00 (3 per slot)           │
│    Instagram:  05:30, 20:30                                │
│    IG Writes:  07:30, 19:30                                │
│    Facebook:   07:00, 13:00, 21:30                         │
│    Twitter:    08:30, 13:00, 19:00, 21:30                  │
│                                                          │
│  Auto-fill: scans output dirs, queues unposted content    │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│           PLATFORM INTEGRATIONS                          │
│                                                          │
│  Instagram Graph API v21.0                               │
│    2-step publish: create container → publish container   │
│    Supports: single image, carousel, stories              │
│    Manages 2 accounts: main + writes                      │
│                                                          │
│  Pinterest API v5                                        │
│    OAuth 2.0 with CSRF protection                         │
│    base64 image upload, board targeting                    │
│    Scopes: boards:read/write, pins:read/write             │
│                                                          │
│  Twitter API v2                                          │
│    OAuth 1.0a, free tier (1500 req/month)                 │
│    Single tweets, threads, auto-reply with links          │
│    v1 media upload for image attachments                   │
│    Key insight: URLs in main tweet = zero reach            │
│                                                          │
│  Facebook Graph API                                      │
│    Page access token, photo + message posts                │
└─────────────────────────────────────────────────────────┘
```

## AI-Powered DM Engine

Handles Instagram and Facebook direct messages via Groq LLM:

| Setting | Value |
|---------|-------|
| Model | `meta-llama/llama-4-scout-17b-16e-instruct` |
| Provider | Groq (free tier) |
| Daily limit | 950 requests |
| Max tokens | 1,024 |
| Temperature | 0.7 |
| Max history | 20 messages per user |
| Max response | 950 chars (Instagram DM limit) |

**Features:**
- Language detection: Devanagari regex for Hindi, Hinglish word list, English fallback
- Per-user conversation locking (prevents race conditions)
- Markdown stripping (bold, italic, headers, code blocks, links)
- Smart truncation at sentence/word boundary
- Conversation flows: welcome, japa-intro, forms-explorer, quiz-funnel
- Triggers: story mentions, comments, DMs
- Guardrails: never reveals AI identity, no medical/legal advice

**Knowledge base:**
- Identity: spiritual guide (Baba Bhairav's sevak)
- Responses: <600 chars, 4-5 lines max, always ends with a question
- Links: deep links only (specific form/stotra URLs), one per message, never in first response
- Quiz funnel: 8-question personality quiz → Ashta Bhairav form recommendation

## Dashboard

React 19 + TypeScript + Vite (port 5173), 15 pages:

| Module | Pages |
|--------|-------|
| Dashboard | Overview hub |
| Instagram | NamavaliPage, SahasranamaPage, StoriesPage, StotrasPage, MantrasPage |
| Pinterest | PinterestHome, pin generation |
| Twitter | TwitterHome, tweet/thread generation |
| YouTube | YouTubeHome (planned) |
| Management | DataPoolPage, SchedulePage, AccountsPage, DmPage, InsightsPage |

- Real-time SSE streaming for generation progress
- Queue management: draft → queued → published status flow
- OAuth token management per platform
- Content preview galleries
- Publishing history and error logs

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Runtime | Node.js |
| Server | Express 5.2.1 |
| Image Rendering | Puppeteer 24 (headless Chrome) |
| Image Processing | sharp 0.34 |
| Dashboard | React 19, TypeScript, Vite |
| Scheduling | node-cron 4.2 |
| AI / DM Engine | Groq SDK 0.37 (Llama 4 Scout) |
| Instagram | Meta Graph API v21.0 |
| Pinterest | Pinterest API v5 |
| Twitter/X | twitter-api-v2 1.29 |
| Facebook | Graph API |
| CLI | Commander 14 |

## Directory Structure

```
contentforge/
├── cli.js                     # Commander-based CLI
├── server/
│   ├── index.js               # Express (port 3030)
│   └── routes/                # API routes per platform
├── client/                    # React 19 + Vite dashboard
│   └── src/
│       ├── pages/             # 15 page components
│       └── components/
├── data/
│   ├── loader.js              # Loads frontend TSX via tsx runtime
│   ├── extractors.js          # Instagram content extraction (309 lines)
│   ├── pinterest-extractors.js # Pinterest extraction (583 lines)
│   └── twitter-extractors.js  # Twitter extraction (583 lines)
├── generators/
│   ├── image-generator.js     # Puppeteer renderer
│   ├── caption-generator.js   # Instagram/Pinterest captions
│   ├── twitter-caption.js     # Tweet text assembler
│   └── content-director.js    # Quality gatekeeper
├── templates/
│   ├── instagram/             # 8 card type templates
│   ├── pinterest/             # Pin templates (14 types)
│   └── shared/                # CSS, components, themes
├── integrations/
│   ├── instagram.js           # Graph API v21.0
│   ├── pinterest.js           # API v5
│   ├── twitter.js             # API v2
│   └── facebook.js            # Graph API
├── scheduler/
│   ├── queue.js               # Queue CRUD
│   ├── cron.js                # Publishing engine
│   ├── auto-fill.js           # Scan & queue unposted
│   ├── constants.js           # Rate limits, schedules
│   └── storage.js             # JSON file persistence
├── dm-engine/
│   ├── gemini.js              # Groq LLM client (Llama 4 Scout)
│   ├── knowledge.js           # System prompt + FAQs
│   ├── state-machine.js       # Conversation state
│   ├── webhook-handler.js     # Meta webhook ingestion
│   ├── comment-replier.js     # Comment automation
│   ├── messenger.js           # DM sending
│   └── flows/                 # welcome, quiz-funnel, etc.
├── config/
│   ├── brand.js               # Colors, fonts, gradients
│   ├── deity-images.js        # 11 Bhairav form images
│   └── paths.js               # Output directories
└── output/                    # Generated content
    ├── instagram/             # namavali, sahasranama, stories, stotras, mantras
    ├── pinterest/             # 14 content type folders
    └── youtube-shorts/        # Planned
```

## Related

- [Bhairav Aaradhyaa](https://github.com/harsh01369/bhairav-aaradhya-showcase) — The platform this engine generates content for
- [Live Site](https://bhairavaaradhyaa.com) — Production deployment
