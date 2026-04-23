# Bulk RNA-seq Analysis — Zebrafish Case 1

Differential expression analysis between a control condition (CTRL) and a mutant condition (MUT), each in triplicate, using zebrafish (*Danio rerio*) RNA-seq data.

## Pipeline

1. **Load data** — import raw count matrix and build sample metadata
2. **DESeq2** — create DESeq object, filter low counts, run differential expression
3. **Visualize** — volcano plot, PCA, heatmap of top 50 DEGs

## Outputs

| Plot | Description |
|------|-------------|
| Volcano plot | Significant genes colored by direction (UP/DOWN) |
| PCA | Sample clustering by condition |
| Heatmap | Top 50 most significant DEGs, scaled expression |

## Dependencies

Run once in R to install:
```r
if (!requireNamespace("BiocManager", quietly = TRUE)) install.packages("BiocManager")
BiocManager::install("DESeq2")
install.packages(c("ggplot2", "pheatmap"))
```

## Usage

Open `bulk_rnaseq_cas1.ipynb` in Jupyter with an R kernel and run all cells top to bottom.

The input file `Data_BulkRNAseq/Raw_counts_cas1.csv` must be present.
