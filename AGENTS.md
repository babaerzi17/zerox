# AGENTS.md

## Cursor Cloud specific instructions

### What this repo is

Zerox is a **library monorepo** (Node `zerox` + Python `py-zerox`). There is no web server or `npm run dev`. Development means building the SDKs and running tests or calling OCR from scripts.

### System dependencies (Linux)

Install once per VM image (not in the startup update script):

```bash
sudo apt-get update
sudo apt-get install -y ghostscript graphicsmagick libreoffice poppler-utils
```

- **Node OCR**: Ghostscript + GraphicsMagick required; LibreOffice for office formats.
- **Python OCR**: Poppler (`pdftoppm`) required for PDFs.

`npm install` runs `node-zerox/scripts/install-dependencies.js` (postinstall), which may install the same packages if `apt-get` works without sudo.

### Node (package root)

| Task | Command |
|------|---------|
| Install | `npm install` |
| Build | `npm run build` |
| Integration tests (live OpenAI) | Put `OPENAI_API_KEY` in `node-zerox/.env`, then `npm test` |
| Performance tests (mocked API, real PDF pipeline) | `npm run test:performance` (slow; ~15+ minutes full suite) |

There is **no** dedicated npm lint script; Python formatting/linting is via Poetry/pre-commit (see below).

### Python

Poetry must be on `PATH` (`~/.local/bin` after the official installer). Use `python3`, not `python` (no `python` shim on this image).

| Task | Command |
|------|---------|
| Install | `export PATH="$HOME/.local/bin:$PATH" && poetry install --with test,dev` |
| Tests | `poetry run pytest py_zerox/tests -v` |
| Editable package | `python3 -m pip install -e .` |
| Lint / format | `poetry run ruff check py_zerox/pyzerox py_zerox/tests` and `poetry run black --check py_zerox/pyzerox py_zerox/tests` |

**Makefile caveat:** `Makefile` sets `SRC_DIR := py_zerox/zerox`, but sources live under `py_zerox/pyzerox/`. Prefer the `poetry run ruff` / `black` paths above instead of `make lint` / `make format` until the Makefile is fixed.

The default pytest suite is a noop (`test_noop.py`); real Python OCR needs LiteLLM provider keys and Poppler.

### Secrets for live OCR

- **Node**: `OPENAI_API_KEY` in `node-zerox/.env` or passed as `openaiAPIKey` to `zerox()`.
- **Python**: provider-specific keys per [LiteLLM providers](https://docs.litellm.ai/docs/providers).

Without `OPENAI_API_KEY`, use `npm run test:performance` to validate Ghostscript/GraphicsMagick + concurrency; it does not call OpenAI.

### Shared fixtures

Regression inputs and expected keywords: `shared/inputs/`, `shared/test.json`.
