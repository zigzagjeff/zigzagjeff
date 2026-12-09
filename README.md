## Hi, I'm Jeff Long

AI engineer in Des Moines, Iowa. I design and direct AI systems (agent fleets, data pipelines, evals) and make them usable by the people who run them. AI coding agents write the code; I architect, review and ship it.

Before AI, I spent 27 years in public education, first as a para-educator, then as a certificated teacher: kindergartners singing, immigrant 4th graders learning English, high schoolers writing essays. I was in Albania when ChatGPT launched in December 2022 and haven't stopped building since.

**Open to AI engineering roles: full-time, contract or contract-to-hire, remote or hybrid in Des Moines.**
[LinkedIn](https://www.linkedin.com/in/zigzagjeff/) · [jlintelligence.net](https://jlintelligence.net) · jeff@jlintelligence.net

### Here

- **[polk-county-graph](https://github.com/zigzagjeff/polk-county-graph)**: a Neo4j graph of Polk County political money (391,881 contributions, 54,059 donors, 2,764 committees), with donors ranked by betweenness centrality. It is built from a 3.1-million-record PostgreSQL database of Iowa contributions ($928M, 2003–2026) that I extracted and loaded from public filings.
- **[mandala-rails](https://github.com/zigzagjeff/mandala-rails)**: a Rails 8 + Hotwire planning app, deployed to production with Kamal. [Try it](https://mandala.jlintelligence.net).
- **[opencode-memfs](https://github.com/zigzagjeff/opencode-memfs)**: a git-backed, two-tier memory plugin that gives OpenCode agents persistent memory across sessions.
- **[AI-data-engineer](https://github.com/zigzagjeff/AI-data-engineer)**: "Marcus," a system prompt for test-driven, data-quality-first ETL work.

### In private repos (happy to walk through any of them)

- A multi-agent system on self-hosted Linux servers that designs and runs its own experiments. Its agent fleet matched the best-known result on an open circle-packing problem from Google DeepMind's AlphaEvolve set in four days.
- Speech pipelines: multi-pass local Whisper transcription with a correction pass and SRT/VTT export, and a real-time voice agent (Voxtral speech recognition, an LLM, text-to-speech) with measured latency and cost per minute.
- A machine-translation publishing pipeline for a 19th-century Greek text: AI first draft, human verification, and a build layer that produces spec-validated EPUBs for Amazon KDP and Payhip ([Salos Press](https://salospress.com)).

### How I work

AI-directed development: Claude Code and other coding agents, steered by specs and checked by review sub-agents, linters and CI gates.
LLMs (Claude, Mistral, DeepSeek, GLM) · AI agents · RAG · MCP · LLM evals · PostgreSQL · Neo4j · Whisper · Docker · Linux
