# Evo2 1B fine-tuning in Galaxy

This experimental workflow preprocesses multi-record FASTA and fine-tunes a
converted [Evo2 1B](https://docs.nvidia.com/bionemo-framework/latest/main/examples/bionemo-evo2/fine-tuning-tutorial/)
checkpoint. The checkpoint is an input, so a conversion can be reused rather
than downloaded and converted for every run.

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
- **Converted Evo2 1B checkpoint:** a `tar` dataset made by the companion
  `evo2_convert` tool from pinned Hugging Face revision
  `7217626d9f843e1830a5de1f5209c046570b6856`.
- **Training steps** and **micro batch size:** the first bound is 100 steps and
  micro batch size 2 on one approximately 45 GB GPU.

The workflow preserves the indexed dataset, preprocessing manifest, trained
checkpoint, TensorBoard scalar metrics converted to a table, and resolved
training command. A validation loss alone is not a downstream biological score.

## Local development

Install the wrapper XML files locally from `tools-iwc-lab/tools/bionemo_evo2/`
in a GPU-backed Galaxy. Run `evo2_convert` once, then pass its archive to this
workflow. The Galaxy job destination must permit the BioNeMo container, NVIDIA
GPU access, large checkpoint archives, and enough disk for two unpacked
checkpoints plus outputs.
