---
name: reference-guided-model-audit
description: Audit scientific, engineering, simulation, data-analysis, or numerical model projects against their local reference documents. Use when Codex is asked to整理/审阅当前文件夹所有代码, run syntax/static checks, find interface mismatches, identify unreasonable parameters, detect incorrect or inconsistent calculation processes, treat local non-code Word/PDF/text/Markdown documents as reference papers or comparison checklists, prioritize documents like 论文结构, 建模流程, paper structure, or modeling workflow, or produce a clean issue-and-fix report before further refinement.
---

# Reference-Guided Model Audit

## Core Rule

Treat the task as a code review and a physics-model audit. Read the project before changing it, verify with executable checks, and separate findings into:

- syntax/interface defects
- code cleanliness and dead-flow issues
- physical-parameter issues
- incorrect or inconsistent physical-process calculations
- reference/guideline mismatches
- assumptions that are plausible but need user confirmation

Use the repository's current modeling convention unless it contradicts conservation laws, stated user requirements, or cited references.

Do not tune reported metrics to make a model look better before verifying model integrity. For any scientific or engineering model, efficiency, accuracy, yield, cost, output power, loss rate, convergence score, or other performance metrics are secondary to whether the implemented process is complete, physically/logically consistent, and faithful to the intended workflow. Parameter tuning, sensitivity scans, and optimization are allowed only after syntax, interfaces, data flow, conservation/logical closure, and reference compliance have been checked; label such work explicitly as tuning or optimization.

## Audit Depth

Use the deepest level implied by the user's request. If the user asks to "整理", "审阅", "从头到尾检查", "对照参考", or "探错", default to `deep`.

- `quick`: Inventory files, identify entry points, run syntax/static checks, run the main workflow, and report obvious interface/runtime issues.
- `standard`: Do everything in `quick`, then check call graph, dead modules, units, parameter consistency, data flow, mass/energy/logical closure, and result-accounting boundaries.
- `deep`: Do everything in `standard`, then extract local non-code references, build a code-vs-reference evidence table, classify mismatches, and recommend narrow fixes.

## Workflow

1. Inventory the workspace.
   - Use `rg --files` first.
   - Identify entry scripts, parameter files, model functions, tests, data files, papers, notes, and unused legacy modules.
   - Build a call graph with `rg -n "function |<known_function>\("` or language-appropriate tools.

2. Run static and executable checks.
   - For MATLAB, run `checkcode` on every `.m` file.
   - Run the main script or the smallest reproducible full-cycle simulation.
   - Capture numerical outputs that affect the audit: key state variables, boundary values, time steps, flow rates, balances, losses, constraints, performance metrics, and stage/module results.

3. Review interfaces.
   - Verify function names match file names.
   - Check input/output arity at every call site.
   - Check units in parameter names, comments, formulas, and outputs.
   - Look for stale modules, hidden optimization scans, duplicated entry points, unused parameters, and variables used before meaningful initialization.

4. Review physical closure.
   - Check conservation or logical closure appropriate to the model, such as mass, energy, species, probability, inventory, financial, data-row, or state-transition balance.
   - Check that state variables, units, dimensions, time steps, boundary conditions, and initial/final conditions are mutually consistent.
   - Check that every implied process, transformation, loss, constraint, source, or sink is either modeled, documented, or explicitly excluded.
   - Verify the same accounting boundary is used for both compared cases.
   - Flag any hidden component implied by a calculation, such as forced intercooling, reheating, pressure reduction, or heat rejection that is not modeled or reported.

5. Discover and compare against project references.
   - Treat non-code files in the current project as references by default: `.docx`, `.doc`, `.pdf`, `.txt`, `.md`, `.rtf`, `.csv`, and spreadsheet notes when present.
   - Prioritize reference files whose filenames or headings contain terms such as `论文结构`, `建模流程`, `逐步建模`, `建模方法`, `paper structure`, `modeling workflow`, `modeling process`, `method`, `guideline`, `checklist`, or `流程`.
   - Extract these local references before judging physics or implementation choices. They may define the intended model structure even when code comments disagree.
   - Summarize the specific reference requirements that affect the audit: intended process order, included/excluded components, pressure/temperature boundary, efficiency definition, comparison cases, and expected outputs.
   - If references are missing and the user explicitly asked for literature/guideline comparison, browse or cite primary/authoritative sources when needed.
   - Do not invent reference support. Mark unsupported assumptions as "needs reference" or "engineering assumption".
   - Do not rely on a bundled domain checklist. If local references are incomplete, mark the gap explicitly and use general conservation, logic, dimensional, and interface checks.

