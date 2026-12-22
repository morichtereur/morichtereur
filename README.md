## Moritz Richter

I build AI systems for finance work, and measure whether they can be trusted.

By day I'm a finance transformation consultant in Zürich (currently at EY): CFO advisory, shared services, record-to-report. That is where these problems come from. In finance a wrong number is worse than no number, so the projects share one design: code does the arithmetic, the model reads and explains, and an eval says how often it is right.

I'm not a software engineer by training, and I build with AI coding tools. That is one more reason every figure on this page has a script behind it.

### Start here

**[finance-lakehouse](https://github.com/morichtereur/finance-lakehouse)**: a finance pipeline on Databricks where data that fails reconciliation never reaches the reports<br>
Remove one of 7,394 invoices and nothing is published. On top sits an agent that picks from ten fixed queries and never writes SQL or a figure. First eval: 36/43. After fixes, on a larger set: **57/58, including 14/15 held-out questions**. The one miss compared the wrong months.<br>
`Databricks` `Unity Catalog` `dbt` `Asset Bundles` `MLflow` `DuckDB` `evals`

**[finance-close-control-agent](https://github.com/morichtereur/finance-close-control-agent)**: exception handling for month-end close and invoice-to-pay<br>
Eighteen deterministic checks find the exceptions, the model classifies them and cites policy, and a review gate it cannot override decides what a person must see. On 60 labelled close cases with two models: **no missed escalation on either**. Risk rating went from 70% (Haiku) to 87% (Sonnet), at three times the cost.<br>
`AWS Bedrock` `LangChain` `LlamaIndex` `Pydantic` `DuckDB` `Next.js`

**[p2p-process-mining](https://github.com/morichtereur/p2p-process-mining)**: what 1.6M SAP events say about purchase-to-pay<br>
Only 20% of 251,734 cases follow the most common path. Model-written case narratives are checked against the log: **all 186 citations traced to a real event**, and Haiku matched Sonnet on grounding at under a third of the price.<br>
`DuckDB` `LLM API` `evals`

**[dax-intelligence](https://github.com/morichtereur/dax-intelligence)**: question answering over 30 annual reports<br>
Hybrid retrieval with re-ranking, and a guardrail that checks every citation against the text the model was actually given. Questions the reports don't cover never reach the model.<br>
`RAG` `BM25` `embeddings` `ChromaDB` `Streamlit` `evals`

**[fpa-decision-intelligence](https://github.com/morichtereur/fpa-decision-intelligence)** ([live](https://fpa-decision-intelligence.vercel.app)): a forecast that says which driver deserves attention<br>
Driver-based forecast for adidas from published filings, backtested on two years. It beats naive extrapolation on all six metric-year pairs, and still missed FY2024 operating profit by 63%.<br>
`FastAPI` `Next.js` `NumPy` `LLM API`

**[gbs-location-selection](https://github.com/morichtereur/gbs-location-selection)** ([live](https://morichtereur.github.io/location-dashboard/)): where a shared-services centre should go, and which cities the data can't separate<br>
Eleven cities scored on seven pillars of public data, then re-scored 10,000 times under different weightings.<br>
`Python` `sensitivity analysis`

### Also here

| Project | Question it answers |
|---|---|
| [gbs-intelligence-agent](https://github.com/morichtereur/gbs-intelligence-agent) | Which of this week's articles matter? 69 feeds scored by an LLM, 1,132 articles in, 30 in the brief |
| [gbs-agentic-shift](https://github.com/morichtereur/gbs-agentic-shift) | Is agentic AI changing shared-services hiring yet? 2,110 postings classified, with the classifier's recall measured |
| [gbs-tom-assignment](https://github.com/morichtereur/gbs-tom-assignment) | What does a handoff have to cost before centralising pays? |
| [gbs-business-case](https://github.com/morichtereur/gbs-business-case) | Is the business case worth it? At central assumptions, no |
| [deckpilot](https://github.com/morichtereur/deckpilot) | Can a status deck be generated as native, editable PowerPoint? |

### How I work

- **Evals before claims.** Gold sets, labelled cases and backtests, with the misses published next to the hits.
- **Models at the edge.** No language model touches arithmetic, matching or a tolerance decision.
- **Vendor as configuration.** Models sit behind a small provider interface.

MSc Financial Economics, Erasmus University Rotterdam. German, English, Dutch.<br>
[Portfolio](https://morichtereur.github.io/) · [LinkedIn](https://www.linkedin.com/in/moritz-richter-28297119a/)
