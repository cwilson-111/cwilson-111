<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=28&pause=1000&color=00F7FF&center=true&vCenter=true&width=900&lines=Hey%2C+I'm+Cole+Wilson;Building+AI+systems;Local-first+LLM+and+speech+systems;Measured%2C+not+just+demoed" alt="Hey, I'm Cole Wilson — building AI systems" />
</div>

I build AI systems that run on real hardware and come with numbers: speech
pipelines, LLM analysis services, retrieval apps, and the evaluation suites
that say whether they actually work. CS at Indiana University ('26,
specialization in AI); MBA with an AI focus at USI ('28).

**Portfolio, with screenshots and results: [cwilson-111.github.io](https://cwilson-111.github.io)**

<table>
  <tr>
    <td width="33%" align="center"><a href="https://cwilson-111.github.io/#atlas"><img src="https://cwilson-111.github.io/img/card-atlas.webp" alt="Atlas AI answers a question and shows its source" /></a><br /><b>Atlas AI</b><br />Answers from company documents</td>
    <td width="33%" align="center"><a href="https://cwilson-111.github.io/#sales"><img src="https://cwilson-111.github.io/img/card-sales.webp" alt="A made-up sales call with its score and summary" /></a><br /><b>Sales call analysis</b><br />From recording to next steps</td>
    <td width="33%" align="center"><a href="https://cwilson-111.github.io/#sentinel"><img src="https://cwilson-111.github.io/img/card-sentinel.webp" alt="Sentinel AI explains why an account looks unusual" /></a><br /><b>Sentinel AI</b><br />Unusual accounts, explained</td>
  </tr>
</table>

<img src="img/results.svg" width="100%" alt="Results: Atlas AI ranks the right passage first for 75% of questions, up from 43%. Sales call analysis has an AUC of 0.83, up from 0.72. Sentinel AI finds 43% of new kinds of attack, against 10% for fixed rules." />

## Featured

### [Atlas AI](https://cwilson-111.github.io/#atlas) — answers from company documents
Hybrid search and reranking (BGE-M3, Qdrant) with a local LLM (Qwen3.5 9B on llama.cpp).
Every answer shows its source, and people only get answers from documents
they're allowed to read. The code is private for now.
- Right passage ranked first for **75%** of 40 held-out questions, against 43% for search by meaning only
- 38 of 40 answers right, 16 of 16 uncovered questions declined, 1.4 s median per answer

### [Sentinel AI](https://cwilson-111.github.io/#sentinel) — unusual accounts in Windows logs
Learns what's normal for each account and explains what isn't. The code is private for now.
- Found **43%** of attacks of kinds it had never seen, against 10% for fixed rules, at about
  3 false alarms per company a week (100 simulated companies, 3.6 million events)

### [Jarvis](https://github.com/cwilson-111/jarvis) — local voice assistant
Wake word → Silero VAD → Parakeet speech-to-text → streaming Ollama LLM →
Kokoro speech, with barge-in, all on an 8 GB M2 MacBook Pro.
- **1.95 s** p50 from end of speech to first audio (3.48 s without sentence streaming)
- **2.38 % WER** on 200 LibriSpeech utterances (faster-whisper small: 3.47 %)
- Per-stage latency traces, wake-word miss/false-trigger rates, 3.6 GB peak RAM

### [AI Sales Call Analysis](https://github.com/cwilson-111/AI-Sales-Analysis) — LLM service + evaluation suite
Transcribes recorded calls with faster-whisper on the GPU, labels who is
speaking, and has a local or hosted LLM summarize and score them against a JSON
schema. Built to read from and write to HubSpot (not yet run with a live account).
- Ranks won calls above lost ones with **AUC 0.83 [0.75, 0.90]**, up from 0.72 with the
  first setup (100 synthetic calls, starting from audio)
- A 13.7-minute call transcribed and analyzed in ~46 s (RTX 5070)
- `sca eval`: ranking (AUC with bootstrap CI), calibration (Brier, ECE),
  run-to-run consistency and baselines

### [context-ledger](https://github.com/cwilson-111/context-ledger) — why your coding agent cost what it did
Charges every context item (tool output, file read, thinking) for each turn it
rides along in the prompt, then flags cache busts, oversized outputs and retry
loops and re-prices sessions under "what if" policies. Reads omp and Claude Code logs locally;
on PyPI as `uvx context-ledger`.
- On 5,591 real requests: **84%** of spend was carrying context, not output; cache busts cost **13.6%**
- Attribution reconciles with recorded billing to within 1.6% of prompt tokens
- Token estimator fitted on held-out data: 10% median error vs 46% for chars/4

### [RAG Study Guide](https://github.com/cwilson-111/RAG-Studyguide) — retrieval over your course files
Hybrid vector + BM25 search over PDF, Word, PowerPoint and Excel, answers that
cite the exact page or slide, OCR fallback, "not in your material" instead of
guessing. Ollama + ChromaDB + Streamlit.

### [Storage Scanner](https://github.com/cwilson-111/Storage-Scanner) — cross-platform desktop app
Concurrent disk-usage analyzer with an NTFS Master File Table fast path,
duplicates, treemap, growth forecasting and an audited cleanup log. Released
for Windows, macOS and Linux; CI benchmarks fail the build on memory regressions.

### More
- [Lumen Grove](https://www.roblox.com/games/119675424382289) — a live idle-grow Roblox game; growth is a pure function of time, so a tampered save can't invent progress
- [Gmail summarizer extension](https://github.com/cwilson-111/gmail-summarizer-extension) — Chrome MV3, summaries from a local Ollama model; nothing leaves the machine
- [Email Summarizer backend](https://github.com/cwilson-111/Email-Summarizer) — Flask service behind a Gmail extension: OpenAI summaries, per-key daily request and token limits, Docker + Fly.io deploy
- [omp-agents](https://github.com/cwilson-111/omp-agents) — specialist coding agents for the Oh My Pi harness, plus hooks for spoken reply briefings and usage budgets

## Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama" />
  <img src="https://img.shields.io/badge/ONNX_Runtime-005CED?style=for-the-badge&logo=onnx&logoColor=white" alt="ONNX Runtime" />
  <img src="https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logo=qdrant&logoColor=white" alt="Qdrant" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="Pytest" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
</p>

Also: llama.cpp, faster-whisper, sherpa-onnx, ChromaDB, OpenAI API, Luau, ruff, mypy

## Contact

<a href="https://www.linkedin.com/in/cole-wilson-1a3874251"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
