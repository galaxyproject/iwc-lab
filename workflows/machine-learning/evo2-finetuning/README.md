# Evo2 1B fine-tuning in Galaxy

This experimental workflow converts the pinned public [Evo2 1B](https://docs.nvidia.com/bionemo-framework/latest/main/examples/bionemo-evo2/fine-tuning-tutorial/)
checkpoint, preprocesses multi-record FASTA, and fine-tunes on one GPU.
The converted checkpoint is an output for reuse in later histories. The full
workflow repeats the conversion on a new run unless Galaxy reuses a matching job.

## Status

This workflow is being developed against local copies of the three
`bionemo_evo2` wrappers in `galaxyproject/tools-iwc-lab`. Its GPU path has not
yet passed a Galaxy invocation, and no biological accuracy claim is made.
Do not enable Dockstore publication until a GPU-backed Galaxy run and the
workflow test have passed. Local tool IDs will need Tool Shed revisions after
the wrappers are published.

## Inputs and outputs

- **Genome FASTA:** at least three records. BioNeMo splits records into
  training, validation, and test; highly related records can leak across splits.
- **Pinned Evo2 1B checkpoint:** the workflow's `evo2_convert` step downloads
  revision `7217626d9f843e1830a5de1f5209c046570b6856` and checks its
  SHA-256 before conversion.
- **Training steps** and **micro batch size:** the first bound is 100 steps and
  micro batch size 2 on one approximately 45 GB GPU.

The workflow preserves the converted starting checkpoint and its manifest,
the indexed dataset, preprocessing manifest, trained
checkpoint, TensorBoard scalar metrics converted to a table, and resolved
training command. A validation loss alone is not a downstream biological score.

## Local development

Install the wrapper XML files locally from `tools-iwc-lab/tools/bionemo_evo2/`
in a GPU-backed Galaxy. The Galaxy job destination must permit the BioNeMo container, NVIDIA
GPU access, large checkpoint archives, and enough disk for two unpacked
checkpoints plus outputs.
