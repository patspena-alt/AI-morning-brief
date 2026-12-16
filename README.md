# AI Morning Brief

A Claude skill that builds me a personal news dashboard every weekday morning. It reads the last 48
hours in the lanes I care about, checks my stock watchlist, picks what actually matters, and
republishes one live page I can read in about 5 minutes over coffee. Every story has its source, a
"why it matters to you" line, and the page ends with hiring signals in my space.

Shared as a template, so you can plug in your own lanes, watchlist, and background.

## How It Works

```mermaid
flowchart LR
    P[reader-profile.md] -.-> R
    R[1. Research your lanes] --> S[2. Stock watchlist]
    S --> K[3. Pick and rank]
    K --> W[4. Write in your voice]
    W --> J[5. Build the JSON]
    J --> D[(Live dashboard page)]
    D -.->|seen list, no repeats| R
```

| Step | What it does |
|---|---|
| 1. Research | Searches each lane separately for the coverage window (48 hours, or the whole weekend on Mondays), then opens the pages whose numbers it will print. |
| 2. Watchlist | Pulls quotes for your tickers in one call, checks the feed isn't stale, and writes a short market story. Any name that moved 3% or more gets a sourced reason, or an honest "no clear news driver found." |
| 3. Pick and rank | Scores stories on fit, hard numbers, newness, and career usefulness. Chooses one lead, a number of the day, and an interview talking point. |
| 4. Write | Short titles that state the point, two or three sentences with numbers, and one line tying each story to your real background. |
| 5. Publish | Swaps only the data block on your dashboard page, reads it back, and spot checks three numbers. |

The page keeps a list of every source it has used, so tomorrow's edition never serves you yesterday's
story with a new headline.

## What You Get Each Morning

- A lead story and a big yellow number of the day
- "Say this in your next call": a talking point built on today's news
- Two priority lanes, three or four stories each
- AI market story plus your watchlist with daily moves
- AI product launches
- Hiring signals: funding rounds and deals in your lanes, labeled as signals, not openings

## What's Inside

```
reader-profile.md                  template: who you are, your lanes, watchlist, and voice
skills/
  ai-morning-brief/SKILL.md        the skill
template/
  dashboard.html                   the page, with a clearly labeled demo edition
examples/
  reader-profile-example.md        a filled in profile for a made up reader
```

Open `template/dashboard.html` in a browser to see the layout.

## Use It Yourself

1. Download this repo.
2. Fill in `reader-profile.md` (see the example). Only add experience you'd say out loud in an
   interview; the brief never claims anything about you that isn't in this file.
3. Add the profile to a Claude Project.
4. Zip the `skills/ai-morning-brief` folder (with `template/dashboard.html` copied inside it) and upload
   it in Claude under Customize > Skills.
5. In that Project, say "run my AI morning brief." The first run creates your dashboard page and tells
   you what to paste into the profile.
6. Set it up as a scheduled task for weekday mornings, and the page refreshes itself.

The watchlist needs a market data tool connected to Claude. Without one, the skill falls back to
closing prices from the web and says so on the page.

## Design Choices

- **Every number has a source.** If a fact can't be traced to a page read that morning, it doesn't run.
  Prices are never guessed.
- **Personal, but only from what you wrote.** The "why it matters to you" lines come from your profile
  and nothing else.
- **Fewer stories beat padded ones.** If a lane is quiet, the brief runs fewer items instead of reaching
  back a week.
- **One page, one data block.** The design lives in the page; each run swaps only the JSON. Cheap to
  update and hard to break.
- **No stock advice.** The market section explains what moved and why. It never says buy or sell.

## About

Built by Pats Pena, product leader working across payments, marketplaces, and social impact.
[LinkedIn](https://www.linkedin.com/in/patspena/)

Licensed under MIT. Use it, change it, share it.
