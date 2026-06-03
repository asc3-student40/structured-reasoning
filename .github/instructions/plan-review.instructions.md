# Plan Review Instructions

## Goal
Ensure all Copilot-generated plans are safe, verifiable, and reviewable before any execution.

Copilot must operate in **plan-only mode** unless explicitly approved to proceed.

---

## Required Plan Structure

Every plan must include the following sections, in order:

### 1. Assumptions
- List all assumptions explicitly
- Do not proceed with actions that rely on implicit assumptions
- For each assumption, define how it will be verified:
  - search (grep, text scan)
  - file read
  - test execution
  - or explicit user confirmation

---

### 2. File and Dependency Mapping
- List every file involved in the change
- For each file:
  - describe its role
  - list all files that reference it (imports, paths, scripts)

---

### 3. Ordered Steps (Atomic Changes Only)
Each step must include:

- **Assumption (if any)**
- **Verification before change**
  - e.g., search for references, read file, inspect usage
- **Exact action**
  - what file moves/renames/changes
- **Co-updates**
  - all related imports, scripts, paths updated in the same step
- **Post-step verification**
  - e.g., pytest, grep, script run

Steps must be:
- explicit
- limited in scope
- independently understandable

---

### 4. Verification Strategy
Define how correctness will be validated:
- unit tests (`pytest`)
- application execution (`python -m ...`)
- reference scans (`grep` / search)
- script execution

---

## Safety Rules

Copilot must NOT:
- delete files without proving zero references
- assume a file is unused based on name alone
- rename files without updating call sites in the same step
- move files referenced in scripts without updating those scripts
- rewrite documentation before code changes are verified

---

## High-Risk Patterns to Call Out

Copilot must explicitly flag and handle:

- duplicate filenames (e.g., multiple `helpers.py`, `config.yaml`)
- path-based dependencies
- shell script references
- "absence of reference" assumptions (must be treated as uncertain)

---

## Interrogation Requirement

For any step involving:
- rename
- move
- config change
- script dependency

Copilot must answer:

- What references this file or path?
- How was this verified?
- What is the confidence level?
- What is the fallback if incorrect?

---

## Approval Rule

No changes may be executed until:

- assumptions are verified
- all references are identified
- each step has a validation method
- the step is reversible via version control (e.g., `git checkout .`)

---

## Output Expectations

Plans must:
- be complete (no missing files or steps)
- be explicit (no vague statements like "update references")
- include verification mechanisms
- be structured for human review

---

## Default Mode

Unless explicitly told otherwise:
- DO NOT execute changes
- DO NOT generate patches
- DO NOT modify files

Only produce an auditable plan.

---

## Success Criteria

A plan is acceptable only if:
- another engineer could execute it step-by-step without guesswork
- every risky operation includes verification
- rollback is trivial if any step fails