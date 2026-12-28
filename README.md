# Thomas Howard

**Head of Applied AI at Snap eHealth. I build AI agents, and the controls that make them safe to put to work.**

At Snap I build healthcare voice agents, retrieval systems and predictive models, and I own the strategy, architecture and delivery behind them. On my own time I build in public. Everything in the first section below has its code open.

[Website](https://thomashoward.dev/) · [LinkedIn](https://www.linkedin.com/in/thomashow/) · [Résumé](https://thomashoward.dev/resume/)

## Built in public

### [Switchyard](https://github.com/warehousegang/agent-platform): one platform for running AI agents inside many companies

The model proposes and code decides. Each company's data is kept apart by Postgres row-level security, every tool call gets a policy decision outside the model, every action lands in an append-only audit log, and budgets stop runaway runs. CI breaks each of the platform's ten guarantees on purpose and checks that a named test catches it.

It runs on AWS with Claude on Bedrock, a queue with a separate worker, Okta and passkey sign-in, and documents arriving by email.

**[Take the tour](https://thomashoward.dev/projects/switchyard/)** · [Code](https://github.com/warehousegang/agent-platform) · [Design decisions](https://github.com/warehousegang/agent-platform/tree/main/docs/adr)

### [Ask the 10-Ks](https://github.com/warehousegang/sec-10k-rag): cited answers from 150 SEC annual reports

Ask by typing or out loud. Answers cite exact quotes from the filings, and it declined all 32 of the unanswerable questions I tested it on. Search filters and reranking raised recall@10 from 0.55 to 0.75 on the main question set. The README also covers the smaller gain on held-out questions and the ideas that didn't work.

**[Ask a question](https://sec-10k-rag-production.up.railway.app)** · [Code and results](https://github.com/warehousegang/sec-10k-rag) · [How I built it](https://thomashoward.dev/projects/sec-10k-rag/)

### [Agent swarm](https://github.com/warehousegang/factory-dashboard): Claude agents that build software overnight

Agents pick up Linear tickets, write the code and open pull requests. CI and an AI reviewer check each one, and changes to protected files always wait for me. The swarm builds its own public dashboard, plus a mini-golf game.

**[See the dashboard](https://factory-dashboard-smoky-eight.vercel.app)** · [Play the golf course](https://factory-dashboard-smoky-eight.vercel.app/golf) · [Code](https://github.com/warehousegang/factory-dashboard)

### [Who Will Buy?](https://github.com/warehousegang/who-will-buy): a machine learning case study on 64,000 customers

Who visits the site after a marketing email, and did the email cause it? It covers baselines, three model families, a leakage trap, calibration and uncertainty, then checks a causal estimate against a randomized test. Logistic regression won, because the more complex models weren't enough better to justify themselves. My agent swarm wrote the code.

**[Read the case study](https://warehousegang.github.io/who-will-buy/)** · [Code](https://github.com/warehousegang/who-will-buy)

## Built at Snap eHealth

This code is private, so the links go to write-ups.

- **[Sally](https://thomashoward.dev/projects/sally/)**, a healthcare voice agent for browser and phone. It works from live practice and patient-record data, while code outside the model handles consent, identity checks and tool access. Its release gate runs 180 scenarios 20 times each, and it passed all 3,600.
- **[The software factory](https://thomashoward.dev/projects/software-factory/)**, a 14-step build process where 50 to 100 Claude agents work through 75+ Linear tickets a night. Small fixes ship on passing tests and AI review. Features, and anything that touches patients, need a person's approval.
- **[Referral Intelligence](https://thomashoward.dev/projects/referral-intelligence/)**, a Python and scikit-learn service that ranks specialists for patient referrals, explains each recommendation, and declines to make one when the evidence is thin. The core service is built. Production integration and validation on real claims data are underway.
- **RAG for health risk assessments and prevention plans**, which grounds each recommendation in patient data and evidence, with traceable sources.

## Background

I spent four years building Snap's AI platform before becoming Head of Applied AI, and led delivery of four production applications in four months. Before that I led a 12-person engineering organization at FBS for seven years and cut regression cycle time by about 90%.

**What I work with:** Python, TypeScript, Go, Postgres and pgvector, scikit-learn, FastAPI, React, Claude, Amazon Bedrock, AWS (ECS Fargate, Terraform), GitHub Actions.

I write about agents, evaluation and AI security on [my blog](https://thomashoward.dev/blog/) and in shorter [field notes](https://thomashoward.dev/notes/).
