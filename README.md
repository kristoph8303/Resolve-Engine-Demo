# Resolve Engine — Archival Preservation

This repository contains the archival preservation documentation and placeholders prepared on 2026-08-12 by the GitHub Copilot Chat Assistant acting as a senior software archivist. The original repository contained only a .gitignore file when this archival work started. The deterministic engine source files and related skin/API/UI files were not present; therefore verification could not be executed.

This README describes the intended project layout and provides commands to run the demo and verification once the original source files are restored.

What Resolve Engine is
- Resolve Engine is a deterministic decision-resolution engine.
- The authoritative deterministic core is expected to be at engine/core.py, implementing the resolution primitives and verification utilities.
- Operators: ZR (Zone Relation), AM (Action Matrix), IC (Intensity Compare).
- Core primitives: resolve(), full_state_sweep(), swap_test(), print_certificate().

Deterministic model
- The engine uses a 3-axis decision vector and deterministic operators to compute outcomes.
- The core is deterministic and must not be altered for archival verification.

Cybersecurity skin
- The skins/cybersecurity package provides a demonstration application layer that maps domain scenarios into engine inputs and presents narratives and ghost mirror demonstrations.
- Ghost Mirror is a demonstration-only module that records behavioral snapshots to skins/cybersecurity/ghost_data.json; this file must remain ignored and not committed.

How to run the demo server (when source is present)
1. Ensure Python 3.10+ is installed.
2. From the repository root, run:
   python api_server.py
3. Open the UI in a browser (if ui/index.html is present): http://localhost:8000 (or the address printed by api_server.py)

How to run verification (when engine is present)
- To run the exhaustive state-space verification and print the certificate:
  python -c "from engine import core; core.full_state_sweep()"
  python -c "from engine import core; core.swap_test()"
  python -c "from engine import core; core.print_certificate()"

Repository layout (expected)
/
├── engine/
│   └── core.py
├── skins/
│   └── cybersecurity/
│       ├── __init__.py
│       ├── skin.py
│       ├── scenarios.py
│       ├── narrative.py
│       └── ghost_demo.py
├── ui/
│   └── index.html
├── api_server.py
├── requirements.txt
├── .gitignore
├── README.md
├── ARCHITECTURE.md
├── VERIFICATION.md
├── API.md
├── CHANGELOG.md
└── LICENSE

Notes
- No source files were modified. This branch adds documentation and placeholders and will be opened as a PR against main.
