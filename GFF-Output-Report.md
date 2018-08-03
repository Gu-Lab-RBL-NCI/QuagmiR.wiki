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
    * _Fliter:_ PASS/REJECT (current version only reports PASS sequences)
    * _Hits:_ Number of matching locations in the database
    * _Expression:_ number of counts
    * _Genomic:_ chr:start-end genomic position as indicated by QuagmiR (reference genome: GRCh38/hg38)
    * _sequence:_ sequence of the read
    * _number_of_paralogs:_ number of matching paralogs



```
## VERSION: 1.0
## source-ontology: miRBase v21 doi:10.25504/fairsharing.hmgte8
## COLDATA: file_name
seqID	source	type	start	end	score	strand	phase	attributes
hsa-mir-92a-2	miRBase21	SO:0002167	8	30	1.0	+	.	UID=isomiRNA-22-RKREZNPN1;Name=hsa-miR-92a-2-5p;Parent=hsa-mir-92a-2;Filter=PASS;Hits=1;Expression=1;Genomic=chrX:134169446-134169468;sequence=GGGGGGGGATTTGTTGCATTAC;number_of_paralogs=1
hsa-mir-92a-2	miRBase21	SO:0002167	8	30	1.0	+	.	UID=isomiRNA-22-R4REZNPE1;Name=hsa-miR-92a-2-5p;Parent=hsa-mir-92a-2;Filter=PASS;Hits=1;Expression=1;Genomic=chrX:134169446-134169468;sequence=GGGTGGGGATTTGTTGCAATAC;number_of_paralogs=1
hsa-mir-92a-2	miRBase21	SO:0002167	8	30	1.0	+	.	UID=isomiRNA-22-R4REZNPM1;Name=hsa-miR-92a-2-5p;Parent=hsa-mir-92a-2;Filter=PASS;Hits=1;Expression=1;Genomic=chrX:134169446-134169468;sequence=GGGTGGGGATTTGTTGCATCAC;number_of_paralogs=1
hsa-mir-92a-2	miRBase21	SO:0002167	8	30	1.0	+	.	UID=isomiRNA-22-R4REZNPNM;Name=hsa-miR-92a-2-5p;Parent=hsa-mir-92a-2;Filter=PASS;Hits=1;Expression=1;Genomic=chrX:134169446-134169468;sequence=GGGTGGGGATTTGTTGCATTGC;number_of_paralogs=1
hsa-mir-92a-2	miRBase21	SO:0002167	8	30	1.0	+	.	UID=isomiRNA-22-R4REZNQZ1;Name=hsa-miR-92a-2-5p;Parent=hsa-mir-92a-2;Filter=PASS;Hits=1;Expression=1;Genomic=chrX:134169446-134169468;sequence=GGGTGGGGATTTGTTGCTTTAC;number_of_paralogs=1
hsa-mir-19b-2	miRBase21	SO:0002166	61	84	0.0	+	.	UID=isomiRNA-23-9VBMJVBD0L;Name=hsa-miR-19b-3p-1-2;Parent=hsa-mir-19b-2;Filter=PASS;Hits=2;Expression=1;Genomic=chrX:134169632-134169655;sequence=TGTGCAAATCCATGCAAAACTGA;number_of_paralogs=2
hsa-mir-20b	miRBase21	SO:0002167	5	28	1.0	+	.	UID=isomiRNA-23-20X9H3P00H;Name=hsa-miR-20b-5p;Parent=hsa-mir-20b;Filter=PASS;Hits=1;Expression=1;Genomic=chrX:134169714-134169737;sequence=CAAAGTGCTCATAGTGCAAGTAG;number_of_paralogs=1
hsa-mir-20b	miRBase21	SO:0002167	5	28	1.0	+	.	UID=isomiRNA-23-20X9H3PK04;Name=hsa-miR-20b-5p;Parent=hsa-mir-20b;Filter=PASS;Hits=1;Expression=1;Genomic=chrX:134169714-134169737;sequence=CAAAGTGCTCATAGTGCAGGTGG;number_of_paralogs=1
hsa-mir-20b	miRBase21	SO:0002167	5	28	1.0	+	.	UID=isomiRNA-23-J0X9H3PK0H;Name=hsa-miR-20b-5p;Parent=hsa-mir-20b;Filter=PASS;Hits=1;Expression=1;Genomic=chrX:134169714-134169737;sequence=CAGAGTGCTCATAGTGCAGGTAG;number_of_paralogs=1
hsa-mir-20b	miRBase21	SO:0002167	43	65	1.0	+	.	UID=isomiRNA-22-031QRFNRH;Name=hsa-miR-20b-3p;Parent=hsa-mir-20b;Filter=PASS;Hits=1;Expression=1;Genomic=chrX:134169752-134169774;sequence=ACAGTAGTATGGGCACTTCCAG;number_of_paralogs=1
hsa-mir-20b	miRBase21	SO:0002167	43	65	1.0	+	.	UID=isomiRNA-22-EW1QRFNRF;Name=hsa-miR-20b-3p;Parent=hsa-mir-20b;Filter=PASS;Hits=1;Expression=1;Genomic=chrX:134169752-134169774;sequence=ACTGTAGTATGGGCACTTCCAA;number_of_paralogs=1
hsa-mir-20b	miRBase21	SO:0002167	43	65	1.0	+	.	UID=isomiRNA-22-IW1QRFNRH;Name=hsa-miR-20b-3p;Parent=hsa-mir-20b;Filter=PASS;Hits=1;Expression=1;Genomic=chrX:134169752-134169774;sequence=ATTGTAGTATGGGCACTTCCAG;number_of_paralogs=1
hsa-mir-18b	miRBase21	SO:0002167	48	70	1.0	+	.	UID=isomiRNA-22-LRUEPRYYM;Name=hsa-miR-18b-3p;Parent=hsa-mir-18b;Filter=PASS;Hits=1;Expression=1;Genomic=chrX:134169989-134170011;sequence=CGCCCTAAATGCCCCTTCTGGC;number_of_paralogs=1
hsa-mir-18b	miRBase21	SO:0002167	48	70	1.0	+	.	UID=isomiRNA-22-YRUEPRYYM;Name=hsa-miR-18b-3p;Parent=hsa-mir-18b;Filter=PASS;Hits=1;Expression=1;Genomic=chrX:134169989-134170011;sequence=TTCCCTAAATGCCCCTTCTGGC;number_of_paralogs=1
 ```