# BCB5460-Spring2026-Project-Wellington

## **Project Overview**

This repository documents the computational replication of the study:  

**["Developmental regulation of endothelial-to-hematopoietic transition from induced pluripotent stem cells"](https://www.cell.com/stem-cell-reports/fulltext/S2213-6711(25)00245-0)** *Published in Stem Cell Reports (2025).*



Our group analyzed the single-cell transcriptomic data from this study to investigate the molecular barriers preventing induced pluripotent stem cells (iPSCs) from becoming bona fide hematopoietic stem cells (HSCs). We specifically focused on the **Endothelial-to-Hematopoietic Transition (EHT)**.

---



## **Repository Architecture**

The repository is organized into distinct directories, each mapping to a specific stage of the [Wellington et al. 2024](https://github.com/FredHutch/Wellington-et-al-2024) analysis pipeline.



### **Directory Summaries**



* **`cellranger/`**

    * **Task:** Raw Data Alignment.

    * **Method:** We utilized the **Cell Ranger** pipeline to process raw FASTQ files for the Zeng et al. and 10X iPSC datasets.

    * **Workflow:** Automated scripts perform genome alignment and UMI counting to generate gene-expression matrices, which are then converted into `cell_data_set` (CDS) objects.



* **`figure-01_sciRNAseq/`**

    * **Task:** *In Vivo* Baseline Mapping.

    * **Method:** Applied **Monocle 3** and **ggplot2** to the sci-RNA-seq embryo atlas.

    * **Workflow:** We used a custom `gene_group_scoring` function to identify Endothelial and Hematopoietic populations, generating the "EHT Bridge" time-course (Figures 1C, 1E) and the Transcriptional Divergence bar chart (Figure 1F).



* **`figure-02_supp-figure-02_iPS-10X/`**

    * **Task:** *In Vitro* Replication.

    * **Method:** Characterization of Day 8 iPSCs using marker scoring and manual cluster annotation.

    * **Workflow:** We utilized `pheatmap` and `plot_cells` to visualize marker expression. A key step involved sub-clustering **Cluster 26** into 26a (Late HE) and 26b (Erythro-myelo precursors) to identify the HSC-competent populations.



* **`figure-03_supp-figure-03_integration/`**

    * **Task:** Dataset Integration & Label Transfer.

    * **Method:** Attempted integration of iPSC data with the [Calvanese et al. 2022](https://www.nature.com/articles/s41586-022-04571-x) human embryo dataset.

    * **Workflow:** We used **Seurat** anchors to merge datasets. This directory contains our documentation on **barcode desynchronization** issues that served as a major roadblock to replication.



* **`figure-04_DEA/` & `figure-05_DEA_and_Visuals/`**

    * **Task:** Functional Genomics.

    * **Method:** Differential Expression Analysis (DEA) and Gene Ontology (GO) Enrichment.

    * **Workflow:** Using `top_markers` in Monocle 3 and **clusterProfiler**, we identified genes uniquely upregulated in embryonic cells, revealing signaling pathways (like FGF) that are misregulated in iPSCs.



---



## **Technical Insights & Reproducibility**



### **Successes**

* **High Fidelity Replication:** We successfully reproduced the UMAP clusters and marker gene gradients (RUNX1, CD34, SPN, DLL4) for Figure 1 and Figure 2.

* **Custom Functions:** We successfully implemented and documented the author's `gene_group_scoring` function to quantify biological signatures.



### **Challenges (Troubleshooting)**

* **Namespace Conflicts:** We documented a common R error where `AnnotationDbi::select` masked `dplyr::select`. We solved this by using explicit namespace calls (`dplyr::select`).

* **Barcode Mismatch (Fig 3):** We identified that the author's script relies on modified barcodes with suffixes (`_7`) and prefixes (`wk5_1_`) that were not present in the provided metadata. 

* **Empty Object Bug:** We diagnosed a "blank plot" error caused by a typo in the author's script (missing pluralization in `calvanese_cell_types_complete`), which we corrected to enable data mapping.



---



## **How to Use This Repo**



1.  **Code:** Commented R scripts are located in the `/code` directory.

2.  **Data:** Due to file size limitations, RDS objects are not hosted here. Please refer to the `/data` directory for a `links.txt` file containing paths to the source data on GEO and Google Drive.

3.  **Figures:** Side-by-side comparisons of our replicated figures versus the published panels are in the `/results` section of the paper.



---



## **Group Information**

* **Prince Ameyaw** 

* **Min Jung Kwon**

* **Yining Fu**

*Submitted as part of the **BCB5460 Spring 2026** course at Iowa State University.*



---



**Does this README cover all the sections you need for your final submission on May 8th?**
