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

Designed the dashboard from scratch around three key questions:

- **Monitoring:** What are competitors doing?
- **Assessment:** Why does each development matter to NCS?
- **Prioritisation:** Which developments should management focus on each week?

Developed a connected workflow that brings together news collection, AI assessment, validation and management review, rather than simply building a news aggregator.

- Automated news collection across ten official competitor newsrooms, developing source-specific readers to accommodate different website structures while preventing duplicate articles from entering the database.
- Reworked the initial keyword-based classification approach into a structured AI assessment framework, evaluating each development according to its strategic relevance rather than simply the topics or keywords mentioned.
- Designed an interactive competitor-category matrix to give users an overview of the competitive landscape, with the ability to explore individual developments, their relevance scores and supporting evidence.
- Developed a weekly ranking that identifies the three highest-scoring developments published each week, allowing users to revisit previous reporting weeks.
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

Recognised that official newsrooms differ in how articles are published and indexed. Developed nine source-specific readers and a general reader to accommodate different website structures, feeds and search mechanisms.

Designed the collection process around incremental refreshes rather than repeated full collections. The system identifies newly published articles, extracts available article content and checks for duplicate URLs and content before storing records in a central database. It distinguishes publication dates from page modification dates where available, so an edited older article is not automatically treated as current news.

Isolated individual source failures from the rest of the collection process. If a website becomes unavailable or changes its structure, the other sources can continue to be processed, while the failure is surfaced in System Status for investigation.

### How a story gets its score

Recognised that an announcement mentioning AI or a new partnership is not necessarily strategically relevant to NCS. Replaced keyword-based classification with a multi-factor AI assessment framework designed around business relevance and supporting evidence.

For example, a general announcement about a company's AI ambitions and a confirmed technology contract may both contain the same keywords but have very different strategic implications. The assessment evaluates the substance of each development, rather than relying on keyword matches alone. The internal assessment criteria, weights and prompts are not included in this public case study.

Each article receives a summary, one or more categories, a relevance score out of 100 and a written explanation. The assessment distinguishes substantive developments from broad promotional claims by considering the evidence provided in the article.

Users can review the rationale alongside the extracted article text and original source, rather than relying solely on a numerical score. Articles may be relevant to multiple business categories, so the dashboard can surface the same development in different contexts without storing multiple copies of the article.

### AI analysis and validation

Designed the analysis workflow around a tracked CSV export and a Custom GPT. Users submit the CSV for analysis and import the returned results into the dashboard. This preserves a manual review step without requiring a direct AI API integration.

Recognised that a plausible-looking AI response can still omit articles, introduce invalid categories or contain inconsistent scores. Designed a tracked export and import workflow that checks the returned analysis against the expected batch.

Before import, the application checks for missing or duplicate article IDs, unrecognised categories, inconsistent relevance labels and scores, and missing explanations. Users can preview the results and confirm the import. Incomplete or invalid tracked batches are rejected rather than partially applied, and previously imported batches cannot be reapplied.

These checks establish completeness and consistency, not the factual accuracy of the AI's judgement. Users can review the original article and rationale when assessing the result.

### From market overview to weekly insights

Designed the dashboard to present competitors and business categories in a colour-coded matrix, giving users an overview of strategically relevant developments before they investigate individual articles. Within a selected category, users can examine the underlying articles, compare their relevance and review the supporting evidence.

The weekly insights page ranks developments published within the selected reporting week by relevance score, rather than by collection or analysis date. This keeps historical reviews tied to the period in which developments occurred, even when articles are collected or assessed later.

## Key Design Decisions

| Challenge | Refinement |
|:--|:--|
| Different newsroom structures made a single collection method unreliable. | Developed source-specific readers with a shared storage and collection workflow. |
| Keyword matches did not distinguish routine announcements from strategically important developments. | Replaced keyword classification with structured, explainable AI assessment. |
| AI-generated results could be incomplete or inconsistent. | Introduced tracked batches, validation and a review step before applying results. |
| A long list of articles made it difficult to identify priorities. | Designed the competitor-category matrix and weekly Top NCS Insights, supported by drill-downs into individual articles. |
| Other teams may monitor different companies. | Separated source configuration from the shared collection and assessment workflow. |

## My Contributions

- Defined the product scope, strategic assessment approach and end-to-end workflow as an individual internship project.
- Developed the newsroom collection pipeline, article database, AI assessment and validation workflow.
- Designed and built the interactive dashboard, weekly insights, article review and system status views.
- Structured the application to support different source configurations and tested collection, analysis imports and ranking logic.

## Results & Validation

- Delivered a working competitor intelligence dashboard that consolidates news from ten official newsrooms into one searchable, prioritised platform.
- Enabled users to review weekly developments and trace AI-generated relevance assessments back to their supporting article evidence.
- Designed a configurable source registry to support adaptation to other teams' competitor monitoring needs, with additional readers where necessary.
- Passed 61 automated tests covering news collection, duplicate handling, batch validation, ranking and dashboard data workflows.

## Limitations & Next Steps

The collection and ranking workflows are automated, while the Custom GPT assessment requires a manual export and import. Validation checks the structure and consistency of AI results, not their factual accuracy or commercial judgement. Reviewing scores against analyst assessments and connecting an approved AI integration would be valuable next steps.

*The portfolio illustration uses fictional articles and scores. Internal source code, assessment prompts and company data remain private.*

[Back to my portfolio](https://github.com/joshualee123456)
