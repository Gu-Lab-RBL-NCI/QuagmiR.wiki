QuagmiR is a novel algorithm for isomiR analysis. Each miRNA sequence is divided into three regions: 5’ part, 3’ part and a central region. The latter is unique to each miRNA and will be termed as the “motif” ([see more](QuagmiR-motif-file)). Reads matching a certain motif are as considered potential isomiRs for the corresponding miRNA (Step 1. Motif pull).

![QuagmiR algorithm](https://raw.githubusercontent.com/Gu-Lab-RBL-NCI/QuagmiR/master/doc/algorithm.png)

The potential isomiR reads are further [filtered](QuagmiR-configuration#filtering) according to the nucleotides that precede and follow the motif (5’ part and 3’ part, respectively) (Step 2. Filtering). The sequence pairwise similarity between a read and the reference miRNA is calculated using the [Levenshtein distances](https://en.wikipedia.org/wiki/Levenshtein_distance) - the number of deletions, insertions, or substitutions required to transform one string into the other.

```
Example of Levenshtein distances
Reference sequence: TAGC
Seq.1 TAGC dist=0
Seq.2 TACC dist=1
Seq.3 TAGT dist=1
Seq.4 TAGC dist=0
Seq.5  AGC dist=1
 ```

The penalty or distance of any change may be [fine-tuned](QuagmiR-configuration#customized-distance-metrics), although the default value is 1. The filtering parameters for the 5' and 3' regions may be set independently to capture the asymmetrical distribution of the sequence heterogeneity. By this approach, users can customize the mapping process to focus on particular types of isomiRs. For example, 3’ isomiRs can be specifically targeted by setting the 5’ distance to 0 and leaving the 3’ distance open to any value (set to -1).

### Intermediate data
`file.collapsed` are generated on the first step of analysis and stored under the `collapsed` folder. They contain the list of all sequences reported on the fastq file and the number of counts for each of them.
```
7608 TCTTTGGTTATCTAGCTGTATG
14861 TCTTTGGTTATCTAGCTGTATGA
 261 TCTTTGGTTATCTAGCTGTATGAA
  74 TCTTTGGTTATCTAGCTGTATGAAA
   2 TCTTTGGTTATCTAGCTGTATGAAAA
   1 TCTTTGGTTATCTAGCTGTATGAAACCA
   1 TCTTTGGTTATCTAGCTGTATGAAACCG
   1 TCTTTGGTTATCTAGCTGTATGAAAGA
   1 TCTTTGGTTATCTAGCTGTATGAAAGGGTTTGA
   1 TCTTTGGTTATCTAGCTGTATGAAATA
   1 TCTTTGGTTATCTAGCTGTATGAAATCTTGATTTTT
 ```
In this example we can see some of the reads pulled with a motif against `miR-9`.

### Nucleotide composition at base-pair level `file.isomir.nucleotide_dist.tsv`
### Isomir descriptors `file.isomir.sequence_info.tsv`
### Isomir summary `file.isomir.tsv`

### Group results `group_results`