<!-- Profile README | Saksham Singh -->
<div align="center">

<img src="assets/profile-banner.svg" alt="Saksham Singh — I build beyond the prompt" width="100%"/>

### Software Engineer · GenAI + Backend

**I build backend systems and practical AI applications — with a bias toward reliability, privacy, and proof.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sakshamsingh102/)
[![GitHub](https://img.shields.io/badge/GitHub-Projects-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/saksham27exe)
![Location](https://img.shields.io/badge/Noida-India-263449?style=flat-square)

</div>

---

## Featured project

<div align="center">

# ◈ ProofLoop

### What if an AI agent says "Done" — but didn't actually do it?

**ProofLoop independently verifies whether an AI agent achieved its task.**

<a href="https://github.com/saksham27exe/ProofLoop">
  <img src="https://img.shields.io/badge/EXPLORE_PROOFLOOP-Open_the_repository-65DCC2?style=for-the-badge&logo=github&logoColor=08111f" alt="Explore ProofLoop"/>
</a>

<img src="assets/proofloop-visual.svg" alt="ProofLoop verification pipeline: task, before snapshot, agent run, after snapshot, evidence-based verdict" width="100%"/>

</div>

### The problem it tackles

An agent can return a confident success message even when it updated the wrong record, made no change, or caused an unintended side effect. Logs alone don't prove the final state.

ProofLoop checks the **real before-and-after state** and returns one of three evidence-backed verdicts:

| Verdict | Meaning |
|---|---|
| <span style="color:#16a085">VERIFIED</span> | Direct evidence confirms the requested outcome. |
| FAILED | Evidence shows the task failed or caused an unacceptable side effect. |
| INCONCLUSIVE | Evidence is missing, ambiguous, or contradictory. |

### What makes it interesting

- **Independent verification:** read-only snapshots before and after an agent run.
- **Deterministic verdicts:** an explicit rule engine decides the result; an LLM never decides whether the task passed.
- **Tamper-evident trace:** tool calls are recorded in a SHA-256 hash chain.
- **Side-effect detection:** identifies wrong-record updates, duplicates, partial changes, and collateral edits.
- **Local-first privacy:** runs locally with Ollama optional; cloud inference is an explicit opt-in.
- **Agent-independent integration:** verify your own agent through a lightweight Python SDK or REST API.

<div align="center">

<img src="https://img.shields.io/badge/237_tests-passing-16a085?style=flat-square" alt="237 tests passing"/>
<img src="https://img.shields.io/badge/Benchmark-174_cases-536dfe?style=flat-square" alt="174 benchmark cases"/>
<img src="https://img.shields.io/badge/Default_mode-Local--first-334155?style=flat-square" alt="Local first"/>
<img src="https://img.shields.io/badge/License-MIT-64748b?style=flat-square" alt="MIT license"/>

</div>

<details>
<summary><b>Technical architecture and stack</b></summary>

| Layer | Implementation |
|---|---|
| API | Python, FastAPI, Uvicorn |
| Dashboard | Streamlit, Altair |
| Persistence | SQLite, SQLAlchemy |
| Verification | Snapshots, state diffs, evidence ledger, deterministic policy engine |
| Trace integrity | SHA-256 hash chaining |
| Model support | Ollama local by default; NVIDIA NIM opt-in |
| Testing | Pytest, 237 tests |

**Execution lifecycle:** task interpretation → read-only before snapshot → agent execution → tool-call trace → after snapshot → evidence evaluation → verdict and report.

</details>

<div align="center">

[**Read the full documentation**](https://github.com/saksham27exe/ProofLoop#readme) · [**View source code**](https://github.com/saksham27exe/ProofLoop) · [**Explore issues**](https://github.com/saksham27exe/ProofLoop/issues)

</div>

---

## Engineering toolkit

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,java,cpp,js,ts,fastapi,flask,react,postgres,mysql,mongodb,redis,docker,git,github,gcp&theme=dark" alt="Technology stack"/>
</p>

**Focus areas:** Backend APIs · Generative AI · RAG · LLM evaluation · Agent workflows · Databases · System reliability

Currently deepening my **Java backend engineering** skills while building with Python and GenAI.

## A little beyond code

Cosmology, philosophy, poetry, badminton, cricket, and video games. I like questions that don't have obvious answers — in science and in software.

---

<div align="center">

### Curious minds make better systems.

[![LinkedIn](https://img.shields.io/badge/LET'S_BUILD_TOGETHER-Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sakshamsingh102/)

<sub>Dark mode · One flagship project · Evidence over hype</sub>

</div>
