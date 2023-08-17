## Gene Ontology
```
if (!require("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install("clusterProfiler", version = "3.8")
BiocManager::install("pathview")
BiocManager::install("enrichplot")

library(clusterProfiler)
library(enrichplot)
library(ggplot2)

# Arabidopsis Database
AT_DB = "org.At.tair.db"
BiocManager::install(AT_DB, character.only = TRUE)
library(AT_DB, character.only = TRUE)
keytypes(org.At.tair.db)

# reading in data from deseq2
data = read.csv("Significant_Genes_max2.csv", header=TRUE)

head(data)

# we want the log2 fold change 
original_gene_list <- data$log2FoldChange

# name the vector
names(original_gene_list) <- data$Name

# omit any NA values 
gene_list<-na.omit(original_gene_list)

# sort the list in descending order
gene_list = sort(gene_list, decreasing = TRUE)

Gene_ontology <- gseGO(geneList=gene_list, 
             ont ="ALL", 
             keyType = "TAIR",  
             minGSSize = 3, 
             maxGSSize = 1000, 
             pvalueCutoff = 0.05, 
             verbose = TRUE, 
             OrgDb = org.At.tair.db)

dotplot(Gene_ontology, showCategory=10, split=".sign") + facet_grid(.~.sign)
```
### [Reference to Build Custom Database](http://yulab-smu.top/biomedical-knowledge-mining-book/clusterprofiler-go.html#clusterProfiler-go-supported-organisms)