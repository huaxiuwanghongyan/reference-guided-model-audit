# reference-guided-model-audit

A Codex skill for auditing scientific, engineering, simulation, data-analysis, or numerical model projects against the project's own reference documents.

## What It Does

This skill guides Codex to:

- inventory source code and non-code references in the current project;
- prioritize local Word, PDF, text, Markdown, and spreadsheet notes as reference materials;
- pay special attention to documents such as `论文结构`, `建模流程`, `paper structure`, and `modeling workflow`;
- run syntax/static checks and the main workflow where possible;
- inspect interfaces, units, parameters, data flow, state closure, and calculation consistency;
- build evidence tables that compare reference requirements with current code behavior;
- avoid tuning metrics such as efficiency, accuracy, yield, cost, loss, convergence, or output before checking whether the model process is complete and internally consistent.

## Usage

Invoke the skill explicitly:

```text
Use $reference-guided-model-audit to review this project.
```

Typical prompts:

```text
Use $reference-guided-model-audit to read all code and local reference documents, then audit syntax, interfaces, parameters, and calculation flow.
```

```text
Use $reference-guided-model-audit in deep mode. Treat the non-code documents in this folder as the modeling references and produce an evidence table.
```

## Audit Depths

- `quick`: file inventory, entry points, syntax/static checks, main workflow run, and obvious runtime/interface issues.
- `standard`: `quick` plus call graph, dead modules, units, parameters, data flow, closure, and accounting boundaries.
- `deep`: `standard` plus local reference extraction, evidence table, mismatch classification, and narrow fix recommendations.

## Install

Place this folder under your Codex skills directory:

```text
~/.codex/skills/reference-guided-model-audit
```

Then invoke it with `$reference-guided-model-audit`.
