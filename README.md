# State-Space Controller Discretizer & Embedded C Codegen Helper

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**MATLAB SIMULINK** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
Translating continuous-time LQR/LQG state-space matrices into fixed-step discrete C99 controller headers is error-prone during HIL bring-up.

## Engineering Context
Performs Tustin/ZOH discretization, verifies pole placement inside the unit circle, and emits MISRA-friendly C header structs and MATLAB Coder scripts.

Key integrated APIs and concepts:
- `matlab.engine`
- `ss`
- `c2d`
- `codegen`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/matlab-statespace-codegen-helper/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/discretize_statespace.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (matlab.engine, ss)"]
    M --> O["Structured Artifacts (discrete_controller.json, controller_gains.h)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/matlab-statespace-codegen-helper` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/matlab-statespace-codegen-helper ~/.gemini/antigravity/skills/matlab-statespace-codegen-helper
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/matlab-statespace-codegen-helper .claude/skills/matlab-statespace-codegen-helper
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/matlab-statespace-codegen-helper ~/.codex/skills/matlab-statespace-codegen-helper
```

## Usage Example

```bash
python .agents/skills/matlab-statespace-codegen-helper/scripts/discretize_statespace.py --input .agents/skills/matlab-statespace-codegen-helper/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/matlab-statespace-codegen-helper/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/matlab-statespace-codegen-helper/scripts/discretize_statespace.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/matlab-statespace-codegen-helper/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/matlab-statespace-codegen-helper/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).
