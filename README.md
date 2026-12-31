<div align="center">

# Subtitle Translation Tools

<p>FastAPI SRT subtitle translation, two-stage contextual polishing, and local transcription pipeline.</p>

<p>
<img src="https://img.shields.io/badge/Python-3.10%2B-3776ab?style=flat-square" alt="Python"> <img src="https://img.shields.io/badge/Framework-FastAPI-009688?style=flat-square" alt="FastAPI">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-10b981?style=flat-square" alt="License"></a>
</p>

<p><strong>English</strong> · <a href="README.zh-CN.md">简体中文</a></p>

</div>

---

## Overview

A web-driven subtitle engineering workbench combining concurrent OpenAI-compatible LLM translation (including xAI Grok) with whole-episode context profiling for natural dialogue consistency.

## Key Features

| Capability | Description |
|---|---|
| **SRT Workbench** | Import, inline-edit, diff, and export standard `.srt` tracks from the browser. |
| **Concurrent LLM Pipeline** | High-throughput batch translation with real-time WebSocket progress streaming. |
| **Two-Stage Polishing** | Builds a full-episode glossary first, then refines phrasing for spoken naturalness. |
| **Resume & Transcription** | Resumes unfinished jobs seamlessly and integrates local speech-to-text transcription. |

## Quick Start

```bash
git clone https://github.com/ossmirror-ops/Subtitle-Translation-Tools.git
cd Subtitle-Translation-Tools
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## Security

Please review [SECURITY.md](SECURITY.md) or email `security@ossmirror.org` for responsible disclosure.

## License

Distributed under the [MIT License](LICENSE). Copyright &copy; 2026 [David Martinez (`@ossmirror-ops`)](https://github.com/ossmirror-ops) · [ossmirror.org](https://ossmirror.org).
