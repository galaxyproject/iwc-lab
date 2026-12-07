# Comparative Panel Inventory and Completeness QC

This workflow profiles a multi-genome comparative panel before launching expensive whole-genome alignments, combining k-mer similarity screening, annotation completeness QC, and panel bookkeeping:

- **Assembly similarity (`sourmash`)**: Sketches every assembly (`sourmash_sketch`) and computes both an `N x N` Jaccard similarity matrix and a size-robust symmetric `--max-containment` matrix (`sourmash_compare`).
- **Annotation completeness (`BUSCO` + `MultiQC`)**: Runs `BUSCO -m prot` on available annotated proteomes (which may be a subset of the assemblies) and aggregates summaries in MultiQC.
- **Alignment bookkeeping**: Builds `samtools faidx` indexes, two-column `chrom.sizes` tables (`Cut1`), and an ordered list of panel member identifiers (`collection_element_identifiers`).

## Inputs

- **Genome assemblies** (`list` of `fasta`): Panel assemblies keyed by member name.
- **Annotated proteomes** (`list` of `fasta`): Protein FASTAs (one protein per gene) for annotated members of the panel.
- **BUSCO database** (`string`): Cached BUSCO database on the target Galaxy instance that contains the chosen lineage (for example `v5` for odb10 lineages). Galaxy otherwise picks the first database it has, which may not contain the lineage.
- **BUSCO lineage** (`string`): Cached BUSCO lineage dataset name available on the target Galaxy instance (e.g. `apicomplexa_odb12`, `saccharomycetes_odb10`, `eukaryota_odb10`).

## Outputs

- **Sourmash signatures**, **Jaccard similarity matrix CSV**, **Jaccard similarity labels**, and **Max-containment similarity matrix CSV**
- **BUSCO summaries** and **BUSCO MultiQC report**
- **FASTA indexes**, **Chromosome sizes**, and **Panel member identifiers**

## Notes

- BUSCO requires a cached `busco_database` data table on the target Galaxy instance whose **BUSCO database** entry contains the chosen **BUSCO lineage**.
- Element identifiers of **Genome assemblies** name the panel members in every similarity matrix, index, and chromosome sizes table; give each assembly a short, unique name before running the workflow.
- **Annotated proteomes** are processed independently of the assemblies (nothing joins the two collections); reuse the assembly element identifiers so BUSCO results line up with panel members. Members without a proteome are absent from the BUSCO outputs.

## Fixed settings

- `sourmash sketch`: DNA signatures with scaled MinHash (`scaled=1000`), no abundance tracking, seed 42.
- `sourmash compare`: one run with default Jaccard similarity and one with `--max-containment`.
- `BUSCO`: protein mode (`-m prot`) with e-value cutoff `0.001`; only the short summary is kept.
- Chromosome sizes are columns 1 and 2 of each `.fai` index.

## Test data

The test uses two 20 kb slices of chromosome `cs10` as the genome assemblies `sampleA` (two slices) and `sampleB` (one slice), and a two-protein FASTA as the proteome of `sampleA`, with the `eukaryota_odb10` BUSCO lineage from the `v5` database.
