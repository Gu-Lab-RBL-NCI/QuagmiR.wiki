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

To use them, we have to specify in `config.yaml` file the option `ambiguous_letters: True`. Running QuagmiR on this mode increases its run time. The activation of this mode also allows the matching of eventual sequence with ambiguous nucleotides from the `fastq` file.

### 2. QuagmiR configuration

Configuration of QuagmiR runs is specified under the `config.yaml` file.
### FILTERING
Reads pulled based on the `miRNA_motif` are further filtered to be considered under `>miRNA_name` based on their sequence similarity to `miRNA_consensus_sequence`. This comparison take place on the nucleotide that precede and follow the `miRNA_motif`. 

It is well known that isomiRs present an asymmetrical distribution of the sequence heterogeneity, being the 3' end much more diverse due to trimmiming and tailoring events. In order to capture this biological diversity, while preserving an accurate mapping of the reads, an independent 5' and 3' filtering parameter has been set in place. The sequence similarity is calculated using the [Levenshtein distance](https://en.wikipedia.org/wiki/Levenshtein_distance). Distances used for insertions, deletions and transversions, can be further customized if necessary under `# DISTANCE METRIC`, although by default any change is set to `1`.
```
edit_distance_3p: 3 # to be set to -1 to switch off 3p filtering
edit_distance_5p: 2 # to be set to -1 to switch off 5p filtering
 ```

We can define with `min_ratio` the minimal percentage that a given isomiR requires to be  considered in the sequence report `isomir.sequence_info.tsv`. 
 ```
min_ratio: .1 # to be set to -1 to switch off min_ratio filtering
  ```
Similarly, we can define with `min_read` the minimal number of counts that a given isomiR requires to be  considered in the sequence report `isomir.sequence_info.tsv`. 
 ```
min_read: 9 # to be set to -1 to switch off min_read filtering
  ```


### DISPLAY
This section allow the user to decide on the generation of various output reports:

**Summary of global outputs `isomir.tsv`**
```
display_summary: True
```

**Detailed sequence of the isomiR sequences `sequence_info.tsv`**
```
display_sequence_info: True
```

**Detailed report on nucleotide composition by position `nucleotide_dist.tsv`**
```
display_nucleotide_dist: True
```
_Note that this report only provides information for nucleotides beyond the `miRNA_motif`_

**Combined summary of global outputs `isomir.tsv`** found under `group_results`**
```
display_group_output: True
```

**Display of counts per million (CPM) and reads per kilobase per million reads (RPKM) on the reports**
```
display_expression: True
```
_Note that the use of CPM is generally preferred given the relative similarity in size of mature miRNA._


**Display distance metric on the reports**
```
display_distance_metric: True
```

### CUSTOMIZED DISTANCE METRICS
 ```
deletion_score: 1
insertion_score: 1
substitution_AG: 1 # transition
substitution_GA: 1 # transition
substitution_CT: 1 # transition
substitution_TC: 1 # transition
substitution_AT: 1 # transversion
substitution_TA: 1 # transversion
substitution_AC: 1 # transversion
substitution_CA: 1 # transversion
substitution_GC: 1 # transversion
substitution_CG: 1 # transversion
substitution_GT: 1 # transversion
substitution_TG: 1 # transversion
```