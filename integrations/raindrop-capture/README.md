# Raindrop.io Capture Integration

> Sync your Raindrop.io bookmarks and highlights into Open Brain as searchable, embedded thoughts.

## What It Does

Pulls bookmarks and highlights from your Raindrop.io account into Open Brain on a scheduled interval. Each bookmark becomes a thought with its title, excerpt, tags, and source URL. Each highlight becomes its own thought with the quoted text, your annotation (if any), and a link back to the source. Everything gets embedded for semantic search and classified with metadata — so you can later ask your AI "what did I highlight about distributed systems?" and get real answers.

## Prerequisites

- A working Open Brain setup (follow the [Getting Started guide](../../docs/01-getting-started.md) through Step 4)
- A Raindrop.io account (free tier works)
- Supabase CLI installed

## Cost

Raindrop.io is free (Pro plan for unlimited highlights, but free works for bookmarks). The Edge Function uses the same OpenRouter credits from your main Open Brain setup. For a typical sync of 20-50 items, expect well under $0.10/month in API costs.

---

## Credential Tracker

Copy this block into a text editor and fill it in as you go.

```text
RAINDROP CAPTURE -- CREDENTIAL TRACKER
--------------------------------------

FROM YOUR OPEN BRAIN SETUP
  OpenRouter API key:    ____________

RAINDROP.IO
  Test Token:            ____________

GENERATED DURING SETUP
  Edge Function URL:     https://____________.supabase.co/functions/v1/sync-raindrop

--------------------------------------
```

---

## Step 1: Get Your Raindrop.io API Token

1. Go to [app.raindrop.io/settings/integrations](https://app.raindrop.io/settings/integrations)
2. Click **Create new app**
3. Name it "Open Brain" (or whatever you like)
4. Click the app name to open its settings
5. Copy the **Test token** — this is your personal access token

> The test token gives access to your own account only. No OAuth flow needed for personal use. The token does not expire unless you regenerate it.

---

## Step 2: Create the Sync State Table

The function needs to track when it last synced so it only fetches new items. Run this SQL in your Supabase SQL Editor (Dashboard → SQL Editor → New Query):

```sql
-- Tracks the last sync timestamp for each integration source
CREATE TABLE IF NOT EXISTS sync_state (
  source TEXT PRIMARY KEY,
  last_synced_at TIMESTAMPTZ NOT NULL DEFAULT '1970-01-01T00:00:00Z',
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Seed the initial state for raindrop
INSERT INTO sync_state (source, last_synced_at)
VALUES ('raindrop', '1970-01-01T00:00:00Z')
ON CONFLICT (source) DO NOTHING;
```

> This table is reusable — other integrations can add their own rows (e.g., `pocket`, `kindle`) without any schema changes.

---

## Step 3: Deploy the Edge Function

Create the function file:

```bash
supabase functions new sync-raindrop
```

Replace the contents of `supabase/functions/sync-raindrop/index.ts` with:

```typescript
import "jsr:@supabase/functions-js/edge-runtime.d.ts";
import { createClient } from "jsr:@supabase/supabase-js@2";

const SUPABASE_URL = Deno.env.get("SUPABASE_URL")!;
const SUPABASE_SERVICE_ROLE_KEY = Deno.env.get("SUPABASE_SERVICE_ROLE_KEY")!;
const OPENROUTER_API_KEY = Deno.env.get("OPENROUTER_API_KEY")!;
const RAINDROP_TOKEN = Deno.env.get("RAINDROP_TOKEN")!;

const RAINDROP_API = "https://api.raindrop.io/rest/v1";

const supabase = createClient(SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY);

// ── Raindrop API helpers ──────────────────────────────────────────

interface RaindropItem {
  _id: number;
  title: string;
  excerpt: string;
  link: string;
  domain: string;
  tags: string[];
  type: string;
  created: string;
  lastUpdate: string;
  highlights: RaindropHighlight[];
  collection: { $id: number };
  important: boolean;
}

interface RaindropHighlight {
  _id: string;
  text: string;
  color: string;
  note: string;
  created: string;
}

async function fetchRaindrops(page = 0): Promise<RaindropItem[]> {
  const res = await fetch(
    `${RAINDROP_API}/raindrops/0?sort=-lastUpdate&perpage=50&page=${page}`,
    { headers: { Authorization: `Bearer ${RAINDROP_TOKEN}` } }
  );
  if (!res.ok) throw new Error(`Raindrop API error: ${res.status}`);
  const data = await res.json();
  return data.items ?? [];
}

// ── Open Brain helpers (same pattern as slack-capture) ────────────

async function getEmbedding(text: string): Promise<number[]> {
  const res = await fetch("https://openrouter.ai/api/v1/embeddings", {
    method: "POST",
    headers: {
      Authorization: `Bearer ${OPENROUTER_API_KEY}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      model: "openai/text-embedding-3-small",
      input: text,
    }),
  });
  const data = await res.json();
  return data.data[0].embedding;
}

