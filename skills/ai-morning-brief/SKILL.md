---
name: ai-morning-brief
description: Builds a weekday AI morning brief tailored to one reader (described in reader-profile.md) and republishes it to that reader's live dashboard page. Covers the reader's priority news lanes, a stock watchlist with a short market story, AI product launches, hiring signals, a number of the day and an interview talking point. Use on the scheduled morning run, or when the reader asks to refresh their brief.
---

# AI morning brief

One live page, refreshed every weekday morning. The reader gets through it in about 5 minutes. It has to be accurate, fun to read, and useful for their career.

Everything personal lives in `reader-profile.md`: who the reader is, their lanes, their niche angles, their stock watchlist, their voice rules and the address of their dashboard page. Read it first, every run. If a fact about the reader isn't in the profile, don't use it.

The dashboard page is its own template. All content lives in one JSON block between `<!--BRIEF_DATA_START-->` and `<!--BRIEF_DATA_END-->`, and the page's script renders it. After the first run you only ever replace that JSON block.

This usually runs unattended. Never ask questions. Make the call, and note your assumptions in the final summary.

## Step 0. First run only: create the page

If the profile has no dashboard page yet, publish `template/dashboard.html` as a new artifact, then tell the reader to paste its slug and URL into the profile. Every later run republishes that same page and never creates a new one.

## Step 1. Set the coverage window

Use today's date in the reader's time zone (from the profile).
- Monday: Friday 00:00 through Monday morning, so the weekend is covered.
- Tuesday to Friday: the previous 48 hours through this morning.
- Never repeat a story already shown. Step 2 gives you the `seen` list.

## Step 2. Read the current page

Read the page with the artifact read tool. Keep the returned version id; you need it to publish. Pull out the exact text between the two markers and parse the JSON. Keep `seen` (every source URL already used) and the previous edition's stories so nothing repeats.

## Step 3. Research

Do the research yourself, one lane at a time, with several web searches per lane in parallel. Use a fuller search mode for niche lanes or when results come back thin. Then open the 4 to 6 pages whose numbers you will print. Add the current month and year to every query.

1. **Priority lanes** from the profile, in order. Use the starter queries listed there, then follow what you find.
2. **AI market:** "stock market today" for each trading day in the window, AI stocks, the biggest AI chip names, earnings this week.
3. **AI product launches:** launches from the major AI labs and big tech, plus daily AI news digests.
4. **Niche radar:** the niche angles from the profile (a region, a city, an industry, a type of company). Fold these into the lanes above and tag them.
5. **Hiring signals:** funding rounds, acquisitions and launches in the reader's lanes and city this week. Weekly funding roundups and investment trackers work well.

Source quality: prefer company newsrooms, wire services, Reuters, AP, Bloomberg and trade press. Aggregators are fine for finding stories; confirm any printed number on a primary or reputable page. Drop anything you can only find in one low quality source.

## Step 4. Stock watchlist

Get quotes for every ticker on the profile's watchlist in one call to a market data tool. A batch real time quote tool works well. Use `close` as the price and the percent change, rounded to 2 decimals.

Check the result. If the quote's previous close equals its close for many names, the feed is stale; pull end of day history for the last two sessions and compute the change yourself. Before the market opens, the numbers are the last close against the prior close, so say that in `asof`. If the data tool fails, take closes from a reliable web source and say so in `asof`. Never invent a price.

Keep the profile's groups and their order.

Market story: 3 short paragraphs. What happened, why (only reasons a source states), and what's next this week (earnings, central bank, data). If a watchlist name moved 3% or more, explain it from a source or write "no clear news driver found". No predictions, no buy or sell advice.

## Step 5. Pick and rank

Budget for a 5 minute read:
- 1 lead story, from a priority lane unless a market or AI event is clearly bigger
- First priority lane: 3 items
- Second priority lane: 3 to 4 items
- AI market: story plus watchlist
- AI product launches: 2 to 3 items
- Hiring signals: 3 to 5 entries
- 1 number of the day and 1 interview talking point

