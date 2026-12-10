# Bacterial Whole Genome Sequencing (WGS) Analysis

A reproducible bioinformatics workflow for **Bacterial Whole Genome Sequencing (WGS)** data analysis—covering raw read quality control, *de novo* assembly, genome quality assessment, taxonomic identification, functional annotation, antimicrobial resistance (AMR) & virulence profiling, and comparative phylogenomics.

---

## 📌 Overview

This repository contains scripts, configurations, and documentation for processing short-read (Illumina) and/or hybrid (Illumina + Oxford Nanopore / PacBio) bacterial sequencing datasets from raw `FASTQ` reads to publication-ready genomic insights.

### Key Analysis Steps
1. **Raw Read Quality Control & Filtering** (`FastQC`, `MultiQC`, `fastp` / `Trimmomatic`)
2. **Taxonomic Screening & Contamination Check** (`Kraken2` / `Bracken`)
3. ***De Novo* Genome Assembly** (`SPAdes` / `Unicycler` / `Flye`)
4. **Assembly Quality & Completeness Assessment** (`QUAST`, `CheckM2` / `BUSCO`)
5. **Genome Annotation** (`Bakta` / `Prokka`)
6. **Sequence Typing & Characterization** (`mlst`, serotype/plasmid typing)
7. **AMR, Virulence & Mobile Genetic Elements** (`AMRFinderPlus`, `ABRicate`, `ResFinder`, `VFDB`, `PlasmidFinder`)
8. **Core-Genome SNP Calling & Phylogenetics** (`Snippy`, `Panaroo` / `Roary`, `IQ-TREE`)

---

## 📂 Repository Structure

```text
bacteria-wgs-analysis/
├── data/
│   ├── raw/                  # Raw FASTQ files (not tracked in Git)
│   └── reference/            # Reference genomes & databases
├── scripts/                  # Pipeline and analysis scripts
├── envs/                     # Conda / Mamba environment YAML files
├── results/                  # Output directories (QC, assemblies, annotations, AMR, trees)
├── docs/                     # Additional notes and methodology details
└── README.md
```

---

## ⚙️ Prerequisites & Installation

### Requirements
- **OS:** Linux (Ubuntu / CentOS) or macOS / Windows WSL2
- **Environment Manager:** [Conda](https://docs.conda.io/) / [Mamba](https://mamba.readthedocs.io/) (or Docker / Singularity)

### Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/bacteria-wgs-analysis.git
   cd bacteria-wgs-analysis
   ```

2. **Create and activate the Conda environment:**
   ```bash
   conda env create -f envs/environment.yml
   conda activate bacteria-wgs
   ```
   *(Alternatively, install individual tools via `bioconda`:)*
   ```bash
   conda create -n bacteria-wgs -c conda-forge -c bioconda \
     fastqc multiqc fastp spades unicycler quast prokka mlst abricate ncbi-amrfinderplus snippy iqtree
   conda activate bacteria-wgs
   ```

---

## 🚀 Usage Workflow

### 1. Quality Control & Read Trimming
Assess raw read quality and trim adapters/low-quality bases:
```bash
fastqc data/raw/*.fastq.gz -o results/01_qc/
fastp -i data/raw/sample_R1.fastq.gz -I data/raw/sample_R2.fastq.gz \
      -o results/02_trimmed/sample_R1.trim.fastq.gz \
      -O results/02_trimmed/sample_R2.trim.fastq.gz \
      --html results/02_trimmed/sample_fastp.html
multiqc results/ -o results/01_qc/
```

### 2. *De Novo* Genome Assembly & Assembly QC
Assemble trimmed reads and evaluate contiguity (`N50`, total length, GC%):
```bash
spades.py -1 results/02_trimmed/sample_R1.trim.fastq.gz \
          -2 results/02_trimmed/sample_R2.trim.fastq.gz \
          --careful -t 8 -o results/03_assembly/sample/

quast.py results/03_assembly/sample/contigs.fasta -o results/04_quast/sample/
```

### 3. Genome Annotation
Predict coding sequences (CDS), rRNAs, tRNAs, and functional features:
```bash
prokka --outdir results/05_annotation/sample \
       --prefix sample \
       --cpus 8 \
       results/03_assembly/sample/contigs.fasta
```

### 4. MLST, AMR & Virulence Gene Detection
Determine sequence type (ST) and screen for resistance/virulence determinants:
```bash
# Multi-Locus Sequence Typing
mlst results/03_assembly/*/contigs.fasta > results/06_typing/mlst_summary.tsv

# Antimicrobial Resistance & Virulence Screening
amrfinder -n results/03_assembly/sample/contigs.fasta -o results/07_amr/sample_amrfinder.tsv
abricate --db resfinder results/03_assembly/*/contigs.fasta > results/07_amr/resfinder_summary.tsv
abricate --db vfdb results/03_assembly/*/contigs.fasta > results/07_amr/vfdb_summary.tsv
```

### 5. Variant Calling & Phylogenetics (Optional)
Generate core-genome alignment and maximum-likelihood phylogenetic tree:
```bash
snippy --cpus 8 --outdir results/08_snippy/sample \
       --ref data/reference/reference.gbk \
       --R1 results/02_trimmed/sample_R1.trim.fastq.gz \
       --R2 results/02_trimmed/sample_R2.trim.fastq.gz

snippy-core --ref data/reference/reference.gbk results/08_snippy/* --prefix results/09_phylogeny/core
iqtree -s results/09_phylogeny/core.full.aln -m GTR+G -bb 1000 -nt AUTO
```

---

## 📊 Expected Outputs

| Step | Output Files | Description |
| :--- | :--- | :--- |
| **QC** | `multiqc_report.html` | Consolidated raw and trimmed read quality metrics |
| **Assembly** | `contigs.fasta`, `scaffolds.fasta` | Assembled bacterial draft genome |
| **Assembly QC** | `report.tsv` / `report.html` | Total contigs, genome size, GC%, `N50` |
| **Annotation** | `.gff`, `.gbk`, `.faa`, `.ffn` | Annotated genomic features and protein sequences |
| **Typing & AMR** | `.tsv` summary tables | MLST sequence types, AMR genes, plasmids, virulence factors |
| **Phylogeny** | `.treefile` | Newick tree for visualization in iTOL / FigTree / Microreact |

---

## 📝 Citation & Acknowledgments

If you use this workflow, please cite the respective bioinformatics tools (`FastQC`, `fastp`, `SPAdes`, `QUAST`, `Prokka`/`Bakta`, `AMRFinderPlus`, `ABRicate`, `Snippy`, `IQ-TREE`).

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