async function extractMetadata(
  text: string
): Promise<Record<string, unknown>> {
  const res = await fetch("https://openrouter.ai/api/v1/chat/completions", {
    method: "POST",
    headers: {
      Authorization: `Bearer ${OPENROUTER_API_KEY}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      model: "openai/gpt-4o-mini",
      response_format: { type: "json_object" },
      messages: [
        {
          role: "system",
          content: `Extract metadata from the user's captured thought. Return JSON with:
- "people": array of people mentioned (empty if none)
- "action_items": array of implied to-dos (empty if none)
- "dates_mentioned": array of dates YYYY-MM-DD (empty if none)
- "topics": array of 1-3 short topic tags (always at least one)
- "type": one of "observation", "task", "idea", "reference", "person_note"
Only extract what's explicitly there.`,
        },
        { role: "user", content: text },
      ],
    }),
  });
  const d = await res.json();
  try {
    return JSON.parse(d.choices[0].message.content);
  } catch {
    return { topics: ["uncategorized"], type: "reference" };
  }
}

// ── Sync logic ────────────────────────────────────────────────────

async function getLastSyncedAt(): Promise<string> {
  const { data } = await supabase
    .from("sync_state")
    .select("last_synced_at")
    .eq("source", "raindrop")
    .single();
  return data?.last_synced_at ?? "1970-01-01T00:00:00Z";
}

async function updateLastSyncedAt(ts: string): Promise<void> {
  await supabase
    .from("sync_state")
    .upsert({ source: "raindrop", last_synced_at: ts, updated_at: new Date().toISOString() });
}

function buildBookmarkContent(item: RaindropItem): string {
  let content = item.title;
  if (item.excerpt) content += `\n\n${item.excerpt}`;
  if (item.tags.length > 0) content += `\n\nTags: ${item.tags.join(", ")}`;
  content += `\n\nSource: ${item.link}`;
  return content;
}

function buildHighlightContent(
  highlight: RaindropHighlight,
  item: RaindropItem
): string {
  let content = `"${highlight.text}"`;
  if (highlight.note) content += `\n\nNote: ${highlight.note}`;
  content += `\n\nFrom: ${item.title} (${item.link})`;
  if (item.tags.length > 0) content += `\nTags: ${item.tags.join(", ")}`;
  return content;
}

async function ingestThought(
  content: string,
  sourceType: string,
  sourceId: string,
  extraMeta: Record<string, unknown>
): Promise<boolean> {
  // Check for duplicates using the unique source ID
  const { data: existing } = await supabase
    .from("thoughts")
    .select("id")
    .contains("metadata", { raindrop_source_id: sourceId })
    .limit(1);

  if (existing && existing.length > 0) return false; // already synced

  const [embedding, metadata] = await Promise.all([
    getEmbedding(content),
    extractMetadata(content),
  ]);

  const { error } = await supabase.from("thoughts").insert({
    content,
    embedding,
    metadata: {
      ...metadata,
      source: "raindrop",
      raindrop_type: sourceType,
      raindrop_source_id: sourceId,
      ...extraMeta,
    },
  });

  if (error) {
    console.error(`Insert error for ${sourceId}:`, error.message);
    return false;
  }
  return true;
}

