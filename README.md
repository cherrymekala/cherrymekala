# Hi, I'm Sharan Mekala

**AI Engineer.** I build LLM agents that run in production: multi-agent pipelines, retrieval over real documents, voice, and the evals that keep them honest.

[Portfolio](https://cherry-portfolio.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/sharanchiranjeevulu-mekala-2b7486241/)

## Featured work

**[Kavach](https://github.com/cherrymekala/kavach)**: an AI agent that helps patients fight rejected health-insurance claims in India, Singapore and Malaysia.
Multi-agent pipeline (Gemini, Google ADK) that decodes the rejection, cites the exact policy clause, regulation and past Ombudsman rulings (3,120 awards in Vertex AI Search), drops any argument it can't source, and drafts the appeal and official filing forms. Also does live hearing rehearsal over the Gemini Live API. FastAPI on Cloud Run, React PWA, Terraform.

**[agentgauge](https://github.com/cherrymekala/agentgauge)**: regression tests and release gates for LLM agents.
Trajectory checks, calibrated LLM judges, flakiness and cost/latency budgets, runnable in CI.

**[computer-use-automation](https://github.com/cherrymekala/computer-use-automation)**: an LLM works out a task in a legacy app once, and that run is compiled into a typed, versioned artifact that replays deterministically with no model in the loop.

**[ai-stock-analysis](https://github.com/cherrymekala/ai-stock-analysis)**: an investment agent for Indian mutual funds and stocks where deterministic code makes every decision and the LLM only explains it, checked by a critic. It covers CAS import, XIRR and FIFO tax lots, fund scorecards with a walk-forward backtest (which found no edge in large caps), and private alerts. Its RAG engine is built without a framework and measured: SEC 10-K QA hit@1 0.667 → 0.875, Indian factsheet QA hit@5 0.974 at entity purity 1.0.

**[pdf-QA-system](https://github.com/cherrymekala/pdf-QA-system)**: grounded QA over enterprise documents, built without a framework so every stage can be ablated and measured. recall@1 0.708 → 0.917 across five configurations.

**[careplus-clinic-bot](https://github.com/cherrymekala/careplus-clinic-bot)**: a multi-channel clinic booking assistant (LangGraph, Ollama, FastAPI, Streamlit).

**Also:** [Llama 3 forward pass from scratch](https://github.com/cherrymekala/Build-LLAMA3) · [Hybrid search for RAG](https://github.com/cherrymekala/Hybrid-Search-for-RAG-retrieval)

## Stack

**LLMs & agents:** Gemini, Google ADK, LangGraph, Ollama, RAG, Vertex AI Search, evals
**Backend:** Python, FastAPI, TypeScript, React
**Cloud:** Google Cloud (Cloud Run, Firestore, Vertex AI), Terraform, Cloud Build, Firebase
