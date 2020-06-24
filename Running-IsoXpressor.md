## Installation

The following programs and libraries are required to run IsoXpressor:

* python 2.7 or above
* libgd
* giflib
* gdmodule
* Pillow
* matplotlib
* biopython
* numpy

These can be installed on Debian using:

`sudo apt-get install libgd-dev libgif-dev`

and

`sudo apt-get install python-gd python-imaging python-matplotlib python-biopython python-numpy`

or on CentOS/RedHat using:

`sudo yum install gd gd-devel giflib-devel`

and

`sudo yum install python python-imaging python-matplotlib python-biopython python-numpy`

### Install dependencies using pip (to install python packages)
`pip install numpy`

`pip install Pillow`

`pip install matplotlib`

`pip install gdmodule`

`pip install biopython`

To install IsoXpressor simply run the following command from within the downloaded IsoXpressor directory.

`./pre-install.sh`

## Parameters
```
usage: IsoXpressor.py [-h] -g GENOME -r READS_DIR -o OUTPUT_DIR -c CONDITIONS
                      [-w WINDOW_SIZE] [-s SEED_ERRORS] [-e TOTAL_ERRORS]
                      [-l SEED_LENGTH] [-a STATISTICAL_ANALYSIS] [-t THREADS]

Assessing transcriptional activity within isochores

optional arguments:
  -h, --help            show this help message and exit
  -g GENOME, --genome GENOME
                        Genome file name
  -r READS_DIR, --reads_dir READS_DIR
                        The directory name where the read files exist.
  -o OUTPUT_DIR, --output_dir OUTPUT_DIR
                        Output directory.
  -c CONDITIONS, --conditions CONDITIONS
                        The conditions file identifying which read belongs to
                        which condition.
  -w WINDOW_SIZE, --window_size WINDOW_SIZE
                        Set window size of isochores in bp for IsoSegmenter
                        (default: 100,000).
  -s SEED_ERRORS, --seed_errors SEED_ERRORS
                        Maximum number of seed errors for REAL (default: 2).
  -e TOTAL_ERRORS, --total_errors TOTAL_ERRORS
                        Total number of errors for REAL (default: 5).
  -l SEED_LENGTH, --seed_length SEED_LENGTH
                        Length of seed in bp for REAL (default: 32).
  -a STATISTICAL_ANALYSIS, --statistical_analysis STATISTICAL_ANALYSIS
                        'TPM' (Transcripts Per Kilobase Million) or 'RPKM'
                        (Reads Per Kilobase Million) (default: 'TPM').
  -t THREADS, --threads THREADS
                        Number of threads to use (default: 1).
```

## Mandatory Parameters 
The following parameters are mandatory where the first three are described in [Input Files](https://github.com/lorrainea/IsoXpressor/wiki/Input-Files)' page and the OUTPUT_DIR parameter is simply the user's chosen name for the output folder where results will be placed:

`-g GENOME -r READS_DIR -c CONDITIONS -o OUTPUT_DIR `

## Optional Parameters for External Tools

IsoXpressor makes use of the external tool [isoSegmenter](https://github.com/bunop/isoSegmenter) which computes isochores in a genome.

`-w WINDOW_SIZE, --window_size WINDOW_SIZE` is the length in bp of the non-overlapping window size to search for isochores.
   

IsoXpressor also makes use of the external tool [REAL](https://github.com/solonas13/REAL) which aligns reads to a reference genome.

`-l SEED_LENGTH, --seed_length SEED_LENGTH` is the length of the seed in bp used to initially identify similarities between the reads and reference.

`-s SEED_ERRORS, --seed_errors SEED_ERRORS` is the maximum number of errors allowed in each seed.

`-e TOTAL_ERRORS, --total_errors TOTAL_ERRORS` is the total number of errors allowed when aligning the read to the reference.


## Optional Parameters for IsoXpressor

`-a STATISTICAL_ANALYSIS, --statistical_analysis STATISTICAL_ANALYSIS` allows for the input of two options, either 'TPM' (Transcripts Per Kilobase Million) or 'RPKM' (Reads Per Kilobase Million) (default: 'TPM'). These metrics are commonly used to normalize for sequencing depth and gene length, but for IsoXpressor they are used to normalize for sequencing depth and **isochore** length.

`-t THREADS, --threads THREADS` are simply the number of threads the user desires to use based on their running machine.


## Example run
The mandatory files for this run can be found in [Input Files](https://github.com/lorrainea/IsoXpressor/wiki/Input-Files) page. We will leave the majority of the optional parameters as default.

`python IsoXpressor.py -g macaca.fa -r reads -c conditions.csv -t 8 -a RPKM -o out`

Note that each module can be run individually. reads.py can be run to compute the raw counts of the number of reads within each isochore if isoSegmenter and REAL have already been run.

`python reads.py -o out -t 8`

analysis.py can be run if the raw reads have already been computed and the user would like to compute the RPKM or TPM score for each isochore and condition.

`python analysis.py -o out -c conditions.csv -a RPKM`

graphs.py can be run to output the chromosome profiles in a visual format given that the analysis has been completed.

`python graphs.py -o out -c conditions.csv -a RPKM`