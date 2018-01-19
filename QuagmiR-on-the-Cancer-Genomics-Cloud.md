### Get QuagmiR from the Public Apps Repository

### Prepare a QuagmiR task on the [Cancer Genomics Cloud](https://cgc.sbgenomics.com/)
1. Load fastq file on your project
2. Load your local computer the `motif-consensus.fa` file with the [uploader](https://docs.cancergenomicscloud.org/docs/upload-via-the-cgc-uploader)
3. (Optional) Edit the `config.yaml` file if necessary
 
### Run QuagmiR task on the [Cancer Genomics Cloud](https://cgc.sbgenomics.com/)
4. Activate QuagmiR `source activate quagmir`
5. Initiate the run `sbatch snakemake`, or in specific nodes `sbatch snakemake -partition ccr` 