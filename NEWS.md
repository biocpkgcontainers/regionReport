# regionReport 1.49.2

SIGNIFICANT USER-VISIBLE CHANGES

* `regionReport` now uses `cli` and `rlang` for its error, warning, and other
messages, following the tidyverse style, as done in `biocthis` for
<https://github.com/lcolladotor/biocthis/issues/47>. Errors from
`DESeq2Report()` now list the `intgroup` variables that are not in
`colData(dds)`.

