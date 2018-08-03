_In an effort to integrate QuagmiR outputs with the guidelines provided by the [miRTop community](https://github.com/miRTop), we have incorporated in the reports an output in the [mirGFF3](https://github.com/miRTop/mirGFF3/blob/master/definition.md) format._

## Columns

* _**Column 1:** seqID:_ precursor name
* _**Column 2:** source:_ databases used (miRBase21, miRBase22)
* _**Column 3:** type:_ Based on [sequence ontology](http://sequenceontology.org/browser/current_svn/term/SO:0002166) guidelines `ref_miRNA, isomiR`(SO:0002166 for ref_miRNA and SO:0002167 for isomiR)
* _**Column 4:** start_ position based on the precursor sequence 
* _**Column 5:** end_ position based on the precursor sequence 
* _**Column 6:** Distance score_ calculated by QuagmiR based on [Levenshtein edit distance](https://github.com/Gu-Lab-RBL-NCI/QuagmiR/wiki/Output-documentation-and-examples)
* _**Column 7**: strand:_ In this case we are mapping against precursor sequence therefore we leave it always as `+`.
* _**Column 8:** phase:_ Currently not relevant. This can be: `.`
* _**Column 9:** attributes:_
    * _Name:_ mature miRNA name
    * _Parent:_ primary miRNA name
    * _sequence:_ sequence of the read
    * _genomic:_ chr:start-end genomic position as indicated by QuagmiR (reference genome: GRCh38/hg38)
    * _expression:_ number of counts
    * _number_of_paralogs:_ number of matching paralogs



```
## VERSION: 1.0
## source-ontology: miRBase v21 doi:10.25504/fairsharing.hmgte8
## COLDATA: file_name
seqID	source	type	start	end	score	strand	phase	attributes
hsa-mir-92a-2	miRBase21	SO:0002167	8	30	1.0	+	.	Name=hsa-miR-92a-2-5p;Parent=hsa-mir-92a-2;sequence=GGGGGGGGATTTGTTGCATTAC;genomic=chrX:134169446-134169468;expression=1;number_of_paralogs=1
hsa-mir-92a-2	miRBase21	SO:0002167	8	30	1.0	+	.	Name=hsa-miR-92a-2-5p;Parent=hsa-mir-92a-2;sequence=GGGTGGGGATTTGTTGCAATAC;genomic=chrX:134169446-134169468;expression=1;number_of_paralogs=1
hsa-mir-92a-2	miRBase21	SO:0002167	8	30	1.0	+	.	Name=hsa-miR-92a-2-5p;Parent=hsa-mir-92a-2;sequence=GGGTGGGGATTTGTTGCATCAC;genomic=chrX:134169446-134169468;expression=1;number_of_paralogs=1
hsa-mir-92a-2	miRBase21	SO:0002167	8	30	1.0	+	.	Name=hsa-miR-92a-2-5p;Parent=hsa-mir-92a-2;sequence=GGGTGGGGATTTGTTGCATTGC;genomic=chrX:134169446-134169468;expression=1;number_of_paralogs=1
hsa-mir-92a-2	miRBase21	SO:0002167	8	30	1.0	+	.	Name=hsa-miR-92a-2-5p;Parent=hsa-mir-92a-2;sequence=GGGTGGGGATTTGTTGCTTTAC;genomic=chrX:134169446-134169468;expression=1;number_of_paralogs=1
hsa-mir-19b-2	miRBase21	SO:0002166	61	84	0.0	+	.	Name=hsa-miR-19b-3p-1-2;Parent=hsa-mir-19b-2;sequence=TGTGCAAATCCATGCAAAACTGA;genomic=chrX:134169632-134169655;expression=1;number_of_paralogs=2
hsa-mir-20b	miRBase21	SO:0002167	5	28	1.0	+	.	Name=hsa-miR-20b-5p;Parent=hsa-mir-20b;sequence=CAAAGTGCTCATAGTGCAAGTAG;genomic=chrX:134169714-134169737;expression=1;number_of_paralogs=1
hsa-mir-20b	miRBase21	SO:0002167	5	28	1.0	+	.	Name=hsa-miR-20b-5p;Parent=hsa-mir-20b;sequence=CAAAGTGCTCATAGTGCAGGTGG;genomic=chrX:134169714-134169737;expression=1;number_of_paralogs=1
hsa-mir-20b	miRBase21	SO:0002167	5	28	1.0	+	.	Name=hsa-miR-20b-5p;Parent=hsa-mir-20b;sequence=CAGAGTGCTCATAGTGCAGGTAG;genomic=chrX:134169714-134169737;expression=1;number_of_paralogs=1
hsa-mir-20b	miRBase21	SO:0002167	43	65	1.0	+	.	Name=hsa-miR-20b-3p;Parent=hsa-mir-20b;sequence=ACAGTAGTATGGGCACTTCCAG;genomic=chrX:134169752-134169774;expression=1;number_of_paralogs=1
hsa-mir-20b	miRBase21	SO:0002167	43	65	1.0	+	.	Name=hsa-miR-20b-3p;Parent=hsa-mir-20b;sequence=ACTGTAGTATGGGCACTTCCAA;genomic=chrX:134169752-134169774;expression=1;number_of_paralogs=1
hsa-mir-20b	miRBase21	SO:0002167	43	65	1.0	+	.	Name=hsa-miR-20b-3p;Parent=hsa-mir-20b;sequence=ATTGTAGTATGGGCACTTCCAG;genomic=chrX:134169752-134169774;expression=1;number_of_paralogs=1
hsa-mir-18b	miRBase21	SO:0002167	48	70	1.0	+	.	Name=hsa-miR-18b-3p;Parent=hsa-mir-18b;sequence=CGCCCTAAATGCCCCTTCTGGC;genomic=chrX:134169989-134170011;expression=1;number_of_paralogs=1
hsa-mir-18b	miRBase21	SO:0002167	48	70	1.0	+	.	Name=hsa-miR-18b-3p;Parent=hsa-mir-18b;sequence=TTCCCTAAATGCCCCTTCTGGC;genomic=chrX:134169989-134170011;expression=1;number_of_paralogs=1
 ```