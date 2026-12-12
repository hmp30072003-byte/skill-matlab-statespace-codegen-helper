---
name: matlab-statespace-codegen-helper
description: "State-Space Controller Discretizer & Embedded C Codegen Helper. Use when the user asks to automate state-space controller discretizer & embedded c codegen helper, run matlab simulink workflows (matlab.engine, ss, c2d), or generate validated engineering outputs (discrete_controller.json, controller_gains.h)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: matlab_simulink
  author: hmp30072003-byte
  version: "1.0.0"
---

# State-Space Controller Discretizer & Embedded C Codegen Helper

## Purpose
Translating continuous-time LQR/LQG state-space matrices into fixed-step discrete C99 controller headers is error-prone during HIL bring-up.

## Engineering Context
Performs Tustin/ZOH discretization, verifies pole placement inside the unit circle, and emits MISRA-friendly C header structs and MATLAB Coder scripts.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `discretize_statespace.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/discretize_statespace.py`

| Flag | Description |
| --- | --- |
| `--matrices` | CLI parameter for `discretize_statespace.py` |
| `--dt` | CLI parameter for `discretize_statespace.py` |
| `--method` | CLI parameter for `discretize_statespace.py` |
| `--dry-run` | CLI parameter for `discretize_statespace.py` |
| `--output` | CLI parameter for `discretize_statespace.py` |

Example invocation:
```bash
python .agents/skills/matlab-statespace-codegen-helper/scripts/discretize_statespace.py --input .agents/skills/matlab-statespace-codegen-helper/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `discrete_controller.json`
- `controller_gains.h`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.
