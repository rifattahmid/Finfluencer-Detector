# Finfluencer Detector

Track and score financial influencer stock calls to separate genuine analysts from LARPs and grifters.

## What It Is

An Excel tracker that logs every public stock call a financial influencer makes, scores their accuracy over time, and produces an objective verdict on whether they are a credible analyst or just a LARP.

## The File

**`Finfluencer Tracker.xlsx`** — One tab per influencer (duplicate the Sample tab and rename it to their handle, e.g. `@billy_invests`).

## How It Works

### 1. Creator Profile

Fill in the top section for each creator:

| Field | Description |
|---|---|
| Creator Name | Full name or alias |
| Platform(s) | Instagram / YouTube / TikTok / X |
| Handle / URL | @handle or profile link |
| Follower Count | Current follower count |
| Claimed Background | e.g. Ex-Goldman, Self-taught, CFA |
| Tracking Since | Date you started logging their calls |
| Monetisation | Courses / Affiliate / Pump & Dump / Ads |
| Credibility Flags | Verified license / ASIC registered / None |
| Notes / Bio Summary | Any relevant context about the creator |

### 2. Log Stock Calls

Each row in the **Stock Calls Log** represents one public call:

| Column | Description |
|---|---|
| Date Posted | When the call was made |
| Ticker | Stock symbol |
| Company Name | Full company name |
| Call Type | BUY / SELL / SHORT / HOLD |
| Entry Price | Price at time of call |
| Price Target | Their stated target (optional) |
| Stop Loss | Their stated stop loss (optional) |
| Timeframe | Stated holding period |
| Conviction | Self-stated conviction level |
| Exit / Check Date | Date you checked or they exited |
| Price at Exit/Check | Price on that date |
| Source Post URL | Link to the original post |
| Notes | Any relevant context |

Return % and Result are calculated automatically.

### 3. Win / Loss Rules

- **WIN**: return >= +10%, or price hit the stated price target
- **LOSS**: return <= -10%, or price hit the stated stop loss
- Calls with no exit price are marked **OPEN**

### 4. Credibility Score (out of 12)

| Metric | Max Points |
|---|---|
| Win Rate (60%+ = 3 pts, 45%+ = 2 pts, 30%+ = 1 pt) | 3 |
| Avg Return on Wins (>15% = 3 pts, >5% = 2 pts, >0% = 1 pt) | 3 |
| Minimum Sample Size (20+ calls = 2 pts, 10+ = 1 pt) | 2 |
| Price Target Discipline (sets PT on 70%+ of calls = 2 pts) | 2 |
| Stop Loss Discipline (sets SL on 70%+ of calls = 2 pts) | 2 |

### 5. Verdict

**Overall Verdict** (auto-calculated):

| Result | Criteria |
|---|---|
| LEGIT | Win rate >= 60% |
| MIXED | Win rate 45-59% |
| LARP | Win rate < 45% |

**Credibility Score Verdict**:

| Score | Label |
|---|---|
| 9-12 / 12 (with 20+ calls) | Genuine Creator |
| 6-8 / 12 | Borderline |
| 3-5 / 12 | Likely LARPing |
| 0-2 / 12 | LARP / Grifter |

## Quickstart

1. Open `Finfluencer Tracker.xlsx`
2. Duplicate the **Sample** tab and rename it to the creator's handle
3. Fill in the Creator Profile (blue cells are inputs)
4. Log each public stock call as you see it posted
5. When the call resolves, enter the exit price and date — Return % and Result calculate automatically
6. Check the Performance Scorecard and Credibility Score to form your verdict
