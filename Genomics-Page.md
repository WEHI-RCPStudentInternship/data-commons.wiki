This page contains basic high-level information about the more biological side of things :)

### Definitions of Gene Expressions  🧬 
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


***

### Measuring mRNA 🔬 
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

    * Interesting article if you want to know more about RNASeq: https://www.technologynetworks.com/genomics/articles/rna-seq-basics-applications-and-protocol-299461#:~:text=RNA%2Dseq%20(RNA%2Dsequencing,off%20and%20to%20what%20extent. TLDR: RNA-seq can tell us which genes are turned on in a cell, what their level of transcription is, and at what times they are activated or shut off. This allows scientists to understand the biology of a cell more deeply and assess changes that may indicate disease. RNAseq has its own advantages and disadvantages.