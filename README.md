# Subtitle Translation Tools

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776ab?style=flat-square)](https://www.python.org/)
[![Framework](https://img.shields.io/badge/Framework-FastAPI-009688?style=flat-square)](https://fastapi.tiangolo.com/)
[![Maintainer](https://img.shields.io/badge/Maintainer-%40ossmirror--ops-10b981?style=flat-square)](https://github.com/ossmirror-ops)

FastAPI-based SRT subtitle translation, two-stage contextual polishing, and local speech transcription pipeline powered by OpenAI-compatible LLMs.

## Overview

Built for high-accuracy dialogue translation, Subtitle Translation Tools combines concurrent LLM translation with full-episode context profiling to preserve speaker tone, honorifics, and narrative consistency across long subtitle tracks.

## Key Features

- **SRT Management**: Import, inspect, inline-edit, and export standard `.srt` files via a modern web UI.
- **Concurrent LLM Translation**: Streams real-time progress over WebSocket with support for OpenAI-compatible endpoints (including xAI Grok).
- **Two-Stage Contextual Polishing**: Generates a global story/character glossary first, then refines translations for natural phrasing and consistency.
- **Resume Mode**: Automatically skips already translated lines so interrupted jobs resume seamlessly.
- **Local Transcription**: Integrates local speech-to-text generation for videos without embedded subtitles.

## Quick Start

```bash
git clone https://github.com/ossmirror-ops/Subtitle-Translation-Tools.git
cd Subtitle-Translation-Tools
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## Maintainer

Maintained by [David Martinez (`@ossmirror-ops`)](https://github.com/ossmirror-ops) · [ossmirror.org](https://ossmirror.org)
