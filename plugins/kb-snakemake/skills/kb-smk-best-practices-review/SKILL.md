---
name: kb-smk-best-practices-review
description: Review a Snakemake workflow against best practices: structure, reproducibility, resources, portability, testing. Use when asked to review, audit or improve an existing pipeline.
---

# Reviewing a Snakemake workflow against best practices

## Process

1. Read the whole workflow first: Snakefile, `rules/*.smk`, `config/`, `envs/`, `profiles/`, `scripts/`, CI files, README.
2. Run the mechanical checks if tools exist, and record the output:
   - `snakemake --lint`
   - `snakefmt --check --diff .`
   - `snakemake -n -p` (needs config and test data)
3. Walk the checklist below. Collect findings with `path:line`.
4. Report ordered by severity. Do not change files unless the user asked for fixes. When fixing, keep changes minimal and one concern per change.

## Checklist

### Structure
- Standard layout (`workflow/`, `config/`, `results/`, `resources/`). Rules split into `workflow/rules/*.smk` by topic, not one giant Snakefile.
- `rule all` (or a clear default target) lists final outputs only.
- No hardcoded absolute paths, sample names, or cluster names in rules. They live in config.
- Config validated by a JSON-schema (`validate(config, schema)`); sample sheet too.

### Rules
- Every rule has named `input`/`output`, `log`, `threads`, `resources` (`mem_mb`, `runtime`), and an environment.
- Logs capture stderr and stdout (`> {log} 2>&1` or `2> {log}`), one log file per job (wildcards in the path).
- `wildcard_constraints` present where wildcards could be ambiguous.
- Intermediates marked `temp()`; no silent growth of disk usage.
- Shell blocks: no unquoted user input, literal braces escaped, `set -euo pipefail` considered for multi-command pipes (Snakemake runs bash in strict mode by default, but verify for your version).
- Longer logic in `script:` files, not inline `run:` blocks.
- Input functions instead of complex string manipulation.
- No heavy Python at parse time.

### Reproducibility
- Software pinned: conda envs with exact versions (or lock files), or containers with digest/version tags. No `latest`.
- Wrappers pinned to a version.
- `min_version(...)` set in the Snakefile.
- Reference data and versions recorded in config, not implicit.
- Deterministic seeds for stochastic tools.

### Portability and HPC
- Cluster settings live in a profile, not in rules. Rules request resources, profiles map them to the scheduler.
- Uses current executor syntax for the installed version (`--executor slurm` in 8+; no `--cluster` on 8+).
- Resource requests realistic. Check against actual usage (benchmarks, `sacct` MaxRSS) rather than guesses; flag both over- and under-requesting.
- `localrules` for trivial rules so they do not queue.
- `latency-wait` set for shared filesystems.
- Retries with scaling resources where failures are resource-driven.

### Quality and testing
- Small test dataset and a test config; a CI job that runs a dry run and a minimal real run.
- `snakemake --lint` and `snakefmt` clean or deviations explained.
- README: purpose, how to configure, how to run (local and cluster), outputs, citation/licence.
- Reports: `report:` / `snakemake --report` for key outputs if useful to users.

## Output format

Group findings as:

- **Must fix**: wrong results, data loss risk, non-reproducible, breaks on target version.
- **Should fix**: maintainability, resource waste, missing logs or validation.
- **Nice to have**: style, docs.

Each finding: `path:line`, what is wrong, why it matters, concrete fix (short snippet). End with what was checked mechanically and what was only read, and anything not verified.
