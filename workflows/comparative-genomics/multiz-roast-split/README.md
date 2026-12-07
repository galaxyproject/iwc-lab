# Pairwise MAF Split and Regroup for Multiz Roast

This workflow is Part 1 of the three-stage multiple alignment and UCSC `bigMaf` hub track pipeline (`multiz-roast-split` → [`multiz-roast`](../multiz-roast/) → [`multiz-roast-track`](../multiz-roast-track/)).

For each species' pairwise MAF alignment, it prefixes target and query rows with species names (`maf_name_rows`), splits the MAF along a reference BED cut list (`ucsc_mafsplit_bed`), and transposes the resulting `species:piece` collection into `piece:species` via Galaxy's native `__APPLY_RULES__` tool so [`multiz-roast`](../multiz-roast/) can process each genomic piece independently.

## Inputs

- **Pairwise synNet MAFs** (`list` collection of `maf`): Unprefixed pairwise MAF alignments (`axtToMaf` output), keyed by panel label.
- **Species name tables** (`list` collection of `tabular`): Parallel list collection (matching element identifiers) where each dataset contains one `label<TAB>species` row.
- **Sequence rename map** (`tabular`): Three-column TSV (`genome`, `hub_name`, `original_name`) mapping raw assembly sequence names to UCSC hub-safe names.
- **Reference chromosome sizes** (`tabular`): Reference `chrom.sizes` (`chrom<TAB>length`).
- **Cut intervals BED** (`bed`): One `chrom<TAB>pos<TAB>pos+1` cut per line defining reference chromosome piece boundaries.
- **Reference species name** (`string`): Reference species prefix for row 1 of every MAF block.

## Outputs

- **Regrouped MAF pieces** (`list:list` collection of `maf`, `piece:species`): Durable partitioned pairwise MAFs ready for [`multiz-roast`](../multiz-roast/).

Each outer element is a genomic piece named by UCSC `mafSplit` (for example `NC_044376.1.00`); reference sequences without a cut are bundled into the `small.00` piece. Each inner element is one pairwise alignment, keyed by the element identifier of the input MAF.

## Fixed settings

- The MAF row-naming step runs in `forward` mode: row 1 of each block is prefixed with `<reference>.<sequence>` and row 2 with `<species>.<hub sequence>`, by row position.
- The `species:piece` to `piece:species` transposition uses Galaxy's built-in Apply rules tool and cannot be configured.

## Input requirements

- **Pairwise synNet MAFs** and **Species name tables** must carry the same element identifiers, because the row-naming step maps over both collections in parallel.

## Test data

The test takes two small pairwise MAFs (`FL02` and `79X` against the `cs10` reference), names their rows, splits them at a single cut on `NC_044376.1`, and checks that the `NC_044376.1.00` piece contains correctly prefixed `cs10` and `FL02` rows.
