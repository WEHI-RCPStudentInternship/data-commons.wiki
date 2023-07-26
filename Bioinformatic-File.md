Welcome to the Data Commons Bioinformatics File Types page. Here, you will find comprehensive information about the various types of bioinformatic files that are commonly encountered within the Data Commons platform. This guide will help you better understand the diverse range of data formats used in the field of bioinformatics.

***
We have to understand first that there are different format of bioinformatic files.These file formats have their own specific use cases depending on: Compatibility with specific software, Data processing, parsing, and human readability needs, and Efficiency for storage

## Sequence format

### FASTA
![image](https://github.com/WEHI-ResearchComputing/data-commons/assets/44901743/6ada50df-2ae4-4320-b9a1-0a6b0155e515)


* is a file format to **store sequence data with annotations**. 
* is a **text-based format** for representing either nucleotide sequences or peptide sequences, in which base pairs or amino acids are represented using single-letter codes. 
* A sequence in FASTA format begins with a single-line description, followed by lines of sequence data. The description line is distinguished from the sequence data by a greater-than (">") symbol in the first column. It is recommended that all lines of text be shorter than 80 characters in length.
* [Code Example](https://zhanggroup.org/FASTA/)


### FASTQ
![image](https://github.com/WEHI-ResearchComputing/data-commons/assets/44901743/46dc25a8-5a9f-418e-a305-108778bb4915)

* is a text file that contains** the sequence data from the clusters** that pass filter on a flow cell If samples were multiplexed, the first step in FASTQ file generation is demultiplexing
* is a **human-readable file format** that stores the nucleotide base sequences, the calculated confidence for each base in a sequence, and information describing the origin of the read down to its position on the sequencing platform flow-cell.
* An*  untrimmed, unfiltered FASTQ file is considered the standard for “raw” sequence in a study and should always be maintained as a permanent part of the study’s data.

### Compare FASTA and FASTQ
* FASTQ is an extension of the FASTA file format 
* allowing for the storage of sequencing quality data along with the sequence itself and the sequence ID. 
* FASTA files are the most common standard for storing reference or consensus sequence data, while FASTQ is the most common format for storing raw sequence data.

## Alignment format

### SAM
### BAM
### CRAM


## Stockholmformat

### VCF


## Generic feature format

### GFF
### GTF

## Unlabeled format

### BED
### tar.gz
### PDB
### PED
### MAP
### CSV

### Reference
* https://www.formbio.com/blog/your-essential-guide-different-file-formats-bioinformatics
* https://knowledge.illumina.com/software/general/software-general-reference_material-list/000002211
* https://zymoresearch.eu/blogs/blog/fastq-file-format
* https://www.ncbi.nlm.nih.gov/genbank/fastaformat/
* https://www.futurelearn.com/info/courses/bacterial-genomes-bioinformatics/0/steps/47005
* https://www.ncbi.nlm.nih.gov/nuccore/587109?report=fasta

