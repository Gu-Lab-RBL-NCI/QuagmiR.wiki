QuagmiR is a novel algorithm for isomiR analysis. Each miRNA sequence is divided into three regions: 5’ part, 3’ part and a central region. The latter is unique to each miRNA and will be termed as the “motif”. Many miRNA families such as miR-148a and miR-148b only differ from each other by a single nucleotide. Nonetheless, a set of 13mer motifs are able to distinguish close to 95% of miRNA sequences. With additional motifs of longer length, we uniquely identified every miRNA reported in miRBase (Kozomara and Griffiths-Jones, 2014). Reads matching a certain motif were considered potential isomiRs for the corresponding miRNA.

![QuagmiR algorithm](https://raw.githubusercontent.com/Gu-Lab-RBL-NCI/QuagmiR/master/doc/algorithm.png)

The potential isomiR reads are further filtered according to the nucleotides that precede and follow the motif (5’ part and 3’ part, respectively). The sequence pairwise similarity between a read and the reference miRNA is calculated using the Levenshtein distances - the number of deletions, insertions, or substitutions required to transform one string into the other. The penalty of any change may be fine-tuned, although the default value is 1. The filtering parameters for the 5' and 3' regions may be set independently to capture the asymmetrical distribution of the sequence heterogeneity. By this approach, users can customize the mapping process to focus on particular types of isomiRs. For example, 3’ isomiRs can be specifically targeted by setting the 5’ distance to 0 and leaving the 3’ distance open to any value (set to -1). 

### Intermediate data
`file.collapsed` are generated on the first step of analysis and stored under the `collapsed` folder. They contain the list of all 


### Nucleotide composition at base-pair level `file.isomir.nucleotide_dist.tsv`
### Isomir descriptors `file.isomir.sequence_info.tsv`
### Isomir summary `file.isomir.tsv`

### Group results `group_results`