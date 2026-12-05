# ambient-rna-benchmark

This repo contains a benchmark plan for ambient RNA removal methods, covering three dataset types, each with its own `demultiplexing` module:

- **mixed-species
- **HTO-hashed** 
- **Flex (probe-based)**
- non-multiplexed datasets

## stages

### `data_download` stage

Three modules, one per dataset type, each deciding `pool_id` values at runtime via `foreach: pool_id` on the shared `rawdata_h5ad` output (`path: "{pool_id}/raw.h5ad"`):

- `d_mixed_species` (`hgmm_10x`) — downloads 4 HGMM pools. Adds `rowData$species` (from the `GRCh*_`/`GRCm*_`genome prefix on each gene name)
- `d_hto` (`human_pbmcs_hto_10x`) — downloads the TotalSeq-hashed PBMC pool, parses the cellranger-multi config CSV into a `sample_id, hto_id` lookup, and attaches it to an `sce` object as `metadata(sce)$pool_lookup`.
- `d_flex`(`mouse_cell_lines_flex_10x`) — downloads the Flex mouse cell-line pool. Each column in the raw matrix is `{16bp GEM barcode}{8bp probe barcode}`; probe barcode is mapped to `probe_id` using 10x's fixed probe barcodes lookup file; parses the cellranger-multi config CSV into a `sample_id, probe_id` lookup, and attaches it to an `sce` object as `metadata(sce)$pool_lookup`.
- `d_not_multiplexed` (`pineda_2024`) - dowloads the Pineda et al. brain dataset from Zenodo (remapped raw CellRanger outputs), adds metadata from SRA.
- `d_mixed_genotype` (`janssen_kidney_2023`) — downloads the 5 mouse-kidney pools of Janssen et al. 2023 (3 inbred strains, BL6/SvImJ/CAST, per 10x channel) from Zenodo record 20030125: the raw CellRanger matrix plus the authors' cellsnp-lite and vireo outputs (no remapping). Counts go to `X`; cellsnp-lite `AD`/`DP`/`OTH` (genotyped barcodes × SNPs, sparse, with their `barcodes`) to `uns['genotype']` (not `obsm`: anndataR densifies obsm when R modules read the h5ad), `obs['genotyped']` marks those barcodes; one row per SNP column with strain genotypes `gt_<strain>`, `alt_frac_all` (pseudobulk over genotyped barcodes) and `dp_total` to `uns['snp_info']`; the authors' vireo labels to `obs['strain_published']`.

`properties_info` (`batch_var`/`sample_var`/`labels_var`/`tenx_assay`) is a single output shared across all pools of a dataset.

### `cell_calling` stage

One module, `emptydrops`, runs `EmptyDrops` per pool and writes a TSV with all barcode called as cells. Exception if Flex data - `emptyDrops` runs separately for each `probe_id` in a pool.

### `demultiplexing` stage

Contains 4 modules, one for each data type/module in the `data_download` stage:

- `dm_mixed_species` — cellranger's own barnyard algorithm: the Nth percentile of same-species-dominant counts sets a per-species threshold; a barcode clearing
  *both* the human and mouse thresholds is a multiplet. Output columns: `pool_id, cell_id, species, sample_id, multiplet` (`sample_id` is `"{pool_id}_{species}"`, `NA` for multiplets).
- `dm_hto` — Seurat's standard `HTODemux` workflow. Output columns: `pool_id, cell_id, hto_id, class, multiplet, sample_id` (`sample_id` is `NA` for both Doublet and Negative).
- `dm_flex` — `probe_id` (already in `colData`) is joined with `pool_lookup` so thet every probe is assigned to the original `sample_id`; if the same GEM was called as a cell for more than one `probe_id`, every `cell_id` sharing GEM barcode is flagged as a multiplet.
- `no_demux` - creates an output TSV where `sample_id` and `pool_id` columns are identical.
- `dm_mixed_genotype` — vireo (vireoSNP) on the AD/DP (`uns['genotype']`) of the called cells. `genotype_mode: known` (default) fixes the donor genotypes to the strain genotypes from `uns['snp_info']`, like the authors' `vireo -d vireo_ref.vcf`; `blind` lets vireo learn them and names donors after the closest strain. Output columns: `pool_id, cell_id, strain, class, sample_id, multiplet, prob_max, prob_doublet, n_vars, strain_published`.

### `cleaning` stage

Two modules, both in `ambient-r`:
- `decontx` — runs DecontX, either in default mode or using the raw matrix as background(`use_background: true|false`), on the called cells.
- `no_cleaning` — subsets the raw counts to the called-cell barcodes with no correction applied.

At the moment `run_decontx.R` does two extra dataset-specific transforms to the raw matrix:

- **Ortholog merging**: finds human-mouse orthologs using the `babelgene` package and sums ortholog counts (the matrix only contains merged features, species-specific features are removed).
- **GEM merging**: collapses the raw matrix with GEM × `probe_id` pseudo-cells down to one column per physical GEM barcode before.

`no_cleaning` does neither of these at the moment so the output isn't directly comparable in shape to `decontx`'s output.

### `AMBIENT_M` stage

`ambient_metrics` ([ambient-metrics](https://github.com/omni-scrna/ambient-metrics)) compares every ambient-removal output with the raw counts of the same cells: count inflation for all datasets, cross-species metrics for barnyard pools, and for mixed-genotype pools a per-cell background fraction fit from foreign-allele reads at homozygous SNPs (Janssen et al. 2023) against each method's removed fraction (Kendall τ, RMSLE).

### `concatenate_dataset` stage

An `over: pool_id` stage that collects every pool's `filtered_h5ad` and `demultiplexed_tsv` for one dataset.

### `doublets` stage

Runs after `concatenate_dataset`, on the whole merged dataset at once (not per pool). A single `scDblFinder()` call uses its own `samples = "pool_id"` argument so doublets are searched for independently within each pool.




## Running

```bash
ob validate plan benchmark_conda.yaml
ob run benchmark_conda.yaml --dry                                    # generate the Snakefile only
ob run benchmark_conda.yaml --cores 8                                # locally
ob run benchmark_conda.yaml --filter filters/mixed_genotype.yaml     # only the mixed-genotype slice
```

`DOUBLET/scdblfinder` is pinned to `main`, so `ob run` currently also needs `--unpinned`.

### On Euler (Slurm)

Everything after `--` goes to snakemake, so the Slurm settings live in a snakemake profile (`profiles/euler/config.yaml`): every rule becomes one `sbatch` job.

```bash
# once: an env with omnibenchmark + the Slurm executor plugin
# (pinned: jobstep >= 0.6 drops the job's memory request from the inner srun,
#  so every step runs with Euler's small default memory and gets OOM-killed)
pip install omnibenchmark "snakemake-executor-plugin-slurm==2.5.4" "snakemake-executor-plugin-slurm-jobstep==0.4.0"
module load eth_proxy                # compute nodes need the proxy for downloads

cd $SCRATCH/ambient-plan            # outputs and conda envs are large; not $HOME
tmux new -s ambient                  # note the login node (hostname) to reattach later
ob run benchmark_conda.yaml --unpinned --filter filters/mixed_genotype.yaml -- --profile profiles/euler
# detach: Ctrl-b d · reattach: ssh to the same login node, then tmux attach -t ambient
```

Raise `mem_mb_per_cpu` / `runtime` in the profile if jobs get killed (`sacct -j <id> --format=JobID,State,MaxRSS,Elapsed`).
