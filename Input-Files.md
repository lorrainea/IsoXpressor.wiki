## 1. Genome

IsoXpressor requires a whole genome to be input. For example the genome of Macaca mulatta (Rhesus monkey) can be found [here](https://www.ncbi.nlm.nih.gov/genome?term=macaca%20mulatta) as seperate chromosomes. These can be downloaded and concatenated using:

`cd 'directory_containing_downloaded_chromosomes'`

`cat * > macaca.fa`

where 'directory_containing_downloaded_chromosomes' is the folder where all the chromosomes have been download to. Note that this folder should only contain the chromosomes and no other files.

***

## 2. Reads Directory

IsoXpressor also requires a directory of reads, where a single read (or more) belong to a certain condtion.
For Macaca mulatta, these reads can be download [here](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE86938).

For the sake of this example we will make use of the following 5 reads which can all be downloaded from [here](https://trace.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?cmd=dload&run_list=SRR4242890,SRR4242891,SRR4242892,SRR4242893,SRR4242894&format=fasta): 
1. GSM2310522 (2 Cell RNA-seq)

2. GSM2310523 (4 Cell RNA-seq)

3. GSM2310524 (8 Cell RNA-seq)

4. GSM2310525 (Morula RNA-seq)

5. GSM2310526 (Blastula RNA-seq)

All these downloaded reads should be **unzipped** and placed into a single folder containing no other files. For the sake of this example, this folder will be named **reads**.

***

## 3. Conditions File

This is a csv file storing the read names (removing the file type) and which condition they correspond to in terms of an integer value in the form (read_name,condition). Using the downloaded reads from above, given they have been named as the following within the reads directory:

1. SRR1.fasta

2. SRR2.fasta

3. SRR3.fasta

4. SRR4.fasta

5. SRR5.fasta

where SRR1.fasta is the file name corresponding to the downloaded file of GSM2310522 and SRR2.fasta is the file name corresponding to the downloaded file of GSM2310523 etc. The conditions file may look like the following and be saved in a file named **conditions.csv**:

SRR1,1,2-cell

SRR2,2,4-cell

SRR3,3,8-cell

SRR4,4,Morula

SRR5,5,Blastula

**Note that although the conditions may not be integers, such as in the case of Macaca mulatta, the reads must be labelled with integers 1-k where k is the number of conditions. The condition names are placed at the end of each row of the csv file**