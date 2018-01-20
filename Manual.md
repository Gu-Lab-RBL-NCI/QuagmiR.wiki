### 1. QuagmiR motif file
The `motif-consensus.fa` file will have the following structure:
  ```
  >miRNA_name miRNA_motif
  miRNA_consensus_sequence

  >hsa-miR-21-5p       TTATCAGACTGAT
  TAGCTTATCAGACTGATGTTGA
  ```
where `miRNA_motif` will be the unique n-mer sequence that characterizes the uniquely the miRNA, and `miRNA_consensus_sequence` the canonical sequence of the miRNA we are comparing all isomiRs it to. 

### 2. QuagmiR configuration