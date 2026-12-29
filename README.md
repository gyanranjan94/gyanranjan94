# Hi, I’m Gyan Ranjan

**Full-stack engineer · Agentic AI · Solution architecture**  
Senior Consultant at Jade Global · Hyderabad, India · [Engineering portfolio](https://gyanranjan94.github.io/) · [Connect on LinkedIn](https://www.linkedin.com/in/gyan-ranjan-601086b7)

I build software that turns requirements into code, runs tests and helps teams understand what changed. Over **7 years** in engineering, I’ve led platform migrations, reviewed system designs and mentored developers while staying hands-on with production code.

**How do I know an agent did the right thing?** I check its answer against the source material, then verify that the requested action actually succeeded.

## Open-source project

**[EvalForge](https://github.com/gyanranjan94/evalforge)** replays saved RAG and AI agent traces, compares them against a baseline, and blocks regressions in CI. The synthetic support demo catches an agent claiming a ticket update succeeded after the tool timed out. Run it locally without API keys or inspect the [passing GitHub Actions run](https://github.com/gyanranjan94/evalforge/actions/runs/52342735712).

## Selected engineering work

### Quality engineering agents
I led delivery of a production platform used by **5 QA engineers across 4 client projects**. I built LangGraph agents that use Graph RAG to generate tests and run tasks on request. I added Playwright script validation and LangSmith tracing. I also led the move from Express to FastAPI with RabbitMQ workers for retries and restart recovery.

### From requirements to reviewed code
I built story and code generation workflows with Google ADK, Azure OpenAI and Azure AI Search. Both use project documents and instance metadata to identify missing details and ask clarifying questions. Generated changes go through syntax and security checks, testing in development and human review before promotion.

```mermaid
flowchart LR
    A[User request] --> B[Retrieve project context]
    B --> C{Enough detail?}
    C -- No --> D[Ask for clarification]
    D --> B
    C -- Yes --> E[Generate story]
    E --> F[Generate code on request]
    F --> G[Validate and test]
    G --> H[Human review]
```

### AI-assisted proposal estimation
I used Azure OpenAI to extract scope from requests for proposals and cite the source material. I kept cost calculations in a deterministic Python engine so reviewers could audit the numbers. In a comparison against the reference workbook, **all 11 summary rows matched to the cent**.

### Enterprise reporting at scale
I led full-stack delivery of an AWS platform serving **1,000+ concurrent users and 10,000+ daily requests**. I replaced an email and spreadsheet procurement process with a centralized workflow that cut manual effort by **approximately 80%**.

## Tools I work with

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![Java](https://img.shields.io/badge/Java-943C18?style=flat&logo=openjdk&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-00796B?style=flat&logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB) ![LangGraph](https://img.shields.io/badge/LangGraph-15444A?style=flat&logo=langgraph&logoColor=white)

| Area | Technologies |
| --- | --- |
| AI agents and evaluation | LangGraph, Google ADK, MCP, RAG, LangSmith, Playwright |
| Full-stack development | Python, FastAPI, Java, Spring Boot, TypeScript, React, Node.js |
| Data and messaging | PostgreSQL, Redis, RabbitMQ, Neo4j, Azure AI Search |
| Cloud and delivery | AWS, Azure, Docker, GitHub Actions, Jenkins |

## Selected credentials

- [IBM RAG and Agentic AI Professional Certificate](https://coursera.org/verify/professional-cert/NYE710JKPZ49)
- [Agentic AI Engineering Specialization](https://coursera.org/verify/specialization/3WJD77I8TDMJ) · Edureka
- [Claude with the Anthropic API](https://verify.skilljar.com/c/j3xnd9dqg2ak) · Anthropic Academy
- [Introduction to Model Context Protocol](https://verify.skilljar.com/c/7zhyecm4hcjp) · Anthropic Academy
