---
name: genefam-pipeline
description: Use when working in the GeneFam-Pipeline repository — running, extending, or debugging its Nextflow gene family workflow, the `genefam` CLI, or its YAML config / species-bank / TSV/FASTA/GFF interfaces (HMMER/DIAMOND identification, phylogeny, JCVI/MCScanX synteny, Ka/Ks, promoter FIMO, PPI, WGD stages).
---

# GeneFam-Pipeline

## Overview

GeneFam-Pipeline is a reusable, Nextflow (DSL2) workflow for genome-wide,
multi-species gene family analysis. A shared **species bank** holds many species;
each run selects a subset via YAML and flows through 14 numbered stages
(`01_preprocess` … `14_report`) with stable **TSV / FASTA / GFF** interfaces
between steps. Every stage is also exposed as a Python module and a `genefam`
subcommand.

Core principle: **YAML picks the species and the modules; the pipeline is a chain
of numbered stages with typed file interfaces.** Do not hardcode species, paths,
or tool locations — read them from the project YAML and the runtime conventions
below.

This skill is agent-agnostic: instructions are plain shell/file actions, not tied
to any one assistant.

## Runtime Conventions (do not deviate)

- Shared conda environment name: **`GeneFamilyFlow`**.
- R execution uses **`/usr/local/bin/R`** (and `/usr/local/bin/Rscript`) — never
  the shell-default `R`/`Rscript`.
- MCScanX / DIAMOND / HMMER / MAFFT / IQ-TREE / MEME / kakscalculator2 live inside
  `GeneFamilyFlow`. JCVI is pip-installed on macOS arm64; it is in the Linux/conda
  file for containers.

## Setup (once per checkout)

```bash
conda env create -f envs/GeneFamilyFlow.conda.yaml   # or ...linux-64.conda.yaml
conda activate GeneFamilyFlow
pip install jcvi                                      # macOS arm64; needs LAST tools (lastdb/lastal)
pip install -e .                                      # exposes `genefam`, makes genefam.* importable
genefam doctor --outdir results/doctor               # check tools + R packages -> results/doctor/doctor.md
```

`pip install -e .` is also what lets `pytest` run without a `PYTHONPATH` prefix.
Full detail: `docs/runtime_environment.md`.

## Input Model

Default input is a species bank, one folder per species; the folder name is the
species ID:

```text
data/species_bank/<Species_name>/<Species_name>.{pep,cds,genome}.fa + .gff3
```

A run analyzes all species, a manual `species.include` list, or a named group from
`configs/species_groups.yaml`. The gene family is defined by HMM profiles plus
optional domain annotations. The bundled `data/species_bank/` holds 11 demo species
(Arabidopsis_thaliana, Brassica_rapa, Oryza_sativa, Zea_mays, … — **no
Capsella_rubella**); a config that lists species absent from the bank drops or fails
them, so populate the bank first.

## Two Config Schemas (do not mix them)

There are **two distinct, incompatible YAML schemas** — pick by run mode:

| Run mode | Config | `modules.*` keys | HMM key |
|----------|--------|------------------|---------|
| **Nextflow** (`workflows/main.nf`) | `configs/*.yaml` — `configs/real_3species.template.yaml` (real, bring-your-own-data) or `configs/example.config.yaml` (**mock smoke test only**) | `feature_summary, promoter, promoter_cis, synteny, kaks, duplication_retention, ppi` | `gene_family.hmm_profiles[].id/path` |
| **`genefam` CLI** | a project `project.yaml` from `genefam create-project` | `preprocess, hmm, blastp, identification, genefamily_info, jcvi, mcscanx, wgd_event` | `hmm.hmm_dir` |

`workflows/main.nf` requires a **Nextflow-schema** config and errors with
`--config configs/example.config.yaml` if missing; passing a CLI `project.yaml`
there means its heavy modules silently never trigger. Conversely the `genefam`
subcommands read the **CLI-schema** `project.yaml`. `configs/real_3species.template.yaml`
is a Nextflow-schema, bring-your-own-data template (fill the bank with its species,
supply `data/hmm_profiles/PF00657.hmm` and `data/domain_annotations/all.domains.txt`).

## Two Ways to Run

**Per-step, via the `genefam` CLI** (uses the CLI-schema `project.yaml`):

```bash
genefam create-project MyFamily_2026 --outdir projects
# create-project scaffolds from projects/template_project with an EMPTY
# species.include and an empty config/hmm_profiles/ — edit project.yaml to add
# species, and drop the family HMM into the project's config/hmm_profiles/ before
# running any stage, or nothing will be identified.
genefam preprocess --raw-root data/species_bank \
  --outdir projects/MyFamily_2026/results/01_preprocess
genefam hmm     --config projects/MyFamily_2026/project.yaml
# … stages 02–14 …
genefam report  --config projects/MyFamily_2026/project.yaml
genefam validate --project projects/MyFamily_2026
```

