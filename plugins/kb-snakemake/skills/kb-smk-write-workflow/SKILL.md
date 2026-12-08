---
name: kb-smk-write-workflow
description: Write or extend Snakemake workflows: layout, rules, wildcards, config, envs, resources, Slurm profile. Use when creating a new pipeline or adding rules.
---

# Writing Snakemake workflows

## Before writing

1. Check the version: `snakemake --version`. Syntax and CLI differ between 7, 8 and 9 (cluster execution, conda flags). Match the installed version.
2. Clarify: input data, sample sheet format, tools needed, expected outputs, where it runs (laptop, Slurm cluster).
3. If extending an existing workflow, read its Snakefile, `rules/*.smk`, config and profile first. Follow its naming and layout instead of imposing a new one.

## Layout (Snakemake standard)

```
config/config.yaml
config/samples.tsv
workflow/Snakefile
workflow/rules/*.smk
workflow/envs/*.yaml
workflow/scripts/
workflow/schemas/
workflow/profiles/default/config.yaml
results/   logs/   benchmarks/   resources/
```

## Snakefile skeleton

```python
from snakemake.utils import min_version, validate
import pandas as pd

min_version("8.0")

configfile: "config/config.yaml"
validate(config, "schemas/config.schema.yaml")

samples = pd.read_csv(config["samples"], sep="\t", dtype=str).set_index("sample", drop=False)
validate(samples, "schemas/samples.schema.yaml")

wildcard_constraints:
    sample="|".join(samples.index),

include: "rules/common.smk"
include: "rules/align.smk"

rule all:
    input:
        expand("results/aligned/{sample}.bam", sample=samples.index),
```

The first rule is the default target. Keep it as `rule all` and list only final outputs.

## Rule template

```python
rule align:
    input:
        reads=get_fastq,                 # input function, see common.smk
        ref=config["ref"],
    output:
        bam="results/aligned/{sample}.bam",
    log:
        "logs/align/{sample}.log",
    benchmark:
        "benchmarks/align/{sample}.tsv"
    threads: 8
    resources:
        mem_mb=16000,
        runtime=120,                     # minutes
    conda:
        "../envs/align.yaml"             # path is relative to this .smk file
    shell:
        "(bwa-mem2 mem -t {threads} {input.ref} {input.reads} "
        "| samtools sort -@ {threads} -o {output.bam} -) 2> {log}"
```

Every rule gets: named inputs and outputs, `log`, `threads`, `resources` (`mem_mb`, `runtime`), and an environment (`conda:` or `container:`). Add `benchmark:` for rules whose cost matters.

## Rules of thumb

- Wildcards: every output path of a rule must contain the same wildcards. Input may only use wildcards that appear in the output.
- Sample-dependent inputs: use an input function (`def get_fastq(wc): ...`), not string tricks.
- `expand()` is for aggregation targets. Escape wildcards that should stay wildcards: `expand("{{sample}}_{read}.fq", read=[1, 2])`.
- Prefer `shell:` for command-line tools. Use `script:` (Python/R in `workflow/scripts/`) once logic exceeds a few lines. Use `run:` rarely; it runs in the main process without a conda env.
- Redirect tool stderr/stdout to `{log}`.
- Intermediates: `temp("...")`. Expensive final results: `protected("...")`.
- Output count unknown before a step runs: use a `checkpoint`.
- Trivial rules (symlink, copy, aggregate): `localrules: all, make_report`.
- No absolute paths or sample names in rules. Put them in config.
- Pin tool versions in `envs/*.yaml`. Specify channels explicitly.
- Prefer an existing wrapper from the snakemake-wrappers repository over reinventing a common tool call; pin the wrapper version.
- Avoid heavy computation at parse time (top-level Python in the Snakefile runs on every invocation, including dry-runs).

## Running on Slurm (Snakemake 8+)

Needs the plugin `snakemake-executor-plugin-slurm`. Example `workflow/profiles/default/config.yaml` (replace the placeholders):

```yaml
executor: slurm
jobs: 50
software-deployment-method: conda
latency-wait: 60
rerun-incomplete: true
printshellcmds: true
default-resources:
  slurm_partition: "<partition>"
  slurm_account: "<account>"
  mem_mb: 4000
  runtime: 60
```

Run: `snakemake --workflow-profile workflow/profiles/default`. On Snakemake 7 the equivalents are `--use-conda` and `--slurm` or `--cluster`; `--cluster` was removed in 8.

## Verify before reporting done

```
snakemake -n -p                      # dry run, prints shell commands
snakemake --lint
snakefmt workflow/                   # if installed
snakemake --dag | dot -Tsvg > dag.svg
snakemake --cores 2 --software-deployment-method conda <small target>
```

State clearly which of these were run and which were not. Never claim a workflow works if only the dry run passed.
