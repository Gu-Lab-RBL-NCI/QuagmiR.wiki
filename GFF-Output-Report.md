_In an effort to integrate QuagmiR outputs with the guidelines provided by the [miRTop community](https://github.com/miRTop), we have incorporated in the reports an output in the [mirGFF3](https://github.com/miRTop/mirGFF3/blob/master/definition.md) format._

## Columns

* Column 1: seqID: precursor name
* Column 2: source: databases used (miRBase21, miRBase22)
* Column 3: type: `ref_miRNA, isomiR`(SO:0002166 ref_miRNA and SO:0002167 isomiR)
* Column 4: start genomic position as indicated by QuagmiR (reference genome: GRCh38/hg38) 
* Column 5: end genomic position as indicated by QuagmiR (reference genome: GRCh38/hg38) 
* Column 6: Distance score calculated by QuagmiR based on Levenshtein edit distance.
* Column 7: strand: In the case of mapping against precursor should be always `+`.
* Column 8: phase: Currently not relevant. This can be: `.`
* Column 9: attributes: