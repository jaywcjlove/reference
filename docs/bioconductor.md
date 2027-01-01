R 生信分析备忘清单
===

[Bioconductor](https://bioconductor.org/) 是 R 语言的生物信息学软件仓库，本清单列出序列、基因组区间、差异表达、富集分析和单细胞分析的常用写法
<!--rehype:style=padding-top: 12px;-->

入门
---

### 安装

```r
install.packages("BiocManager")

# 安装 Bioconductor 或 CRAN 的包
BiocManager::install(c("DESeq2", "GenomicRanges"))
```

```r
BiocManager::version()    # Bioconductor 版本
BiocManager::valid()      # 检查包的版本是否匹配
```

每个 Bioconductor 版本对应固定的 R 版本

### 常用的包
<!--rehype:wrap-class=row-span-2-->

包 | 用途
:- | :-
`Biostrings` | DNA、RNA、蛋白序列
`GenomicRanges` | 基因组区间
`rtracklayer` | 读写 BED、GTF、BigWig
`Rsamtools` | 读取 BAM
`VariantAnnotation` | 读取 VCF
`SummarizedExperiment` | 表达矩阵与样本信息
`DESeq2` / `edgeR` / `limma` | 差异表达
`AnnotationDbi` / `biomaRt` | 基因注释与 ID 转换
`clusterProfiler` | 富集分析
`Seurat`（CRAN） | 单细胞分析
<!--rehype:className=left-align-->

### 查看帮助

```r
browseVignettes("DESeq2")   # 包的教程
?GenomicRanges::GRanges     # 函数帮助
sessionInfo()               # 记录包版本
```

### 常见文件格式

格式 | 内容 | 坐标
:- | :- | :-
FASTA | 序列 | -
FASTQ | 测序读段与质量值 | -
SAM / BAM | 比对结果 | 从 1 / 从 0
BED | 区间 | 从 0 开始，不含终点
GTF / GFF | 基因注释 | 从 1 开始，含终点
VCF | 变异 | 从 1 开始
<!--rehype:className=left-align-->

`GRanges` 从 1 开始并包含终点，`import()` 读取 BED 时会自动转换

序列分析
---

### 创建序列

```r
library(Biostrings)

dna <- DNAString("ATGGCCTAA")
length(dna)               # 9
subseq(dna, 1, 3)         # ATG
complement(dna)           # TACCGGATT
reverseComplement(dna)    # TTAGGCCAT
translate(dna)            # MA*
```

### 多条序列

```r
set <- DNAStringSet(c(a = "ATGC", b = "GGGCC"))
width(set)                # 4 5
set[["a"]]                # 取出一条
letterFrequency(set, "GC", as.prob = TRUE)
```

`"GC"` 统计 G 与 C 之和，即 GC 含量

### 查找模式

```r
m <- matchPattern("GC", DNAString("GCATGCGC"))
start(m)                  # 1 5 7

countPattern("GNC", DNAString("GACGTC"),
             fixed = FALSE)   # 2，N 为任意碱基
vcountPattern("GC", set)      # 每条序列的次数
```

### 读写 FASTA

```r
fa <- readDNAStringSet("seqs.fa")
names(fa)
writeXStringSet(fa[width(fa) >= 5], "long.fa")
```

蛋白序列用 `readAAStringSet()`

基因组区间
---

### 创建 GRanges

```r
library(GenomicRanges)

gr <- GRanges(
  seqnames = c("chr1", "chr1", "chr2"),
  ranges = IRanges(start = c(100, 150, 300),
                   width = 100),
  strand = c("+", "-", "+"),
  score = c(5, 8, 3)
)
GRanges("chr1:100-199:+")    # 从字符串创建
```

### 访问与筛选

```r
seqnames(gr)
start(gr); end(gr); width(gr)
strand(gr)
gr$score                     # 元数据列
mcols(gr)                    # 全部元数据
gr[gr$score > 4]
gr[seqnames(gr) == "chr1"]
sort(gr)
```

### 变换区间

函数 | 说明
:- | :-
`shift(gr, 10)` | 平移 10 bp
`resize(gr, 50, fix = "center")` | 以中心调整为 50 bp
`flank(gr, 20)` | 上游 20 bp
`promoters(gr, 2000, 200)` | 启动子区域
`reduce(gr)` | 合并重叠区间
`gaps(gr)` | 未覆盖的区间
`disjoin(gr)` | 切成互不重叠的区间
<!--rehype:className=left-align-->

默认区分正负链，用 `ignore.strand = TRUE` 忽略

### 重叠

```r
peaks <- GRanges(c("chr1:120-160", "chr2:10-20"))

hits <- findOverlaps(peaks, gr)
queryHits(hits)              # peaks 的下标
subjectHits(hits)            # gr 的下标
countOverlaps(peaks, gr)     # 2 0
subsetByOverlaps(peaks, gr)  # 有重叠的 peaks
distanceToNearest(peaks, gr)
```

### 读写文件

```r
library(rtracklayer)

bed <- import("peaks.bed")
gtf <- import("genes.gtf")
genes <- gtf[gtf$type == "gene"]
genes$score <- 0             # BED 的分数不能为 NA
export(genes, "genes.bed")
```

格式由扩展名决定，也支持 `.gz` 和 BigWig

基因注释
---

### ID 转换

```r
library(org.Hs.eg.db)

mapIds(org.Hs.eg.db,
       keys = c("TP53", "BRCA1"),
       keytype = "SYMBOL",
       column = "ENSEMBL")
```

`mapIds` 每个基因默认只返回第一个结果

### 查询多列

```r
AnnotationDbi::select(
  org.Hs.eg.db,
  keys = c("7157", "672"),
  keytype = "ENTREZID",
  columns = c("SYMBOL", "GENENAME"))

columns(org.Hs.eg.db)        # 可用的列
```

写明包名可以避免与 `dplyr::select` 冲突

### 物种注释包

包 | 物种
:- | :-
`org.Hs.eg.db` | 人
`org.Mm.eg.db` | 小鼠
`org.Rn.eg.db` | 大鼠
`org.Dm.eg.db` | 果蝇
`org.At.tair.db` | 拟南芥
<!--rehype:className=left-align-->

### biomaRt 在线查询
<!--rehype:wrap-class=col-span-2-->

```r
library(biomaRt)

mart <- useEnsembl("genes", dataset = "hsapiens_gene_ensembl")
getBM(attributes = c("ensembl_gene_id", "hgnc_symbol", "chromosome_name"),
      filters = "hgnc_symbol",
      values = c("TP53", "BRCA1"),
      mart = mart)
```

用 `listAttributes(mart)` 和 `listFilters(mart)` 查看可用字段

表达矩阵
---

### SummarizedExperiment
<!--rehype:wrap-class=row-span-2-->

```r
library(SummarizedExperiment)

m <- matrix(1:12, nrow = 3,
            dimnames = list(paste0("g", 1:3),
                            paste0("s", 1:4)))
info <- DataFrame(
  group = c("a", "a", "b", "b"),
  row.names = colnames(m))

se <- SummarizedExperiment(
  assays = list(counts = m),
  colData = info)

assay(se, "counts")          # 表达矩阵
colData(se)                  # 样本信息
se$group                     # 样本信息的一列
se["g1", ]                   # 一个基因
se[, se$group == "a"]        # 一组样本
```

行为基因，列为样本；筛选时矩阵与样本信息保持同步

### 从 CSV 读取

```r
counts <- as.matrix(
  read.csv("counts.csv", row.names = 1))
coldata <- read.csv("samples.csv", row.names = 1)

# 样本顺序必须一致
coldata <- coldata[colnames(counts), , drop = FALSE]
```

### CPM 标准化

```r
library(edgeR)

cpm(counts)                  # 每百万计数
logcpm <- cpm(counts, log = TRUE)
```

差异表达
---

### DESeq2
<!--rehype:wrap-class=row-span-2-->

```r
library(DESeq2)

coldata$condition <- factor(
  coldata$condition,
  levels = c("ctrl", "treat"))  # 第一个为对照

dds <- DESeqDataSetFromMatrix(
  countData = counts,
  colData = coldata,
  design = ~ condition)

# 去除低表达基因
dds <- dds[rowSums(counts(dds) >= 10) >= 3, ]

dds <- DESeq(dds)
res <- results(
  dds,
  contrast = c("condition", "treat", "ctrl"),
  alpha = 0.05)
summary(res)
```

输入必须是未标准化的整数计数；有批次时使用 `design = ~ batch + condition`

### 结果列

列 | 说明
:- | :-
`baseMean` | 标准化计数的均值
`log2FoldChange` | log2 倍数变化
`lfcSE` | 倍数变化的标准误
`stat` | 统计量
`pvalue` | P 值
`padj` | 多重检验校正后的 P 值
<!--rehype:className=left-align-->

`padj` 为 `NA` 表示被独立过滤或含有离群值

### 筛选与导出

```r
df <- as.data.frame(res)
sig <- subset(df, padj < 0.05 &
                  abs(log2FoldChange) > 1)
sig <- sig[order(sig$padj), ]
write.csv(sig, "deg.csv")
```

### 收缩倍数变化

```r
resultsNames(dds)
shr <- lfcShrink(
  dds,
  coef = "condition_treat_vs_ctrl",
  type = "apeglm")
plotMA(shr)
```

需要安装 `apeglm`，用于排序和绘图

### edgeR

```r
library(edgeR)

group <- coldata$condition
y <- DGEList(counts, group = group)
y <- y[filterByExpr(y), , keep.lib.sizes = FALSE]
y <- normLibSizes(y)

design <- model.matrix(~ group)
fit <- glmQLFit(y, design)
qlf <- glmQLFTest(fit, coef = 2)
topTags(qlf)
```

### limma-voom

```r
library(limma)

v <- voom(y, design)
fit <- lmFit(v, design)
fit <- eBayes(fit)
topTable(fit, coef = 2, number = 10)
```

芯片数据已取对数，可跳过 `voom` 直接 `lmFit`

可视化
---

### PCA

```r
vsd <- vst(dds)              # 方差稳定变换
plotPCA(vsd, intgroup = "condition")
```

变换后的数据只用于可视化和聚类，不用于差异分析

### 火山图

```r
library(ggplot2)

df$sig <- !is.na(df$padj) & df$padj < 0.05 &
  abs(df$log2FoldChange) > 1

ggplot(df, aes(log2FoldChange, -log10(pvalue),
               colour = sig)) +
  geom_point(size = 1) +
  geom_vline(xintercept = c(-1, 1), linetype = 2) +
  theme_bw()
```

### 热图

```r
library(pheatmap)

top <- head(order(res$padj), 30)
pheatmap(
  assay(vsd)[top, ],
  scale = "row",             # 按基因标准化
  annotation_col = coldata["condition"])
```

富集分析
---

### GO 富集

```r
library(clusterProfiler)

data(geneList, package = "DOSE")   # 示例数据
genes <- names(geneList)[abs(geneList) > 2]

ego <- enrichGO(
  gene = genes,              # ENTREZID
  universe = names(geneList),
  OrgDb = "org.Hs.eg.db",
  ont = "BP",                # BP、MF、CC 或 ALL
  readable = TRUE)
head(as.data.frame(ego))
```

`universe` 为背景基因，应使用检测到的全部基因

### GSEA

```r
# 有名称、按降序排列的数值向量
geneList <- sort(geneList, decreasing = TRUE)

gse <- gseGO(
  geneList,
  OrgDb = "org.Hs.eg.db",
  ont = "BP")
```

使用全部基因的排序，无需设定差异阈值

### KEGG 与 ID 转换

```r
ids <- bitr(c("TP53", "BRCA1"),
            fromType = "SYMBOL",
            toType = "ENTREZID",
            OrgDb = "org.Hs.eg.db")

kk <- enrichKEGG(genes, organism = "hsa")
```

需要联网；人为 `hsa`，小鼠为 `mmu`

### 绘图

```r
library(enrichplot)

dotplot(ego, showCategory = 10)
barplot(ego, showCategory = 10)
cnetplot(ego)
gseaplot2(gse, geneSetID = 1)
```

单细胞分析
---

### 读取与质控

```r
library(Seurat)

mat <- Read10X("filtered_feature_bc_matrix/")
obj <- CreateSeuratObject(
  mat, min.cells = 3, min.features = 200)

obj[["percent.mt"]] <-
  PercentageFeatureSet(obj, pattern = "^MT-")
obj <- subset(
  obj, nFeature_RNA > 200 & percent.mt < 10)
```

小鼠线粒体基因使用 `^mt-`，阈值需要按数据调整

### 标准流程

```r
obj <- NormalizeData(obj)
obj <- FindVariableFeatures(obj)
obj <- ScaleData(obj)
obj <- RunPCA(obj)
obj <- FindNeighbors(obj, dims = 1:10)
obj <- FindClusters(obj, resolution = 0.5)
obj <- RunUMAP(obj, dims = 1:10)
DimPlot(obj, reduction = "umap", label = TRUE)
```

用 `ElbowPlot(obj)` 选择主成分数量

### 标记基因

```r
markers <- FindAllMarkers(obj, only.pos = TRUE)

FeaturePlot(obj, features = rownames(obj)[1:2])
VlnPlot(obj, features = rownames(obj)[1])
```

### 转换对象

```r
sce <- as.SingleCellExperiment(obj)
saveRDS(obj, "obj.rds")
obj <- readRDS("obj.rds")
```

另见
---

- [Bioconductor 官网](https://bioconductor.org/) _(bioconductor.org)_
- [DESeq2 教程](https://bioconductor.org/packages/release/bioc/vignettes/DESeq2/inst/doc/DESeq2.html) _(bioconductor.org)_
- [clusterProfiler 手册](https://yulab-smu.top/biomedical-knowledge-mining-book/) _(yulab-smu.top)_
- [Seurat 官方文档](https://satijalab.org/seurat/) _(satijalab.org)_
- [R 语言备忘清单](./r.md)
