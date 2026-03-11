<h2><img src="https://i.imgur.com/kEuy7Sd.png" width="20" align="top">&ensp;Dependencies</h2>

- MAFFT
- MCL
- PRANK
- IQ-TREE2
- ASTRAL
- PHYX
- MMseqs2
- vsearch
- Python (>=3.7) with:

#### Ubuntu/Debian:
```bash
sudo apt-get install mafft mcl prank iqtree phyx vsearch mmseqs2
```

#### Python dependencies:
```bash
pip install -r requirements.txt
```
  - numpy
  - pysam
  - biopython
  - ete3
  - pyyaml
  - six
  - dataclasses; python_version < '3.7'

If you're using python 3.6 or below, there _**might**_ be errors when printing to the terminal.

<h2><img src="https://i.imgur.com/kEuy7Sd.png" width="20" align="top">&ensp;Installation</h2>

1. Clone the repository:
```bash
git clone https://github.com/ericbretz/TreeForge.git
cd TreeForge
```

2. Install Python dependencies:
```bash
pip install -r requirements.txt
```