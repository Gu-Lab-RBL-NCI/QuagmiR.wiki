### Install QuagmiR on [Biowulf](https://hpc.nih.gov/docs/userguide.html#ack)
Use `ssh biowulf.nih.gov` to connect from the terminal command line to [Biowulf](https://hpc.nih.gov/docs/userguide.html#ack)

### Pre-run a QuagmiR job on Biowulf
1. Load fastq file on the data folder
2. Load/edit your `motif-consensus.fa` file
3. (Optional) Edit the `config.yaml` file if necessary
 
### Run a QuagmiR job on Biowulf
4. Activate QuagmiR `source activate quagmir`
5. Initiate the run `sbatch snakemake`, or in specific nodes `sbatch snakemake -partition ccr` 