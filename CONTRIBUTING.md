# Contributing to SvaraLens Pro

Thanks for helping improve Indic speech AI QA.

## Setup
- Python 3.10+, Node.js 18+, FFmpeg in PATH.
- Backend: `python3 -m venv .venv && source .venv/bin/activate && pip install -r backend/requirements.txt`
- Copy `.env.example` to `.env`. Never commit real API keys.
- Seed: `PYTHONPATH=backend python3 scripts/demo_data.py`
- Run: `PYTHONPATH=backend uvicorn app.main:app --port 8000`
- Frontend: `cd frontend && npm install && npm run dev`

## Before a pull request
1. Comment on the issue you want to work on so effort is not duplicated.
2. Keep changes focused; add or update tests for behaviour changes.
3. Run `PYTHONPATH=backend pytest backend/tests/ -v` and state the result honestly in the PR.
4. Do not add fabricated benchmark numbers. Automated findings stay `SUSPECTED` until human-confirmed — preserve that epistemic rule.
5. Use only synthetic speech/text. No customer PII, Aadhaar, PAN, phone numbers, or credentials in code, fixtures, issues, or screenshots.
6. Disclose AI assistance in your PR description if you used it, and make sure you personally understand and have tested your change.

## Good first contributions
Hindi/Hinglish normalizer cases, DSP check edge cases, documentation fixes, frontend accessibility, and additional synthetic corpus scenarios. See issues labelled `good first issue`.

## Licence
By contributing, you agree your contributions are licensed under the MIT Licence.
