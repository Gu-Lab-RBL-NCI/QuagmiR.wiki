### Create a [CGC](https://cgc.sbgenomics.com/) account and project
1. [Create an account on the CGC](https://docs.cancergenomicscloud.org/docs/sign-up-for-the-cgc)
2. [Create a project](https://docs.cancergenomicscloud.org/docs/quickstart#section--create-a-project-)
### Import data into your project
3. Import data into your project using one of the following approaches:
* Upload your own data using the [CGC Uploader](https://docs.cancergenomicscloud.org/docs/upload-via-the-cgc-uploader) (recommended) or other available tools 
![Uploader Cancer Genomics Cloud](https://raw.githubusercontent.com/Gu-Lab-RBL-NCI/QuagmiR/master/doc/uploader-cgc.png)
* Browse and select data from one of the publicly available datasets on the CGC using the [Data Browsers](https://docs.cancergenomicscloud.org/docs/data-browser-query-start-from-scratch)

### Get QuagmiR from the Public Apps Repository
4. Add QuagmiR app to your project
* Click on Tab Apps in your Project
* Click on `+ Add app`
* Browse for `QuagmiR` and copy to your project

![Select QuagmiR from Public Apps](https://raw.githubusercontent.com/Gu-Lab-RBL-NCI/QuagmiR/master/doc/public-app.png)

### Get Motif Reference file
5. Add Motif Reference file to your project
* [Upload your own motif reference file](QuagmiR-motif-file)
* Browse for `motif_list_hsa.fa` under `Public Reference Files` on the tab `Files`
![Public Reference File](https://raw.githubusercontent.com/Gu-Lab-RBL-NCI/QuagmiR/master/doc/public-ref.png)

### Prepare a QuagmiR task on the Cancer Genomics Cloud
6. Select fastq file/s and Motif Reference File from within your project
![Select data and reference file](https://raw.githubusercontent.com/Gu-Lab-RBL-NCI/QuagmiR/master/doc/select-data-2.png)
7. Edit the [configuration](https://github.com/Gu-Lab-RBL-NCI/QuagmiR/wiki/QuagmiR-configuration) of the run if necessary under `Define App Settings`
 
### Run QuagmiR task on the Cancer Genomics Cloud
8. Click on `Run` 

# QuagmiR workflows on the Cancer Genomics Cloud
Cancer Genomics Cloud allow the creation of workflows combining different bioinformatic tools ([see more](https://docs.cancergenomicscloud.org/docs/create-a-workflow)).

_Example of a workflow on the Cancer Genomics Cloud combining `Picard SamToFastq` to convert `*.bam` files into `*.fastq`. Followed by a `FastQC Analysis` report and `QuagmiR`_
![QuagmiR workflow on CGC](https://raw.githubusercontent.com/Gu-Lab-RBL-NCI/QuagmiR/master/doc/cgc_quagmir_workflow.png)