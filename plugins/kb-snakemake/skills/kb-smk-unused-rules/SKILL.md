---
name: kb-smk-unused-rules
description: Find Snakemake rules that are defined but never used in the DAG or past runs, and write them to a text file. Use for dead-rule cleanup or workflow audits.
---

# Find unused Snakemake rules

Compare the rules defined in a workflow with the rules that are actually used, and write the unused ones to a text file. This skill only reports. It never edits or deletes rules.

## Definitions

- **Defined**: every `rule` and `checkpoint` that Snakemake knows after parsing the Snakefile, including `include:` files and modules.
- **Used (DAG)**: rules that appear in the job graph for the real targets and config, computed with a forced dry run. Nothing is executed.
- **Used (history)**: rules that appear in the Job stats tables of earlier real runs, taken from `.snakemake/log/`.
- **Unused**: defined, but not used in the sources selected below.

Default: use the DAG, and add the history if `.snakemake/log/` exists. State in the report which sources were used.

## Steps

1. Find the workflow root (directory with the Snakefile, usually `workflow/Snakefile`). Ask the user for the exact invocation used in real runs if it is not obvious: targets, `--configfile`, `--config`, `--profile` / `--workflow-profile`. Reuse the same flags, otherwise rules that depend on config are wrongly reported as unused.
2. Create a scratch directory for intermediate files, for example `mktemp -d`. Do not write into the workflow directory except the final report.
3. Collect defined rules:

   ```bash
   snakemake <same flags> --list-rules | sort -u > "$TMP/defined.txt"
   ```

   On Snakemake 7 use `--list`. If the output contains more than rule names, keep only the first column. Cross-check with `grep -rnE '^(rule|checkpoint) ' workflow/` and note any rule found there but missing from the list (rules in unselected modules, or in code that is commented out).
4. Collect rules used in the DAG (dry run, nothing is executed, nothing is deleted):

   ```bash
   snakemake <same flags> <targets> --forceall -n --cores 1 2>&1 \
     | awk '/^Job stats:/{f=1;next} /^total/{f=0} f && $2 ~ /^[0-9]+$/ {print $1}' \
     | sort -u > "$TMP/used_dag.txt"
   ```

   `--forceall` is needed so that up-to-date jobs still show up. Together with `-n` it is safe.
5. Collect rules used in earlier runs, if logs exist:

   ```bash
   cat .snakemake/log/*.snakemake.log 2>/dev/null \
     | awk '/^Job stats:/{f=1;next} /^total/{f=0} f && $2 ~ /^[0-9]+$/ {print $1}' \
     | sort -u > "$TMP/used_history.txt"
   ```

   Logs only reflect runs in this working directory and may have been cleaned up.
6. Compute the unused set:

   ```bash
   sort -u "$TMP/used_dag.txt" "$TMP/used_history.txt" > "$TMP/used.txt"
   comm -23 "$TMP/defined.txt" "$TMP/used.txt" > "$TMP/unused.txt"
   ```

7. Add definition locations: for each unused rule, run `grep -rnE "^(rule|checkpoint) <name>:" <workflow dir>` and record `path:line`.
8. Write `unused_rules.txt` in the workflow root, or at the path the user names. Format:

   ```
   # Unused Snakemake rules
   # Generated: <date>
   # Workflow: <path>
   # Snakemake version: <version>
   # Invocation: <flags and targets used>
   # Sources for "used": DAG dry run [+ run history from .snakemake/log]
   # Defined: <n>  Used: <n>  Unused: <n>

   <rule_name>    <path>:<line>
   ```

   If nothing is unused, still write the file with the header and a line `none`.
9. Report in chat: counts, the path of the file, and the caveats below that apply.

## Caveats to state when relevant

- **Checkpoints**: a dry run cannot see rules downstream of an unevaluated checkpoint. Those rules can be wrongly listed as unused. Mark them as "possibly used" when a checkpoint exists, or rely on run history.
- **Config-dependent rules**: rules enabled only by some config values or sample types look unused under one config. Run with each relevant config, or merge the results from several runs.
- **Several target sets**: if the workflow has different entry targets (for example `all`, `qc_only`, `report`), run step 4 for each and take the union.
- **Modules and `use rule ... as`**: renamed rules appear under their new names. Treat the original rule as used if a derived rule is used.
- **Rules called by other tools** (for example target rules invoked by name by users or CI): list them in the report as "unused in the DAG but possibly called directly" if `--list-target-rules` shows them.
- **Parsing**: if the Job stats table format differs in the installed version, adjust the awk filter and say so.

## Do not

- Do not delete or comment out rules, and do not edit any workflow file, unless the user asks for it as a separate step.
- Do not run the workflow for real. Dry run only.
- Do not report a rule as unused without stating the sources and flags the result is based on.
