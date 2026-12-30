# Changelog

## [0.2] - 2026-12-29

- Use `evo2_probe` version `2.7.1+galaxy2` to observe model-state restoration.
- Add the restore receipt and check it in the workflow fixture. The probe
  keeps the restore callback active and suppresses checkpoint saves.

## [0.1] - 2026-12-29

- Initial local workflow draft for pinned Evo2 1B conversion, FASTA
  preprocessing, GPU fine-tuning, and a one-step trained-checkpoint reuse
  probe.
