# User & Customer Feedback Intelligence Skill

A Claude skill for collecting, analyzing, and presenting user feedback as professional stakeholder-ready Word documents — with optional competitor analysis.

## What This Does

This skill turns raw user feedback (or online research) into structured, actionable `.docx` reports. It guides Claude through a smart intake flow, collects feedback from 20+ platforms, analyzes it by theme and sentiment, and generates a professional document ready to share with leadership or product teams.

### Key Features

- **Smart Intake Flow** — Asks what you're looking for (by Goal, Signal Type, or your own data) before doing anything
- **20+ Platform Coverage** — App Stores, Reddit, G2, Trustpilot, Capterra, YouTube, Hacker News, GitHub Issues, and more
- **Scraper Integration** — Works natively with [feedback-scraper](https://github.com/dkdot7/feedback-scraper) for automated data collection
- **Triangulated Research** — Combines Explicit, Implicit Behavioral, Structured Quantitative, and Exploratory Qualitative signals
- **Professional Reports** — 7-section `.docx` output with Executive Summary, PAS Analysis, Key Findings, and Next Steps
- **Competitor Analysis** — After the main report, optionally run the same analysis on selected competitors and generate a side-by-side comparison doc

## Installation

### For Claude Code Users

```bash
mkdir -p ~/.claude/skills/user-customer-feedbacks
cp SKILL.md ~/.claude/skills/user-customer-feedbacks/
```

Then use it by typing `/user-customer-feedbacks` in Claude Code.

### Manual Download

1. Download `SKILL.md` from this repo
2. Place it in `~/.claude/skills/user-customer-feedbacks/`
3. Restart Claude Code

## Usage

### Trigger Phrases

- "Generate user feedback report for [Product]"
- "What are users saying about [Product]?"
- "Create a customer insights report for [Company]"
- "Analyze reviews and present to stakeholders"
- "Find competitor feedback and summarize"
- "Turn our NPS responses into a stakeholder report"

### Example Flow

```
User:  "Generate user feedback report for Notion"

Claude: "What are you looking for?"
        A) By Goal (Quick wins, Root cause discovery, Brand perception...)
        B) By Signal Type (Explicit, Implicit Behavioral, Quantitative, Qualitative)
        C) I have my own data

User:  "Brand perception check"

Claude: Searches Reddit, X, G2, Trustpilot, Product Hunt...
        Analyzes themes, sentiment, priority
        Generates ElevenLabs_Brand_Perception_Report.docx
        
        "Would you like a competitor analysis too?"

User:  "Yes"

Claude: Finds top 6 competitors, user selects
        Runs same loop for each
        Generates Notion_Competitor_Feedback_Analysis.docx
```

## Report Structure (7 Sections)

1. **Cover Page** — Product, date, sources
2. **Executive Summary** — Sentiment breakdown, top 3 findings, platform overview
3. **Feedback by Theme** — Each theme with sentiment, quotes, priority level (🔴🟡🟢)
4. **Key Findings** — Priority-ordered list with platform references
5. **PAS Analysis** — Problem → Impact → Solution for all High priority issues
6. **Recommended Next Steps** — 🔴 Immediate / 🟡 Short-term / 🟢 Long-term
7. **Appendix** — Sources, methodology, raw feedback sample

## Platform Coverage

### Tier 1 — Free APIs (always available)
Google Play Store, Apple App Store, Reddit (via PRAW), Hacker News, Stack Overflow, YouTube, GitHub Issues, Steam

### Tier 2 — HTML Scrapers (requires `--tos-aware` flag in scraper)
G2, Trustpilot, Capterra, GetApp, Sitejabber, Product Hunt, Consumer Affairs, Amazon, Quora, MouthShut, Flipkart

### Tier 3 — Playwright (requires `--tos-aware` flag)
Gartner Peer Insights, Microsoft Store

### Optional — Paid API
Twitter / X (requires bearer token)

## Scraper Integration

This skill works natively with the [feedback-scraper](https://github.com/dkdot7/feedback-scraper) repo. Run the scraper first, share the JSON output with Claude, and the skill will analyze and generate the report from it.

```bash
# Run all Tier 1 sources
python main.py run --product "Notion" --all

# Run all sources including Tier 2/3
python main.py run --product "Notion" --all --tos-aware

# List available sources
python main.py list-sources
```

## Research Framework

The skill uses four signal types for triangulated research:

| Signal Type | Examples | Best For |
|-------------|----------|----------|
| Explicit Feedback | Reviews, tickets, surveys | Known pain points at scale |
| Implicit Behavioral | Drop-offs, rage clicks | Friction users don't verbalize |
| Structured Quantitative | NPS, CSAT | Sentiment trends over time |
| Exploratory Qualitative | Interviews, usability tests | Understanding the "why" |

**Advanced Pattern (Mature Teams):**
1. Detect problem in analytics *(implicit signal)*
2. Validate with support tickets *(explicit signal)*
3. Explore with interviews *(deep signal)*
4. Quantify with surveys *(structured signal)*

This is called **triangulated research**.

## Output Files

| Report | Filename |
|--------|----------|
| Main feedback report | `[ProductName]_Feedback_Report.docx` |
| Competitor analysis | `[ProductName]_Competitor_Feedback_Analysis.docx` |

## Requirements

- Claude Code CLI
- For `.docx` generation: Node.js + `docx` npm package (`npm install -g docx`)
- For scraper integration: Python 3.10+ + [feedback-scraper](https://github.com/dkdot7/feedback-scraper)

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Main skill instructions for Claude |
| `README.md` | This file |

## License

MIT — Use it, modify it, share it.
