# AI-Training-Policies | Max Hostetter

This project examines how AI language in major online platforms' and AI labs' privacy policies and terms of service changed from 2019 to 2026, and whether those changes tracked rising federal attention to AI. Using archived versions of policy pages from the Wayback Machine, it measures how often AI terms appear over time, identifies when each policy first allowed user content to be used to train AI models, and compares where companies disclosed training (privacy policy vs. terms of service). It then compares that timeline with federal AI activity (Federal Register documents and FTC press releases and blog posts) and with key events: ChatGPT's launch (November 30, 2022), the FTC's February 13, 2024 warning against quietly changing terms to allow AI training, and the EU AI Act entering into force (August 1, 2024).

## Data

**1. Company policies (Wayback Machine CDX API)**
- 43 policy pages from 19 companies: 15 platforms (e.g., Google, Meta, X, LinkedIn, Microsoft, Reddit, Zoom, Adobe) and 4 AI labs (OpenAI, Anthropic, xAI, Perplexity).
- For each company: the main privacy policy and terms of service, plus any separate official page governing AI use of user data. Pages that moved (e.g., twitter.com → x.com) are merged into one history.
- One snapshot per quarter, 2019–2026, plus daily snapshots where needed to date a training clause.

**2. Federal Register (Federal Register API)**
- Every document mentioning "artificial intelligence," published 2016–2026 (one request per year, paginated).
- 1,293 documents; 244 are mainly about AI (AI in the title or abstract).
- Fields kept: document number, title, type, agencies, publication date, abstract, URL.

**3. FTC activity (Wayback Machine CDX API)**
- FTC press releases, business blog posts, and Tech@FTC posts whose URL slug mentions AI, algorithms, chatbots, machine learning, or generative AI.
- 65 items, 2019 through 2026 Q3.

**Personal information:** none. All sources are public corporate policies and public government publications. No user data or private individuals' information was collected.

## Methods

1. **AI language:** count AI-related terms (artificial intelligence, machine learning, generative AI, large language models, training models) in every quarterly snapshot, normalized per 10,000 words.
2. **Training clauses:** automatically flag sentences that mention user content, training/improving, and AI or models; then hand-code each one as *allows*, *promises not to*, or *neither* (`data/training_clause_review.csv`).
3. **Dating clauses:** for each page's first confirmed training clause, binary-search the daily Wayback snapshots between the last quarterly version without the clause and the first with it. Final dates were reviewed by hand (`data/training_dates.csv`).
4. **Cross-document analysis:** compare whether each company disclosed training in its privacy policy, its terms of service, or both, and how far apart those disclosures were.
5. **Federal comparison:** compare company trends with quarterly Federal Register and FTC activity and the three key events.

## Findings

- **Federal attention:** Federal Register documents mainly about AI rose from 14 in 2019 to a peak of 69 in 2024, then fell to 33 in 2025 after the AI executive order was revoked. FTC AI activity followed a similar curve, peaking in 2024 and dropping sharply in 2025.
- **AI language:** AI was nearly absent from platform policies through 2022 and rose sharply after ChatGPT's launch. Companies updated policies after AI became publicly visible, not as it became capable.
- **Training on user content:** apart from Adobe, no platform allowed AI training on user content before 2023. Most platforms added training language after the FTC's warning: Grammarly (June 2024), Microsoft and Reddit (August 2024), LinkedIn (September 2024), X (October 2024), Pinterest (May 2025), and Google (September 2025). None has reversed.
- **Split disclosure:** no company disclosed training in both its privacy policy and terms of service from the start, leaving users with notice but no contract, or a contract but no notice.
- **Anthropic's reversal:** Anthropic explicitly promised not to train on user conversations, held that promise for six quarters, then replaced it with an opt-out in late 2025.
- **Overall:** federal attention appears to have accelerated disclosure without improving its quality, and when federal attention fell in 2025, company policies did not retreat.

## Limitations

- Only main privacy policies, terms of service, and official AI policy pages are tracked. Help-center articles, in-product notices, and consent flows are not.
- Consumer terms only. AI labs' business and API terms often differ.
- The training-clause search requires possessive language ("your content," "user data") and misses training framed as using "publicly available" content (e.g., Meta).
- The companies were hand-picked. Results describe these companies, not the industry as a whole.
- Archive dates show when a change was first captured, not necessarily when it was published.

## Repository structure

```
├── ai_training_policies-For_Github.ipynb  
├── data/
│   ├── training_clause_review.csv  
│   ├── training_dates.csv     
│   ├── policy_versions.csv        
│   ├── coverage.csv                
│   ├── federal_register_ai.csv
│   ├── ftc_ai_items.csv
│   ├── quarterly_series.csv
│   └── anthropic_timeline.csv
└── cache/                           # cached API responses and page text
    ├── cdx/      # Wayback snapshot lists
    ├── text/     # extracted text of each archived policy page
    └── fedreg/   # Federal Register API responses
```

## How to reproduce

1. Clone the repository and install the dependencies
2. Notebook won't run unless the cache/ and data/ folders are in your directory.
