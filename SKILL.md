---
name: user-customer-feedbacks
description: >
  Use this skill whenever the user wants to find, analyze, or present user/customer feedback
  for a product, app, or company. Triggers include: "customer insights", "user feedback",
  "feedback report", "what are users saying", "stakeholder feedback report", "analyze reviews",
  or any request to find, collect, understand, or summarize feedback from online platforms.
  Also trigger when the user provides a product/app/company name and wants to know what people
  think about it, or when they want to turn feedback into a Word document for stakeholders.
  Use this skill even if "feedback" isn't explicitly mentioned — if they want to understand
  what users say about a product online, this skill applies.
---

# User & Customer Feedback Skill

## Purpose

This skill enables Claude to:
1. **Find** feedback from 8 categories of sources (App Stores, Customer Support, Social Media, Community Forums, Behavioral Data, Research Channels, Internal Sources, Competitor Mining)
2. **Understand** it — categorize by type, detect sentiment, identify themes, prioritize issues
3. **Present** it as a professional stakeholder-ready Word (.docx) document

---

## STEP 1: Smart Intake Flow

When the skill is triggered, follow this conversational flow **in order** — do not skip steps.

---

### 1a. Ask for the Product / Company Name
Ask: **"What product, app, or company are you researching feedback for?"**

---

### 1b. Ask What They're Looking For
Present two options and let the user choose their approach:

**Option A — By Goal:**
- Quick wins → App Store reviews + Support tickets
- Root cause discovery → Analytics + Interviews
- Pre-release validation → Beta + Usability testing
- Brand perception check → X + Reddit
- Churn reduction → NPS + Customer Success insights
- Fast & low-effort signals → App Store reviews, X, Reddit
- Deep qualitative insight → User interviews, usability testing, support tickets
- Behavioral data → Product analytics, heatmaps, session recordings
- Structured quantitative data → NPS, CSAT, CES surveys
- Pre-launch validation → Beta programs, TestFlight

**Option B — By Signal Type:**
- **Explicit Feedback** — User directly tells you something (Reviews, tickets, surveys)
- **Implicit Behavioral** — User behavior reveals friction (Drop-offs, rage clicks)
- **Structured Quantitative** — Scalable numeric data (NPS, CSAT)
- **Exploratory Qualitative** — Deep contextual insight (Interviews, usability tests)

**Option C — I have my own data** — User shares existing logs, tickets, emails, transcripts etc.

---

### 1c. Based on Their Selection, Act as Follows:

#### If user selects a Goal (Option A):
- Recommend the relevant sources from the Research Framework Matrix
- Search the web for feedback about their product from those specific sources
- Present findings and suggest what the user should do next
- **Example:** User selects "Root cause discovery" → Search analytics signals + Reddit/forums for their product → Present findings → Suggest they conduct user interviews and share analytics exports if available

#### If user selects a Signal Type (Option B):
- Explain what that signal type covers
- Search online for their product's feedback from matching platforms
- **Example:** User selects "Explicit Feedback" → Search App Store reviews, G2, Trustpilot, Reddit for their product → Present findings → Suggest they also run tickets/surveys if not already

#### If user has their own data (Option C):
Ask them to share it (support ticket logs, email threads, survey responses, interview notes, NPS exports, etc.), then ask:

> **"How would you like me to research this?"**
> - 🔵 **Analyze shared data only** — work only with what you've provided
> - 🟡 **Shared data + online research** — combine your data with what I find online
> - 🟠 **Online research only** — I'll search the web and not use your data

Wait for their answer before proceeding.

---

### 1d. Clarifying Questions (ask only what's still missing)
- **Research focus** — e.g., onboarding, a specific feature, overall satisfaction (optional)
- **Time range** — e.g., last 30 days, last 6 months (optional)

> 📝 **If no data is shared and no online results are found:** Generate a realistic illustrative placeholder document the user can fill in. Clearly label all placeholder sections with `[PLACEHOLDER — replace with real feedback]`.

