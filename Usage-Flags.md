<h2><img src="https://i.imgur.com/kEuy7Sd.png" width="20" align="top">&ensp;Usage</h2>

### Basic Usage

```bash
python treeforge.py -d /path/to/fasta/files
```

### Command Line Options

| Option | Short | Description | Default |
|--------|-------|-------------|---------|
| **Basic Parameters** | | | |
| `--input-dir` | `-d` | Directory containing FASTA files | Current directory |
| `--output-dir` | `-o` | Output directory | Same as input |
| `--iter` | `-i` | Number of MAFFT/Tree iterations | 5 |
| `--threads` | `-t` | Number of threads for parallel processing | 2 |
| `--clutter` | `-c` | Remove intermediate files after completion | False |
| `--subprocess-logs` | `-sl` | Save subprocess stdout/stderr to log files | False |
| **BLAST Stage** | | | |
| `--blast-evalue` | `-be` | BLAST E-value threshold | 10.0 |
| `--blast-max-targets` | `-bm` | BLAST max target sequences | 1000 |
| **MCL Stage** | | | |
| `--mcl-hit-frac-cutoff` | `-mf` | Hit fraction cutoff for MCL clustering | 0.3 |
| `--mcl-minimum-taxa` | `-mt` | Minimum taxa for MCL clustering | 4 |
| `--mcl-inflation` | `-mi` | MCL inflation parameter | 1.4 |
| `--mcl-perfect-identity` | `-mp` | Perfect identity threshold | 100.0 |
| `--mcl-coverage-threshold` | `-mc` | Coverage threshold for identical sequences | 0.9 |
| `--mcl-min-seq-length` | `-ml` | Minimum sequence length | 300 |
| **MAFFT Stage** | | | |
| `--mafft-maxiter` | `-mm` | MAFFT max iterations | 1000 |
| `--mafft-pxclsq-threshold` | `-mx` | pxclsq probability threshold (MAFFT) | 0.1 |
| `--mafft-thread-divisor` | `-md` | Thread division factor | 4 |
| **Tree Stage** | | | |
| `--tree-start-from-prev` | `-tg` | Use previous iteration's trees as IQ-TREE starting trees | False |
| `--tree-relative-cutoff` | `-tr` | Relative cutoff for trimming tips | 0.2 |
| `--tree-absolute-cutoff` | `-ta` | Absolute cutoff for trimming tips | 0.3 |
| `--tree-branch-cutoff` | `-tb` | Branch cutoff for cutting branches | 0.02 |
| `--tree-mask-paralogs` | `-tm` | Mask paraphyletic tips (y/n) | n |
| `--tree-outlier-ratio` | `-to` | Ratio threshold for outlier detection | 20.0 |
| `--tree-max-trim-iterations` | `-ti` | Maximum trimming iterations | 10 |
| `--tree-min-subtree-taxa` | `-ts` | Minimum taxa for valid subtrees | 4 |
| `--tree-min-leaves` | `-tl` | Minimum leaves for valid tree | 4 |
| **Prune Stage** | | | |
| `--prune-orthocutoff` | `-po` | Ortholog minimum taxa cutoff | 4 |
| `--prune-relative-cutoff` | `-pr` | Relative tip cutoff for pruning | 0.2 |
| `--prune-absolute-cutoff` | `-pa` | Absolute tip cutoff for pruning | 0.3 |
| `--prune-outlier-ratio` | `-por` | Outlier ratio for pruning | 20.0 |
| `--prune-max-trim-iterations` | `-pmt` | Max trim iterations for pruning | 10 |
| `--prune-min-tree-leaves` | `-pml` | Min tree leaves for pruning | 3 |
| **PRANK Stage** | | | |
| `--prank-seqtype` | `-ps` | Sequence type for PRANK (dna/aa) | aa |
| `--prank-pxclsq-threshold` | `-pp` | pxclsq probability threshold (PRANK) | 0.3 |
| `--prank-bootstrap` | `-pb` | IQ-TREE bootstrap replicates | 1000 |
| **Super Stage** | | | |
| `--super-bootstrap` | `-sb` | Supermatrix bootstrap replicates | 1000 |
| `--bes-support` | `-bs` | Molecular distance support threshold | 0.0 |
| `--super-matrix` | `-sm` | Output supermatrix tree | False |
| **HCluster Stage** | | | |
| `--hcluster-enabled` | `-hc` | Run Hierarchical Clustering | False |
| `--hcluster-id` | `-hi` | Clustering identity threshold | 0.9 |
| `--hcluster-iddef` | `-hid` | Clustering identity definition | 2 |
| `--hcluster-tool` | `-ht` | Clustering tool (`vsearch` or `mmseqs2`) | mmseqs2 |
| `--hcluster-tree` | `-hg` | Path to a custom guide tree (skips guide tree generation) | - |
| `--hcluster-use-busco` | `-hub` | Use BUSCO-filtered files for clustering | False |
| **BUSCO Stage** *(used with HCluster)* | | | |
| `--busco-evalue` | `-bce` | DIAMOND E-value threshold for BUSCO extraction | 1e-5 |
| `--busco-max-targets` | `-bct` | DIAMOND max target sequences for BUSCO | 1 |
| `--busco-coverage-threshold` | `-bcc` | Coverage threshold for BUSCO hits | 0.5 |
| **Configuration** | | | |
| `--config` | | Path to configuration file | - |
| `--config-create` | | Create default configuration file | - |
| `--config-save` | | Save current arguments to config.yaml | - |
| **Utility** | | | |
| `--version` | `-v` | Print version | - |