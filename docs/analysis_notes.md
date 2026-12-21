# Analysis notes

## Project

scRNAseq-system-immunology-demo-2024102345

## Research field

Medical omics and systems immunology

## Data type

Single-cell RNA-seq

## Main software

- R
- Seurat
- dplyr
- ggplot2
- patchwork

## Input data

The input data should be stored locally in:

```text
data/raw/filtered_feature_bc_matrix/

QC parameters
min.cells = 3
min.features = 200
nFeature_RNA > 200
nFeature_RNA < 6000
percent.mt < 15

Dimensional reduction and clustering parameters
only.pos = TRUE
min.pct = 0.25
logfc.threshold = 0.25

Marker gene analysis
only.pos = TRUE
min.pct = 0.25
logfc.threshold = 0.25

Notes
These parameters should be adjusted according to species, tissue source, sequencing depth and biological question.

For human data, mitochondrial genes usually start with MT-.

For mouse data, mitochondrial genes usually start with mt-.


这个文件用于记录关键分析参数，方便后续：

```text
论文方法学撰写；
项目交接；
代码复现；
文章返修；
课题组内部检查。
