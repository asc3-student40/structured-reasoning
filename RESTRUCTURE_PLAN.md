## Plan: src Layout Restructure With Risk Controls

This is a planning-only document. It defines the ordered Steps 1-9 and adds stronger validation controls in Steps 4, 5, and 6 before and after renames.

### Step 1 - Create package scaffolding
- Assumption being validated:
  The package layout can be introduced without changing runtime behavior before any moves.
- Verification method:
  Read [RESTRUCTURE_BRIEF.md](RESTRUCTURE_BRIEF.md#L11) and target tree constraints in [RESTRUCTURE_BRIEF.md](RESTRUCTURE_BRIEF.md#L37).
- Exact move/rename:
  Add [src/messy_project/__init__.py](src/messy_project/__init__.py) and [tests/__init__.py](tests/__init__.py).
- Required co-updates:
  None in this step.
- Post-step verification action:
  Confirm files exist and no import paths were changed yet.

### Step 2 - Move app modules into src package
- Assumption being validated:
  [old_utils.py](old_utils.py) is still required and must move, not be archived, because active imports remain.
- Verification method:
  Search for inbound references to old_utils and load_config, and confirm active call sites by reading [main.py](main.py#L2) and [main.py](main.py#L5).
- Exact move/rename:
  Move [main.py](main.py) to [src/messy_project/main.py](src/messy_project/main.py), [helpers.py](helpers.py) to [src/messy_project/helpers.py](src/messy_project/helpers.py), and [old_utils.py](old_utils.py) to [src/messy_project/old_utils.py](src/messy_project/old_utils.py).
- Required co-updates:
  Update imports in [src/messy_project/main.py](src/messy_project/main.py), [tests/test_helpers.py](tests/test_helpers.py), and [test_main.py](test_main.py) to package paths.
- Post-step verification action:
  Run targeted import checks and helper tests to ensure moved modules resolve correctly.

### Step 3 - Move root app test into tests package
- Assumption being validated:
  Root test relocation is required by target layout and can be done without changing test behavior.
- Verification method:
  Read current references in [scripts/run_tests.sh](scripts/run_tests.sh#L3) and [README.md](README.md#L15).
- Exact move/rename:
  Move [test_main.py](test_main.py) to [tests/test_main.py](tests/test_main.py).
- Required co-updates:
  Update [scripts/run_tests.sh](scripts/run_tests.sh) to target new test location and ensure moved test imports point to packaged module paths.
- Post-step verification action:
  Execute pytest on [tests/test_main.py](tests/test_main.py) and validate script test command behavior.

### Step 4 - Rename app config with full dependency capture
- Assumption being validated:
  Not all config references are necessarily known from prior scans, so a fresh complete discovery is required immediately before rename.
- Verification method:
  Run a complete repository search for the literal string config.yaml across source, tests, scripts, and docs; produce an explicit reference list before changing anything.
  Current known executable references to include in that list:
  [main.py](main.py#L5), [test_main.py](test_main.py#L5), [data/config.yaml](data/config.yaml#L2), [README.md](README.md#L14), [README.md](README.md#L19), [scripts/deploy.sh](scripts/deploy.sh) if present, [scripts/run_tests.sh](scripts/run_tests.sh) if present.
- Exact move/rename:
  Move [config.yaml](config.yaml) to [config/app.yaml](config/app.yaml).
- Required co-updates:
  In the same step, update all discovered executable/path references, including:
  [src/messy_project/main.py](src/messy_project/main.py) default config path,
  [tests/test_main.py](tests/test_main.py) explicit config path,
  any script path usages in [scripts/deploy.sh](scripts/deploy.sh) and [scripts/run_tests.sh](scripts/run_tests.sh),
  and any additional code/script occurrences returned by the pre-rename search.
- Post-step verification action:
  Run a second full search for stale config.yaml references and run pytest from project root.

### Step 5 - Rename data config with external-reference confirmation
- Assumption being validated:
  data/config.yaml may have external references not yet identified, so absence of known references cannot be assumed.
- Verification method:
  Run a repository search for the literal path data/config.yaml and list all matching files.
  Then classify matches as external references versus internal self-reference/comment.
- Exact move/rename:
  Move [data/config.yaml](data/config.yaml) to [data/data_loader.yaml](data/data_loader.yaml).
- Required co-updates:
  In the same step, update every identified reference from the search results, including internal comment/path text in [data/data_loader.yaml](data/data_loader.yaml) and any external code/script/doc path references.
- Post-step verification action:
  Re-run search for data/config.yaml to confirm zero stale references and verify expected references now point to data/data_loader.yaml.

### Step 6 - Rename scripts helper with medium-confidence usage handling
- Assumption being validated:
  Empty grep results alone are insufficient proof of non-usage; script behavior must be validated after rename.
- Verification method:
  Search for helpers.py across repository, then read [scripts/deploy.sh](scripts/deploy.sh) and [scripts/run_tests.sh](scripts/run_tests.sh) directly to confirm whether helper file is sourced or invoked by path.
  Treat no findings as medium confidence, not certainty.
- Exact move/rename:
  Move [scripts/helpers.py](scripts/helpers.py) to [scripts/deploy_helpers.py](scripts/deploy_helpers.py).
- Required co-updates:
  Update all discovered references from the pre-rename search, including any script, python import, or docs path mentions.
- Post-step verification action:
  Execute [scripts/deploy.sh](scripts/deploy.sh) and [scripts/run_tests.sh](scripts/run_tests.sh).
  Rollback strategy if failures occur after rename:
  restore helper filename to scripts/helpers.py and revert only the helper-rename related reference edits, then rerun both scripts to confirm recovery before proceeding.

### Step 7 - Normalize deploy invocation for src layout
- Assumption being validated:
  Deploy script should use module invocation consistent with the new package layout.
- Verification method:
  Read [scripts/deploy.sh](scripts/deploy.sh) and compare with run requirement in [RESTRUCTURE_BRIEF.md](RESTRUCTURE_BRIEF.md#L44).
- Exact move/rename:
  No file move in this step.
- Required co-updates:
  Update runtime command in [scripts/deploy.sh](scripts/deploy.sh) to module-based invocation and align any dependent README command text later in Step 9.
- Post-step verification action:
  Execute deploy script and confirm successful app output.

### Step 8 - Ensure root pytest works with one allowed mechanism
- Assumption being validated:
  After src move, test imports may require one standardized path setup.
- Verification method:
  Run pytest from project root and inspect import failures, if any.
- Exact move/rename:
  No move.
- Required co-updates:
  If needed, add a single [tests/conftest.py](tests/conftest.py) path setup; do not introduce additional path hacks.
- Post-step verification action:
  Re-run full pytest from project root and ensure all tests pass.

### Step 9 - Update README after technical verification
- Assumption being validated:
  README must be updated only after verified restructure completion.
- Verification method:
  Confirm prior steps passed and read constraint in [RESTRUCTURE_BRIEF.md](RESTRUCTURE_BRIEF.md#L50).
- Exact move/rename:
  No move.
- Required co-updates:
  Update [README.md](README.md) layout tree and run commands to match the final verified structure and invocation.
- Post-step verification action:
  Search README for stale old-layout paths and confirm documented commands match validated commands.
