---
name: bycrawl-audience-enrichment
description: Enrich audience segments with real-time social behavior signals from Threads, Xiaohongshu, TikTok, Instagram, and X/Twitter. Use when user wants to add social engagement data to existing audience profiles, build interest graphs from social activity, or understand what target audiences are actually engaging with right now.
---

# Audience Enrichment with Social Signals

Add a real-time social behavior layer on top of existing audience segments by capturing cross-platform engagement signals using ByCrawl MCP tools.

## Prerequisites

- ByCrawl MCP server connected (`claude mcp add bycrawl -e BYCRAWL_API_KEY=sk_byc_xxx -- npx -y @bycrawl/mcp`)
- ByCrawl API key from [bycrawl.com](https://bycrawl.com)

## Use Case

Traditional audience models rely on device data and declared interests. This skill adds **what people are actually talking about, sharing, and reacting to** on social platforms right now — giving interest profiles more depth and recency.

## Workflow

### Step 1: Define the Audience Segment

Ask the user:
1. What audience segment to enrich? (e.g., "25-34 females interested in skincare")
2. What interest categories matter? (e.g., beauty, fitness, food, tech)
3. Which platforms does the target audience use most?
4. What output format? (structured signals for model ingestion, or human-readable report)

### Step 2: Capture Real-Time Interest Signals

Search for the audience's interest topics across platforms to see what's trending *right now*:

| Signal Type | ByCrawl MCP Tools | What You Get |
|------------|-------------------|--------------|
| What they're discussing | Threads search posts, X/Twitter search tweets | Active conversation topics |
| What they're reviewing | Xiaohongshu search notes, Xiaohongshu comments | Product opinions, brand preferences |
| What they're watching | TikTok search, TikTok browse by category | Viral content in their interest space |
| What they're posting | Instagram search hashtags, Instagram get user posts | Visual trends and lifestyle signals |
| What they're debating | Reddit search posts, Dcard search posts | Unfiltered opinions and pain points |

### Step 3: Extract Engagement Patterns

For each platform's results, extract:

1. **Topic clusters** — group mentions into interest categories
   - Search multiple related terms per interest (e.g., "保養" "護膚" "skincare" for skincare)
   - Note which sub-topics get the most engagement

2. **Sentiment signals** — how the audience feels about each topic
   - Pull comments via Instagram comments, TikTok comments, YouTube comments
   - Categorize as positive/negative/neutral

3. **Engagement intensity** — how actively they interact
   - High likes + low comments = passive interest
   - High comments + shares = active engagement
   - High saves/bookmarks on Xiaohongshu = purchase intent

4. **Brand affinity** — which brands appear in their conversations
   - Search for brand names across platforms
   - Note which brands get positive vs. negative sentiment

### Step 4: Build Enrichment Output

Structure the signals for model integration:

```
Segment: [audience description]
Enrichment Date: [YYYY-MM-DD]

Active Interest Signals:
├── [Topic 1]: engagement_score, sentiment, top_platforms
├── [Topic 2]: engagement_score, sentiment, top_platforms
└── [Topic 3]: engagement_score, sentiment, top_platforms

Brand Affinity:
├── [Brand A]: mention_count, sentiment_score, platforms
├── [Brand B]: mention_count, sentiment_score, platforms
└── [Brand C]: mention_count, sentiment_score, platforms

Trending Now (last 7 days):
├── [Emerging topic 1]: velocity, platform_origin
├── [Emerging topic 2]: velocity, platform_origin
└── [Emerging topic 3]: velocity, platform_origin

Content Format Preferences:
├── Short video (TikTok/Reels): engagement_level
├── Image posts (Instagram/小紅書): engagement_level
├── Text discussions (Threads/Reddit): engagement_level
└── Long video (YouTube): engagement_level
```

Offer export as CSV or JSON for model ingestion.

### Step 5: Suggest Refresh Cadence

| Signal Type | Recommended Refresh |
|------------|-------------------|
| Trending topics | Daily |
| Interest clusters | Weekly |
| Brand affinity | Bi-weekly |
| Content format preferences | Monthly |

## Example Demo

**Input:** "Enrich our 25-34 female skincare audience segment"

**Execution:**
1. `xiaohongshu_search_notes` for "保養", "護膚", "skincare routine"
2. `tiktok_search` for "skincare", "護膚"
3. `threads_search_posts` for "skincare routine"
4. `instagram_search_hashtags` for "skincare", "保養品"
5. Pull comments on top results to gauge sentiment

**Output:** Structured interest signals showing that this segment is currently engaging heavily with "barrier repair" skincare on Xiaohongshu, "glass skin" tutorials on TikTok, and debating retinol vs. peptides on Threads — signals that static interest profiles would miss.

## Error Handling

- `ByCrawl MCP not connected` — Run: `claude mcp add bycrawl -e BYCRAWL_API_KEY=sk_byc_xxx -- npx -y @bycrawl/mcp`
- `Invalid API key` — Check your key at [bycrawl.com](https://bycrawl.com)
- `No results found` — Try broader search terms or translated keywords (zh-TW/en)
- `Rate limit exceeded` — Wait briefly and retry
