# FinDash

**Product lead and GraphRAG engineer · Six-person NYU graduate team**

FinDash brought market exploration, strategy backtesting, and SEC filing research into one workspace for retail investors. I created the FinDash Research GitHub organization and drove the project from product direction through delivery. I proposed making the 3D market constellation, which grew out of a teammate’s options visualization, the center of the product. The team workshopped each feature together, and I contributed to the design of every one of them, coordinated the team around a shared experience, and set expectations for the quality of the final release. I also built the filing intelligence engine, integrated it with Django, and implemented the citation interaction in React. The course later used FinDash as the model project for the following class.

![FinDash public landing page with the 3D market constellation and the free-tier chat assistant](public/assets/release-landing.webp)

*The public landing page. Sectors wrap around the constellation, the vertical axis counts days to each company’s next earnings report, and the chat assistant is open on the right.*

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=white) ![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat&logo=threedotjs&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![Django REST Framework](https://img.shields.io/badge/Django%20REST%20Framework-092E20?style=flat&logo=django&logoColor=white) ![Azure SQL](https://img.shields.io/badge/Azure%20SQL-0078D4?style=flat) ![Azure OpenAI](https://img.shields.io/badge/Azure%20OpenAI-0078D4?style=flat) ![Neo4j](https://img.shields.io/badge/Neo4j-008CC1?style=flat&logo=neo4j&logoColor=white)

[System architecture](#system-architecture) · [Tech stack](#tech-stack)

## Product direction and team delivery

The core workflow started with a question about a company. A visitor could scan the market, open the company’s profile, and then decide whether to inspect its filings, save it to a watchlist, or compare investment strategies. The team designed the features around that workflow in group sessions, and I kept the visualization, data, and application work pointed at the same release.

The market constellation began as Yukang Luo’s 3D visualization for options data. I proposed turning it into the landing page, named it the market constellation, and arranged the rest of the product around it, so the asset panel, the backtest overlay, and the chat all open on top of the same view of the market. The team adapted his design into that centerpiece and built the surrounding features.

Teammates implemented the features their commits show, across frontend, backend, data, and deployment branches. I drove integration and followed through on issues that cut across those workstreams, including authentication, database setup, and filing chat. Their implementation work includes the asset search and news experience, the market and strategy visualizations, and major parts of the application and deployment.

| Product decision | Result |
| --- | --- |
| Make the market itself the landing page | The constellation placed every tracked company in one 3D view, so a visitor saw sector, earnings timing, size, and price movement before choosing a company. |
| Give visitors something useful before sign-in | Public market overview, ticker search, asset details, and market news gave visitors a way to explore the product immediately. |
| Carry the selected company across tasks | A ticker could lead to an asset panel, join a watchlist, or become the subject of a backtest. The constellation remained a reference point during that exploration. |
| Make filing answers inspectable | The chatbot exposed the filing period, section, supporting passage, and SEC link directly from a numbered citation. |
| Ship a backtest with available data | The release compared buy-and-hold and two recurring-investment schedules with daily equity prices. Full options-chain analytics depended on data beyond the project budget. |

### Research audiences

The final report defined four entry points. These made the release decisions concrete.

| Audience | Delivered workflow |
| --- | --- |
| Casual investor | Scan the constellation and news without an account, then save an asset after sign-in. |
| Options trader | Find a ticker and use plain-language prompts for concepts such as implied volatility and dealer gamma. Live chains and Greeks remained deferred with the paid-data integration. |
| Finance-curious learner | Explore assets and ask contextual questions, then experiment with a historical equity strategy on the same surface. |
| Portfolio manager | Use a persisted watchlist, inspect filing-backed answers, and compare the three strategy legs. |

## Product walkthrough

The screenshots come from the team’s deployed application and appear in the final project report, except the H20 chat pair, which comes from the original frontend running locally with an example response.

### Market exploration and asset details

The constellation uses horizontal angle for sector, height for days to earnings, and bubble radius for market cap. The Three.js renderer compresses market cap with a square-root transform of its logarithm so mid-cap stocks remain visible beside the largest companies. Price movement controls the color, with a separate glow for the magnitude of news sentiment. The vertical axis is drawn on a dome marked in 10-day bands, gold for earnings already reported and cyan for upcoming ones, and the hover card colors the earnings date the same way. The gold band at the bottom of the dome is also the drop zone that starts a backtest.

![Signed-in FinDash constellation with a hover card for Walt Disney showing price, change, market cap, beta, sentiment and earnings timing](public/assets/release-constellation.webp)

*Hovering a bubble after sign-in shows a card with the company’s price, daily change, market cap, beta, sentiment score, and earnings timing.*

Selecting a bubble and using autocomplete both open the same asset panel. It presents price history, trailing and forward P/E, PEG, RSI, beta, short interest, and ownership in place. The frontend can display its built-in example curve during loading, then replace it with historical points from Django.

![Micron asset panel with price history, valuation, momentum and ownership above the constellation](public/assets/release-asset-detail.webp)

*The asset panel for Micron, opened from a bubble click. It stays on top of the constellation, so research on one company happens in the same workspace.*

### News and saved assets

Django pulled a news feed from Finnhub and used Azure OpenAI to help extract tickers and score sentiment. The sentiment shading scales each story against the strongest positive or negative score in the current feed, so the most bearish story is always the deepest red and the most bullish the deepest green. The contrast holds even when the scores for a day cluster close together. Hovering a story changes the adjacent stock context to its ticker list. This lets an investor move from a headline to the companies it references.

![FinDash news feed with red and green sentiment shading, impacted stocks and top signals](public/assets/release-news.webp)

*The news feed. Bearish stories shade red and bullish stories green, and the side panel shows impacted stocks and the day’s strongest signals.*

Simple JWT issues a short-lived access token kept in browser memory. A refresh cookie lets the app restore a session after reload, and Django tracks session revocation. The application stores a signed-in user’s watchlist and sort order in Azure SQL. Adding a ticker from the asset panel opens the drawer, where saved assets can be opened, removed, or reordered.

### Strategy backtesting

A signed-in user could drag an asset from the constellation into a vortex that opened its backtest. The strategy splits its budget across buy-and-hold, weekly dollar-cost averaging, and monthly dollar-cost averaging. The simulator invests the buy-and-hold allocation on the first available date. Each recurring strategy divides its budget evenly over the first trading day in each week or month. Daily closing prices come from the SQL cache or Yahoo Finance, and Django returns per-day position value, deployed capital, profit or loss, and return on deployed capital. Three.js draws the aggregate portfolio and individual strategy legs as ribbons. The date-range handles adjust the visible comparison window without rebuilding the simulation.

![FinDash release showing the translucent backtest overlay inside the original market constellation](public/assets/release-vortex.webp)

*A Berkshire Hathaway backtest from April 2022 to May 2025, drawn over the constellation with the buy-and-hold, weekly, and monthly legs expanded.*

### Filing intelligence

I built the [Filing Intelligence Engine](https://github.com/adamwwardak/filing-intel-engine), ported its query path to Django, and connected the response to the React chatbot. I also refined headline retrieval and SEC citation URLs. In the signed-in experience, an eligible question goes through GraphRAG. A weak graph result can fall back to general Azure OpenAI chat with a notice about coverage. The general chat path can also call tools for ticker lookup, quotes, asset details, and backtests. On the filing path, the frontend matches each numbered marker to a citation record and displays the original evidence alongside the answer.

For the walkthrough, the question is **“What did NVIDIA disclose about H20 export restrictions?”** The answer points to a $4.5 billion charge tied to excess H20 inventory and purchase obligations after a U.S. export licensing requirement reduced demand. The expanded citation shows the passage “we incurred a $4.5 billion charge in the first quarter of fiscal year 2026,” which appears verbatim in Item 1A of [NVIDIA’s fiscal 2026 Form 10-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm).

| Answer | Expanded citation |
| --- | --- |
| ![FinDash chat with the NVIDIA question and numbered answer](public/assets/chat-answer.webp) | ![Expanded FinDash citation showing filing period, section, supporting evidence and SEC link](public/assets/chat-evidence.webp) |

*The chat component running locally with the H20 example answer and its expanded citation.*

![FinDash release view with a signed-in filing-graph answer about NVIDIA's biggest filing risks and a numbered citation](public/assets/release-filing-chat.webp)

*The signed-in chat answering “What are NVDA’s biggest filing risks?” from the filing graph. Each numbered marker opens its citation.*

### Filing graph

The filing answers come from the Neo4j graph that the engine builds. The full graph holds 57,104 nodes and 125,764 relationships across 50 companies and 268 filings. In the rendering below, filings sit on the middle ring grouped by sector, the 53 risk concepts sit on the inner ring, and the 3,131 named entities sit on the outer ring near the filings that mention them. Every risk mention draws a line inward to its concept, and every entity mention draws a line outward to its entity.

![Radial rendering of the complete filing graph with filings grouped by sector, risk concepts in the center, and named entities around the edge](public/assets/filing-graph-full.webp)

*All 57,104 nodes and 125,764 relationships of the project graph.*

Zoomed in to one filing, the query below returns NVIDIA’s fiscal 2026 10-K and three of its risk mentions tied to the H20 export licensing requirement. Each mention links to the risk concept it instantiates and to the named entities it involves, such as H20, China, and the U.S. government. The two DRIFTED_ON edges mark the concepts whose disclosure language moved past the drift cutoff since NVIDIA’s previous filing.

![Neo4j Browser showing NVIDIA's fiscal 2026 10-K connected to three risk mentions, three risk concepts, five named entities, and two drift edges](public/assets/neo4j-h20-graph.webp)

*Neo4j Browser query result from the project graph, with 14 nodes and 15 relationships.*

## System architecture

```text
┌───────────────────────────────────────────────────────────────────┐
│ Frontend · React 18, TypeScript, Three.js, Vite                   │
│ ├── Market constellation and earnings dome                        │
│ ├── Asset panel and watchlist drawer                              │
│ ├── News feed with sentiment shading                              │
│ ├── Backtest ribbons over the constellation                       │
│ └── Chat with citation renderer                                   │
└─────────────────────────────────┬─────────────────────────────────┘
                                  │ JSON · JWT access token and refresh cookie
┌─────────────────────────────────▼─────────────────────────────────┐
│ Backend · Django REST Framework, Simple JWT, WhiteNoise           │
│ ├── /api/auth/              login, refresh, sessions              │
│ ├── /api/market-overview/   constellation data                    │
│ ├── /api/asset/  /api/news/  /api/search/                         │
│ ├── /api/watchlist/         saved assets and order                │
│ ├── /api/backtest/position/ three strategy legs                   │
│ └── /api/chat/              GraphRAG or chat with tools           │
└─────────┬───────────────────────┬───────────────────────┬─────────┘
          │                       │                       │
┌─────────▼─────────┐   ┌─────────▼─────────┐   ┌─────────▼─────────┐
│ Azure SQL         │   │ Market data       │   │ Filing research   │
│ ├── Users         │   │ ├── Finnhub news  │   │ ├── Neo4j graph   │
│ ├── Sessions      │   │ ├── Yahoo Finance │   │ ├── GraphRAG port │
│ ├── Watchlists    │   │ └── Azure OpenAI  │   │ └── Azure OpenAI  │
│ └── Price cache   │   │     sentiment     │   │     synthesis     │
└───────────────────┘   └───────────────────┘   └─────────▲─────────┘
                                                          │ builds
                                   ┌──────────────────────┴─────────┐
                                   │ Filing Intelligence Engine     │
                                   │ ├── EDGAR ingestion            │
                                   │ ├── MongoDB checkpoints        │
                                   │ ├── Qdrant embeddings          │
                                   │ └── 50 companies, 268 filings  │
                                   └────────────────────────────────┘

          Deployed to Azure App Service by GitHub Actions
```

React calls Django REST for every feature. Signed-in filing questions go through the GraphRAG module I ported from the engine into Django, which reads the Neo4j graph directly. The engine runs separately and builds the graph, its MongoDB checkpoints, and the Qdrant embeddings used for drift detection. The team deployed FinDash to Azure App Service through GitHub Actions. The filing graph covered 50 companies and 268 filings.

## Release engineering and user feedback

The early GraphRAG prototype produced unreliable answers. In the final sprint I rebuilt it as a standalone engine with separate classification, entity resolution, retrieval, and synthesis modules, then ported the working path into Django. The Django integration exposed an intermittent connection failure caused by reusing Neo4j’s async driver across the event loops used by synchronous requests. I fixed it by creating and closing the driver inside the graph request. That made the lifetime of the driver match the lifetime of its event loop.

The team also hardened the release after moving the app to Azure. The build and deploy path covered the Vite output, Django static serving, the single-page-app routes, and a release-branch trigger. Authentication fixes covered cookie and browser state across refresh and logout. The release carried 112 Django backend tests covering authentication, watchlists, the backtest simulator, chat routing, and tool dispatch, and all 112 pass on the shipped commit. Two Playwright smoke tests load the landing page and open the chatbot. GitHub Actions deployed the release branch to Azure App Service on every push, and 9 of the 12 runs between April 29 and May 13, 2026 succeeded. The standalone filing pipeline passed 41 tests. Two recorded live queries, for NVIDIA filing risks and headline exposure, each returned 10 citations.

A feedback form after release collected 13 unique responses. The average recommendation score was 9.1 out of 10, with eight respondents selecting 10. Visual design was the most consistently praised area. Three respondents flagged mobile display problems, and multiple people requested an easier orientation to the workspace. Those findings set responsive layout fixes and onboarding as the next improvements.

## Tech stack

| Area | Languages and tools | Role |
| --- | --- | --- |
| Web application | TypeScript, React 18, Vite, Three.js, Recharts | Market constellation, asset panels, strategy visualization, and chat |
| API and persistence | Python, Django 5.2, Django REST Framework, Simple JWT, WhiteNoise, Azure SQL, SQLite | Market and account endpoints, token refresh, saved assets, and historical price cache |
| Market data | Finnhub, Yahoo Finance, yfinance | News, quotes, equities search, company metrics, and daily close history |
| Filing research | Neo4j, Cypher, MongoDB, Qdrant, Azure OpenAI | Filing graph retrieval, pipeline state, embeddings, and cited synthesis |
| Delivery and testing | GitHub Actions, Azure App Service, Django test framework, Playwright | Deploys from the release branch, 112 backend tests, and 2 browser smoke tests |

The backend suite exercises watchlist isolation, strategy deposit schedules, and chat tool dispatch. I used the signed-in filing path to check the integration between a natural-language question, graph evidence, and the browser’s SEC link.
