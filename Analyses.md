## FASTQC & MULTIQC
The rawdata obtained were quality checked by using the software FastQC. The commands used for this step can be seen in the _code_ page section _fastaqc_. Thereafter, a scaffold was chosen to continue the other analyses with. The scaffold 10 was chosen and a script was done using the program multiqc (the script can be seen in the _code_ page section _multiqc_) so that the quality reports for scaffold 10 were gathered into a summary report instead. The generated summary reports from illumina, pacbio and the trancriptome were downloaded. 

**Illumina quality report**
<img scr="https://user-images.githubusercontent.com/98012841/165517760-3a0890f6-455b-4e19-b708-96dd9a51ea1e.png" width="600" height="500">
![image](https://user-images.githubusercontent.com/98012841/165517920-5b63a7e3-d208-4e5f-9c2e-959d027045ac.png)

**Pacbio quality report**
![image](https://user-images.githubusercontent.com/98012841/165519723-790c0447-2f7c-49c9-922f-2ff1c4da3b98.png)
![image](https://user-images.githubusercontent.com/98012841/165519777-111b62e7-8a58-47af-9e8f-06aee3f22b67.png)

**Transcriptomic quality report** 
Trimmed:
![image](https://user-images.githubusercontent.com/98012841/165520238-80251b65-c08e-48ea-91df-bb938f316d19.png)
![image](https://user-images.githubusercontent.com/98012841/165520342-2bf94d3e-35c5-4520-962c-43008721c7a3.png)

Untrimmed:
![image](https://user-images.githubusercontent.com/98012841/165520443-75df72f8-4494-49cd-8360-d0d21a73c05d.png)
![image](https://user-images.githubusercontent.com/98012841/165520514-11e56f24-ccbe-433f-8c0a-e1b30978b7af.png)

Trimmed data that previously was untrimmed:
![image](https://user-images.githubusercontent.com/98012841/165520662-a055677d-1ac9-447f-81c0-f09f0d7a103c.png)
![image](https://user-images.githubusercontent.com/98012841/165520728-45e1b9da-1406-4a34-91e5-6cfefab0c07b.png)


## CANU
The pacbio scaffold 10 data was assembled using the program canu. A script was made and can be seen in the _code_ page section _canu_ and was runned with the command sbatch. 

## TRIMMOMATIC
The untrimmed transcriptomic data was trimmed using the program trimmomatic. A script was made and can be seen in the _code_ page section _trimmomatic_ and was runned with the command sbatch. 

## BWA
Mapping of the illumina reads (scaffold 10 1P and scaffold 10 2P) and the assembled pacbio scaffold 10 data was done with the program BWA so that the assembly thereafter could be corrected with the illumina reads. The code can be seen in the _code_ page section _mapping with bwa_ and the script was runned with the command sbatch. 

## PILON
Improvement of the assembly was made by using the program pilon that required the assembly as imput as well as the aligned bam file from the previous step. A script was made and can be seen in the _code_ page section _pilon_. 

## QUAST
Quality assessment was made with quast. The script can be seen in the _code_ page section _quast_.

## REPEATMASKER
The program repeatmasker was used on the fasta file obtained from the pilon analysis. This program was used in order to improve the prediction accuracy  by masking the repeats in the genome. A script was made and can be seen in the _code_ page section _repeatmasker_.  
***