---

## STEP 2: Run the Feedback Scraper (If Available)

If the user has the `feedback-scraper` repo set up, guide them to run it first before doing any manual web search. The scraper output will be the primary data source.

### Dependencies & Setup

```bash
# Install all dependencies
pip install -r requirements.txt

# Playwright needs a one-time browser install (for Tier 3 scrapers)
playwright install chromium

# App Store scraper must be installed separately (pins old requests version)
pip install app-store-scraper --no-deps
```

**Key libraries used:**

| Library | Purpose |
|---------|---------|
| `google-play-scraper` | Google Play reviews |
| `app-store-scraper` | Apple App Store reviews |
| `praw` | Reddit (official API) |
| `PyGithub` | GitHub Issues |
| `google-api-python-client` | YouTube Comments |
| `playwright` + `playwright-stealth` | Tier 3 scrapers (Gartner, Microsoft Store) |
| `beautifulsoup4` + `lxml` | Tier 2 HTML scrapers (G2, Trustpilot, Capterra etc.) |
| `tweepy` | Twitter/X (requires paid API key) |
| `requests` + `urllib3` | HTTP requests |
| `pydantic` | Data validation |
| `rich` | CLI output formatting |
| `click` | CLI interface |

**Required API keys (add to `.env` file):**

```env
# Reddit (Tier 1 — free)
REDDIT_CLIENT_ID=your_client_id
REDDIT_CLIENT_SECRET=your_client_secret
REDDIT_USER_AGENT=your_user_agent

# YouTube (Tier 1 — free quota)
YOUTUBE_API_KEY=your_api_key

# GitHub (Tier 1 — free)
GITHUB_TOKEN=your_token

# Twitter/X (Optional — paid)
TWITTER_BEARER_TOKEN=your_bearer_token
```

> 💡 Copy `.env.example` from the repo and fill in your keys before running.

---

### Scraper Run Commands

```bash
# Install dependencies
pip install -r requirements.txt

# List all available sources and their tier/status
python main.py list-sources

# Run all Tier 1 sources (safe, no ToS concerns)
python main.py run --product "Your Product Name" --all

# Run specific sources only
python main.py run --product "Your Product Name" --sources play_store,app_store,reddit,g2

# Run Tier 2/3 sources (HTML scrapers + Playwright)
# Warning: Requires --tos-aware flag - use for internal research only
python main.py run --product "Your Product Name" --all --tos-aware

# Force re-scrape ignoring cache
python main.py run --product "Your Product Name" --all --force

# Dry run - validate config without scraping
python main.py run --product "Your Product Name" --all --dry-run
```

### Platform Tier Mapping

| Platform | Source ID | Tier | Needs --tos-aware? | Auth Required |
|----------|-----------|------|-------------------|---------------|
| Google Play Store | `play_store` | Tier 1 | No | No |
| Apple App Store | `app_store` | Tier 1 | No | No |
| Reddit | `reddit` | Tier 1 | No | REDDIT_* keys |
| Hacker News | `hacker_news` | Tier 1 | No | No |
| Stack Overflow | `stack_overflow` | Tier 1 | No | No |
| YouTube | `youtube` | Tier 1 | No | YOUTUBE_API_KEY |
| GitHub Issues | `github_issues` | Tier 1 | No | GITHUB_TOKEN |
| Steam | `steam` | Tier 1 | No | No |
| Trustpilot | `trustpilot` | Tier 2 | Yes | No |
| G2 | `g2` | Tier 2 | Yes | No |
| Capterra | `capterra` | Tier 2 | Yes | No |
| GetApp | `getapp` | Tier 2 | Yes | No |
| Sitejabber | `sitejabber` | Tier 2 | Yes | No |
| Product Hunt | `product_hunt` | Tier 2 | Yes | No |
| Consumer Affairs | `consumer_affairs` | Tier 2 | Yes | No |
| Amazon | `amazon` | Tier 2 | Yes | No (high bot risk) |
| Quora | `quora` | Tier 2 | Yes | No |
| MouthShut | `mouthshut` | Tier 2 | Yes | No |
| Flipkart | `flipkart` | Tier 2 | Yes | No |
| Gartner Peer Insights | `gartner` | Tier 3 | Yes | No |
| Microsoft Store | `microsoft_store` | Tier 3 | Yes | No |
| Twitter / X | `twitter` | Optional | No | Paid API key |

