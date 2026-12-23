## Moritz Richter

I build AI systems for finance.

I'm a finance transformation consultant at EY in Zürich. I know finance processes from client work, and I build the systems myself, with AI coding tools. These are my own projects. They use published data or data I made up, and nothing comes from clients.

**[See them on my website](https://morichtereur.github.io/)**, or [decide on six invoices yourself](https://morichtereur.github.io/finance-close-control-agent/play/).

### Four main projects

**[finance-lakehouse](https://github.com/morichtereur/finance-lakehouse)**: get a company's revenue right, even when the source files are wrong<br>
Three offices send their accounts in three formats. Added up as they are, revenue comes out €24.5m too high, and no error message appears. A Databricks pipeline cleans the files and releases nothing until all 65 checks pass. An assistant on top answered 61 of 64 test questions correctly. Databricks' own tool, Genie, did about as well, and the README says so.<br>
*Made-up data.* `Databricks` `dbt` `DuckDB` `MLflow`

**[finance-close-control-agent](https://github.com/morichtereur/finance-close-control-agent)**: catch supplier invoices that should not be paid<br>
Code compares every invoice with its order, a model explains what is wrong, and fixed rules decide when a person has to look. All 48 risky test cases went to a person. It is still overcautious.<br>
*Made-up data.* `AWS Bedrock` `LangChain` `Pydantic` `Next.js`

**[dax-intelligence](https://github.com/morichtereur/dax-intelligence)**: ask 30 annual reports a question and see the page behind the answer<br>
52 of 53 test questions right, and 13 of 15 on reports it had never seen. The model often names the wrong page, so code looks up the figure and corrects the page number.<br>
*Real data.* `RAG` `ChromaDB` `BM25` `Streamlit`

**[p2p-process-mining](https://github.com/morichtereur/p2p-process-mining)**: find out what really slows down purchasing<br>
Orders that need corrections take 19.6 days longer. Compared with orders from the same supplier, it is 6.2 days. A savings plan based on the first number would have promised three times too much.<br>
*Real data: 1.6 million SAP events, published for research.* `DuckDB` `Polars` `Python`

### Smaller projects

| Project | Question |
|---|---|
| [gbs-location-selection](https://github.com/morichtereur/gbs-location-selection) | Which city suits a shared finance centre, and which are too close to call? |
| [gbs-tom-assignment](https://github.com/morichtereur/gbs-tom-assignment) | Which purchasing tasks should be done where? |
| [gbs-business-case](https://github.com/morichtereur/gbs-business-case) | Is it worth investing in fewer purchasing corrections? With my assumptions it is not |
| [gbs-agentic-shift](https://github.com/morichtereur/gbs-agentic-shift) | Are companies already hiring people to run AI agents in shared finance centres? |
| [fpa-decision-intelligence](https://github.com/morichtereur/fpa-decision-intelligence) | How good is a forecast for adidas built only from its annual reports? |
| [gbs-intelligence-agent](https://github.com/morichtereur/gbs-intelligence-agent) | Which of this week's articles matter? |
| [deckpilot](https://github.com/morichtereur/deckpilot) | Can a status deck be generated as editable PowerPoint? |

### How I work

- Code does the arithmetic. The model reads and explains.
- The main projects are tested against known answers, and the mistakes are published too.

[Website](https://morichtereur.github.io/) · [LinkedIn](https://www.linkedin.com/in/moritz-richter-28297119a/)
