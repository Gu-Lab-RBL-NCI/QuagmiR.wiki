### Create a [CGC](https://cgc.sbgenomics.com/) account and project
1. [Create an account on the CGC](https://docs.cancergenomicscloud.org/docs/sign-up-for-the-cgc).
2. [Create a project](https://docs.cancergenomicscloud.org/docs/quickstart#section--create-a-project-).
### Import data into your project.
3. Import data into your project using one of the following approaches:
* Upload your own data using the [CGC Uploader](https://docs.cancergenomicscloud.org/docs/upload-via-the-cgc-uploader) (recommended) or other available tools 
![Uploader Cancer Genomics Cloud](https://raw.githubusercontent.com/Gu-Lab-RBL-NCI/QuagmiR/master/doc/uploader-cgc.png)
* Browse and select data from one of the publicly available datasets on the CGC using the [Data Browsers](https://docs.cancergenomicscloud.org/docs/data-browser-query-start-from-scratch)

### Copy QuagmiR to your project
4. Add the `QuagmiR` app to your project.
* Click on the `Apps` tab in your project.
* Click on `+ Add app`.
* Browse for `QuagmiR` in the CGC Public Apps gallery.
* Click `Copy` to copy `QuagmiR` to your project.

![Select QuagmiR from Public Apps](https://raw.githubusercontent.com/Gu-Lab-RBL-NCI/QuagmiR/master/doc/public-app.png)

### Add a motif reference file to your project
5. Add a motif reference file to your project using one of the following approaches:
* [Create your own file,](https://github.com/Gu-Lab-RBL-NCI/QuagmiR/wiki/QuagmiR-motif-file) and upload it to your project (see step 3).
* Copy the available `motif_list_hsa.fa` reference file into your project.
    * Click on the `Files` tab in your project.
    * Click on `+ Add app`.
    * Browse for the file in the `Public Reference Files`.
    * Check the checkbox next to the file.
    * Click `Copy to Project`.

![Public Reference File](https://raw.githubusercontent.com/Gu-Lab-RBL-NCI/QuagmiR/master/doc/public-ref.png)

### Run QuagmiR
6. Click on the `Apps` tab in your project.
7. Next to the QuagmiR app, click `Run`.
8. In the `Set Input Data` tab, select the desired fastq file(s) and motif reference file from within your project.

![Select data and reference file](https://raw.githubusercontent.com/Gu-Lab-RBL-NCI/QuagmiR/master/doc/select-data-2.png)

9. Edit the [configuration](https://github.com/Gu-Lab-RBL-NCI/QuagmiR/wiki/QuagmiR-configuration) of the run as needed in the `Define App Settings` tab.
10. Click on `Run`.

# Create a custom QuagmiR workflow
11. If desired, use the CGC Workflow Editor to [create a custom workflow](https://docs.cancergenomicscloud.org/docs/create-a-workflow) that combines `QuagmiR` with other available bioinformatics tools.

_Example workflow on the CGC that uses `Picard SamToFastq` to convert `*.bam` files into `*.fastq`followed by analysis of those files using `FastQC Analysis` and `QuagmiR`_

![QuagmiR workflow on CGC](https://raw.githubusercontent.com/Gu-Lab-RBL-NCI/QuagmiR/master/doc/cgc_quagmir_workflow.png)