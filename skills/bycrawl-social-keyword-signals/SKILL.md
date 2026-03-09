---
name: bycrawl-social-keyword-signals
description: Extract early keyword and topic signals from social platforms before they appear in traditional search volume tools. Use when user wants to discover trending search terms, feed social signals into SEO keyword models, or identify emerging topics earlier than Google Trends.
---

# Social Keyword Signals for SEO

Capture keyword and topic signals from social platforms that predict search behavior weeks before traditional SEO tools detect them, using ByCrawl MCP tools.

## Prerequisites

- ByCrawl MCP server connected (`claude mcp add bycrawl -e BYCRAWL_API_KEY=sk_byc_xxx -- npx -y @bycrawl/mcp`)
- ByCrawl API key from [bycrawl.com](https://bycrawl.com)

## Use Case

Social platforms are leading indicators for search behavior. A topic trending on Reddit or 小紅書 today often becomes a high-volume Google search term in 2-4 weeks. This skill captures those early signals and structures them as keyword candidates for SEO models.

## Workflow

### Step 1: Define the Keyword Domain

Ask the user:
1. What industry or product category?
2. Target market language? (zh-TW, zh-CN, en, ja, etc.)
3. Current seed keywords they're tracking?
4. What format for output? (keyword list with scores, or structured feed for their model)

### Step 2: Harvest Social Keyword Signals

Search across platforms optimized for keyword discovery:

| Signal Source | ByCrawl MCP Tools | Why It's Valuable |
|-------------|-------------------|-------------------|
| Reddit discussions | Reddit search posts, Reddit get subreddit | Long-tail natural language queries people actually ask |
| Dcard forums | Dcard search posts, Dcard get forum | Taiwan-specific terms and slang before they hit search |
| 小紅書 notes | Xiaohongshu search notes | Chinese consumer terms, product names, brand comparisons |
| X/Twitter | X/Twitter search tweets | Real-time terminology shifts, new product names |
| Threads | Threads search posts | Conversational terms, question-format queries |
| YouTube | YouTube search, YouTube transcription | Spoken keywords, how-to phrases, long-tail terms |
| TikTok | TikTok search, TikTok subtitles | Gen-Z vocabulary, viral product terms, trending phrases |

### Step 3: Extract and Score Keywords

From collected social data, extract keyword candidates:

1. **Term extraction** — pull recurring phrases from post titles, content, and comments
   - Focus on noun phrases, question patterns ("how to...", "best..."), comparison terms ("A vs B")
   - Include both original language and transliterations

2. **Social volume scoring** — rank by engagement
   - Count mentions across platforms
   - Weight by engagement (high-comment posts > low-engagement posts)
   - Flag acceleration (terms appearing more frequently over the past 7 days)

3. **Search intent classification**
   - Informational: "什麼是...", "how does X work"
   - Commercial: "推薦", "best X for Y", "X評價"
   - Transactional: "哪裡買", "X優惠", "X折扣"
   - Navigational: brand names, product names

4. **Platform origin tracking** — where the signal started
   - Reddit/Dcard-first = community-driven demand
   - TikTok/小紅書-first = trend-driven demand
   - X/Threads-first = news/event-driven demand

### Step 4: Deliver Keyword Signal Report

Structure output for SEO model ingestion:

```
Domain: [industry/category]
Report Date: [YYYY-MM-DD]
Language: [target language]

Emerging Keywords (not yet in Google Trends):
├── "[keyword 1]": social_volume, acceleration_rate, intent, origin_platform
├── "[keyword 2]": social_volume, acceleration_rate, intent, origin_platform
└── "[keyword 3]": social_volume, acceleration_rate, intent, origin_platform

Accelerating Keywords (growing fast):
├── "[keyword 1]": 7d_growth_%, top_platform, sample_context
├── "[keyword 2]": 7d_growth_%, top_platform, sample_context
└── "[keyword 3]": 7d_growth_%, top_platform, sample_context

Long-Tail Opportunities (question-format):
├── "[question 1]": source_platform, engagement_score
├── "[question 2]": source_platform, engagement_score
└── "[question 3]": source_platform, engagement_score

Comparison Terms (commercial intent):
├── "[A vs B]": mention_count, sentiment_lean
├── "[C vs D]": mention_count, sentiment_lean
└── "[E 推薦]": mention_count, platform
```

Offer export as CSV or JSON.

### Step 5: Suggest Integration Cadence

| Signal Type | Recommended Refresh | Lead Time vs Google |
|------------|--------------------|--------------------|
| Emerging keywords | Daily | 2-4 weeks ahead |
| Accelerating keywords | Every 3 days | 1-2 weeks ahead |
| Long-tail questions | Weekly | Ongoing discovery |
| Comparison terms | Weekly | 1-3 weeks ahead |

## Example Demo

**Input:** "Find emerging skincare keywords in Traditional Chinese for Taiwan market"

**Execution:**
1. `dcard_search_posts` for "保養", "護膚", "美妝"
2. `xiaohongshu_search_notes` for "護膚", "保養推薦"
3. `reddit_search_posts` for "skincare Taiwan", "Asian skincare"
4. `tiktok_search` for "保養"
5. `youtube_search` for "保養推薦" + `youtube_transcription` on top results

**Output:** Discovers that "油保養" (oil-based skincare) is surging on Dcard and 小紅書 with 3x engagement growth this week, "早C晚A" (vitamin C morning, retinol night) is being discussed as a routine on TikTok, and "屏障修復" (barrier repair) questions are spiking on Threads — all before these terms show significant Google search volume in Taiwan.

## Error Handling

- `ByCrawl MCP not connected` — Run: `claude mcp add bycrawl -e BYCRAWL_API_KEY=sk_byc_xxx -- npx -y @bycrawl/mcp`
- `Invalid API key` — Check your key at [bycrawl.com](https://bycrawl.com)
- `No results found` — Try broader terms, check language/market alignment
- `Rate limit exceeded` — Wait briefly and retry
