# Stage / Command Reference

The pipeline is 14 numbered stages (`01_preprocess` … `14_report`) plus a few
utility commands. Each stage is a `genefam` subcommand AND an importable Python
module; every module is also runnable directly as `python bin/genefam/<module>.py`.

`genefam --help` lists commands; `genefam <cmd> --help` shows per-step flags
(flags are **not** uniform — always confirm with `--help`).

| Stage | Command | Module | Purpose |
|-------|---------|--------|---------|
| — | `doctor` | `genefam.doctor` | check CLI tools and R packages |
| — | `create-project` | `genefam.create_project` | scaffold a project from the template |
| 01 | `preprocess` | `genefam.build_species_clean_bank` | clean species bank, species metadata |
| 02 | `hmm` | `genefam.run_hmm_module` | HMM-profile candidate screening |
| 03 | `blastp` | `genefam.run_blastp_module` | seed peptides + BLASTP/DIAMOND evidence |
| 04 | `identify` | `genefam.run_identification_module` | merge HMM/BLASTP → final members |
| 05 | `info` | `genefam.run_genefamily_info_module` | gene locations, protein properties |
| 06 | `tree` | `genefam.run_phylogeny_module` | align + build phylogeny |
| 07 | `features` | `genefam.run_domain_motif_genestructure_module` | domain / motif / gene structure |
| 08 | `jcvi` | `genefam.run_jcvi_module` | inter-species synteny, karyotype |
| 09 | `mcscanx` | `genefam.run_mcscanx_module` | intra-species MCScanX + circlize |
| 10 | `kaks` | `genefam.run_kaks_module` | Ka/Ks analysis |
| 11 | `promoter` | `genefam.run_promoter_module` | promoter extraction + FIMO motif scan |
| 12 | `ppi` | `genefam.run_ppi_module` | AraNet PPI transfer + ggNetView |
| 13 | `wgd` | `genefam.run_wgd_event_module` | WGD-layer / event interpretation |
| 14 | `report` | `genefam.run_full_bioinformatics_report` | final report |
| — | `validate` | `genefam.validate_project_results` | validate project results |

## Flag conventions (non-uniform — the common trip-ups)

- `preprocess` takes `--raw-root` / `--outdir` and does **NOT** read the YAML;
  keep `--raw-root` in sync with the config's `input.root`.
- Most stages 02–14 take `--config` (a CLI-schema `project.yaml`).
- `validate` takes `--project`.
