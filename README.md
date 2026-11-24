<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=28&pause=1000&color=00F7FF&center=true&vCenter=true&width=900&lines=Hey%2C+I'm+Cole+Wilson;AI+%2F+ML+Engineer;Local-first+LLM+and+speech+systems;Measured%2C+not+just+demoed" alt="Hey, I'm Cole Wilson — AI / ML Engineer" />
</div>

I build AI systems that run on real hardware and come with numbers: speech
pipelines, LLM analysis services, retrieval apps, and the evaluation suites
that say whether they actually work. CS at Indiana University ('26,
specialization in AI); MBA with an AI focus at USI ('28).

## Featured

### [Jarvis](https://github.com/cwilson-111/jarvis) — local voice assistant
Wake word → Silero VAD → Parakeet speech-to-text → streaming Ollama LLM →
Kokoro speech, with barge-in, all on an 8 GB M2 MacBook Pro.
- **1.95 s** p50 from end of speech to first audio (3.48 s without sentence streaming)
- **2.38 % WER** on 200 LibriSpeech utterances (faster-whisper small: 3.47 %)
- Per-stage latency traces, wake-word miss/false-trigger rates, 3.6 GB peak RAM

### [AI Sales Call Analysis](https://github.com/cwilson-111/AI-Sales-Analysis) — LLM service + evaluation suite
Pulls recorded calls from HubSpot, transcribes them with faster-whisper on
the GPU, has a local or hosted LLM score them against a JSON schema, and
writes the results back to the CRM.
- A 13.7-minute call transcribed and analyzed in ~46 s (RTX 5070)
- `sca eval`: ranking (AUC with bootstrap CI), calibration (Brier, ECE),
  run-to-run consistency and baselines — e.g. llama3.2 **AUC 0.73 [0.64, 0.82]**
  vs 0.59 for a length baseline on 100 synthetic calls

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

Python · TypeScript · Luau — local inference with ONNX Runtime, sherpa-onnx,
faster-whisper and Ollama · OpenAI API · ChromaDB · Streamlit · pydantic ·
pytest / ruff / mypy · GitHub Actions

## Contact

<a href="https://www.linkedin.com/in/cole-wilson-1a3874251"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
