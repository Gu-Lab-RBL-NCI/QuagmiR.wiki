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

### Nucleotide composition at base-pair level 
The report `file.isomir.nucleotide_dist.tsv` provides for each position on the mature miRNA sequence the number of reads covering it and the composition in nucleotides. This allows the user to easily spot any particular position where and editing event takes place or preferred nucleotide tailings by position. 
 ```
MIRNA	NT_POSITION	A	C	G	T	N	READS
mir-9-5p	-4	0.0	0.0	0.0	1.0	0.0	1
mir-9-5p	-3	0.0	0.0	1.0	0.0	0.0	1
mir-9-5p	-2	0.0	0.0	1.0	0.0	0.0	2
mir-9-5p	-1	0.75	0.0	0.0	0.25	0.0	4
mir-9-5p	0	0.0022	0.0022	0.0	0.9955	0.0	445
mir-9-5p	1	0.0003	0.9976	0.0006	0.0015	0.0	3323
mir-9-5p	2	0.0006	0.0036	0.0004	0.9954	0.0	16242
mir-9-5p	3	0.0002	0.0021	0.0003	0.9974	0.0	16390
mir-9-5p	4	0.0004	0.0021	0.0002	0.9973	0.0	16395
mir-9-5p	5	0.0	0.0	1.0	0.0	0.0	16401
mir-9-5p	6	0.0	0.0	1.0	0.0	0.0	16401
mir-9-5p	7	0.0	0.0	0.0	1.0	0.0	16401
mir-9-5p	8	0.0	0.0	0.0	1.0	0.0	16401
mir-9-5p	9	1.0	0.0	0.0	0.0	0.0	16401
mir-9-5p	10	0.0	0.0	0.0	1.0	0.0	16401
mir-9-5p	11	0.0	1.0	0.0	0.0	0.0	16401
mir-9-5p	12	0.0	0.0	0.0	1.0	0.0	16401
mir-9-5p	13	1.0	0.0	0.0	0.0	0.0	16401
mir-9-5p	14	0.0	0.0	1.0	0.0	0.0	16401
mir-9-5p	15	0.0002	0.9988	0.0	0.0009	0.0	16401
mir-9-5p	16	0.0005	0.0017	0.0002	0.9975	0.0	16393
mir-9-5p	17	0.0004	0.0002	0.9988	0.0006	0.0	16390
mir-9-5p	18	0.0006	0.003	0.0007	0.9957	0.0	16389
mir-9-5p	19	0.9935	0.0008	0.0043	0.0015	0.0	16342
mir-9-5p	20	0.0004	0.0055	0.0063	0.9878	0.0	16040
mir-9-5p	21	0.0079	0.0008	0.9878	0.0036	0.0	15975
mir-9-5p	22	0.9316	0.0064	0.0407	0.0212	0.0	14790
mir-9-5p	23	0.0585	0.0097	0.8991	0.0327	0.0	9834
mir-9-5p	24	0.0848	0.1026	0.0735	0.7392	0.0	3880
mir-9-5p	25	0.0519	0.1398	0.0652	0.743	0.0	751
mir-9-5p	26	0.1684	0.1158	0.1368	0.5789	0.0	190
mir-9-5p	27	0.0577	0.1731	0.1731	0.5962	0.0	52
mir-9-5p	28	0.16	0.04	0.28	0.52	0.0	25
mir-9-5p	29	0.1667	0.0	0.1667	0.6667	0.0	12
 ```

### Isomir descriptors `file.isomir.sequence_info.tsv`
### Isomir summary `file.isomir.tsv`

### Group results `group_results`