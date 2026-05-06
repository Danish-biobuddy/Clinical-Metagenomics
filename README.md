# Clinical-Metagenomics
# Genomic Characterization and Variant Analysis of Clinical *E. coli* Isolates

**Dissertation Project | Tata Institute for Genetics and Society (TIGS), Bangalore**

## Biological Question

> *What is the genomic basis of antimicrobial resistance and virulence in multidrug-resistant clinical Escherichia coli isolates — and do SNV patterns in virulence genes reflect phylogroup-specific pathogenic adaptation?*

---

## Study Highlights

| Metric | Value |
|---|---|
| Clinical isolates sequenced | 10 (8 retained after QC filtering) |
| Sequencing platform | Illumina NovaSeq 6000 (paired-end, 101 bp) |
| Total AMR genes identified | 32 unique genes across all isolates |
| MDR isolates | 8/8 (100%) |
| XDR isolates (blaNDM-5 + rmtB) | BUC51, BUC52, BUC57 |
| Total virulence genes screened | 56 |
| Core virulence genes (universal) | 9 (nlpI, terC, csgA, fdeC, gad, hha, yehB, yehC, yehD) |
| Total SNVs detected (virulence genes) | 1,652 across 10 target genes |
| Sequence types identified | ST131, ST648, ST14, ST410, ST2851, ST101 |
| Phylogroups identified | B2, F, C, B1 |

---

## Key Findings

### 1. Assembly & Annotation
- 8 high-quality genome assemblies retained (2 removed: BBC115, BUC49, coverage <50%)
- Genome sizes ranged from **4.8 – 5.6 Mbp**, consistent with expected *E. coli* range
- N50 values: **99 – 166 kbp** across isolates; CDS count: **4,520 – 4,958** per genome
- Functional annotation via Prokka identified CDS, rRNA, tRNA, tmRNA, and repeat regions

### 2. MLST & Phylogrouping
- **ST131 / Phylogroup B2 (BBC31)** — globally dominant MDR ExPEC clone
- **ST648 / Phylogroup F (BBC59)** — highest virulence gene count (37 genes); ESBL + macrolide resistant
- **ST14 / Phylogroup B2 (BBC76)** — only isolate carrying K1 capsule genes (*kpsMII_K1*, *neuC*) associated with neonatal meningitis
- **ST410 / Phylogroup C (BBC151, BUC48)** — emerging carbapenem-resistant clone; co-occurrence of ST410 in two independent isolates is clinically significant
- **ST101 / Phylogroup B1 (BUC51, BUC57)** — near-identical virulome and resistome; shared lineage or transmission event suggested
- **ST2851 / Phylogroup C (BUC52)** — highest AMR gene count (13); unique colicin gene cluster (*cib*, *cma*, *cvaC*)

### 3. Virulence Profile
- **9 core virulence genes** universally present: *csgA* (biofilm), *gad* (acid stress), *terC* (tellurite resistance), *yehBCD*, *fdeC*, *nlpI*, *hha*
- **BBC59 (ST648)** harbored the most diverse virulence repertoire (37 genes) including the complete afimbrial adhesin cluster (*afaA–afaE*), invasion genes (*eilA*, *tia*, *espY2*), and 8 iron acquisition genes
- **BBC76 (ST14)** uniquely carried *kpsMII_K1*, *neuC* (neonatal meningitis), and *usp* (uropathogenic-specific protein)
- **BBC31 (ST131)** showed a classic ExPEC virulence profile: *fimH*, *papA_F43*, *chuA*, *iutA*, iron siderophores, immune evasion (*traT*, *ompT*)
- **BUC52** was the only isolate carrying a conjugative colicin plasmid (*traJ*, *cib*, *cma*, *cvaC*, *hlyF*)

