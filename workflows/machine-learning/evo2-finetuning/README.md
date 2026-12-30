# Evo2 1B fine-tuning in Galaxy

This experimental workflow converts the pinned public [Evo2 1B](https://docs.nvidia.com/bionemo-framework/latest/main/examples/bionemo-evo2/fine-tuning-tutorial/)
checkpoint, preprocesses multi-record FASTA, fine-tunes on one GPU, then
checks that NeMo restores the trained model state in a second GPU job and runs
one training step.
The converted checkpoint is an output for reuse in later histories. The full
workflow repeats the conversion on a new run unless Galaxy reuses a matching job.

## Status

This workflow is being developed against local copies of the four
`bionemo_evo2` wrappers in `galaxyproject/tools-iwc-lab`. An earlier four-step
GPU smoke on disposable Galaxy 26.1 checked archive staging and one probe step.
Release `0.2` uses `evo2_probe` version `2.7.1+galaxy2` and has passed a
four-job S288C run on private Galaxy 26.2.rc1. An independent server-side
SHA-256 matched the trained archive in the probe's restore receipt. The
separate synthetic fixture passed 1/1 in Planemo 0.75.48.
[Runtime evidence](https://github.com/jmchilton/galaxy-field-guides/blob/main/planning/model-tuning/evo2-gpu-evidence.md) · [Workflow test](https://github.com/jmchilton/galaxy-field-guides/blob/main/planning/model-tuning/evo2-workflow-test.md)

Dockstore publication remains disabled. Reader-facing Galaxy verification and
Tool Shed publication are pending. Local tool IDs will need Tool Shed revisions
after the wrappers are published.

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
training command, and reuse-probe metrics, command and restore evidence. The
restore evidence identifies the input archive by SHA-256. A downstream
biological comparison requires a separate evaluation.
The first two-step trained archive was about 15.5 GB with optimizer state;
budget storage for Galaxy job files and test-harness downloads.

## Local development

Install the wrapper XML files locally from `tools-iwc-lab/tools/bionemo_evo2/`
in a GPU-backed Galaxy. The Galaxy job destination must permit the BioNeMo container, NVIDIA
GPU access, large checkpoint archives, and enough disk for two unpacked
checkpoints plus outputs.
