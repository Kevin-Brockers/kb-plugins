---
name: kb-smk-debug-workflow
description: Debug failing or misbehaving Snakemake workflows: error messages, wildcards, missing inputs, locks, reruns, Slurm job failures. Use when a run fails or does unexpected things.
---

# Debugging Snakemake workflows

## Approach

1. Get the exact error text and the command used. Check `snakemake --version`.
2. Classify the failure: parse/DAG-building error, job failed, job succeeded but output missing, unexpected reruns, or nothing to do.
3. Reproduce cheaply with a dry run: `snakemake -n -p -r <target>`. `-r` prints the reason each job runs.
4. Fix the root cause. Re-run the dry run, then a small real run.
5. Report: cause, fix, what was run, what was not.

## Safety

- Do not delete `results/`, `.snakemake/` or outputs, and do not use `--forceall` or `--delete-all-output`, without telling the user exactly what will be lost and getting a yes.
- `--unlock` only after confirming no other Snakemake instance is running on the same working directory.
- On a shared cluster, do not submit large runs to test a fix. Use a dry run or one small target.

## Error to cause

| Symptom | Usual cause and fix |
|---|---|
| `MissingInputException` | No rule produces the file, or the path has a typo, or the file is not in the sample sheet or config. Run `snakemake -n <file>`. Compare the requested path with the rule's `output` pattern. |
| `AmbiguousRuleException` | Two rules can create the same file. Add `wildcard_constraints`, make output paths distinct, or use `ruleorder:`. |
| `WildcardError` / "Wildcards in input files cannot be determined from output files" | Input uses a wildcard not present in output. Add it to the output or use an input function / `expand` with explicit values. |
| Wildcards match too much (`{sample}` swallows `/` or `_`) | Add `wildcard_constraints`, for example `sample="[^/]+"` or a list of known samples. |
| `CyclicGraphException` | Output of a rule feeds its own input chain. Draw it: `snakemake --dag \| dot -Tsvg`. |
| `MissingOutputException` after a job ran | Output path in the rule does not match what the tool writes, or the filesystem is slow (NFS, Lustre). Check the shell command. Raise `--latency-wait` (for example 60). |
| `LockException` | Previous run died or another run is active. Confirm none is active, then `snakemake --unlock`. |
| `IncompleteFilesException` | Earlier run was killed mid-job. `snakemake --rerun-incomplete`. |
| Python `SyntaxError` / `IndentationError` | Snakemake uses 4-space blocks. A missing comma between `input:`/`output:` entries is the most common one. `snakefmt` shows the position. |
| Quoting or brace problems in `shell:` | Literal `{` and `}` must be doubled (`{{ }}`), for example in awk or bash `${var}`. |
| `Nothing to be done` unexpectedly | Targets already exist and are newer than inputs. Check with `-r` and `--list-changes input` / `code` / `params`. |
| Unexpected reruns | Code, params or software env changed (rerun triggers). See `snakemake --list-code-changes`, `--list-params-changes`, `--list-input-changes`. To rerun only on input mtime: `--rerun-triggers mtime`. Be sure this is intended. |
| Conda env creation fails | Run on a node with network access, or pre-build with `--conda-create-envs-only`. Check channel config and `.snakemake/conda/`. |
| `KeyError` / config errors at parse time | Config key missing or sample sheet column mismatch. Validate with a schema (`validate()`). |

## Finding why a job failed

- Rule log: the `log:` path of the rule. Always read it first.
- Snakemake log: `.snakemake/log/` (latest file).
- Run with `--printshellcmds` to see the exact command. Copy and run it by hand on a test input to separate Snakemake problems from tool problems.
- Extra detail: `--verbose`, `--debug-dag` (DAG building), `--notemp` (keep temp files), `--keep-incomplete`.
- Jobs with `script:`: the traceback is in the rule log; the script receives `snakemake.input`, `snakemake.params`, `snakemake.wildcards`.

## Slurm failures

- Plugin logs: `.snakemake/slurm_logs/`.
- Job state and resources: `sacct -j <jobid> --format=JobID,State,ExitCode,Elapsed,MaxRSS,ReqMem,Timelimit`.
- `OUT_OF_MEMORY` or `TIMEOUT`: raise `mem_mb` or `runtime` for that rule. Optionally scale per retry: `resources: mem_mb=lambda wc, attempt: 8000 * attempt` together with `--retries 2`.
- Job stuck pending: wrong `slurm_partition` / `slurm_account`, or requested resources exceed partition limits. Check with `squeue` and `scontrol show job <id>`.
- Output missing right after a successful job: shared filesystem latency. Raise `--latency-wait`.
- Version differences: Snakemake 8+ uses `--executor slurm` (plugin). `--cluster` and `--cluster-config` were removed in 8.

## Reporting

Give: root cause (one sentence), the changed file and line, the verification command and its result. If a hypothesis is unverified, say so.
