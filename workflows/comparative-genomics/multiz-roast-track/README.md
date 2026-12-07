# Multiz Roast Pieces to UCSC bigMaf Track

This workflow is Part 3 of the three-stage multiple alignment and UCSC hub track pipeline ([`multiz-roast-split`](../multiz-roast-split/) → [`multiz-roast`](../multiz-roast/) → `multiz-roast-track`).

It regroups piece-wise [`multiz-roast`](../multiz-roast/) MAF outputs (`<sequence>.<NN>`) by reference sequence, concatenates each sequence's pieces in coordinate order (`maf_concat`), restores hub species names from roast-safe aliases (`maf_name_rows`), converts each sequence MAF to `bigMaf` text (`ucsc_maftobigmaf`), concatenates the text across sequences, and compiles a single UCSC `bigMaf` BigBed track (`ucsc_bedtobigbed`).

## Inputs

- **Roasted alignment pieces** (`list` collection of `maf`): Per-piece multiple-alignment MAFs from [`multiz-roast`](../multiz-roast/), with element identifiers matching `<sequence>.<NN>`.
- **Reference species name** (`string`): Reference species prefix in the MAF rows.
- **Species alias rename map** (`tabular`): Headered two-column TSV (`from<TAB>to`) translating roast-safe species aliases back to hub display names.
- **Reference chromosome sizes** (`tabular`): Reference `chrom.sizes` (`chrom<TAB>length`).
- **bigMaf autoSql schema** (`txt`): UCSC `bigMaf.as` autoSql definition.

## Outputs

- **Per-sequence multiple alignments** (`list` collection of `maf`): One coordinate-ordered MAF per reference sequence.
- **UCSC bigMaf track** (`bigbed`): Whole-genome `bed3+1` `bigMaf` BigBed track ready for a UCSC assembly hub.

## Fixed settings and input requirements

- Pieces are grouped by splitting each element identifier on its last `.` followed by digits (`^(.*)\.([0-9]+)$`), so every element identifier must end in `.<digits>`.
- Species names are restored with `maf_name_rows` in species mode; the rename map must start with a `from<TAB>to` header row.
- The BigBed is built with `bedToBigBed -type=bed3+1` and tab-separated input, as the UCSC `bigMaf` format requires. Every sequence present in the alignments must be listed in the reference chromosome sizes.

## Test data

The test uses two [`multiz-roast`](../multiz-roast/) pieces of human `chr21` (`chr21.00`, `chr21.01`) with `hg38` as the reference species, a one-line `hg38` chromosome sizes file for `chr21`, a one-entry species rename map, and a bigMaf autoSql schema.