Deno.serve(async (req: Request): Promise<Response> => {
  try {
    // Optional: protect with a shared secret for cron callers
    const authHeader = req.headers.get("Authorization");
    const cronSecret = Deno.env.get("SYNC_CRON_SECRET");
    if (cronSecret && authHeader !== `Bearer ${cronSecret}`) {
      return new Response("Unauthorized", { status: 401 });
    }

    const lastSyncedAt = await getLastSyncedAt();
    const cutoff = new Date(lastSyncedAt);
    let newestTimestamp = lastSyncedAt;

    let page = 0;
    let totalBookmarks = 0;
    let totalHighlights = 0;
    let keepGoing = true;

    while (keepGoing) {
      const items = await fetchRaindrops(page);
      if (items.length === 0) break;

      for (const item of items) {
        const itemDate = new Date(item.lastUpdate);

        // Stop paginating once we hit items older than our last sync
        if (itemDate <= cutoff) {
          keepGoing = false;
          break;
        }

        // Track the newest timestamp we've seen
        if (item.lastUpdate > newestTimestamp) {
          newestTimestamp = item.lastUpdate;
        }

        // Ingest the bookmark itself
        const bookmarkId = `bookmark-${item._id}`;
        const ingested = await ingestThought(
          buildBookmarkContent(item),
          "bookmark",
          bookmarkId,
          {
            raindrop_id: item._id,
            url: item.link,
            domain: item.domain,
            raindrop_tags: item.tags,
            important: item.important,
          }
        );
        if (ingested) totalBookmarks++;

        // Ingest each highlight as its own thought
        if (item.highlights && item.highlights.length > 0) {
          for (const hl of item.highlights) {
            const highlightId = `highlight-${hl._id}`;
            const hlIngested = await ingestThought(
              buildHighlightContent(hl, item),
              "highlight",
              highlightId,
              {
                raindrop_id: item._id,
                highlight_id: hl._id,
                highlight_color: hl.color,
                url: item.link,
                domain: item.domain,
                raindrop_tags: item.tags,
              }
            );
            if (hlIngested) totalHighlights++;
          }
        }
      }

      page++;
      // Safety: don't paginate more than 20 pages (1000 items) per sync
      if (page >= 20) break;
    }

    // Update the sync cursor
    if (newestTimestamp !== lastSyncedAt) {
      await updateLastSyncedAt(newestTimestamp);
    }

    const summary = {
      synced_bookmarks: totalBookmarks,
      synced_highlights: totalHighlights,
      last_synced_at: newestTimestamp,
    };
    console.log("Sync complete:", JSON.stringify(summary));

    return new Response(JSON.stringify({ result: true, ...summary }), {
      headers: { "Content-Type": "application/json" },
    });
  } catch (err) {
    console.error("Sync error:", err);
    return new Response(
      JSON.stringify({ result: false, error: String(err) }),
      { status: 500, headers: { "Content-Type": "application/json" } }
    );
  }
});
```

### Set Your Secrets

```bash
supabase secrets set OPENROUTER_API_KEY=your-openrouter-key-here
supabase secrets set RAINDROP_TOKEN=your-raindrop-test-token-here
```

Optionally, add a shared secret so only your cron caller can trigger the function:

```bash
supabase secrets set SYNC_CRON_SECRET=any-random-string-here
```

> `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` are automatically available inside Edge Functions — you don't need to set them.

### Deploy

```bash
supabase functions deploy sync-raindrop --no-verify-jwt
```

Copy the Edge Function URL after deployment. It looks like:
`https://YOUR_PROJECT_REF.supabase.co/functions/v1/sync-raindrop`

---

## Step 4: Set Up Scheduled Sync

Since Raindrop.io doesn't support webhooks, the function runs on a schedule. You have two options:

### Option A: Supabase pg_cron (recommended)

Run this in the SQL Editor to sync every 15 minutes:

```sql
SELECT cron.schedule(
  'sync-raindrop-every-15m',
  '*/15 * * * *',
  $$
  SELECT net.http_post(
    url := 'https://YOUR_PROJECT_REF.supabase.co/functions/v1/sync-raindrop',
    headers := jsonb_build_object(
      'Content-Type', 'application/json',
      'Authorization', 'Bearer YOUR_SYNC_CRON_SECRET'
    ),
    body := '{}'::jsonb
  ) AS request_id;
  $$
);
```