6. Build an evidence table for reference-guided audits.
   - Create this table internally for `deep` audits and include it in the final report when it helps the user see the mismatch clearly.
   - Keep evidence concise; cite exact local file paths and line numbers or document sections when available.
   - Use this format:

| Reference source | Reference requirement | Code location | Current implementation | Judgment |
|---|---|---|---|---|
| `paper/modeling-flow.md` | Stage output should feed the next modeled transformation unless a reset step is documented | `model/main_simulation.m:48` | The next stage input is reset to a fixed value without a modeled reset process | Mismatch |

7. Fix narrowly when requested.
   - Remove obsolete paths only after confirming they are unreachable.
   - Prefer conservation-law fixes over efficiency tuning.
   - Avoid adding extra process steps unless the user explicitly accepts them.
   - Keep outputs explicit when a prior ambiguity caused errors.

8. Report results.
   - Lead with issues and fixes, ordered by severity.
   - Include file links and line references where useful.
   - Include validation commands run and key numerical outputs.
   - Distinguish "fixed", "remaining physical concern", and "requires user/reference confirmation".

## MATLAB Commands

Use these patterns from the project root:

```matlab
files = dir('model/*.m');
for k = 1:numel(files)
    f = fullfile(files(k).folder, files(k).name);
    info = checkcode(f, '-struct');
    if ~isempty(info)
        fprintf('\n%s\n', files(k).name);
        for i = 1:numel(info)
            fprintf('L%d: %s\n', info(i).line, info(i).message);
        end
    end
end
```

```powershell
matlab -batch "run('model/main_simulation.m')"
rg -n "TODO|FIXME|eval|assignin|evalin|floor\(|function |unused_module_name" model
```

## Local Reference Discovery

Use these patterns before the physics audit:

```powershell
rg --files | rg -i "\.(docx|doc|pdf|txt|md|rtf|csv|xlsx)$"
rg -n -i "论文结构|建模流程|逐步建模|建模方法|paper structure|modeling workflow|modeling process|guideline|checklist|流程" .
```

Read high-priority text/Markdown files directly. For Word or PDF files, use available document/PDF extraction tools or render/read workflows; extract only the sections needed for model structure and comparison rules. Do not substitute generic domain assumptions for the user's local project references.

## Document Extraction Strategy

Use the lightest extraction method that preserves the reference requirement:

- `.md`, `.txt`, `.rtf`: Read directly. Search headings and keywords first, then read the relevant sections.
- `.docx`: Extract paragraphs and tables. Pay attention to numbered workflows, tables of parameters, equations embedded as text, captions, and section headings.
- `.doc`: Try available document conversion or text extraction. If extraction fails, report the file as unreadable and continue with other references.
- `.pdf`: Try text extraction first. If formulas, tables, figures, or scanned pages matter, render or inspect relevant pages visually. Do not infer equations from a bad text extraction.
- `.csv`, `.xlsx`: Treat as reference tables only when filenames, sheet names, or columns indicate parameters, scenarios, validation data, or checklists.

When multiple references conflict, prefer in this order:

1. User's latest explicit instruction.
2. Project-local documents whose title or content describes model workflow or required structure.
3. Project-local parameter tables, validation notes, or result-comparison notes.
4. External authoritative references, only when requested or needed.
5. General conservation, dimensional, logic, and interface checks when references are incomplete.

## Review Heuristics

Flag these as high priority:

- state histories calculated under mutually inconsistent assumptions
- stage inputs reset without a modeled or documented reset process
- boundary conditions inconsistent between connected modules or comparison cases
- quantities accumulated over one interval or population but consumed or compared over another
- implementation flow that contradicts local "论文结构", "建模流程", or equivalent project guidance documents
- adjusting an efficiency, accuracy, yield, cost, loss, convergence, or output metric before checking whether the model process is complete and internally consistent
- domain-specific effects counted without their required limiting variables, conservation terms, constraints, or validity range
- losses, penalties, constraints, or corrections applied after dependent outputs are already chosen
- performance metrics compared between cases with different boundaries, inputs, data subsets, assumptions, or hidden auxiliary flows
- "optimization" loops that choose a better result without being reported as an optimization
- reference comments that no longer match the implemented workflow, stages, parameters, scenarios, or outputs

## Output Shape

Use this concise structure:

- `已检查`: files/modules and commands.
- `参考依据`: local non-code references read and the key requirements extracted from them.
- `证据表`: only when reference-code mismatches or ambiguous assumptions need clear tracing.
- `已修正`: concrete edits and why.
- `仍需注意`: physical assumptions or reference gaps.
- `当前结果`: full-cycle numerical summary after the final run.
- `下一步`: one or two targeted recommendations only when useful.
