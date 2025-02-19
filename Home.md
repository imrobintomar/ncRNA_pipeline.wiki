# 🧬 **ncRNA Prioritization Pipeline – GitHub Wiki**

This wiki provides a comprehensive guide to using the **ncRNA Prioritization Pipeline**, which identifies and prioritizes non-coding RNAs (ncRNAs) involved in autoimmune and inflammatory pathways. The pipeline covers data generation, integration, feature engineering, and analysis.

---
## 📂 **Directory Structure**
```plaintext
ncRNA_pipeline/
├── .github/
│   └── workflows/
│       └── python-app.yml          # CI workflow for testing and linting
├── data/
│   ├── expression_data.csv         # Simulated expression data
│   ├── autoimmune_genes.csv        # Curated autoimmune pathway genes
│   ├── ncRNA_protein_interactions.csv # Predicted ncRNA-protein interactions
│   ├── snps.bed                    # SNP data in BED format
│   ├── ncrna.bed                   # ncRNA genomic locations in BED format
│   ├── snp_ncrna_proximity.txt     # SNP proximity results to ncRNAs
│   └── integrated_dataset.csv      # Final integrated dataset for analysis
├── scripts/
│   ├── generate_expression_data.py     # Simulates ncRNA expression data
│   ├── fetch_autoimmune_genes.py       # Downloads and processes autoimmune genes
│   ├── generate_protein_interactions.py# Predicts ncRNA-protein interactions
│   ├── generate_gwas_data.py           # Generates synthetic SNP data
│   ├── predict_secondary_structure.py  # Predicts ncRNA secondary structure
│   ├── analyze_rna_binding_motifs.py   # Analyzes RNA-binding motifs
│   └── integrate_data.py               # Integrates all generated data
└── requirements.txt
```

---
## ⚙️ **Setup & Installation**
1. **Clone the repository:**
   ```bash
   git clone https://github.com/imrobintomar/ncRNA_pipeline.git
   cd ncRNA_pipeline
   ```

2. **Create a virtual environment (optional but recommended):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

---
## 🚀 **Run the Pipeline**
Run the following scripts in sequence for complete data generation and integration:
```bash
cd scripts
python generate_expression_data.py
python fetch_autoimmune_genes.py
python generate_protein_interactions.py
python generate_gwas_data.py
python predict_secondary_structure.py
python analyze_rna_binding_motifs.py
python integrate_data.py
```
✅ **Output:** `data/integrated_dataset.csv` will be generated with features ready for ncRNA prioritization.

---
## 🧪 **Continuous Integration**
The pipeline uses GitHub Actions for automated testing and linting.

### 📄 **Workflow File:** `.github/workflows/python-app.yml`
```yaml
name: Python application

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python 3.10
        uses: actions/setup-python@v3
        with:
          python-version: "3.10"
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install flake8 pytest
          if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
      - name: Lint with flake8
        run: |
          flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
          flake8 . --count --exit-zero --max-complexity=10 --max-line-length=127 --statistics
      - name: Test with pytest
        run: |
          pytest
```

---
## 📝 **requirements.txt**
```txt
pandas
numpy
requests
pytest
flake8
bedtools
biopython
```

---
## 📊 **Features Included in the Final Dataset**
- **Expression Levels:** Simulated ncRNA expression profiles.
- **Autoimmune Gene Proximity:** Distance of ncRNAs to known autoimmune-related genes.
- **ncRNA-Protein Interactions:** Predicted interaction scores.
- **SNP Proximity:** Distance from ncRNAs to GWAS-identified SNPs.
- **Secondary Structure Scores:** Predicted stability measures.
- **RNA-Binding Motifs:** Presence of known RNA-binding motifs.

---
## 🖥️ **Visualization & Analysis**
Post-integration, use tools like Cytoscape or Python libraries (e.g., `networkx`, `matplotlib`) to visualize ncRNA-pathway interaction networks.

Example (in `scripts/visualize_network.py`):
```python
import networkx as nx
import matplotlib.pyplot as plt

G = nx.read_edgelist('../data/integrated_dataset.csv', delimiter=',', data=(('weight', float),))
plt.figure(figsize=(12, 10))
nx.draw_networkx(G, with_labels=True, node_color='skyblue', edge_color='gray', node_size=500)
plt.show()
```

---
## ✅ **Contributing**
Contributions are welcome! Submit a pull request or open an issue for suggestions.

---
## 📄 **License**
This project is licensed under the MIT License.

---
## 📬 **Contact**
For questions or feedback, please reach out at [itsrobintomar@gmail.com](mailto:itsrobintomar@gmail.com).
