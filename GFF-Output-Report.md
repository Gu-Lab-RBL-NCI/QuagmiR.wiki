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
    
    *_UID:_ (R): unique ID based on [MINTplates](https://github.com/TJU-CMC-Org/MINTmap/tree/master/MINTplates) sequences following such structure isomiRNA-length-unique_sequence_code (eg. isomiRNA-22-RKREZNPN1
    * _Name:_ mature miRNA name
    * _Parent:_ primary miRNA name
    * _Variant:_ Categorical types describing the gain and loss of nucleotides (adapted from isomiR-SEA)
        * iso_5p Categorical types describing the gain and loss of nucleotides (adapted from isomiR-SEA)
        * iso_3p Categorical types describing the gain and loss of nucleotides (adapted from isomiR-SEA)
    * _Fliter:_ PASS/REJECT (current version only reports PASS sequences)
    * _Hits:_ Number of matching locations in the database
    * _Expression:_ number of counts
    * _Genomic:_ chr:start-end genomic position as indicated by QuagmiR (reference genome: GRCh38/hg38)
    * _sequence:_ sequence of the read
    * _number_of_paralogs:_ number of matching paralogs



```
## VERSION: 1.0
## source-ontology: miRBase v21 doi:10.25504/fairsharing.hmgte8
## COLDATA: data/sample.fastq
hsa-mir-20a	miRBase21	SO:0002167	7	29	1.0	+	.	UID=isomiRNA-22-U0XZH3PKO; Name=hsa-miR-20a-5p; Parent=hsa-mir-20a; Variant=iso_3p:-1,iso_snp_seed; Hits=1; Genomic=chr13:91350972-91350994; Expression=27; Filter=Pass; sequence=TAAAGTGCTTATAGTGCAGGTA; number_of_paralogs=1
hsa-mir-20a	miRBase21	SO:0002166	7	30	0.0	+	.	UID=isomiRNA-23-U0XZH3PK0H; Name=hsa-miR-20a-5p; Parent=hsa-mir-20a; Variant=iso_snp_seed; Hits=1; Genomic=chr13:91350972-91350995; Expression=23; Filter=Pass; sequence=TAAAGTGCTTATAGTGCAGGTAG; number_of_paralogs=1
hsa-mir-20a	miRBase21	SO:0002167	7	28	2.0	+	.	UID=isomiRNA-21-U0XZH3PKE; Name=hsa-miR-20a-5p; Parent=hsa-mir-20a; Variant=iso_3p:-2,iso_snp_seed; Hits=1; Genomic=chr13:91350972-91350993; Expression=3; Filter=Pass; sequence=TAAAGTGCTTATAGTGCAGGT; number_of_paralogs=1
hsa-mir-20a	miRBase21	SO:0002167	7	31	1.0	+	.	UID=isomiRNA-24-U0XZH3PK2X; Name=hsa-miR-20a-5p; Parent=hsa-mir-20a; Variant=iso_3p:+1,iso_snp_seed; Hits=1; Genomic=chr13:91350972-91350996; Expression=3; Filter=Pass; sequence=TAAAGTGCTTATAGTGCAGGTAGA; number_of_paralogs=1
hsa-mir-20a	miRBase21	SO:0002167	7	30	1.0	+	.	UID=isomiRNA-23-U0XZH3PK0I; Name=hsa-miR-20a-5p; Parent=hsa-mir-20a; Variant=iso_snp_seed,iso_snp; Hits=1; Genomic=chr13:91350972-91350995; Expression=3; Filter=Pass; sequence=TAAAGTGCTTATAGTGCAGGTAT; number_of_paralogs=1
hsa-mir-20a	miRBase21	SO:0002167	7	27	3.0	+	.	UID=isomiRNA-20-U0XZH3PK; Name=hsa-miR-20a-5p; Parent=hsa-mir-20a; Variant=iso_3p:-3,iso_snp_seed; Hits=1; Genomic=chr13:91350972-91350992; Expression=1; Filter=Pass; sequence=TAAAGTGCTTATAGTGCAGG; number_of_paralogs=1
hsa-mir-20a	miRBase21	SO:0002167	7	30	1.0	+	.	UID=isomiRNA-23-U0XZH3PK0F; Name=hsa-miR-20a-5p; Parent=hsa-mir-20a; Variant=iso_snp_seed,iso_snp; Hits=1; Genomic=chr13:91350972-91350995; Expression=1; Filter=Pass; sequence=TAAAGTGCTTATAGTGCAGGTAA; number_of_paralogs=1
hsa-mir-20a	miRBase21	SO:0002167	7	31	1.0	+	.	UID=isomiRNA-24-U0XZH3PK29; Name=hsa-miR-20a-5p; Parent=hsa-mir-20a; Variant=iso_3p:+1,iso_snp_seed; Hits=1; Genomic=chr13:91350972-91350996; Expression=1; Filter=Pass; sequence=TAAAGTGCTTATAGTGCAGGTAGC; number_of_paralogs=1
hsa-mir-20a	miRBase21	SO:0002167	7	31	1.0	+	.	UID=isomiRNA-24-U0XZH3PK2Z; Name=hsa-miR-20a-5p; Parent=hsa-mir-20a; Variant=iso_3p:+1,iso_snp_seed; Hits=1; Genomic=chr13:91350972-91350996; Expression=1; Filter=Pass; sequence=TAAAGTGCTTATAGTGCAGGTAGT; number_of_paralogs=1
hsa-mir-20a	miRBase21	SO:0002167	7	29	2.0	+	.	UID=isomiRNA-22-UKXZH3PKO; Name=hsa-miR-20a-5p; Parent=hsa-mir-20a; Variant=iso_3p:-1,iso_snp_seed; Hits=1; Genomic=chr13:91350972-91350994; Expression=1; Filter=Pass; sequence=TAAGGTGCTTATAGTGCAGGTA; number_of_paralogs=1
hsa-mir-20a	miRBase21	SO:0002167	8	31	2.0	+	.	UID=isomiRNA-23-B3QXV4J3Z; Name=hsa-miR-20a-5p; Parent=hsa-mir-20a; Variant=iso_5p:-1,iso_3p:+1,iso_snp_seed; Hits=1; Genomic=chr13:91350973-91350996; Expression=1; Filter=Pass; sequence=AAAGTGCTTATAGTGCAGGTAGT; number_of_paralogs=1
hsa-mir-19b-1	miRBase21	SO:0002166	53	76	0.0	+	.	UID=isomiRNA-23-9VBMJVBD0L; Name=hsa-miR-19b-3p-1-2; Parent=hsa-mir-19b-1; Variant=iso_snp_seed; Hits=2; Genomic=chr13:91351145-91351168; Expression=4; Filter=Pass; sequence=TGTGCAAATCCATGCAAAACTGA; number_of_paralogs=2
hsa-mir-19b-1	miRBase21	SO:0002167	53	75	1.0	+	.	UID=isomiRNA-22-9VBMJVBDP; Name=hsa-miR-19b-3p-1-2; Parent=hsa-mir-19b-1; Variant=iso_3p:-1,iso_snp_seed; Hits=2; Genomic=chr13:91351145-91351167; Expression=2; Filter=Pass; sequence=TGTGCAAATCCATGCAAAACTG; number_of_paralogs=2
hsa-mir-92a-1	miRBase21	SO:0002166	47	69	0.0	+	.	UID=isomiRNA-22-VY2ZSR67N; Name=hsa-miR-92a-3p-1-2; Parent=hsa-mir-92a-1; Variant=iso_snp_seed; Hits=2; Genomic=chr13:91351261-91351283; Expression=7; Filter=Pass; sequence=TATTGCACTTGTCCCGGCCTGT; number_of_paralogs=2
hsa-mir-92a-1	miRBase21	SO:0002167	47	68	1.0	+	.	UID=isomiRNA-21-VY2ZSR670; Name=hsa-miR-92a-3p-1-2; Parent=hsa-mir-92a-1; Variant=iso_3p:-1,iso_snp_seed; Hits=2; Genomic=chr13:91351261-91351282; Expression=2; Filter=Pass; sequence=TATTGCACTTGTCCCGGCCTG; number_of_paralogs=2
hsa-mir-92a-1	miRBase21	SO:0002167	47	70	1.0	+	.	UID=isomiRNA-23-VY2ZSR670B; Name=hsa-miR-92a-3p-1-2; Parent=hsa-mir-92a-1; Variant=iso_3p:+1,iso_snp_seed; Hits=2; Genomic=chr13:91351261-91351284; Expression=1; Filter=Pass; sequence=TATTGCACTTGTCCCGGCCTGTA; number_of_paralogs=2
 ```