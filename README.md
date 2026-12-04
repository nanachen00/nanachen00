<h1 align="center">Tzu-Chiao (Selina) Chuang</h1>
<p align="center"><strong>AI applications · Backend systems · Product delivery</strong></p>
<p align="center">Management Information Systems @ National Chengchi University</p>
<p align="center">
  <a href="https://github.com/personalfinancialmanagementplatform/cosmetic-agent">BLINK AI</a> ·
  <a href="https://github.com/sophia112306/rag-npc-game">NPC Storytelling RPG</a> ·
  <a href="https://github.com/nanachen00/nccu-belly-buddies">Belly Buddies</a>
</p>

---

I turn product ideas into working systems. My recent work covers agent workflows, API integration, deployment, and the debugging needed to make an application usable beyond a demo. I'm interested in backend engineering, AI applications, and technical solutions.

## Featured work

### 01 · [BLINK AI — Multi-Agent Skincare Platform](https://github.com/personalfinancialmanagementplatform/cosmetic-agent)

**Team project · Sep 2025–present**  
Co-developed a Python/FastAPI platform using Root Agent orchestration and BGE-M3/Neo4j GraphRAG. I debugged LLM routing through logs and improved skin-consult latency from **12.30s to 8.47s (31.1%)**. I also added cross-worker Redis state and tuned admission limits, raising success in a 20-request test from **60% to 100%**. The team's PoC user test reached **78.7% satisfaction (n=207)**. [My source snapshot](https://github.com/nanachen00/cosmetic_agent).

### 02 · [LLM-Powered Interactive Storytelling RPG](https://github.com/sophia112306/rag-npc-game)

**Team project · Sep 2026–present**  
Co-developed a FastAPI gateway that routes eight NPC LoRA adapters over a shared Qwen2.5-7B-AWQ model via vLLM. I worked on Docker Compose runtime setup and server-authoritative turns with transactional state, idempotency, deterministic validation, and fail-closed output guards. API route tests verified five story endings.

### 03 · [Belly Buddies — Campus Dining Database System](https://github.com/nanachen00/nccu-belly-buddies)

**Team course project · Mar–Jun 2025; now continuing in my own fork**  
Designed the ERD and implemented the PostgreSQL schema with Drizzle ORM in TypeScript, including foreign-key and many-to-many constraints. Built Node.js dining-group CRUD and session-authenticated membership join/leave flows with Better Auth. [Original team repository](https://github.com/gjc14/nccu-belly-buddies).

## How I work

- **Connect the pieces:** integrate APIs, data stores, retrieval, and agent steps into an end-to-end flow.
- **Find the bottleneck:** separate slow requests from failed ones, inspect timing and logs, then fix the underlying step.
- **Ship with checks:** use tests, CI, deployment checks, and monitoring to catch regressions.

At **Wiwynn**, I also built internal workflow tools for budget lookup and procurement review, translating business rules into repeatable steps and checking the results against the actual system.

<details>
<summary><strong>Technical toolkit</strong></summary>

Python · FastAPI · PostgreSQL · Redis · REST APIs · Next.js · TypeScript  
Agent workflows · Retrieval · Neo4j GraphRAG · vLLM  
Docker Compose · GitHub Actions · Vercel · Better Stack

</details>
