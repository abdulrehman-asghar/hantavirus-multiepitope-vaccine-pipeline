# In Silico Design of a Multi-Epitope Vaccine Against Pan-Old World Hantavirus
[![DOI](https://zenodo.org/badge/github/1517167111.svg)](https://doi.org/10.5281/zenodo.25771639)


An end-to-end immunoinformatics, structural modeling, molecular docking, normal mode analysis, immune simulation, and *in silico* cloning pipeline targeting Old World Hantaviruses (HTNV, PUUV, DOBV, SEOV) causing Hemorrhagic Fever with Renal Syndrome (HFRS).

**Author:** Abdul Rehman Asghar  
**Institution:** Department of Life Sciences, University of Management and Technology (UMT), Lahore  

---

## Pipeline Overview

![Pipeline Workflow](figures/01_pipeline_workflow.png)

## Repository Structure

```text
hantavirus-multiepitope-vaccine-pipeline/
├── 01_sequences_and_msa/       # Reference sequences, MAFFT/MEGA alignments
├── 02_epitopes/                # Screened B/T-cell epitopes & population coverage data
├── 03_construct_and_3d/        # Final 121-aa FASTA, ProtParam, secondary/3D models, validation
│   ├── Secondary_structure_outputs/PSIPRED_results/
│   └── validation_results/
├── 04_docking_and_nma/         # ClusPro Cluster 0, curated 5-chain complex, PDBePISA, iMODS
│   └── imods_results/
├── 05_simulation_cloning/      # C-ImmSim report, JCat codon optimization, SnapGene cloning
│   └── cimmsim_results/
└── figures/                    # Highlight publication figures
```

---

## Key Results Summary

### 1. Epitope Screening & Population Coverage
* Screened epitopes showed broad global and regional coverage across endemic Old World regions using IEDB Population Coverage.
* **Average combined coverage:** `53.48%` (SD: `10.64%`), average hit: `1.05`, PC90: `0.22`.

![Population Coverage Part 1](figures/02_population_coverage_summary_a.png)
![Population Coverage Part 2](figures/02_population_coverage_summary_b.png)


### 2. Multi-Epitope Construct & 3D Structural Validation
* **Length:** `121 aa` (`final_121aa_construct.fasta`)
* **Physicochemical properties (ProtParam):** Molecular weight `12,844.59 Da` | pI `9.16` | Instability index `36.16` | GRAVY `-0.409`
* **Homology Modeling & Refinement:** SWISS-MODEL (`6l2n.1.A`) refined via GalaxyRefine (Model 5: GDT-HA `0.9340`, RMSD `0.544`, Clash score `7.5`, Rama favored `92.9%`)
* **Validation (SAVES v6.1 & ProSA-web):** ERRAT `98.1132%` | PROCHECK `90.2%` favored / `0.0%` disallowed | Verify3D `58.33%` | ProSA Z-score `-3.59`

![Ramachandran Plot](figures/03_refined_3d_ramachandran.png)

### 3. Molecular Docking & Normal Mode Analysis (TLR4/MD-2)
* **Docking (ClusPro 2.0):** Cluster 0 lowest energy `-1058.4 kcal/mol` (69 members).
* **5-Chain Curated Complex (`complex_final.pdb`):** TLR4 (chains A/B), MD-2 (chains C/D), vaccine construct core `33–104` (chain E).
* **Interface Audit (PDBePISA):** Combined interface area `1,889.1 Å²`, `21` hydrogen bonds, `12` salt bridges.
* **Dynamics (iMODS):** Eigenvalue `3.099942e-5`.

![Docked Complex TLR4/MD-2](figures/04_docked_complex_tlr4_md2.png)
![iMODS Covariance Map](figures/05_imods_nma_summary.jpg)

### 4. Immune Simulation & *In Silico* Cloning
* **C-ImmSim (3-dose regimen; HLA `A0101`, `B0702`, `DRB1_0101`):** Robust secondary and tertiary `IgM`/`IgG1`/`IgG2` responses alongside elevated `IFN-γ` and `IL-2` levels leading to rapid antigen clearance.
* **Codon Optimization (JCat, *E. coli* K12):** `363 bp` sequence (`CAI = 1.0`, `GC = 55.92%`).
* **Cloning (SnapGene):** `375 bp` insert flanked by *NdeI* (`CATATG`) and *XhoI* (`CTCGAG`) cloned into `pET-28a(+)` yielding a **`5,659 bp`** recombinant plasmid.

![C-ImmSim Antibody Response](figures/06_cimmsim_antibody.jpg)
![SnapGene Plasmid Map](figures/07_snapgene_plasmid_map.png)
![Simulated Agarose Gel](figures/08_snapgene_agarose_gel.png)

---

## Key Tools Used
* **Sequence & Epitope Prediction:** MAFFT, MEGA12, IEDB, BepiPred-3.0, VaxiJen, AllerTOP, ToxinPred
* **Modeling & Validation:** ExPASy ProtParam, SOPMA, PSIPRED, SWISS-MODEL, GalaxyRefine, SAVES v6.1, ProSA-web, UCSF Chimera
* **Docking & Dynamics:** ClusPro 2.0, PDBePISA, iMODS
* **Simulation & Cloning:** C-ImmSim, JCat, SnapGene 8.2.2

