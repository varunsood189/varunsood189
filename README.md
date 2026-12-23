# Varun Sood

**Senior AI Engineer**, Pune, India

I build data-driven and AI-powered systems: schema-aware agents, retrieval, multi-agent orchestration, and computer vision that has actually shipped. Current role is AVP, Python Engineer FX (Gen AI) at Citi. Before that, production vision and document systems at dataeaze, and SystemC modeling at Infineon.

[Portfolio](https://varunsood189.github.io) | [LinkedIn](https://www.linkedin.com/in/varunsood189/) | [Resume (PDF)](https://varunsood189.github.io/Resume_varun_sood.pdf) | [Email](mailto:varunsood189@gmail.com) | [School of AI catalog](https://varunsood189.github.io/schoolofai.html)

Numbers are tagged in words: **(portfolio)** from the public portfolio, which cites the resume, **(repo-reported)** from that repository's README, **(design in repo)** described in the repository with no separate benchmark number.

## Featured projects

| Project | Problem and method | Result or constraint |
|---|---|---|
| [system-design-knowledge-graph](https://github.com/varunsood189/system-design-knowledge-graph) | Ingest engineering blogs, extract concepts and relationships with structured LLM agents, persist an evolving NetworkX graph, and stream the agent steps to a learning UI. | Case study on the portfolio. FastAPI, MCP, Gemini (portfolio). |
| [A27-directory-agent](https://github.com/varunsood189/A27-directory-agent) | MCP agent over a Party / PartyRelationship contacts spine: deduplicate customers and answer who-we-know. Writes stay off unless explicitly enabled. | 54 pytest in the repo; who-we-know scored by relationship id sets (repo-reported). |
| [S18Code](https://github.com/varunsood189/S18Code) | An evaluation harness for coding agents that states what a benchmark can and cannot say. Fixed config, repeats, and a rescore on the same journals. | Rewriting tests to `assert True` can fake a pass; after the suite is restored the grade fails (repo-reported). |
| [glc_v5](https://github.com/varunsood189/glc_v5) | Local gateway for LLM providers and channels: keys, routing, rate limits, cost and audit records, voice, and channel adapters. Agent runtimes call it over HTTP. | Provider keys stay in the gateway. Agents do not import provider code or read the keys (design in repo). |

More: [eag-cognitive-agent](https://github.com/varunsood189/eag-cognitive-agent) (Memory, Perception, Decision, Action with FAISS and MCP), [Assignment-8](https://github.com/varunsood189/Assignment-8) (multi-agent growing graph), [agent-observatory](https://github.com/varunsood189/agent-observatory) (live frontend for the Session 17 coding agent), [ResumeForge](https://github.com/varunsood189/ResumeForge) (local LaTeX resume compiler, TeX Live in Docker), [summerize-research-paper](https://github.com/varunsood189/summerize-research-paper) (research-page summaries with citations the model is not allowed to invent), [stock-intelligence-platform](https://github.com/varunsood189/stock-intelligence-platform) (side panel that links news dates to price moves).

Work that is not a public repo, from the portfolio: schema-aware English-to-Q generation for kdb+ at Citi; at dataeaze, DINOv2 image-quality classification with LoRA, 90%+ precision using 0.68% trainable parameters, and a pipeline storage cut of about 80% with training time cut by about 67% (portfolio).

## Selected writing

Case studies on the portfolio, not a separate blog:

- [System Design Knowledge Graph](https://varunsood189.github.io/projects/knowledge-graph.html)
- [Multi-Agent Growing-Graph Orchestrator](https://varunsood189.github.io/projects/growing-graph.html)
- [EAG Cognitive Agent](https://varunsood189.github.io/projects/eag-cognitive.html)
- [Directory Agent](https://varunsood189.github.io/projects/directory-agent.html)

EAG V3 certificate EAGV3-C-00038 is linked from the [School of AI catalog](https://varunsood189.github.io/schoolofai.html).

## Core stack

- **Agents and retrieval:** MCP, RAG, schema-aware tool loops, multi-agent graph orchestration, evaluation harnesses, Gemini, FAISS
- **Vision:** production vision pipelines, DINOv2, LoRA, experiment tracking
- **Systems and data:** Python, FastAPI, TypeScript, OpenShift, Docker, kdb+/Q, gateway services, durable agent journals

## Contact

[varunsood189@gmail.com](mailto:varunsood189@gmail.com) | [LinkedIn](https://www.linkedin.com/in/varunsood189/) | [Portfolio](https://varunsood189.github.io) | [Resume (PDF)](https://varunsood189.github.io/Resume_varun_sood.pdf)