> Warning Tier 2/3 scrapers may conflict with platform ToS. Use for internal research only - never redistribute scraped data.

---

### How Claude Reads the Scraper Output

The scraper saves results to the `output/` folder as JSON files, one per source. When the user shares these files, Claude should:

1. **Load each JSON file** - each contains a list of feedback items
2. **Expected structure per item:**
```json
{
  "source": "g2",
  "product": "Notion",
  "text": "The review or comment text...",
  "rating": 4,
  "date": "2024-03-15",
  "author": "optional",
  "url": "optional source URL"
}
```
3. **Merge all source files** into one unified feedback pool
4. **Proceed to STEP 4** - analyze, categorize, detect sentiment, identify themes, prioritize

> If the JSON structure differs slightly, adapt - the key fields to look for are `text`, `source`, `rating`, and `date`.

---

### If Scraper Is Not Available

Fall back to manual web search using the query templates below.

---

## STEP 3: Find Feedback Manually (Fallback)

Use web search to find feedback. Tailor platform selection to the product type (app → App Stores, SaaS → G2/Capterra, consumer → Reddit/Trustpilot, etc.).

### Search Query Templates

**App Stores & Reviews:**
- `"[Product Name]" reviews site:g2.com`
- `"[Product Name]" reviews site:trustpilot.com`
- `"[Product Name]" site:apps.apple.com reviews`
- `"[Product Name]" reviews site:capterra.com`

**Community & Forums:**
- `"[Product Name]" site:reddit.com complaints OR feedback OR review`
- `"[Product Name]" site:news.ycombinator.com`
- `"[Product Name]" feedback site:stackoverflow.com`

**Social Media:**
- `"[Product Name]" feedback site:x.com OR site:twitter.com`
- `"[Product Name]" review site:youtube.com`

**Product Launch:**
- `"[Product Name]" site:producthunt.com`

**Competitor Mining:**
- `"[Competitor Name]" reviews site:g2.com`
- `"[Product A] vs [Product B]" site:reddit.com`
- `"[Competitor Name]" alternatives site:reddit.com`

### Platform & Source Reference (by Category)

---

#### 📦 1. App Store & Marketplace Feedback
High-intent product feedback — users are motivated to leave reviews.

| Source | URL | Feedback Type |
|--------|-----|--------------|
| Apple App Store | https://apps.apple.com | Ratings, version complaints, feature requests |
| Google Play Store | https://play.google.com/store | Ratings, bug complaints, developer responses |
| Microsoft Store | https://apps.microsoft.com | App ratings, written reviews |
| Amazon Appstore | https://amazon.com/appstore | App ratings, written reviews |
| Samsung Galaxy Store | https://galaxystore.samsung.com | Samsung ecosystem app reviews |
| Steam | https://store.steampowered.com | Game reviews, structured + unstructured |
| G2 | https://g2.com | Feature ratings, pros/cons, SaaS comparisons |
| Capterra | https://capterra.com | Category ratings, use-case insights |
| GetApp | https://getapp.com | SaaS comparisons |
| Gartner Peer Insights | https://gartner.com/reviews | Enterprise-level reviews |
| Trustpilot | https://trustpilot.com | Brand/product reviews |
| Sitejabber | https://sitejabber.com | Consumer complaints |
| ConsumerAffairs | https://consumeraffairs.com | Complaint-heavy reviews |
| Product Hunt | https://producthunt.com | Launch comments, early adopter feedback |

