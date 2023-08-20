This page contains the summarization of the interview session on 15 August 2023 - Spatial Omics and Data Commons chat. The interview session can be accessed through [this link](https://wehieduau.sharepoint.com/:v:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Data%20Commons/2023%20Semester%202%20Client%20Interviews/Spatial%20Omics%20and%20Data%20Commons%20chat-20230815_140341-Meeting%20Recording.mp4?csf=1&web=1&e=uK598t).

***

## Participants
1. Elizabeth: Project Manager, associated with multi omics research
2. Jurgen: Postdoctoral researcher, a microscopy specialist, been into both wet lab and dry lab
3. Rowland
4. Natakon, Vanessa, Nigel

## Takeaway Points
- This discussion is only focused on spatial omics data, but in the big picture they would like to be able to store all types of data
- Data Common won’t solve all the problem we had, Not 1 size fit all solution
- The goal is rather hope to link all the platform + spatial omics data, keep track of each data (consistent) + collaborative
- We show Aquila because we want to present the idea of bringing data together in 1 place
- Spatial Omics Analysis Platform idea is quite brand new to the researchers ex: Aquila
> However, Aquila doesn’t cover all of the types of data that the researchers had hoped to (There are many more)

### Current Workflow
- They are currently testing 3 different technologies to determine the most suitable one for their project
- Cataloging and storage of data is important because all the data needs to be reconstructed later
- There are many databases on 1 server
- Use R, python
- Combine spatial data between different technologies
- Analyzed on Milton and the result can be stored somewhere else (but still in WEHI)
- Detailed Workflow: The raw data (clinical data) → sequencing (extract RNA, DNA from sample: determine order can also view gene expression level) → spatial (like spatial transcriptomics: sequenced while preserving its spatial location within the tissue)
- They stored data in folders sitting in the same server
> - With different technology: VISIUM, seqFISH
> - With different types of data: raw, processed, …
- They have a very detailed guideline to separate the file processed in that server

### Raw (FASTA, FASTQ), Processed (BAM, SAM), Analyzed 
- All data file won’t go through the same process
- For example, if the information is from 10x Platform → it would be a bunch of folder and files
- There’s also a mapping file between image and data → There’s a lot of different types of data over 1 sample

### Data Combination
- Spatial data and single-cell RNA sequencing (scRNA-seq) data are linked through a process known as spatial transcriptomics integration. This integration allows researchers to combine information about gene expression patterns from both spatially resolved data and scRNA-seq data, providing a more comprehensive understanding of the molecular characteristics of tissues.
- They would like to see data merge together (like above example)
- However, when using visualization, we have to use different tools for different files → This is why Aquila is interesting as they combined all types of data in the same website → However, it would be nice to do that within the same platform

### Current (To-be) System Plan
<img width="329" alt="Screenshot 2566-08-21 at 04 18 14" src="https://github.com/WEHI-ResearchComputing/data-commons/assets/44901743/a4aa3f6a-1aa6-4338-aa79-c5e5990a942d">
<img width="319" alt="Screenshot 2566-08-21 at 04 18 50" src="https://github.com/WEHI-ResearchComputing/data-commons/assets/44901743/38451141-e7eb-4d37-9c8b-9330e50b999a">

- Provide service for other, but the systems will be in-house
- Have data governance
- Combine data from different dataset (includes public dataset)
- Data of a patient is linked across different platform
- There’s different user that can access this platform: Data Researchers, Clinicians where their usage, access-level are different