Score each candidate on fit with the reader's lanes, concrete facts and numbers, newness, and career usefulness. Combine related stories into one item. When quality is equal, prefer the profile's niche angles and tag them. If a lane is genuinely quiet, run fewer items; never reach outside the window just to fill space.

**Number of the day:** the single most striking verified figure, ideally from a priority lane. Don't repeat that figure elsewhere on the page.

**Interview talking point:** 3 to 4 sentences the reader could say on a recruiter or hiring manager call, built on today's news, with the reader's real experience (from the profile) as the punchline.

**Hiring signals:** say what the company does and why it fits the reader. Label them as signals, not openings. Never claim a company is hiring unless the source says so.

## Step 6. Write it

Use the voice rules in the profile. The defaults below hold unless the profile overrides them:
- Plain, smart and casual, like a friend who gets it. Mix short and long sentences. Active voice, contractions, a little wit.
- No buzzwords and no filler transitions.
- Every fact comes from a source you read this run, and every item lists its sources, with the outlet's name as the link text.
- Titles state the point. Bodies are 2 to 3 sentences with concrete numbers.
- Each item ends with one "why it matters to you" sentence tied to the reader's real background, using only what the profile says.
- Tags: a lane or niche tag plus the date or date span.
- Paraphrase. No quote longer than a short phrase.

## Step 7. Build the JSON

Exact schema (keep the key names):

```json
{
  "edition": "YYYY-MM-DD",
  "dateLabel": "Tuesday, December 15, 2026",
  "window": "Covers Dec 13 to 15 morning",
  "readMin": 5,
  "number": {"value": "$200M", "label": "Number of the day", "text": "...", "source": {"name": "...", "url": "..."}},
  "lead": {"kicker": "Top story · <lane>", "title": "...", "body": ["para", "para", "para"], "why": "...", "sources": [{"name": "...", "url": "..."}]},
  "talk": "...",
  "sections": [
    {"id": "lane1", "name": "<first priority lane>", "sub": "Priority lane", "items": [ITEM]},
    {"id": "lane2", "name": "<second priority lane>", "sub": "Priority lane", "items": [ITEM]},
    {"id": "products", "name": "AI product launches", "sub": "What shipped", "items": [ITEM]}
  ],
  "market": {"headline": "...", "story": ["p1", "p2", "p3"], "asof": "...", "sources": [SRC], "tickers": [{"g": "Group name", "s": "NVDA", "n": "Nvidia", "p": 127.85, "c": 0.25}]},
  "hiring": [{"co": "Company (City)", "what": "...", "why": "...", "src": {"name": "Outlet, Dec 14", "url": "..."}}],
  "seen": ["url", "..."]
}
```

ITEM = `{"title": "...", "tags": ["..."], "body": "...", "why": "...", "sources": [{"name": "...", "url": "..."}]}`

Keep three sections in this order; the page places the market block between the second and third. `seen` holds every source URL used today plus the previous `seen`, newest first, capped at 400. The JSON must not contain the text `</script>`.

## Step 8. Publish

1. Validate: the JSON parses, every item has at least one source URL, the prose follows the profile's voice rules, and every ticker has a numeric `p` and `c`.
2. Replace only the JSON block with the artifact edit tool: base version from Step 2, one edit whose old text is the full JSON exactly as read and whose new text is the new JSON. Label the version `Edition YYYY-MM-DD`.
3. On a version conflict, read the page again, rebuild the edit against the fresh JSON, and retry once.
4. If publishing fails twice, write the brief as a Markdown file named `AI_morning_brief_YYYY-MM-DD.md`, send it to the reader, and say plainly that the dashboard couldn't be updated and why.

## Step 9. Check and finish

Read the page back once and confirm the new `edition` is live. Spot check 3 printed numbers against their sources.

Final message (short, since it may arrive as a phone notification): the lead headline, the number of the day, one line on the market, the dashboard URL, and any assumptions or gaps. Never post anything anywhere else.
