Every run writes its metrics to `<output>/TreeForge/04_metrics/`.

---

## 1. `pipeline_summary.csv`

| Column | Description |
|---|---|
| `run_timestamp` | Timestamp when the run was initiated (format `YYYYMMDD_HHMMSS`). |
| `contig_count` | Total number of input contigs submitted to BLAST. |
| `mcl_count` | Number of gene clusters produced by MCL. |
| `mcl_inflation` | MCL inflation parameter used, controls cluster granularity. |
| `mcl_hit_frac` | Minimum BLAST hit fraction threshold applied before MCL. |
| `mcl_eval_power` | Negative log10 of the BLAST e-value cutoff (e.g. `5` → e-value ≤ 1e-5). |
| `total_iterations` | Number of tree-trimming/masking/cutting iterations executed. |
| `ortho1to1_count` | Number of strict 1-to-1 ortholog gene trees recovered after pruning. |
| `ortho_mi_count` | Number of maximum inclusion orthologs recovered after pruning. |
| `num_trees` | Number of gene trees passed to ASTRAL for species tree inference. |
| `finaltree` | Path to the final species tree file. |
| `super` | Whether a supermatrix (concatenation) tree was also produced. |
| `supermatrix_taxa` | Number of taxa in the supermatrix alignment. |
| `supermatrix_bp` | Total aligned length of the supermatrix in base pairs. |
| `bes_tree_count` | Number of BES trees generated. |
| `mean_gene_tree_log_likelihood` | Mean log-likelihood across all final gene trees (from IQ-TREE). |
| `mean_gene_tree_length` | Mean total branch length across all final gene trees. |
| `mean_pct_parsimony_informative` | Mean percentage of parsimony-informative sites across all final gene alignments. |
| `astral_mean_branch_support` | Mean local posterior probability across all internal branches of the ASTRAL species tree. |
| `astral_pct_branches_gt_0_95` | Percentage of internal branches with local posterior probability > 0.95. |
| `blast_time` | Wall time for the BLAST all-vs-all step. |
| `mcl_time` | Wall time for the MCL clustering step. |
| `iteration_time` | Total wall time summed across all alignment/tree-building iterations. |
| `prune_time` | Wall time for the pruning/ortholog-identification step. |
| `prank_time` | Wall time for final PRANK alignments and IQ-TREE gene trees. |
| `astral_time` | Wall time for ASTRAL species tree inference. |
| `total_time` | Total wall time for the entire pipeline. |

---

## 2. `iteration_flow.csv`

| Column | Description |
|---|---|
| `Iteration` | Iteration label (`iter_0`, `iter_1`, … , `Prune`). |
| `Input` | Number of clusters/trees entering this iteration. |
| `After_MAFFT` | Number of clusters that a MAFFT alignment was successfully produced. |
| `After_pxclsq` | Number of alignments after `pxclsq` cleaning. |
| `After_IQTree` | Number of cleaned alignments that IQ-TREE inferred a gene tree for. |
| `After_TrimTips` | Number of trees remaining after the tip trimming. |
| `After_MaskTips` | Number of trees remaining after the monophyletic/paraphyletic masking. |
| `After_CutBranch` | Total trees produced by the cut-branches step. |
| `To_Prune` | Number of trees sent to paralog pruning. |
| `To_Next_Iter` | Number of trees sent to the next iteration if there were trees modified in current iteration. |

---

## 3. `clustering_summary.csv`

| Column | Description |
|---|---|
| `stage` | Processing stage. |
| `contig_count` | Total input contigs. |
| `raw_blast` | Path to the raw BLAST output file. |
| `concatenated` | Path to the concatenated FASTA used as BLAST input. |
| `mcl_count` | Number of clusters produced by MCL. |
| `mcl_out` | Path to the MCL output file. |
| `ident_out` | Path to the identity-filtered output file used by MCL. |
| `blast_mcl_out` | Path to the minus-log-e-value file passed to MCL. |
| `mcl_inflation` | MCL inflation parameter. |
| `mcl_hit_frac` | Minimum BLAST hit fraction threshold. |
| `mcl_eval_power` | Negative log10 of the BLAST e-value cutoff. |
| `time` | Time in seconds for this stage. |

---

## 4. `mafft_summary.csv`

