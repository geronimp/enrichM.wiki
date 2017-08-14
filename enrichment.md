```
Output options:
  --output OUTPUT       Output directory
  --force               Overwrite previous run

Input options:
  --enrichm_annotations ENRICHM_ANNOTATIONS
                        Input annotations file from enrichm.
  --annotation_matrix ANNOTATION_MATRIX
                        Input annotation matrix (PFAM, Tigrfam, etc).
  --metadata METADATA   Metadata file with two columns, the first with the genome name, the second with the groupings to compare.
  --taxonomy TAXONOMY   Taxonomy of genomes

Runtime options:
  --modules MODULES     Modules to limit analysis to.
  --abundances ABUNDANCES
                        Genome abundance matrix.
  --no_ivi              Do not conduct individual vs individual tests (Fisher).
  --no_gvg              Do not conduct group vs group tests (T-test).
  --no_ivg              Do not conduct individual vs group tests (Z score).
  --cutoff CUTOFF       Only output results with a p-value below a this cutoff.
  --threshold THRESHOLD
                        The threshold to control for in false discovery rate of familywise error rate.
  --multi_test_correction MULTI_TEST_CORRECTION
                        The form of mutiple test correction to use. Uses the statsmodel module and consequently has all of its options.
```