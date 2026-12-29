# Evo2 1B fine-tuning in Galaxy

This experimental workflow converts the pinned public [Evo2 1B](https://docs.nvidia.com/bionemo-framework/latest/main/examples/bionemo-evo2/fine-tuning-tutorial/)
checkpoint, preprocesses multi-record FASTA, fine-tunes on one GPU, then
reopens the trained checkpoint in a second GPU job for one update.
The converted checkpoint is an output for reuse in later histories. The full
workflow repeats the conversion on a new run unless Galaxy reuses a matching job.

## Status

This workflow is being developed against local copies of the four
`bionemo_evo2` wrappers in `galaxyproject/tools-iwc-lab`. A four-step GPU
smoke test passed on disposable Galaxy 26.1: four green jobs and one
Planemo test success with zero failures, errors, or skips. This does not establish
biological accuracy. Dockstore publication remains disabled until a
reader-facing GPU server and biological evaluation have been checked.
Local tool IDs will need Tool Shed revisions after the wrappers
are published.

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
checkpoint, TensorBoard scalar metrics converted to a table, resolved
training command, and reuse-probe metrics and command. A validation loss
alone is not a downstream biological score.
The first two-step trained archive was about 15.5 GB with optimizer state;
budget storage for Galaxy job files and test-harness downloads.

## Local development

Install the wrapper XML files locally from `tools-iwc-lab/tools/bionemo_evo2/`
in a GPU-backed Galaxy. The Galaxy job destination must permit the BioNeMo container, NVIDIA
GPU access, large checkpoint archives, and enough disk for two unpacked
checkpoints plus outputs.