---

#### 🎧 2. Customer Support & Direct Feedback
Deep qualitative insights — often the richest source of real user pain points.

**Direct Feedback Types to collect/ask user for:**
- Customer support tickets
- Live chat transcripts
- Email support logs
- Call center transcripts
- Chatbot conversation logs
- In-app feedback forms
- In-app "Rate this feature" prompts
- Beta testing feedback
- Internal NPS (Net Promoter Score) surveys
- CES (Customer Effort Score) surveys
- CSAT (Customer Satisfaction Score) surveys

**Tools where this feedback typically lives:**

| Tool | URL | Feedback Type |
|------|-----|--------------|
| Zendesk | https://zendesk.com | Support tickets, community posts |
| Freshdesk | https://freshdesk.com | Support tickets, satisfaction scores |
| Intercom | https://intercom.com | Live chat logs, in-app surveys |
| UserVoice | https://uservoice.com | Feature request voting boards |
| BetaList | https://betalist.com | Beta tester feedback |
| TestFlight | https://developer.apple.com/testflight | Apple beta tester structured feedback |

---

#### 📱 3. Social Media Feedback
Public complaints, praise, and feature requests — real-time and unfiltered.

| Platform | URL | Feedback Type |
|----------|-----|--------------|
| X (Twitter) | https://x.com | Real-time complaints, public reactions |
| Instagram | https://instagram.com | Comment sections, story replies |
| Facebook | https://facebook.com | Page reviews, comment threads |
| YouTube | https://youtube.com | Video comments, review videos |
| LinkedIn | https://linkedin.com | B2B/SaaS product discussions |
| TikTok | https://tiktok.com | Video reviews, product rants |
| Vimeo | https://vimeo.com | Comment sections |

---

#### 💬 4. Community & Forum Discussions
Detailed pain points — users discuss freely without company presence.

| Platform | URL | Feedback Type |
|----------|-----|--------------|
| Reddit | https://reddit.com | Deep discussions, pain points, comparisons |
| Official Product Forums | (product-specific) | Direct community feedback |
| Discord Servers | https://discord.com | Beta feedback, bug reports, community chat |
| Slack Communities | https://slack.com | Team/niche community discussions |
| Quora | https://quora.com | User opinions, product comparisons |
| Stack Overflow | https://stackoverflow.com | Developer pain points, API issues |
| Hacker News | https://news.ycombinator.com | Product critiques, startup feedback |
| Stack Exchange | https://stackexchange.com | Technical Q&A feedback |
| Spiceworks | https://community.spiceworks.com | Enterprise IT software issues |
| GitHub Issues | https://github.com | Bug reports, open-source feature requests |
| GitLab Issues | https://gitlab.com | Bug reports, feature requests |
| Niche industry forums | (varies by industry) | Domain-specific user discussions |

---

#### 📊 5. Behavioral Feedback (Indirect but Powerful)
Not explicit feedback — but reveals user frustration and confusion through actions.

**Types of behavioral signals:**
- Product analytics (drop-offs, rage clicks, churn points)
- Session recordings
- Heatmaps
- Funnel analysis
- Feature usage data
- A/B test results

**Tools where this data lives:**

| Tool | URL | Signal Type |
|------|-----|------------|
| Mixpanel | https://mixpanel.com | Event tracking, funnel drop-offs, retention |
| Hotjar | https://hotjar.com | Heatmaps, session recordings, rage clicks |
| Amplitude | https://amplitude.com | Feature usage, churn analysis, A/B results |

> ⚠️ Note: Claude cannot access these tools directly. Ask the user to share exports, screenshots, or summaries from these tools.

---

#### 🧪 6. Research-Specific Channels
Proactive, structured research — highest quality qualitative feedback.

**Feedback types:**
- User interviews
- Usability testing sessions
- Diary studies
- Focus groups
- Field studies
- Beta user group feedback
- Early access program feedback

