# PyPI Package and Demo Roadmap

SvaraLens Pro v0.1.0 is a full FastAPI + React workbench. Next steps to make the core checks reusable:

## pip package (issue #4)
Extract the dependency-light parts into `svaralens` on PyPI:
- WER/CER and Hindi/Hinglish text normalization (`backend/app/text/`)
- Acoustic DSP checks: clipping, silence, truncation, pace (`backend/app/checks/`)
- No FastAPI, database, or vendor API dependency in the package.

Planned layout: `packages/svaralens/` with `pyproject.toml`, `src/svaralens/`, and unit tests using hand-computed Hindi/Hinglish WER/CER examples. TestPyPI first, then PyPI.

## Live demo
A public Hugging Face Space (Gradio, CPU) where anyone can:
- Paste reference + hypothesis Hindi/Hinglish text and get WER/CER with token diff.
- Upload a WAV file and get clipping/silence/truncation checks.
No API keys required; synthetic examples preloaded.

## Screenshots
Real dashboard screenshots with synthetic demo data will be added to the README once the demo is live.

Contributions welcome — see the good-first-issues. AI assistance disclosure: this roadmap doc was drafted with an AI coding assistant and reviewed by the maintainer.
