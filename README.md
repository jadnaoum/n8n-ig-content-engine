# AI Instagram Content Engine for a Yoga Retreat Brand (n8n)

Two chained [n8n](https://n8n.io) workflows that keep a small wellness brand's Instagram on-brand **without a social media manager**:

1. **Monthly:** read the brand's own Instagram posts + website and distil them into a machine-readable **Brand Vibe Guide** (JSON).
2. **Weekly:** use that guide to generate **3 ready-to-review Instagram Stories** — image, reflective question and caption — and drop them into a Google Sheet for approval.

Built for [Reboot Week](https://www.reboot-week.com/), a yoga & meditation retreat brand targeting women 25–55 in Germany.

---

## Why

Small brands struggle with consistency: posting regularly *and* sounding and looking like themselves. Generic AI content drifts off-brand fast. This system solves it by:

- **Learning the brand from its own content** instead of a hand-written style guide that goes stale.
- **Refreshing that understanding monthly**, so tone and visuals evolve with the brand and the season.
- **Keeping a human in the loop** — nothing is auto-published; drafts land in a sheet for a quick weekly review.

## Architecture

```mermaid
flowchart LR
    subgraph M["Workflow 1 · Monthly"]
        A[Schedule: 1st of month] --> B[Pull last ~100 IG posts<br/>Instagram Graph API]
        A --> C[Scrape brand website]
        B --> D[Flatten captions]
        C --> E[Strip HTML → text + images]
        D --> F[Merge & cap corpus]
        E --> F
        F --> G[GPT-4.1-mini<br/>Brand strategist prompt]
        G --> H[(Google Drive<br/>brand-vibe-guide-YYYY-MM-01.json)]
    end

    subgraph W["Workflow 2 · Weekly"]
        I[Schedule: weekly 07:00] --> J[Find this month's guide]
        J --> K[Download & read JSON]
        K --> L[Build creative-director prompt]
        L --> N[GPT-4.1<br/>3 posts as JSON]
        N --> O[Fan out posts]
        O --> P[Imagen 4<br/>9:16 story image]
        P --> Q[(Google Drive<br/>image upload)]
        Q --> R[(Google Sheets<br/>review queue)]
        R -.-> S[Gmail reminder]
    end

    H -.feeds.-> J
```

## Workflow 1 — Build Brand Vibe Guide (Monthly)

[`workflows/01-build-brand-vibe-guide-monthly.json`](workflows/01-build-brand-vibe-guide-monthly.json)

| Step | What it does |
|---|---|
| Pull IG posts | Paginates the Instagram Graph API (4 × 25 posts) for captions, media and timestamps |
| Scrape website | Fetches the homepage, strips scripts/styles/tags, extracts text and image URLs |
| Prepare corpus | Sorts captions newest-first, truncates per caption and in total to control token cost |
| Brand analysis | GPT-4.1-mini returns a strict JSON guide (structure below) |
| Save | Writes `brand-vibe-guide-YYYY-MM-DD.json` to Google Drive |

**Guide structure** — designed to be consumed by another prompt, not a human:

- `brand_identity_summary`
- `visual_style` — palette (with hex), lighting, composition, textures, Story-specific framing
- `tone_voice` — emotional feel, humour level, spirituality style, citation style, sentence rhythm
- `seasonality_rules` — winter / spring / summer / autumn **for Germany**, plus grey-weather moods
- `content_patterns` — recurring themes, audience expectations, how the brand reframes them
- `negative_rules` — explicit off-brand directions (glossy fitness, neon, toxic positivity…)
- `prompt_snippets` — reusable style taglines for downstream prompts

## Workflow 2 — Weekly Instagram Story Generator

[`workflows/02-weekly-instagram-story-generator.json`](workflows/02-weekly-instagram-story-generator.json)

| Step | What it does |
|---|---|
| Locate guide | Builds the filename for the current month and searches Drive |
| Build prompt | Injects the full guide as the "source of truth" into a creative-director prompt |
| Generate posts | GPT-4.1 (JSON mode) writes 3 posts in a fixed order: **question → caption → image description** |
| Fan out | Splits the response into one item per post |
| Generate image | Google **Imagen 4** via REST, 9:16, adults only |
| Store | Converts base64 → file, uploads to Drive, appends a row to the review sheet with an inline `=IMAGE()` preview |
| Notify | Optional Gmail reminder (disabled by default) |

**Prompt design choices worth noting**

- **Order matters:** the image description is generated *last*, so the visual echoes the emotional theme of the question and caption rather than the other way round.
- **Bilingual by design:** questions and captions in **German** (audience), image prompts in **English** (better image-model results).
- **Seasonality** is applied from the calendar month so imagery shifts naturally through the year.
- **Guard-rails** for people in images: reflect the real audience, natural details, never name ethnicity.
- **Strict JSON contract** so the output parses reliably without a cleanup step.

## Tech stack

`n8n` · `OpenAI GPT-4.1 / GPT-4.1-mini` · `Google Imagen 4 (Gemini API)` · `Instagram Graph API` · `Google Drive` · `Google Sheets` · `Gmail` · `JavaScript (n8n Code nodes)`

## Setup

1. In n8n: **Workflows → Import from File** and import both JSON files.
2. Create credentials and map them on each node:
   - OpenAI API
   - Google Drive OAuth2 and Google Sheets OAuth2
   - Gmail OAuth2 (optional)
3. Replace the placeholders:

   | Placeholder | Where |
   |---|---|
   | `YOUR_INSTAGRAM_ACCESS_TOKEN` | *Pull 100 IG Posts* (long-lived Instagram token) |
   | `YOUR_GOOGLE_AI_STUDIO_API_KEY` | *Generate Image (Imagen 4)* header |
   | `YOUR_BRAND_VIBE_FOLDER_ID` | *Create file from text* (Workflow 1) |
   | `YOUR_IMAGE_OUTPUT_FOLDER_ID` | *Upload file* (Workflow 2) |
   | `YOUR_GOOGLE_SHEET_ID` | *Append row in sheet* + Gmail message |

   > Tip: move tokens into n8n credentials or environment variables (`{{ $env.MY_KEY }}`) rather than pasting them into node fields.
4. Point *Pull Reboot-Week Website* at your own site and adapt the audience description in the prompts.
5. Run Workflow 1 once manually so a guide exists, then activate both.

The review sheet needs the columns: `Date`, `Description`, `Image URL`, `Image`, `Question`, `Caption`.

## Notes

- All API keys, tokens, account IDs and personal details have been removed from the exported workflows.
- A few experimental nodes (a GPT-5 prompt variant and a DALL·E image path) are kept in Workflow 2 but disconnected — they document alternatives I tested.

## Author

**Jad Naoum** — product operations leader building practical AI automation.
