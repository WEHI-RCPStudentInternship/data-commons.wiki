This page contains basic high-level information about the more biological side of things :)

## What is Spatial Omics :microscope:
Spatial omics involves analyzing biomolecular data, such as genomics or proteomics, in specific spatial locations within a biological sample to understand their spatial distribution and interactions.

## Definitions of Gene Expressions  🧬 
* **DNA**
    * The genetic information inside the body's cells that helps make people who they are.
    * Contains the original codes for making the proteins that living things need

* **mRNA (messenger RNA)**
    * A copy of a gene located on the DNA molecule
    * mRNA will leave the nucleus of the cell and the ribosome will create the protein based
on that mRNA.
    * So, we can measure the amount of mRNA in a cell as a surrogate measure of gene
expression.

* **Gene Expression**
   * Gene expression is the process by which the instructions in our DNA are converted into a functional product, such as a protein.
   * Explanation on Gene Expressions (starting 10:36 to end): https://www.youtube.com/watch?v=BoUS65mxnIE
            <img width="450" alt="Screen Shot 2023-07-11 at 2 22 57 pm" src="https://github.com/WEHI-ResearchComputing/data-commons/assets/127648504/1a8a25cb-af24-4ba3-9f37-2f4736d90fe6">

   * This image is hopefully a good summary of the video.

* **Dataset**
    * For genomics data analysis purposes, a dataset is the single output from a machine (more about machines below) used to make the measurement (eg. gene expression).
    * So you could end up with multiple datasets from same starting samples if they were split up and run separately on the machine.
</br>
<p align="center">
  <img width="450" alt="Screen Shot 2023-07-11 at 3 07 35 pm" src="https://github.com/WEHI-ResearchComputing/data-commons/assets/127648504/af9203ae-6c05-4a75-b5ec-021da6a96884">
</p>


* **PCA**
    * Principal Component Analysis reduces dimensionality of large datasets.
    * Captures maximum amount of variability.
    * Usually if two points are close together on a PCA plot, it means they are close in terms of data.
</br>
<p align="center">
   <img width="450" alt="Screen Shot 2023-07-11 at 3 08 36 pm" src="https://github.com/WEHI-ResearchComputing/data-commons/assets/127648504/a2dc7ad1-d45c-4349-b58a-496a916560e8">
</p>


* **Problems with merging datasets**
   * PCA of the samples when two datasets are concatenated (no correction) shows clear separation based on dataset and not on cell type.
</br>
<p align="center">
   <img width="450" alt="Screen Shot 2023-07-11 at 3 09 12 pm" src="https://github.com/WEHI-ResearchComputing/data-commons/assets/127648504/003b116d-247b-4a98-a08d-128188e1db6b">
</p>

* **Normalisation**
    * Data normalisation changes values of a dataset or across multiple datasets in order to make fair comparisons.
    * Why do we normalise? Each sample will have a different number of reads assigned to it due to the fact that one sample may have lower quality reads or another sample may have a slightly higher concentration on the flow cell.  More details on the youtube video link attached in the next section.


***

## Measuring mRNA 🔬 
* Machines
    * Common machines to measure mRNAs in sample are Microarray, RNASeq and scRNASeq (single-cell RNASeq). Microarrays were often used in the past; however, RNASeq machines have now superseded them. scRNASeq machines can work on a single cell as its sample, rather than a collection of cells.


    * Differences between the machines: 
        | Details      | MicroArray | Bulk RNASeq     | Single-cell RNASeq     | 
        | :---        |    :----:   |    :----:   |         :---: |
        | File Size (largest we have seen)     | 1GB       | 1TB       | 5TB+   |
        | Genes   | Some Genes      |All Genes     | Some Genes     |
        | How it works   | Probes that measure genes are created by humans. Probes light up when complementary RNA found       |Fragment the RNA and sequence these as reads. Map the reads to some genome.       | Same as bulk RNASeq, but very lowly expressing genes can’t pool together so may not be detected.      |
        | Data pre-processing difficulty   | Easy       |Average (mature)     | Bigger, more complex and immature      |
        |Data analysis difficulty   | Easy      |Average (mature)    | Very involved + immature      |
        | Row id (data file)   | Probe (map to gene)    |Gene       | Gene      |

    * Video that gives an intro to RNA-seq (worth having a quick view): https://www.youtube.com/watch?v=tlf6wYJrwKY
        * Raw data example is in minute 6:55
        * Normalisation in minute 11:35
        * Data analysis in minute 13:25
        * This video helped me understood the definitions above and consolidated my understanding :)
    * RNA-seq can tell us which genes are turned on in a cell, what their level of transcription is, and at what times they are activated or shut off. This allows scientists to understand the biology of a cell more deeply and assess changes that may indicate disease. 

* Data Workflow 
    * Data workflow is the process of managing data in a structured manner. It involves collecting, organizing, and processing data so that it can be used for various purposes.

* For those who are interested, here is a RNASeq Analysis Tutorial in R (https://bioinformatics-core-shared-training.github.io/RNAseq-R/). This tutorial teaches on how to analyze RNASeq Count data in R within the following sections. 
    * Alignment and Counting
    * RNASeq pre-processing
    * Differential expression for RNASeq
    * Annotation and Visualization for RNASeq result

* Example of datas surrounding RNASeq:
   * Count Data: https://figshare.com/s/1d788fd384d33e913a2a?file=5057929 and https://figshare.com/s/1d788fd384d33e913a2a?file=6005547
   * Raw Data: FASTQ format (text file that contains the sequence data)
</br>
<p align="left">
   <img width=460" alt="Screen Shot 2023-07-13 at 8 01 22 am" src="https://github.com/WEHI-ResearchComputing/data-commons/assets/127648504/f3c0b322-cc9c-41b8-a05e-4853120d5166">
</p>

    
    
    

***

## The Omics  🧫 🧪
* Genomics: The study of organisms’ whole genomes.

* Transcriptomics: The study of all RNA molecules in a cell.
    * Example of spatial single cell transcriptomics: https://vizgen.com/technology/ and https://www.10xgenomics.com/products/spatial-gene-expression

* Proteomics: The study of the structure and function of proteins, including the way they work and interact with each other inside cells.
    * Example of spatial proteomics: https://www.kennedy.ox.ac.uk/platforms-and-technologies/digital-pathology/multiplexed-ion-beam-imaging-mibiscope and https://www.10xgenomics.com/platforms/xenium

* Spatial Multiomics
   * Spatial Multiomics is the study of whole transcriptome of RNA expression and protein abundance with spatial context to decode functional biology. Integrating different scales of analysis from spatial omics and single‐cell omics improves our understanding of tissue and cellular microenvironments.
   * It is critical to recognize that (multi)omics data, that is, omics data generated within isolated and not yet integrated contexts, need to be analysed and interpreted as a whole through effective and integrative pipeline. 
   * By combining genomic, transcriptomic, and proteomic datasets with spatial context we gain a greater understanding of complex populations, and processes can be obtained which drive improved clinical diagnostics and therapies.

Sources:  <br>
https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6018996/ (read this for detailed info about each omic) <br>
https://nanostring.com/research-focus/spatial-multiomics/ (brief description of spatial multiomics)

***
## Use Cases: Raw, Processed and Summarised Data

![RDM#0245 Data Commons for WEHI ](https://github.com/WEHI-ResearchComputing/data-commons/assets/104125767/c35e97d8-7019-4917-bd62-8ab540b6f44f)