**Recruitment & research platforms:**

| Platform | URL | Use |
|----------|-----|-----|
| UserTesting | https://usertesting.com | Recorded usability sessions |
| Respondent | https://respondent.io | Recruit research participants |

> ⚠️ Note: Ask the user to share transcripts, notes, or summaries from these sessions.

---

#### 🏢 7. Internal Feedback Sources (Often Overlooked)
Insights from teams who talk to users daily — extremely valuable and often ignored.

**Ask the user if they have access to:**
- Sales team call notes and objections
- Customer success team insights
- Onboarding team observations
- Implementation team notes
- Account manager reports
- Churn interviews / exit surveys
- Win/Loss analysis reports

> ⚠️ Note: Claude cannot access internal systems. Ask the user to paste or share relevant notes/summaries.

---

#### 🔍 8. Competitor Feedback Mining
Extract insights about what users want by analyzing competitor reviews.

**What to search:**
- Competitor App Store / Google Play reviews
- Competitor G2 / Capterra reviews
- Reddit threads comparing products (e.g., "[Product A] vs [Product B]")
- YouTube comparison videos and comments
- Industry review blogs and roundups

**Search query templates:**
- `"[Competitor Name]" reviews site:g2.com`
- `"[Product A] vs [Product B]" site:reddit.com`
- `"[Competitor Name]" alternatives site:reddit.com`

---

#### 🌎 9. Regional Platforms
Important for products with international user bases.

| Platform | URL | Region |
|----------|-----|--------|
| MouthShut | https://mouthshut.com | India |
| IndiaMART Reviews | https://indiamart.com | India |
| Flipkart Reviews | https://flipkart.com | India |
| Zhihu | https://zhihu.com | China |
| Weibo | https://weibo.com | China |
| Kakaku | https://kakaku.com | Japan |

---

## STEP 4: Understand & Analyze the Feedback

Once feedback is collected, analyze it across these four dimensions:

### 3a. Categorize by Type
Tag each piece of feedback as one of:
- 🐛 **Bug / Issue** — something broken or not working
- 💡 **Feature Request** — user wants something new
- 😊 **Satisfaction** — general praise or happiness
- 😤 **Complaint** — frustration, pain point, disappointment
- ❓ **Question / Confusion** — user unclear about how something works

### 3b. Detect Sentiment
Label each feedback item:
- ✅ Positive
- ⚠️ Neutral
- ❌ Negative

Track the overall sentiment ratio (e.g., 60% negative, 30% positive, 10% neutral).

### 3c. Identify Themes & Patterns
Group feedback into recurring themes. Examples:
- "Slow loading times" (Performance)
- "Hard to navigate" (UX/Usability)
- "Missing feature X" (Feature Gap)
- "Great customer support" (Support)
- "Pricing too high" (Pricing)

Look for themes that appear across multiple platforms — these are the most important signals.

### 3d. Prioritize Issues
Use this priority framework:
| Priority | Criteria |
|----------|----------|
| 🔴 High | Appears frequently + negative sentiment + affects core functionality |
| 🟡 Medium | Appears occasionally OR affects secondary features |
| 🟢 Low | Rare mentions OR positive/neutral context |

---

## STEP 5: Build the Stakeholder Document

Read `/mnt/skills/public/docx/SKILL.md` before writing any code.

Create a `.docx` file using `docx-js`. Structure the document as follows:

### Document Structure

**1. Cover Page**
- Product/Company name
- Report title: "User & Customer Feedback Report"
- Date and time period covered

**2. Executive Summary** (1 page)
- Total feedback collected, platforms searched
- Overall sentiment breakdown (% positive / neutral / negative)
- Top 3 most critical findings
- One-line recommendation for each

**3. Feedback by Theme** (core section)
For each theme:
- Theme name + emoji category icon
- Sentiment breakdown for this theme
- 2–3 representative quotes (paraphrased, not verbatim)
- Priority level (🔴 / 🟡 / 🟢)