Replace `YOUR_PROJECT_REF` with your Supabase project reference and `YOUR_SYNC_CRON_SECRET` with the secret you set in Step 3 (or remove the Authorization header if you didn't set one).

> **Prerequisite:** The `pg_net` and `pg_cron` extensions must be enabled. Go to Dashboard → Database → Extensions, search for each, and toggle them on if they aren't already.

### Option B: External cron (GitHub Actions, cron-job.org, etc.)

If you prefer an external scheduler, set up an HTTP POST to your function URL on your desired interval:

```bash
curl -X POST https://YOUR_PROJECT_REF.supabase.co/functions/v1/sync-raindrop \
  -H "Authorization: Bearer YOUR_SYNC_CRON_SECRET" \
  -H "Content-Type: application/json"
```

---

## Step 5: Test It

### Manual test

Trigger the function manually:

```bash
curl -X POST https://YOUR_PROJECT_REF.supabase.co/functions/v1/sync-raindrop \
  -H "Authorization: Bearer YOUR_SYNC_CRON_SECRET" \
  -H "Content-Type: application/json"
```

You should see a response like:

```json
{
  "result": true,
  "synced_bookmarks": 12,
  "synced_highlights": 5,
  "last_synced_at": "2026-03-18T14:22:31.000Z"
}
```

### Verify in the database

Open Supabase Dashboard → Table Editor → `thoughts`. Filter by metadata containing `"source": "raindrop"`. You should see rows for each bookmark and each highlight, each with an embedding vector and extracted metadata.

### Test with your AI

Ask Claude (or any MCP-connected client):

> "What have I bookmarked about machine learning?"

or

> "Show me my highlights from the last week."

The semantic search in your Open Brain MCP server will surface the relevant captures.

---

## Expected Outcome

Every sync cycle, the function:

- Fetches bookmarks updated since the last sync (newest first, stops when it hits already-synced items)
- Creates one thought per bookmark with title, excerpt, tags, and source URL
- Creates one thought per highlight with the quoted text, your annotation, and the parent bookmark's URL
- Deduplicates using a unique `raindrop_source_id` in metadata — re-running the sync is always safe
- Embeds everything with a 1536-dimensional vector for semantic search
- Classifies each thought with topics, type, people, and action items
- Updates the sync cursor so the next run picks up where this one left off

You can search for these thoughts using any MCP-connected AI via the Open Brain MCP server.

---

## Troubleshooting

### Function returns 401 Unauthorized

You set a `SYNC_CRON_SECRET` but the caller isn't sending it. Make sure the `Authorization: Bearer <secret>` header matches the value you set in `supabase secrets set`. If you don't want auth, remove the `SYNC_CRON_SECRET` secret entirely.

### Function runs but no thoughts in the database

Check Edge Function logs: Supabase Dashboard → Edge Functions → sync-raindrop → Logs. Common causes:

- **Raindrop token is wrong.** Go to [app.raindrop.io/settings/integrations](https://app.raindrop.io/settings/integrations), open your app, and copy the test token again.
- **OpenRouter key has no credits.** Check your balance at [openrouter.ai/account](https://openrouter.ai/account).
- **No new bookmarks since last sync.** The function only fetches items updated after the `last_synced_at` timestamp. To re-sync everything, reset the cursor:

```sql
UPDATE sync_state SET last_synced_at = '1970-01-01T00:00:00Z' WHERE source = 'raindrop';
```

### Highlights aren't showing up

- **Free Raindrop plan:** Highlights are limited on the free tier. Verify you have highlights by visiting [app.raindrop.io](https://app.raindrop.io) and checking a bookmark's highlights.
- **Highlights are nested inside the raindrop object.** The function fetches full raindrop objects, which include highlights. If a bookmark has no highlights, none will be created — that's expected.

### Duplicate thoughts appearing

The function checks for duplicates using `raindrop_source_id` in the metadata JSONB column. If you see duplicates, it's likely from a sync that ran before the deduplication logic was deployed. Delete the duplicates manually in Table Editor, then the next sync will be clean.

### pg_cron job not firing

Verify the extensions are enabled (Dashboard → Database → Extensions → search for `pg_cron` and `pg_net`). Check the cron schedule is registered:

```sql
SELECT * FROM cron.job WHERE jobname = 'sync-raindrop-every-15m';
```

If it's not there, re-run the `cron.schedule` SQL from Step 4.

### Rate limiting (429 errors)

Raindrop.io allows 120 requests per minute. Each sync page is one API call. Even a full 20-page sync (1000 items) is well within limits. If you're seeing 429s, you may have another integration hammering the API simultaneously.

---

## What You Just Built

You now have a scheduled pipeline that pulls your Raindrop.io reading life into Open Brain. Every bookmark you save and every highlight you make becomes a searchable, semantically-embedded thought. You can ask your AI questions like "what articles did I save about React Server Components?" or "what did I highlight about pricing strategy?" and get real answers grounded in your actual reading.

This complements other capture sources (Slack, Discord, direct MCP capture) — your Open Brain doesn't care where thoughts come from, it just makes them findable.

---

*Built for the [Open Brain project](https://github.com/NateBJones-Projects/OB1)*
