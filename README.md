# LAM Drug Discovery - Bioinformatics Project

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
- Tool: AutoDock Vina / PyMOL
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