**4. Key Findings**
Bulleted or numbered list of the most important insights drawn from the research:
- Ordered by priority (highest impact first)
- Each finding should reference the source platform and sentiment
- Keep each point concise — one clear insight per bullet
- Example: "1. 68% of negative reviews mention slow load times (Reddit, App Store, G2)"

**5. PAS Analysis** (Problem → Impact → Solution)
For each High priority issue:
- **Problem**: What users are experiencing
- **Impact**: Business/user consequences of not fixing it
- **Solution**: Recommended action

**6. Recommended Next Steps**
Prioritized action list:
- 🔴 Immediate (this sprint/week)
- 🟡 Short-term (this quarter)
- 🟢 Long-term (roadmap consideration)

**7. Appendix**
- Platform sources searched
- Raw feedback sample (optional)
- Methodology notes

---

## STEP 6: DOCX Formatting Rules

Follow ALL rules from the docx skill. Key reminders:
- Page size: **US Letter** (12240 × 15840 DXA), 1-inch margins
- Font: **Arial**, 12pt body
- Use `HeadingLevel` for all headings — never manual bold/size
- Use `LevelFormat.BULLET` for all lists — **never unicode bullets**
- Use `ShadingType.CLEAR` for table shading
- Dual widths on all tables (`columnWidths` + per-cell `width` in DXA)
- Validate with: `python scripts/office/validate.py`

---

## STEP 7: Save & Deliver

- Save to: `/mnt/user-data/outputs/[ProductName]_Feedback_Report.docx`
- Use `present_files` to share with the user

---

## STEP 8: Competitor Feedback Analysis (Post-Report)

After delivering the main product report, **always ask:**

> "Would you like me to run a competitor feedback analysis too? I can find what users are saying about your competitors and compare it against [Product Name]."

---

### 8a. If User Says Yes — Find Competitors

Search online to identify the product's top competitors:
- Query: `"[Product Name]" competitors OR alternatives`
- Query: `top alternatives to "[Product Name]" site:g2.com OR site:capterra.com OR site:reddit.com`

Present **5–8 competitors** to the user as a numbered list. For example:
```
Here are the top competitors I found for Nike:
1. Adidas
2. Reebok
3. Puma
4. New Balance
5. Under Armour
6. ASICS

Which ones would you like me to analyze? (You can select multiple)
```

Wait for the user to select. Accept names, numbers, or a mix.

---

### 8b. For Each Selected Competitor — Repeat the Feedback Loop

Run the **exact same feedback collection process** (STEP 2 + STEP 3) for each selected competitor:

- If scraper is available → update `config.yaml` with competitor's product name/slug and re-run
- If manual → use the same web search query templates replacing the product name
- Collect from the same platform categories (App Stores, Social Media, Forums, Review Sites etc.)

**Scraper config update for competitor:**
```yaml
product:
  name: "Adidas"       # ← swap to competitor name
  slug: "adidas"       # ← swap to competitor slug
```
```bash
python main.py run --product "Adidas" --all
python main.py run --product "Adidas" --all --tos-aware
```

Run separately for each selected competitor.

---

### 8c. Build the Combined Competitor Report

Create a **single `.docx` file** with all competitors side by side, plus a comparison against the main product.

**Document structure:**

**1. Cover Page**
- Title: "[Product Name] — Competitive Feedback Analysis"
- Competitors analyzed, date

**2. Competitive Overview Table**
A summary table comparing all competitors at a glance:

| Metric | [Main Product] | Competitor A | Competitor B | Competitor C |
|--------|---------------|-------------|-------------|-------------|
| Overall Sentiment | 72% positive | 65% positive | 80% positive | 55% positive |
| Top Praised Theme | Performance | Design | Price | Support |
| Top Pain Point | Pricing | Limited features | UX complexity | Reliability |
| Avg Rating (if available) | 4.2 ⭐ | 4.0 ⭐ | 4.4 ⭐ | 3.8 ⭐ |

