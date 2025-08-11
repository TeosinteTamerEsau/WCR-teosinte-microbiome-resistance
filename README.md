# WCR-teosinte-microbiome-resistance
Analysis scripts and data for "Domestication Compromised Microbiome-Mediated Resistance to Western Corn Rootworm in Maize" - Microbiome diversity analysis across wild teosinte, ancestral maize, and modern maize varieties
# Western Corn Rootworm Resistance in Teosinte: Microbiome-Mediated Defense Mechanisms

[![R](https://img.shields.io/badge/R-%3E%3D4.0-blue)](https://www.r-project.org/)
[![Python](https://img.shields.io/badge/Python-%3E%3D3.8-blue)](https://www.python.org/)

## 📋 Overview

This repository contains analysis scripts, data processing workflows, and supplementary materials for the research paper:

**"Domestication Compromised Microbiome-Mediated Resistance to Western Corn Rootworm in Maize"**

*Authors:* Esaú De la Vega-Camarillo¹'²'³, Cesar Hernández-Rodríguez¹, Sanjay Anthony-Babu²*, Julio S. Bernal³*

¹Instituto Politécnico Nacional, México | ²Texas A&M University, USA | ³Texas A&M University, USA

## 🔬 Abstract

Western corn rootworm (WCR) poses a $1+ billion annual threat to maize production. While modern maize is highly susceptible, wild teosinte exhibits superior resistance through mechanisms involving rhizosphere microbiomes. This study demonstrates that domestication progressively eroded microbiome-mediated defense mechanisms, with resistant teosinte recruiting 4x more beneficial bacteria than modern maize.

## 📊 Key Findings

- **31 vs 7-16 bacterial species** enriched in resistant vs susceptible accessions
- **85.4% vs 46.7%** root retention in resistant vs susceptible varieties  
- **22.5% vs 78.6%** larval survival rates
- **4x higher** microbial diversity in wild teosinte compared to modern maize

## 🗂️ Repository Structure
wcr-teosinte-microbiome-resistance/
├── README.md
├── data/
│   ├── raw/                    # Raw sequencing and phenotypic data
│   ├── processed/              # Cleaned and processed datasets
│   └── metadata/               # Sample information and experimental design
├── scripts/
│   ├── 01_data_preprocessing/  # Quality control and data cleaning
│   ├── 02_microbiome_analysis/ # Diversity and taxonomic analysis
│   ├── 03_statistical_tests/   # Statistical comparisons and modeling
│   ├── 04_visualization/       # Figure generation scripts
│   └── 05_functional_analysis/ # FAPROTAX and PICRUSt2 analysis
├── results/
│   ├── figures/                # Publication-ready figures
│   ├── tables/                 # Statistical results and summaries
│   └── supplementary/          # Supplementary materials
├── docs/
│   ├── experimental_design.md  # Study design and methodology
│   ├── analysis_workflow.md    # Step-by-step analysis guide
│   └── protocols/              # Laboratory protocols
└── environments/
├── requirements.txt        # Python dependencies
├── renv.lock              # R package versions
└── conda_environment.yml   # Conda environment
## 🚀 Getting Started

### Prerequisites
- R ≥ 4.0.0
- Python ≥ 3.8
- Git

### Installation

1. **Clone the repository:**
```bash
git clone https://github.com/esau-delavega/wcr-teosinte-microbiome-resistance.git
cd wcr-teosinte-microbiome-resistance

Set up R environment:

r# Install renv if not already installed
install.packages("renv")

### Restore R package environment
renv::restore()

### Set up Python environment:

bash# Create conda environment
conda env create -f environments/conda_environment.yml
conda activate wcr-microbiome

# Or use pip
pip install -r environments/requirements.txt
Quick Start Analysis
r# Load required libraries
source("scripts/00_setup/load_libraries.R")

# Run complete analysis pipeline
source("scripts/run_complete_analysis.R")

# Generate main figures
source("scripts/04_visualization/generate_main_figures.R")

### 📈 Main Results
Figure 1: Resistance Classification

Canonical centroid analysis separating resistant, intermediate, and susceptible accessions
86.15% variance explained by first two components

Figure 2: Microbiome Diversity Patterns

Alpha diversity comparison across plant groups and resistance categories
Significant differences in OTU richness and Shannon diversity

Figure 3: Taxonomic Enrichment

Differential abundance of beneficial bacteria in resistant vs susceptible accessions
Key taxa: Pseudomonas, Stenotrophomonas, Bacillus

Figure 4: Functional Predictions

FAPROTAX and PICRUSt2 analysis revealing defense-related pathways
Antimicrobial production and plant growth promotion functions

### 🔧 Analysis Workflow

Data Quality Control (scripts/01_data_preprocessing/)
Microbiome Community Analysis (scripts/02_microbiome_analysis/)
Statistical Testing (scripts/03_statistical_tests/)
Visualization (scripts/04_visualization/)
Functional Profiling (scripts/05_functional_analysis/)

Detailed workflow available in docs/analysis_workflow.md
### 📋 Experimental Design

23 accessions: 15 wild teosinte, 6 ancestral maize, 2 modern maize
Controlled greenhouse conditions: 27±1°C, 16:8 photoperiod
Western corn rootworm bioassays: 10 larvae per plant, 10-day exposure
Oxford Nanopore sequencing: 16S rRNA gene, rhizosphere samples
Triplicated design: 3 independent trials, 6 biological replicates

### 🤝 Contributing
We welcome contributions! Please see our Contributing Guidelines for details.
### 📄 Citation
bibtex@article{delavegacamarillo2024wcr,
  title={Domestication Compromised Microbiome-Mediated Resistance to Western Corn Rootworm in Maize},
  author={De la Vega-Camarillo, Esaú and Hernández-Rodríguez, Cesar and Anthony-Babu, Sanjay and Bernal, Julio S.},
  journal={[Journal Name]},
  year={2024},
  note={In preparation}
}
📞 Contact

Esaú De la Vega-Camarillo: esau.delavega@tamu.edu
Dr. Julio S. Bernal: julio.bernal@ag.tamu.edu
Dr. Sanjay Anthony-Babu: sanjay.antonybabu@ag.tamu.edu

### 📜 License
This project is licensed under the MIT License - see the LICENSE file for details.
