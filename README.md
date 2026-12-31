<img src="images/cover.png" alt="AI-Powered Competitor Intelligence Dashboard – automated news collection, explainable relevance scoring and weekly strategic insights." width="100%">

# AI-Powered Competitor Intelligence Dashboard

**Internship Project (NCS Group)**

Designed and developed an AI-powered dashboard to consolidate official competitor updates, assess their strategic relevance to NCS and surface the key developments each week. The dashboard provides a structured way to monitor competitors while allowing users to understand and review the reasoning behind each recommendation.

| | |
|:--|:--|
| **Period** | Jun 2026 – Sep 2026 |
| **Role** | Strategy and Innovation Intern, CEO Office |
| **Team** | Individual project |
| **Tech stack** | Python, Streamlit, SQLite, BeautifulSoup, Custom GPT |
| **Source code** | Private; this repository documents the project as a portfolio case study |

## Problem Context

Monitoring competitor developments across multiple company newsrooms requires manually navigating different websites, identifying new announcements and assessing their implications for the business. With updates spanning contracts, partnerships, emerging technologies and market expansion, consolidating the news alone does not address the difficulty of identifying which developments warrant management's attention.

The challenge was to automate news collection and transform the information into a prioritised view of the competitive landscape, with clear explanations of why each development matters to NCS.

## Approach

Designed the dashboard from scratch around three key questions: what are competitors doing, why does it matter to NCS, and which developments should management prioritise?

- Automated news collection across ten official competitor newsrooms, developing source-specific readers to accommodate different website structures while preventing duplicate articles from entering the database.
- Reworked the initial keyword-based classification approach into a structured AI assessment framework, evaluating each development according to its strategic relevance rather than simply the topics or keywords mentioned.
- Designed an interactive competitor-category matrix to give users an overview of the competitive landscape, with the ability to explore individual developments, their relevance scores and supporting evidence.
- Developed a weekly ranking that identifies the three highest-scoring developments based on their publication dates, allowing users to revisit previous reporting weeks.
- Built a validation workflow to check AI-generated results before they are reflected in the dashboard.

## What It Does

| Feature | How it supports users |
|:--|:--|
| **Dashboard** | Presents competitor developments across business categories in a colour-coded matrix. Users can identify high-relevance developments at a glance and explore all articles within each category. |
| **Top NCS Insights** | Highlights the three highest-scoring developments each week, accompanied by their summaries, relevance explanations and original sources. |
| **Favourites** | Allows users to save developments of interest for subsequent review. |
| **Database** | Provides a searchable archive of collected articles, with filters for competitor, category, relevance, publication date and AI analysis status. |
| **System Status** | Provides visibility into collection progress, recent refreshes and source failures. |

## How It Works

```mermaid
flowchart TD
    A[Official competitor newsrooms] --> B[Collect and deduplicate articles]
    B --> C[Prepare tracked analysis CSV]
    C --> D[Assess articles using Custom GPT]
    D --> E[Import and validate AI results]
    E --> F{Valid analysis batch?}
    F -- Yes --> G[Review and confirm import]
    F -- No --> H[Flag errors for correction]
    G --> I[Competitor dashboard and weekly insights]
```

### Automated news collection

Recognised that official newsrooms differ in how articles are published and indexed. Developed nine source-specific readers and a general reader to retrieve newly published articles, extract available content and avoid repeated collection of the same news. A source failure is recorded without interrupting collection from the other newsrooms.

### How a story gets its score

Recognised that an announcement mentioning AI or a new partnership is not necessarily strategically relevant to NCS. Designed a six-factor assessment framework covering competitive impact, market relevance, capabilities, commercial significance, urgency and strength of evidence.

Each article receives a summary, one or more categories, a relevance score out of 100 and a written explanation. The assessment distinguishes substantive developments from broad promotional claims by considering the evidence provided in the article.

<img src="images/scoring.png" alt="Illustrative example of an article receiving a relevance score based on six assessment criteria. The article and scores are fictional." width="100%">

Users can review the rationale alongside the extracted article text and original source, rather than relying solely on a numerical score.

### AI analysis and validation

Designed the analysis workflow around a tracked CSV export and a Custom GPT. Users submit the CSV for analysis and import the returned results into the dashboard. This preserves a manual review step without requiring a direct AI API integration.

Before a tracked batch is imported, the application checks for missing or duplicate article IDs, unrecognised categories, inconsistent relevance labels and scores, and missing explanations. Users can preview the results and confirm the import. Incomplete or invalid tracked batches are rejected to prevent incomplete analysis from entering the dashboard.

## Results & Validation

- Delivered a working competitor intelligence dashboard that consolidates news from ten official newsrooms into one searchable, prioritised platform.
- Enabled users to review weekly developments and trace AI-generated relevance assessments back to their supporting article evidence.
- Designed a configurable source registry to support adaptation to other teams' competitor monitoring needs, with additional readers where necessary.
- All 61 offline automated tests passed in a local verification run, covering collection, duplicate handling, batch validation, ranking and dashboard data workflows.

## Limitations & Next Steps

The collection and ranking workflows are automated, while the Custom GPT assessment requires a manual export and import. Validation checks the structure and consistency of AI results, not their factual accuracy or commercial judgement. Reviewing scores against analyst assessments and connecting an approved AI integration would be valuable next steps.

*The illustrations use fictional articles and scores. Internal source code and company data remain private.*

[Back to my portfolio](https://github.com/joshualee123456)