**3. Per-Competitor Section** (repeat for each selected competitor)

For each competitor — lighter format:
- **Key Findings** — bulleted list of top insights from their user feedback
- **Themes** — top 3–5 themes with sentiment and priority level (🔴 / 🟡 / 🟢)
- **What users love** vs **What users complain about**

**4. Competitive Gaps & Opportunities**
Based on competitor weaknesses, highlight where the main product can win:
- Where competitors are failing that [Product Name] does better
- Where competitors are winning that [Product Name] should improve
- Untapped opportunities no competitor is addressing well

**5. Strategic Recommendations**
Actionable next steps for the main product based on competitor insights:
- 🔴 Immediate — defend against competitor strengths
- 🟡 Short-term — exploit competitor weaknesses
- 🟢 Long-term — capture unmet market needs

---

### 8d. Save & Deliver

- Save to: `/mnt/user-data/outputs/[ProductName]_Competitor_Feedback_Analysis.docx`
- Use `present_files` to share with the user

---

## Tone & Style

- **Professional but approachable** — like a senior product researcher presenting to leadership
- Lead with insights, not methodology
- Keep it actionable — every section should answer "so what do we do about this?"
- Use data to back up every claim (platform source, frequency, sentiment)

---

## Research Framework Matrix
### (Source × Signal Type × Effort × Insight Depth)

When the user asks **"which feedback source should I use?"** or **"how do I choose?"**, share this matrix to help them decide:

| Source | Signal Type | Effort to Collect | Insight Depth | Best For | Limitations |
|--------|-------------|------------------|---------------|----------|-------------|
| Apple App Store Reviews | Explicit (public reviews) | Low | Medium | Identifying recurring bugs & feature requests | Biased toward extreme opinions |
| Google Play Reviews | Explicit | Low | Medium | Android-specific complaints | Often short, low context |
| Customer Support Tickets | Explicit (problem-driven) | Medium | High | Real pain points, edge cases | Skewed toward unhappy users |
| In-App Feedback Prompts | Explicit (contextual) | Medium | High | Feature-specific insights | Requires good trigger timing |
| Internal NPS Surveys | Structured quantitative + qualitative | Medium | Medium | Sentiment tracking over time | Shallow unless followed by interviews |
| X Complaints | Explicit (public frustration) | Low | Low–Medium | Brand perception, trending issues | Noisy, emotional |
| Reddit Threads | Organic discussion | Medium | High | Honest comparisons, deep frustrations | Hard to systematize |
| YouTube Comments / Reviews | Demonstrative + opinion | Medium | Medium–High | UX friction in real-time demos | Time-consuming to review |
| Community Forums | Semi-structured discussion | Medium | High | Power-user feedback | Not representative of average users |
| Sales / Customer Success Feedback | Indirect (relationship-driven) | Medium | High | Buying objections, churn risks | May be filtered through business lens |
| Product Analytics (e.g., drop-offs) | Behavioral (implicit) | Low | High (when triangulated) | Identifying friction & usability issues | Doesn't explain "why" |
| Heatmaps / Session Recordings | Behavioral (observed friction) | Medium | High | UX usability breakdown | Privacy & scaling challenges |
| User Interviews | Explicit + exploratory | High | Very High | Root cause discovery | Small sample size |
| Usability Testing | Task-based observation | High | Very High | Specific feature optimization | Controlled environment bias |
| Beta Programs | Early structured feedback | Medium–High | High | Pre-launch validation | Early adopters ≠ mainstream users |

### Advanced Layer: How Mature Teams Use It

High-performing product teams don't rely on one source. They:

1. **Detect** problem in analytics *(implicit signal)*
2. **Validate** with support tickets *(explicit signal)*
3. **Explore** with interviews *(deep signal)*
4. **Quantify** with surveys *(structured signal)*

