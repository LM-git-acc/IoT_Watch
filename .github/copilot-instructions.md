<!-- .github/copilot-instructions.md
     Generated: concise, actionable guidance for AI coding agents working in this repo.
     NOTE: When this file was created the repository root listed no source files. The
     guidance below is therefore discovery-first and conditional: perform the listed
     searches and open indicated files when they exist. Do not assume a particular
     language or framework unless you find the matching manifest/config file. -->

# Copilot / AI agent quick guide — IoT_Watch/Program

Purpose: help an AI agent become productive quickly by describing where to look,
how to discover the architecture and developer workflows, and which patterns or
integration points are important for this IoT/watch project.

Key assumptions and first steps
- This repo was empty at the time this file was generated. Begin with an automated
  discovery pass using the file globs and search terms below, then open the
  matching files before making any edits.
- Run these repo searches (adjust paths if the repo is nested):

  - Look for top-level manifests and build configs:

    - `platformio.ini`, `CMakeLists.txt`, `Makefile`, `platformio.ini`, `arduino.json`
    - `package.json`, `pyproject.toml`, `requirements.txt`, `setup.py`
    - `.github/workflows/*.yml` for CI commands

  - Common directories to scan: `firmware/`, `src/`, `esp/`, `arduino/`, `host/`, `backend/`, `web/`, `tools/`.

Architecture reconnaissance (what to open)
- Embedded/firmware: if `platformio.ini` or `CMakeLists.txt` exists, open them first to
  learn target board, framework (Zephyr, ESP-IDF, Arduino), and build commands.
  Look for `src/main.c`, `src/main.cpp`, or `src/main.ino` as firmware entry points.
- Host or web: if `package.json` exists, inspect `scripts` (build/test/start) and
  `src/index.js`, `src/app.js`, or `www/` for web assets.
- Backend: search for `app.py`, `main.py`, `server.js`, `src/` with HTTP or MQTT usage.
- CI: open `.github/workflows/*.yml` to learn how maintainers build/test and what commands
  are authoritative (use those commands in your edits/tests).

Developer workflows & concrete commands
- If PlatformIO is present: build/test with `platformio run` and `platformio test`.
- If `Makefile` exists: prefer `make` targets listed at the top of the file.
- Node.js frontends: `npm install` then `npm run build` / `npm test` (or `yarn` if yarn.lock present).
- Python services: create a venv, `pip install -r requirements.txt` then `pytest` if tests present.
- If CI contains a reproducible build step (in `.github/workflows`), prefer matching local commands.

Patterns & repository conventions to respect
- Directory-based separation: firmware and host code often live in different top-level
  folders (look for `firmware/` vs `host/` or `backend/`). Keep changes scoped to the
  component you're editing and reference cross-component interfaces explicitly.
- Config-first: board/target and dependency declarations appear in `platformio.ini`,
  `CMakeLists.txt`, `package.json`, or `requirements.txt`. Update those rather than
  hardcoding paths in source files.
- Tests and CI: maintainers rely on CI workflow files. Mirror CI commands in local runs
  before pushing changes.

Integration points (what to search for and how they connect)
- Hardware protocols: search for `I2C`, `SPI`, `UART`, `BLE`, `Bluetooth`, `BLEService`, `nrf`, `esp32`.
- Network/telemetry: search for `MQTT`, `mosquitto`, `HTTP`, `REST`, `WebSocket`, `CoAP`.
- If you find `credentials`, `.env`, or `secrets` references, do not attempt to fetch or print secrets.

Useful grep/search recipes (run these when the repo has content)

```bash
# find build manifests
rg "platformio.ini|CMakeLists.txt|Makefile|package.json|requirements.txt" || true

# find protocol usage
rg "MQTT|I2C|SPI|UART|BLE|esp32|nrf|CoAP" || true

# show CI workflow commands
ls -1 .github/workflows || true
``` 

What to change and what to avoid
- Small, well-scoped edits are preferred: update docs, CI steps, or a single source file with tests
  that demonstrate the change. Prefer adding a short test or build step that proves the change.
- Avoid large refactors without an accompanying integration/build run. If you propose one,
  include automated steps to validate (CI commands or small unit tests).

If the repository is empty or missing context
- Do not fabricate files or implementations. Instead, open an issue or create a short
  PR template that documents the missing components and lists hypotheses and next steps.
- Suggested minimal PR content when adding new components:
  1) What part you added (firmware/host/backend)
  2) The concrete local commands to build/test it
  3) A short smoke test that verifies the build succeeded

Files to reference when making decisions
- `platformio.ini`, `CMakeLists.txt`, `Makefile`, `package.json`, `requirements.txt`,
  `.github/workflows/*.yml` — these define the authoritative build/test commands.

Review & iteration
- After making changes, run the same build/test commands used by CI locally. If builds fail,
  capture the exact failing output and update the PR description with reproduction steps.

---
If any of the above is unclear or you want me to tailor this guide once source files are added,
tell me which directories or files were added and I will update this file to include concrete
examples extracted directly from the codebase.
