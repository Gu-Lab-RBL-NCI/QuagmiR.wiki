_In an effort to integrate QuagmiR outputs with the guidelines provided by the [miRTop community](https://github.com/miRTop), we have incorporated in the reports an output in the [mirGFF3](https://github.com/miRTop/mirGFF3/blob/master/definition.md) format._

## Columns

* Column 1: seqID: precursor name

* Column 2: source: databases used (miRBase21, miRBase22)

* Column 3: type: Based on [sequence ontology](http://sequenceontology.org/browser/current_svn/term/SO:0002166) guidelines `ref_miRNA, isomiR`(SO:0002166 for ref_miRNA and SO:0002167 for isomiR)

* Column 4: start position based on the precursor sequence 

* Column 5: end position based on the precursor sequence 

* Column 6: Distance score calculated by QuagmiR based on [Levenshtein edit distance](https://github.com/Gu-Lab-RBL-NCI/QuagmiR/wiki/Output-documentation-and-examples).

* Column 7: strand: In this case we are mapping against precursor sequence therefore we leave it always as `+`.
* Column 8: phase: Currently not relevant. This can be: `.`
* Column 9: attributes:
end genomic position as indicated by QuagmiR (reference genome: GRCh38/hg38)