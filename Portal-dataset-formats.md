# cBioPortals format
* Check this documentation for various types: [ Documentation ](https://docs.cbioportal.org/file-formats/#introduction)

# [Aquila](https://aquila.cheunglab.org/) dataset format

### Background
Spatial omics is a technique that merges high-throughput molecular data such as gene expression, with the specific locations of these activities in a tissue. It produces a spatial omics dataset, which includes both molecular information and spatial coordinates, offering insights into the complex patterns of how genes and proteins function within their physical environment. This approach allows for understanding diseases, cellular development, and tissue structure by demonstrating **what** and **where** it is happening.

### Spatial Omics Data set
Aquila only collects publicly available data. For it to handle different types of spatial omics data, 3 files are required:
* **Region of interest (ROI)** file: a `.csv` file. Each line specifies the ROI that the cell belongs to. 
Example:
<img width="641" alt="image" src="https://github.com/WEHI-ResearchComputing/data-commons/assets/119104583/049048be-90e0-45b0-84c5-905a6cba3ced">

* **Cell info (spatial location)** file: a `.csv` file. The 2 columns are the X and Y coordinates of the cells, can add an extra column to specify cell type.
Example:
<img width="641" alt="image" src="https://github.com/WEHI-ResearchComputing/data-commons/assets/119104583/ca7ad13a-e049-4fd6-ba66-1fe7b447a32f">


* **Expression file**: a `.mtx` file. Each column is a gene, and the header is the gene name.
Example:
<img width="641" alt="image" src="https://github.com/WEHI-ResearchComputing/data-commons/assets/119104583/1716b700-cfe4-4348-b11f-529e33f493ce">

The top three lines of this file are header lines. The third line contains the total number of rows in all the three files in this folder (genes.tsv, barcodes.tsv, matrix.mtx).
The next lines (line number 4 onwards) have three columns:
- The first column refers to the "gene id" index.
- The second column refers to "cell id" index.
- The third column represents the total UMI count per cell and gene combination.

[ Relevant page for understanding the data in this file ](https://kb.10xgenomics.com/hc/en-us/articles/115000794686-How-is-the-MEX-format-used-for-the-gene-barcode-matrices)


All example images are from an Aquila dataset 
