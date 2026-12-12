# LAM Drug Discovery - Bioinformatics Project## LAM Bioinformatics Analysis - Final Project

This project identifies key genes, pathways, and potential drugs for Lymphangioleiomyomatosis (LAM) using public RNA-seq data (GSE120490).

**Key Findings:**
* Top Hub Genes: LOX, SERPINE1, CDH1, CDH2, MFAP5
* Key Pathway: TGF-beta drives EMT and ECM remodeling
* Potential Drugs: PRIMAQUINE (targets LOX) and ORLISTAT (targets SERPINE1)

Dataset: GSE120490 | Tools: GEO2R, Enrichr, STRING, DGIdb

## The Problem
Lymphangioleiomyomatosis (LAM) is a rare, progressive lung disease that affects almost exclusively women.
It is caused by mutations in TSC1 / TSC2 genes, leading to over-activation of mTOR pathway and uncontrolled growth of LAM cells in the lungs.

The only approved drug, Sirolimus, only slows the disease. It is not curative, and the disease returns after stopping treatment.

## My Goal
To use Bioinformatics + Drug Discovery to find a better drug / drug combination for LAM patients, targeting the TSC2 / mTOR pathway.

## My Approach

**1. Genomics Analysis**
- Dataset: GSE12027 (14 LAM patients vs 11 controls)
- Tool: GEO2R / Python / R
- Target: Identify differentially expressed genes (DEGs) in LAM, focusing on TSC1, TSC2, VEGF-D, PMEL, ACTA2

**2. Target Selection**
- Main Target: mTOR protein (PDB)
- Secondary Targets: FKBP12, VEGF-D, Autophagy pathway

**3. Drug Discovery - Molecular Docking**
- Tool: AutoDock Vina / PyMOL## Results### Pathway Enrichment (Enrichr)### Drug Prediction (DGIdb)

Drug-gene interactions for hub genes:

**LOX:**
* PRIMAQUINE - Approved
* CCT365623 - Inhibitor
* COMPOUND 21B - Inhibitor

**SERPINE1:**
* ARGIPRESSIN - Approved
* EPIRUBICIN HYDROCHLORIDE - Approved
* CETRORELIX - Approved
* ORLISTAT - Approved
* LINITANIB - Not Approved

Interpretation: LOX and SERPINE1 are druggable targets. PRIMAQUINE and ORLISTAT are FDA-approved drugs that could be repurposed for LAM treatment.

Top enriched pathways from Top 20 DEGs:

* **Extracellular Matrix Organization** (Reactome) - ECM remodeling, LOX, MFAP5
* **Epithelial to Mesenchymal Transition - EMT** (Reactome / MSigDB Hallmark) - CDH1 / CDH2 switch
* **TGF-beta Signaling** (MSigDB Hallmark / WikiPathways) - SERPINE1 activation
* **Hippo Signaling Pathway** (KEGG) - cell proliferation

Interpretation: TGF-beta drives EMT and ECM remodeling in LAM, with LOX and SERPINE1 as central mediators.

### Protein-Protein Interaction Network

![STRING Network](string_network.png)

**Hub Genes identified from GSE12027 (14 LAM vs 11 Controls):**

* LOX - central hub, connected to ECM remodeling
* CDH1 / CDH2 - cell adhesion, EMT
* SERPINE1 - TGF-beta / fibrosis pathway
* MFAP5 - extracellular matrix
* MYH11 - smooth muscle contraction

Top 20 DEGs: CDH2, CXCL6, ANXA10, MFAP5, RPS4Y1, DCBLD2, PAPPA, TFPI2, SERPINE1, LOX, MYH11, RGS1, SEPP1, TMOD1, ID1, SFTPB, CDH1, HTR2B, OGN, IGLC1
- Drugs tested: Sirolimus (reference), Everolimus, Hydroxychloroquine, Simvastatin
- Goal: Find a drug with higher binding affinity than Sirolimus, or a combination that blocks 2 pathways at once.

## Tools Used
- Python, R
- BLAST, GEO2R
- AutoDock Vina, PyMOL
- PubChem, NCBI, PDB, DrugBank

## Status
🚧 In Progress - Step 1: Genomics Analysis

## Author
Zoba - Bioinformatics | Genomics | Drug Discovery
