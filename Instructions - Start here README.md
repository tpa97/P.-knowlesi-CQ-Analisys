## Analysis workflow

The analyses are organized into sequential steps, starting with data preparation and DESeq2 object construction, followed by exploratory analyses, gene expression assessment, and statistical comparisons.

### Recommended order of analysis

1. **Data preparation and DESeq2 object construction:** Start with `Table counts and DESeq2_object.R` to prepare the count matrix, organize sample metadata, and generate the DESeq2 object required for downstream analyses.

2. **Preliminary analysis:** Use `Number_of_genes_detected.R` to assess gene detection across samples.

3. **Quality control:** Run `PCA_and_heatmap.R` to explore sample distribution, clustering patterns, and variability across experimental conditions.

4. **Gene expression analysis:** Explore average gene expression and expression patterns across experimental conditions using the corresponding scripts.

5. **Reference gene selection:** Use `Control_gene_selection.R` to evaluate candidate reference genes.

6. **Differential expression analysis:** Perform statistical comparisons between experimental groups and time points using the corresponding scripts.

**Note:** The DESeq2 object generated in the first step serves as the starting point for the downstream analyses. Some scripts may require additional objects or intermediate results generated in previous steps. Please check the comments within each script before execution.