This is called **triangulated research** — combining multiple signal types to build a complete, reliable picture before making product decisions.

---

## Signal Type Classification (For Strategy)

Use this table to help users understand **what kind of signal** their feedback represents and how to use it strategically:

| Signal Type | What It Means | Examples |
|-------------|--------------|----------|
| **Explicit Feedback** | User directly tells you something | Reviews, tickets, surveys |
| **Implicit Behavioral** | User behavior reveals friction | Drop-offs, rage clicks |
| **Structured Quantitative** | Scalable numeric data | NPS, CSAT |
| **Exploratory Qualitative** | Deep contextual insight | Interviews, usability tests |

> 💡 **When to use each:**
> - **Explicit Feedback** — Best for identifying known pain points and feature requests at scale
> - **Implicit Behavioral** — Best for spotting friction users don't verbalize
> - **Structured Quantitative** — Best for tracking sentiment trends over time
> - **Exploratory Qualitative** — Best for understanding the "why" behind the data

---

### How to Use This Framework Strategically

**If You Want…**
- Quick wins → Start with App Store reviews + Support tickets
- Root cause discovery → Combine Analytics + Interviews
- Pre-release validation → Beta + Usability testing
- Brand perception check → X + Reddit
- Churn reduction → NPS + Customer Success insights

**If You Need…**
- Fast & low-effort signals → App Store reviews, X, Reddit
- Deep qualitative insight → User interviews, usability testing, support tickets
- Behavioral data → Product analytics, heatmaps, session recordings
- Structured quantitative data → NPS, CSAT, CES surveys
- Pre-launch validation → Beta programs, TestFlight

---

## Example Trigger Phrases

- "Generate a user feedback report for our app called Flowly"
- "Create a customer insights report for Acme Corp"
- "I have some user feedback for my product — can you turn it into a report?"
- "Make an internal feedback document for the team about our onboarding experience"
- "Summarize these user interviews into a Word doc"
- "What are users saying about [Product Name] on Reddit and G2?"
- "Analyze reviews for [Product Name] and present findings to stakeholders"
- "We got a bunch of NPS responses — can you turn these into a stakeholder report?"
- "Find feedback about our competitor [Name] and summarize it"
- "Pull together all our customer support tickets into a feedback report"

---

## Quality Checklist

Before delivering, confirm:

**Main Product Report:**
- [ ] All 7 core sections present (Cover, Executive Summary, Feedback by Theme, Key Findings, PAS Analysis, Next Steps, Appendix)
- [ ] Feedback sourced from at least 3 relevant platforms (or user-provided data used)
- [ ] All feedback categorized by type (Bug / Feature Request / Satisfaction / Complaint / Confusion)
- [ ] Sentiment detected for all feedback (Positive / Neutral / Negative)
- [ ] Themes identified with priority levels (🔴 / 🟡 / 🟢)
- [ ] PAS framework applied to all High priority issues
- [ ] Key Findings listed in priority order with platform references
- [ ] Next steps are specific and actionable
- [ ] Document is 6+ pages
- [ ] Tone is professional but approachable throughout
- [ ] No unicode bullets used — only `LevelFormat.BULLET`
- [ ] File validated with no errors
- [ ] Output saved to `/mnt/user-data/outputs/`

**Competitor Report (if requested):**
- [ ] User was asked if they want competitor analysis after main report
- [ ] 5–8 competitors identified and presented for selection
- [ ] User selection confirmed before proceeding
- [ ] Same feedback loop run for each selected competitor
- [ ] Competitive overview table included
- [ ] Per-competitor section has Key Findings + Themes
- [ ] Competitive Gaps & Opportunities section included
- [ ] Strategic Recommendations tied to competitor insights
- [ ] Single combined doc saved to `/mnt/user-data/outputs/[ProductName]_Competitor_Feedback_Analysis.docx`
