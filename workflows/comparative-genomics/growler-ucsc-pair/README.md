# Pairwise Whole-Genome Alignment with KegAlign and UCSC Chain/Net (Growler Pair)

This workflow aligns a pair of soft-masked genome assemblies (`Target genome FASTA` × `Query genome FASTA`) using GPU-accelerated `KegAlign` seeding, mapped `growler_lastz_lav` gapped extension, and UCSC kent `doBlastzChainNet.pl` + `doRecipBest.pl` chaining and netting steps.

It produces both **syntenic-net MAF** (recommended for closely related genomes feeding [`multiz-roast-split`](../multiz-roast-split/) / [`multiz-roast`](../multiz-roast/)) and **reciprocal-best MAF** (recommended for reference-free [`multiz-tba`](../multiz-tba/) across divergent species), alongside liftOver chains (`over.chain`), reciprocal-best chains/nets, and all-chains.

## Inputs

- **Target genome FASTA** / **Query genome FASTA** (`fasta`): Soft-masked genome assemblies (e.g. from [`genome-soft-masking`](../genome-soft-masking/)).
- **Target chromosome sizes** / **Query chromosome sizes** (`tabular`): Two-column `chrom.sizes` files (`chrom<TAB>length`).
- **LASTZ scoring matrix** (`tabular`): LASTZ scoring matrix (e.g. `HOXD70`, `HoxD55`, or clade-specific matrix).
- **axtChain linear gap table** (`tabular`): UCSC `medium.lineargap` or `loose.lineargap` gap-cost file.
- **Alignment parameters**: UCSC/LASTZ defaults for `K` (`hspthresh`), `L` (`gappedthresh`), `X` (`xdrop`), `Y` (`ydrop`), `H` (`inner`), `M` (`masking`), `T=2` (`notransition`), entropy filtering, `chain_min_score`, `batch_lines`, and `num_gpu`.

## Outputs

- **All chains** (`chain`)
- **Syntenic net** (`net`), **LiftOver chain** (`chain`), **Filtered syntenic net** (`net`), and **Syntenic net MAF** (`maf`)
- **Reciprocal-best chain** (`chain`), **Reciprocal-best net** (`net`), and **Reciprocal-best MAF** (`maf`)
- **LASTZ LAV alignments** (`lav`, one per KegAlign pair element): the raw alignment record. For whole-genome pairs it is by far the largest output, so keep it only if you need LAV downstream.

## Fixed settings

- The KegAlign seed is fixed to `12of19` (the tool default). Galaxy needs the seed's conditional case when the workflow is defined, so it cannot be a workflow input; changing the seed means editing the workflow.
- KegAlign aligns both strands and emits pair files for the mapped LASTZ step; the KegAlign `--format` setting does not affect the LAV that LASTZ writes.

## Hardware Requirement

- The `kegalign` seeding step requires a Galaxy server with a **CUDA GPU** destination. It cannot run on CPU-only servers, including default CPU-only CI runners.

## Test data

The test aligns two small soft-masked sequences with their chromosome sizes, a LASTZ scoring matrix and a UCSC linear gap table.