Flags are **not** uniform (`preprocess` uses `--raw-root`/`--outdir` and ignores
the YAML; most 02–14 use `--config`; `validate` uses `--project`) — see
`reference/stages.md` and always confirm with `genefam <cmd> --help`.

**End-to-end, via Nextflow** (uses a Nextflow-schema `configs/*.yaml`, NOT the CLI
`project.yaml`). The `activated` profile assumes the env is created and its bin is
on PATH:

```bash
conda activate GeneFamilyFlow
cp configs/real_3species.template.yaml configs/my_run.yaml   # then edit species/paths
PATH="$CONDA_PREFIX/bin:$PATH" nextflow run workflows/main.nf \
  -c workflows/nextflow.config -profile activated \
  --config configs/my_run.yaml
```

**Do not run `configs/example.config.yaml` on real data** — it sets
`dev.mock_external_tools: true` and points at `tests/fixtures/`, so it exercises
the wiring with fake tools/evidence (a smoke test, not a real analysis). Copy
`configs/real_3species.template.yaml` (`mock_external_tools: false`) for real runs.

Profiles (`workflows/nextflow.config`): `local` (conda-managed), `activated`
(tools already on PATH), `docker`, `apptainer` — see `docs/runtime_environment.md`
for the container routes. When first bringing up a run, keep heavy modules
(`promoter_cis`, `ppi`, `synteny`, `kaks`, `duplication_retention`) off until the
identification chain (01–06) is correct.

## Stage / Command Quick Reference

14 numbered stages (`01_preprocess` … `14_report`) plus `doctor`, `create-project`,
and `validate`. Each stage is a `genefam` subcommand and an importable module.

**Full stage → command → module → purpose table, and the non-uniform flag
conventions: see `reference/stages.md`.**

`genefam --help` lists commands; `genefam <cmd> --help` shows per-step flags.

## Interfaces & Conventions

- Between stages, pass **TSV** tables, **FASTA** sequences, and **GFF3** — do not
  invent new formats; extend the existing tables.
- Chromosome-like IDs are **natural-sorted** (`Chr1, Chr2, Chr10`) via
  `bin/genefam/natural_sort.py`; full-genome audit rows keep FASTA order.
- Large genome/GFF files default to symlink mode; cleaned protein/CDS are written.
- Reuse plotting logic from `Reference/` but as parameterized `scripts/*.R`; do not
  edit `Reference/` scripts.

## Scientific Cautions

- Named WGD events (**gamma, beta, alpha, theta**) are only asserted with an
  event map or literature-backed config (`configs/wgd_events.*.yaml`); otherwise
  report **anonymous WGD layers** inferred from Ks peaks and syntenic blocks.
- Keep gene **duplication-type** classification separate from historical WGD
  **event naming**.
- Record assumptions about species naming, gene-ID cleaning, and file-pattern
  matching.

## Validate & Test

```bash
pytest                                   # full suite (config sets pythonpath=bin)
bash scripts/run_local_acceptance.sh     # release + audit + delivery closure
```

Result validation report:
`projects/<Project>/results/project_validation/report/project_result_validation.md`.

## Key Files

- `CLAUDE.md`, `AGENT.md` — project rules; `HISTORY.md` — required dev diary.
- `docs/quickstart.md`, `docs/input_contract.md`, `docs/module_usage.zh-CN.md`,
  `docs/runtime_environment.md`, `docs/release_audit.md`.
- `configs/` — example, real-3-species template, species groups, WGD events.
- `workflows/main.nf`, `workflows/modules/*.nf`, `workflows/nextflow.config`.

## Common Mistakes

- **Feeding a CLI `project.yaml` to Nextflow** (or a `configs/*.yaml` to the CLI) —
  the two schemas use different `modules.*` keys; heavy modules silently never run.
- Running `configs/example.config.yaml` on real data — it is a **mock smoke test**
  (`dev.mock_external_tools: true`, inputs under `tests/fixtures/`); copy
  `configs/real_3species.template.yaml` for real runs.
- Listing species in the config that are absent from `data/species_bank/`.
- Skipping `conda env create` / `conda activate GeneFamilyFlow` before an
  `activated`-profile Nextflow run (tools not on PATH).
- Using shell `R`/`Rscript` instead of `/usr/local/bin/R`.
- Running `pytest` or the CLI without `pip install -e .` → `No module named 'genefam'`.
- Assuming `preprocess` reads the YAML — it needs explicit `--raw-root`/`--outdir`.
- Enabling all heavy modules before the 01–06 identification chain is verified.
- Presenting named WGD events as auto-detected without an event map.
- Editing `Reference/` scripts instead of adapting them into `scripts/`.
