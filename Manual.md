### 1. QuagmiR motif file
The `motif-consensus.fa` file will have the following structure:
  ```
  >miRNA_name miRNA_motif
  miRNA_consensus_sequence

  >hsa-miR-21-5p       TTATCAGACTGAT
  TAGCTTATCAGACTGATGTTGA
  ```
where `miRNA_motif` will be the unique n-mer sequence that characterizes the uniquely the miRNA, and `miRNA_consensus_sequence` the canonical sequence of the miRNA we are comparing all isomiRs it to.

In order to increase the sensitivity to RNA editing events that may happen in the miRNA, the `miRNA_motif` allow the usage of [ambiguous nucleotides](https://genomevolution.org/wiki/index.php/Ambiguous_nucleotide).

|Code|Bases|
| -------------  |:-------------:| 
| R  | A or G |
| Y  | C or T |
| S  | G or C |
| W  | A or T |
| K | G or T |	
| M | A or C |	
| B | C or G or T |
| D | A or G or T |
| H | A or C or T |
| V | A or C or G |
| N | any base |	
	
### 2. QuagmiR configuration