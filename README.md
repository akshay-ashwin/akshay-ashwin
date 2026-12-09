<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Akshay Ashwin. Backend and AI systems, CS and Business Systems at KJSCE Mumbai. Open to 2027 internships in AI engineering, founder's office and early-stage VC." src="assets/banner-light.svg" width="100%">
</picture>

### Fair Drop: ticket drops that bots can't win by being fast

When limited seats go on sale, the fastest scripts usually take them. In Fair Drop, your chance of a seat depends only on how many verified identities you control, never on how fast or how often you send requests. **I owned the backend** in a team of 3: one row per seat with atomic claims, guarded state changes, and a random draw whose seed is committed (SHA-256) before registration opens.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/fairdrop-dark.svg">
  <img alt="Fair Drop results. Bot advantage: FIFO 9.01×, Fair 0.87×. Seats won by bots: FIFO 34 of 50, Fair 14 of 50. Arrival-order correlation: FIFO 0.65, Fair 0.04. Zero oversold, duplicate or replayed seats in both modes." src="assets/fairdrop-light.svg" width="100%">
</picture>

`Python` `FastAPI` `PostgreSQL` `Redis` `Docker` &nbsp;·&nbsp; 279 API tests &nbsp;·&nbsp; the team's attack simulator replays 10,000 bot clients against the live API

### [Nidaan](https://github.com/akshay-ashwin/Nidaan-Agentic-Incident-Response): an LLM agent that handles payment incidents

Faults get injected into a simulated payment-settlement system, and the agent has to find and fix them. It's benchmarked against a rule-based runbook and a one-shot LLM planner, with Wilson confidence intervals and every result tied to the exact prompt version that produced it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/nidaan-dark.svg">
  <img alt="Nidaan loop: an incident is injected into SettleSim; the LLM agent plans and acts only through guarded tools; a verifier re-checks system state and sends unfixed incidents back to the agent." src="assets/nidaan-light.svg" width="100%">
</picture>

`Python` `LangGraph` `Groq` `Streamlit`

### Also built

| | |
|---|---|
| **[C++ Order Book](https://github.com/akshay-ashwin/cpp-order-book-simulator)**<br>Exchange-style matching engine: price-time priority, partial fills, Limit / Market / IOC / FOK, GoogleTest suite.<br>`C++17` | **[AI Stock Screener](https://github.com/akshay-ashwin/ai-stock-screener)**<br>*"Debt-free IT stocks with high ROE"* → Gemini builds the filters → live NSE fundamentals.<br>`FastAPI` `Gemini` `React` |
| **[Heatwave Early Warning](https://github.com/akshay-ashwin/AI-Heatwave-Prediction)**<br>Multi-day heatwave forecasts from Google Earth Engine climate data, explained with SHAP.<br>`Python` `Earth Engine` | **Road Health AI** · Smart India Hackathon 2026<br>Road-defect detection feeding an OR-Tools CP-SAT model that schedules repair crews.<br>`Computer Vision` `OR-Tools` |

**Stack:** Python · C++ · SQL · FastAPI · PostgreSQL · Redis · Docker · LangGraph · scikit-learn · Flutter

[LinkedIn](https://www.linkedin.com/in/akshay-ashwin-83768028a/) &nbsp;·&nbsp; [football highlight extractor](https://github.com/akshay-ashwin/football-highlight-extractor) &nbsp;·&nbsp; [brain-training app](https://github.com/akshay-ashwin/brain_training_app)
