# One-to-Many Whole-Genome Alignment Panel with KegAlign and UCSC Chain/Net (Growler Panel)

This workflow aligns a single soft-masked reference genome (`Target genome FASTA`) against a list collection of soft-masked query genomes (`Query genome FASTAs`) in one flat Galaxy workflow, emitting per-query collections of chains, nets, syntenic-net MAFs (ready for [`multiz-roast-split`](../multiz-roast-split/) → [`multiz-roast`](../multiz-roast/) → [`multiz-roast-track`](../multiz-roast-track/)), and reciprocal-best MAFs.

Seeding and gap-free extension run on the GPU with KegAlign; gapped extension runs with LASTZ over each KegAlign pair file. Everything after that follows the UCSC kent `doBlastzChainNet.pl` (chain, net, syntenic net, liftOver chain, syntenic-net MAF) and `doRecipBest.pl` (reciprocal-best chains, nets and MAF) scripts, wired in their order.

## Inputs

- **Target genome FASTA** (`fasta`) and **Target chromosome sizes** (`tabular`, `name<TAB>length`)
- **Query genome FASTAs** (`list` of `fasta`; the element identifier is used as the genome label) and **Query chromosome sizes** (`list` of `tabular`, matching order and identifiers)
- **LASTZ scoring matrix** (`tabular`; KegAlign and LASTZ read it as text, axtChain as tabular)
- **axtChain linear gap table** (`tabular`): UCSC `loose.lineargap` for distant genomes (chicken–human) or `medium.lineargap` for closer ones (mouse–human and closer)
- **Alignment parameters**, with UCSC/LASTZ defaults: **HSP threshold (K)**, **Gapped threshold (L)**, **X-drop threshold (X)**, **Y-drop threshold (Y)**, **Inner interpolation threshold (H)**, **Dynamic masking threshold (M)**, **Disallow transitions (T=2)**, **Disable entropy filtering**, **Minimum chain score**, **KegAlign segment lines per batch** and **Number of GPUs for KegAlign**.

## Outputs

Per-query `list` collections keyed by query element identifier:
- **All chains**, **Syntenic nets**, **LiftOver chains**, **Filtered syntenic nets**, **Syntenic net MAFs**
- **Reciprocal-best chains**, **Reciprocal-best nets**, **Reciprocal-best MAFs**
- **LAV alignments** (`list:list`, query then KegAlign pair element): the raw LASTZ alignment record. For whole genomes this is by far the largest output, and it is the only copy of the raw alignments.

The syntenic-net MAFs are the multiz input for close genomes; the reciprocal-best MAFs are the multiz input for more distant ones.

## Fixed settings

- The KegAlign seed is fixed at `12of19` (the tool default). It is a conditional selector, which Galaxy cannot take from a workflow input, so changing the seed means editing the workflow.
- KegAlign aligns both strands; chainNet runs with `minSpace=1`.

## Requirements and limitations

- The `kegalign` step requires a **CUDA GPU**. Run this workflow on a Galaxy server that sends KegAlign jobs to a GPU destination; it cannot run on CPU-only servers.

## Test data

The test aligns small soft-masked FASTA segments (one target, a one-element query list) with matching chromosome sizes files, a LASTZ scoring matrix and the `medium.lineargap` table, and checks that the reciprocal-best MAF is produced.

## Related resources

No tutorial or comparable IWC workflow is linked yet.
