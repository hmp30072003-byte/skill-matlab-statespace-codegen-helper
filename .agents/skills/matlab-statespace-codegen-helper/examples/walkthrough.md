# Prompt Walkthrough: State-Space Controller Discretizer & Embedded C Codegen Helper

## Example User Prompt
> "Use `matlab-statespace-codegen-helper` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `matlab-statespace-codegen-helper` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/matlab-statespace-codegen-helper/scripts/discretize_statespace.py --input .agents/skills/matlab-statespace-codegen-helper/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.