| Column | Description |
|---|---|
| `iteration` | Iteration count. |
| `input_clusters` | Number of clusters entering this iteration. |
| `aln_files` | Number of MAFFT alignment files produced. |
| `cln_files` | Number of `pxclsq` cleaned alignment files. |
| `iqtree_files` | Number of IQ-TREE gene trees inferred. |
| `time` | Time in seconds for the combined MAFFT + IQ-TREE step. |
| `success_rate` | Percentage of input clusters that yielded a gene tree. |

---

## 5. `tree_processing.csv`

| Column | Description |
|---|---|
| `iteration` | Iteration count (`iter_0`, `iter_1`, …). |
| `sub_stage` | Processing stage (`trim_tips`, `mask_tips`, or `cut_branches`). |
| `total_trees` | Number of trees entering the stage. |
| `trees_processed` | Number of trees processed. |
| `trees_skipped` | Number of trees skipped (e.g. too few taxa). |
| `error_count` | Number of trees that encountered errors during processing. |
| `cutting_threshold_relative` | Relative branch-length cutoff used for tip trimming. |
| `cutting_threshold_absolute` | Absolute branch-length cutoff used for tip trimming. |
| `written_files` | Number of subtrees written out to the next iteration. |
| `files_moved_to_prune` | Number of subtrees sent to the pruning stage. |
| `total_sequences` | Total number of individual sequences across all trees stages. |
| `modified_files_count` | Number of tree files that were actually modified. |
| `monophyletic_tips_masked` | Number of monophyletic tips masked. |
| `paraphyletic_tips_masked` | Number of paraphyletic tips masked. |
| `time` | Time in seconds for  of this iteration. |

---

## 6. `prune_metrics.csv`

| Column | Description |
|---|---|
| `total_trees` | Total number of trees entering the pruning step. |
| `ortho1to1_count` | Number of 1-to-1 orthologs trees. |
| `pruned_trees` | Number of trees from which orthologs were extracted via pruning. |
| `ortho_mi_count` | Number of maximum inclusion ortholog trees extracted during pruning. |
| `skipped_trees` | Number of trees skipped by the pruning (e.g. unresolvable topology). |
| `success_rate` | Percentage of input trees that had at least one ortholog. |
| `time` | Time in seconds for the pruning step. |

---

## 7. `final_alignment.csv`

| Column | Description |
|---|---|
| `stage` | Processing stage. |
| `fasta_from_tree` | Number of ortholog FASTA files extracted from trees and sent to PRANK. |
| `alignments` | Number of raw PRANK alignments. |
| `cleaned_alignments` | Number of PRANK alignments after `pxclsq` cleaning. |
| `prank_trees_generated` | Number of IQ-TREE gene trees inferred PRANK alignments. |
| `gene_trees` | Number of gene trees passed to ASTRAL. |
| `supermatrix_taxa` | Number of taxa in the supermatrix concatenation. |
| `supermatrix_bp` | Total aligned length of the supermatrix in base pairs. |
| `bes_tree_count` | Number of BES trees produced. |
| `time` | Time in seconds for this stage. |

---

## 8. `gene_tree_stats.csv`

| Column | Description |
|---|---|
| `gene_id` | Identifier of the gene cluster. |
| `num_sequences` | Number of sequences (taxa) in the alignment. |
| `num_sites` | Total number of alignment columns (bp). |
| `num_constant_sites` | Number of invariant sites. |
| `pct_constant` | Percentage of sites that are constant. |
| `num_parsimony_informative` | Number of parsimony-informative sites. |
| `pct_parsimony_informative` | Percentage of sites that are parsimony-informative. |
| `num_distinct_patterns` | Number of unique site patterns in the alignment. |
| `substitution_model` | Best-fit substitution model selected by ModelTest/IQ-TREE. |
| `log_likelihood` | Log-likelihood of the gene tree under the best-fit model. |
| `AIC` | Akaike Information Criterion score for model selection. |
| `AICc` | Corrected AIC (accounts for sample size). |
| `BIC` | Bayesian Information Criterion score for model selection. |
| `gamma_alpha` | Shape parameter (α) of the gamma rate-variation distribution. |
| `total_tree_length` | Sum of all branch lengths in the gene tree. |
| `internal_branch_length` | Sum of internal branch lengths only. |
| `pct_internal_length` | Internal branch length as a percentage of total tree length. |
| `cpu_time_s` | CPU time (seconds) consumed by IQ-TREE for this gene. |
| `wall_time_s` | Time in seconds for IQ-TREE for this gene. |

