```
Input options:
  --matrix MATRIX       KO matrix. REQUIRED.
  --transcriptome TRANSCRIPTOME
                        Transcriptome KO matrix.
  --metabolome METABOLOME
                        Metabolome CID matrix.
  --metadata METADATA   Metadata file with two columns, the first with the genome name, the second with the groupings to compare.

Output options:
  --output OUTPUT       Output directory
  --force               Overwrite previous run

Query options:
  --queries QUERIES     A file containing the KEGG ids of the compounds from which to start in the metabolic network
  --depth DEPTH         Number of steps to take into the metabolic network
```