### 4. AMR / Resistome
- **All 8 isolates were MDR** (resistant to ≥3 antibiotic classes)
- Universal resistance backbone: beta-lactams (ESBL), aminoglycosides, sulfonamides, tetracyclines, trimethoprim
- **Critical findings:**
  - **BUC51, BUC57, BUC52** carried *blaNDM-5* (carbapenemase) + *rmtB* (pan-aminoglycoside resistance) → **XDR classification**
  - **BUC48** carried *blaOXA-181*, a community-acquired carbapenemase of increasing global concern
  - **BBC76 & BBC59** carried *aac(6')-Ib-cr* — bifunctional aminoglycoside + fluoroquinolone resistance enzyme
  - **BBC151** carried *blaCTX-M-15* + *qnrS1* — ESBL + plasmid-mediated quinolone resistance
  - AMR gene count per isolate: 7 (BBC151) to 13 (BUC52)

### 5. SNV Analysis in Virulence Genes
- **1,652 total SNVs** detected across 10 target genes: *chuA, csgA, fdeC, fimH, gadA, hlyE, ompT, terC, traT, yehB*
- **Most polymorphic genes:** *yehB* (380 SNVs), *gadA* (374 SNVs), *fdeC* (162 SNVs)
- **BBC31 (ST131)** harbored the highest SNV burden: **363 SNVs**
- **Phylogroup-restricted genes:**
  - *chuA* — all 142 SNVs exclusively in B2/F isolates (BBC31, BBC76, BBC59); zero in B1/C
  - *ompT* — absent/non-variable in 5 isolates; restricted to B2/F lineages
- **fimH allelic divergence:** BUC51/BUC57 (ST101, B1) carried 17 SNVs each vs. 1 SNV in most BBC isolates — functional implications for receptor binding specificity and uropathogenic tropism
- BUC51 and BUC57 showed near-identical SNV profiles (121 vs. 122 total), consistent with shared lineage

---

## Pipeline Overview

```
Raw FASTQ (Illumina NovaSeq 6000)
        │
        ▼
Quality Control — FastQC (pre + post trimming)
        │
        ▼
Adapter Trimming — Cutadapt v5.0 (min length 36, Q20)
        │
        ▼
Host Depletion — BWA-MEM → SAMtools (-f 4 unmapped)
        │
        ▼
E. coli Reference Alignment — BWA (NC_000913)
Filter: removed BBC115, BUC49 (<50% coverage)
        │
        ├──────────────────────────────────────┐
        ▼                                      ▼
De novo Assembly (SPAdes)          Targeted Variant Calling
QUAST quality assessment           BWA + BCFtools → VCF
Prokka annotation (GFF/GBK)        (10 virulence genes)
        │
        ├─────────────────────────────────────────────┐
        ▼                                             ▼
MLST (PubMLST)                            AMR Profiling
Phylogrouping (ClermonTyping)             ResFinder 4.7.2
Virulence profiling (VirulenceFinder 2.0) (80% ID, 60% cov)
```

---

## Tools & Versions

| Tool | Version | Purpose |
|---|---|---|
| FastQC | — | Quality control of raw reads |
| Cutadapt | v5.0 | Adapter trimming |
| BWA-MEM | — | Read alignment |
| SAMtools | — | BAM processing, host depletion |
| SPAdes | — | De novo genome assembly |
| QUAST | — | Assembly quality assessment |
| Prokka | — | Genome annotation |
| PubMLST | — | Sequence typing |
| ClermonTyping | — | Phylogrouping |
| VirulenceFinder | 2.0 | Virulence gene detection |
| ResFinder | 4.7.2 | AMR gene identification |
| BCFtools | — | Variant calling (SNVs) |
| BLAST | — | Sequence alignment (VF/ResFinder) |

---



## Clinical Significance

This study identifies three XDR isolates (BUC51, BUC52, BUC57) carrying *blaNDM-5* carbapenemase — resistance to last-resort antibiotics — in a clinical setting. The co-occurrence of ST410 in two independent isolates and the near-identical resistome of BUC51/BUC57 (ST101) raise concerns about transmission or shared plasmid pools in this clinical collection. These findings have direct implications for antibiotic stewardship and hospital infection control.

---



---

## Author

**Md Danish Ali**
📧 alid62348@gmail.com | 📞 +91 9507601951
🔗 [linkedin.com/in/danish-ali-b087411a6](https://linkedin.com/in/danish-ali-b087411a6)