---

## 9. `alignment_quality.csv`

| Column | Description |
|---|---|
| `gene_id` | Identifier of the gene cluster. |
| `num_sequences` | Number of sequences in the cleaned alignment. |
| `alignment_length_bp` | Length of the cleaned alignment in base pairs. |
| `mean_gap_pct` | Mean percentage of gap/missing characters for each sequence in the cleaned alignment. |
| `max_gap_pct` | Maximum per-sequence gap percentage in the cleaned alignment. |
| `pct_missing_data` | Overall fraction of the alignment matrix that is gap/missing. |
| `sites_before_pxclsq` | Alignment length in bp before `pxclsq`. |
| `sites_after_pxclsq` | Alignment length in bp after `pxclsq`. |
| `pct_sites_retained` | Percentage of sites retained after `pxclsq`. |

---

## 10. `species_coverage.csv`

| Column | Description |
|---|---|
| `species` | Species/taxon label. |
| `gene_trees_present` | Number of final gene trees containing taxa. |
| `total_gene_trees` | Total number of final gene trees. |
| `coverage_pct` | Percentage of gene trees that include the taxa. |

---

## 11. `astral_branch_support.csv`

| Column | Description |
|---|---|
| `branch_topology` | Newick representation of the clade defined by this branch. |
| `num_gene_trees` | Number of gene trees that contain quartet support information for this branch. |
| `mean_local_posterior` | Mean local posterior probability for this branch across all supporting gene trees. |
| `median_local_posterior` | Median local posterior probability for this branch. |
| `min_local_posterior` | Minimum local posterior probability observed for this branch. |
| `max_local_posterior` | Maximum local posterior probability observed for this branch. |

---

## 12. `astral_summary.csv`

| Column | Description |
|---|---|
| `num_branches` | Total number of internal branches in the ASTRAL species tree. |
| `mean_support` | Mean local posterior probability across all internal branches. |
| `median_support` | Median local posterior probability across all internal branches. |
| `min_support` | Minimum local posterior probability across all internal branches. |
| `max_support` | Maximum local posterior probability across all internal branches. |
| `branches_gt_0.95` | Count of internal branches with local posterior probability > 0.95 (well-supported). |
| `branches_lt_0.50` | Count of internal branches with local posterior probability < 0.50 (poorly supported). |
| `pct_branches_gt_0.95` | Percentage of internal branches with local posterior probability > 0.95. |

---

## 13. `hcluster_metrics.csv`

| Column | Description |
|---|---|
| `Run_Timestamp` | Timestamp when the run was initiated (format `YYYYMMDD_HHMMSS`). |
| `Input_Files` | Number of input FASTA files provided to hcluster. |
| `BUSCO_Extraction_Count` | Number of BUSCO genes extracted from input files to build the guide tree. |
| `Gene_Clusters_Created` | Number of gene clusters created from BUSCO and used for guide tree input. |
| `Guide_Tree_Gene_Count` | Number of individual gene sequences represented in the guide tree. |
| `Guide_Tree_Depth` | Maximum depth of the hierarchical guide tree. |
| `Guide_Tree_Clades` | Number of internal clade nodes in the guide tree. |
| `Total_Input_Sequences` | Total number of sequences across all input files. |
| `Sequence_Clusters_Produced` | Number of sequence clusters produced by the identity clustering tool. |
| `Total_Sequences_Clustered` | Total number of sequences assigned to a cluster (including sequences represented by their centroid). |
| `Sequences_Unclustered` | Number of sequences that could not be assigned to any cluster. |
| `Clustering_Efficiency_Percent` | `Total_Sequences_Clustered / Total_Input_Sequences × 100`. |
| `Sequences_Per_Cluster_Mean` | Mean number of sequences per cluster. |
| `Clustering_Tool` | Clustering tool used. |
| `Identity_Threshold` | Sequence identity threshold used during clustering. |
| `Identity_Definition` | Identity definition mode used. |
| `Threads_Used` | Number of CPU threads allocated. |