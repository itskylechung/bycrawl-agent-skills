---
name: bycrawl-content-resonance
description: Analyze what content messaging and creative angles actually resonate with audiences across Instagram, TikTok, YouTube, Xiaohongshu, and Threads. Use when user wants to understand which content styles drive engagement, extract winning copywriting patterns, or discover what messaging triggers audience reactions.
---

# Content Resonance Analysis

Discover what messaging, creative angles, and content formats actually drive engagement — not just what's being searched, but what's being shared, commented on, and saved — using ByCrawl MCP tools.

## Prerequisites

- ByCrawl MCP server connected (`claude mcp add bycrawl -e BYCRAWL_API_KEY=sk_byc_xxx -- npx -y @bycrawl/mcp`)
- ByCrawl API key from [bycrawl.com](https://bycrawl.com)

## Use Case

Traditional keyword tools tell you what people search for. This skill tells you **what makes people react** — which headlines get clicks, which angles drive comments, which styles get shared. It extracts winning content patterns from real social engagement data to inform copywriting direction.

## Workflow

### Step 1: Define the Content Domain

Ask the user:
1. What topic, product, or industry?
2. Target audience and language?
3. Which platforms matter most for their content strategy?
4. What type of content? (social posts, ad copy, blog angles, video scripts)
5. Any competitors or reference accounts to analyze?

### Step 2: Collect High-Engagement Content

Find top-performing content in the domain:

| Content Source | ByCrawl MCP Tools | What You Get |
|---------------|-------------------|--------------|
| Top Instagram posts | Instagram search hashtags → Instagram get post | Best-performing visual content + captions |
| Viral TikTok content | TikTok search → TikTok get video | Hooks, scripts, formats that go viral |
| YouTube winners | YouTube search → YouTube transcription | Full scripts of high-engagement videos |
| 小紅書 top notes | Xiaohongshu search notes | Product review angles that get saves and comments |
| Threads discussions | Threads search posts → Threads get replies | Conversation starters that spark engagement |
| X/Twitter viral posts | X/Twitter search tweets | Short-form copy that gets retweets |
| Reddit top posts | Reddit search posts | Headlines and angles that drive discussion |

### Step 3: Analyze Why Content Resonates

For each piece of high-engagement content:

1. **Hook analysis** — what makes people stop scrolling
   - First line of caption / first 3 seconds of video
   - Question hooks vs. statement hooks vs. story hooks
   - Emotional triggers (curiosity, fear, aspiration, humor)

2. **Comment sentiment mining** — what made people react
   - Use Instagram comments, TikTok comments, YouTube comments, Xiaohongshu comments
   - Extract the *reasons* people engage: agreement, surprise, personal experience, questions
   - Identify trigger phrases that generate replies

3. **Content format patterns** — what structures work
   - Listicles ("5 things...") vs. stories vs. tutorials vs. comparisons
   - Short vs. long form
   - User-generated feel vs. polished production

4. **Messaging angle patterns** — what framing works
   - Problem-solution ("I had X problem, Y fixed it")
   - Social proof ("Everyone is using X")
   - Contrarian ("Stop doing X, do Y instead")
   - Educational ("Here's how X actually works")
   - Comparison ("X vs Y — which is better?")

### Step 4: Deliver Resonance Report

Structure findings for copywriting teams:

```
Domain: [topic/industry]
Platforms Analyzed: [list]
Content Sampled: [count]

Top Performing Angles:
├── Angle 1: [description]
│   ├── Example: "[actual high-engagement caption/title]"
│   ├── Why it works: [analysis from comment sentiment]
│   ├── Avg engagement: [likes/comments/shares]
│   └── Best platform: [where it performs best]
├── Angle 2: [description]
│   └── ...
└── Angle 3: [description]
    └── ...

Winning Hook Patterns:
├── "[Hook template 1]" — used in N top posts, avg engagement X
├── "[Hook template 2]" — used in N top posts, avg engagement X
└── "[Hook template 3]" — used in N top posts, avg engagement X

Comment Trigger Words:
├── Words that drive agreement: [list]
├── Words that drive debate: [list]
├── Words that drive saves: [list]
└── Words that drive shares: [list]

Content Format Rankings:
├── [Format 1]: avg_engagement, best_platform
├── [Format 2]: avg_engagement, best_platform
└── [Format 3]: avg_engagement, best_platform

Avoid (Low Resonance):
├── [Angle/format that consistently underperforms]
├── [Common mistake in this domain]
└── [Overused approach with declining engagement]
```

### Step 5: Generate Copywriting Recommendations

Based on the analysis, suggest:
- **3-5 content angles** to test, with example headlines/hooks
- **Platform-specific adaptations** (what works on TikTok vs. 小紅書 vs. Instagram)
- **Tone and voice guidance** based on what resonates with the audience
- **Content calendar suggestions** — what types to mix and at what frequency

## Example Demo

**Input:** "What skincare content angles resonate with Taiwan audiences?"

**Execution:**
1. `xiaohongshu_search_notes` for "保養推薦" — find top-saved notes
2. `tiktok_search` for "保養" — find viral skincare videos
3. `instagram_search_hashtags` for "保養" → `instagram_get_user_posts` on top accounts
4. `dcard_search_posts` for "保養" in beauty forum
5. Pull comments on top 10 posts across platforms

**Output:** Discovers that:
- **"Before/after" angles** get 3x more engagement than product-only posts on Instagram
- **"踩雷" (product fails)** posts on 小紅書 get 5x more comments than positive reviews
- **"平價替代" (affordable alternatives)** is the #1 comment-triggering angle on Dcard
- **Tutorial hooks** ("一步驟搞定...") outperform listicle hooks on TikTok by 2x
- **Question-format Threads posts** ("你們覺得...") drive 4x more replies than statements

These patterns directly inform what copywriting angles to prioritize.

## Error Handling

- `ByCrawl MCP not connected` — Run: `claude mcp add bycrawl -e BYCRAWL_API_KEY=sk_byc_xxx -- npx -y @bycrawl/mcp`
- `Invalid API key` — Check your key at [bycrawl.com](https://bycrawl.com)
- `No results found` — Try broader terms, check language/market alignment
- `Rate limit exceeded` — Wait briefly and retry
