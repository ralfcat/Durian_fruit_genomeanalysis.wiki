To analyze why the Durian fruit has its certain characteristics, differential expression is highly suitable. Since the data comes from different tissues as well as different cultivars of the Durian fruit (see *Metadata.csv*), comparing the expression levels across these could result in findings of genes that are specifically responsible of the fruits characteristics. DESeq2 was used for the differential expression analysis and HTSeq for generating the count files used in DESeq2.
## Gene count HTSeq
HTSeq is a Python library used to count the number of RNA-Seq reads aligning to each gene in a genome and it uses the structural annotation obtained from Braker to do this. It takes the GTF file obtained from Braker, as well as the BAM files from the Star mapping as its input. The  output of the script is a count file for each BAM file provided. HTSeq needs to be run before the actual differential expression analysis, since the count files are a required input for DESeq2. 
### Command
The command was executed with version htseq/2.0.2.

htseq-count -f bam -s no \
$BAM /home/victoe/Genome_analysis/Data/Annotation/braker_output2/GeneMark-ET/genemark.gtf > $(basename $BAM .bam).counts2.txt

The flag "f bam" specifies that the format of the input file is BAM and "s no" tells HTSeq that the reads are not strand specific, which is the case for this project. This needs to be specified due to the default being "s yes". The command then takes the GTF file obtained from Braker and also specifies the output name.
## Differential Expression DESeq2
DESeq2 is a package for R specifically intended for differential expression analysis. DESeq2 utilizes the metadata containing the information about the samples for its analysis, as well as the counts file obtained from HTSeq. 

Two different differential expression analysis was performed; Aril comparison between cultivars and tissue comparison within the Musang King 
cultivar.

### Command
The "command" for the Tissue comparison:
dds <- DESeqDataSetFromMatrix(countData = count_matrix,
                              colData = metadata,
                              design = ~ tissue)

keep <- rowSums(counts(dds) >= 10) >= 2 
dds <- dds[keep,]
# Run DESeq analysis
dds <- DESeq(dds)

The command for aril comparison:
dds <- DESeqDataSetFromMatrix(countData = count_matrix,
                              colData = metadata,
                              design = ~ Cultivar)

keep <- rowSums(counts(dds) >= 10) >= 2 
dds <- dds[keep,]
# Run DESeq analysis
dds <- DESeq(dds)

The "design" variable instructs DESeq2 to filter samples on a certain column in the metadata, in this case tissue or cultivar. "Keep" and the first "dds" removes genes that has low counts in two samples or more. By doing this, the data becomes less noisy and easier to analyze. Genes with low counts also can not be statistically analyzed as much as other genes can, thus giving risk of false results.

### Tissue Comparison in Musang King
From the samples provided, five of them were from the Musang King cultivar. Two of these samples were from the aril and the remaining three were from the leaf, root and stem. The aril of the fruit is of special interest due to the odor of the fruit coming from the aril and not the leaf, root or stem. Doing a differential expression analysis across these tissues will show which genes are under- respectively overexpressed. 

![bild](https://github.com/ralfcat/Durian_fruit_genomeanalysis/assets/37572934/ed19d0b9-b9ae-46ad-aa84-4059680c422d)

This volcano plot shows the log2 fold change (log2FC) plotted against the log10 adjusted p-value. A gene is classified as upregulated if the log2FC is greater 1 and the adjusted p-value is significant, i.e. <0.05. In contrast, a gene is classified as downregulated if the log2FC is lower than -1 and has a significant p-value (<0.05). Aril was used as the reference for this volcano plot.

More specifically, the plot shows 1306 genes with 81 of them being upregulated, 49 downregulated and the rest being not significant (p-value greater than 0.05). Meaning that 81 genes were upregulated in reference to the aril, while 49 were downregulated in reference to the aril. The biological purpose of a leaf, stem, root and aril varies alot. Therefore, it is highly likely that gene expression levels in these tissues will differ, which is what can be seen in the volcano plot above.


#### Heatmap of 10 Most Significant Genes

![bild](https://github.com/ralfcat/Durian_fruit_genomeanalysis/assets/37572934/a4ecc142-ae1f-4e6a-ad22-24ea516df5ac)

By extracting the ten most significant genes, i.e. the genes with the smallest p-values and significant fold changes, a heatmap was constructed. Every row in the heatmap represents a given name and the columns represent each sample. See *Biological Interpretation* for further analysis of the significant genes. 

### Aril Comparison Between Different Cultivars
The second differential expression analysis compared aril samples between the Musang King and Monthong cultivar. Comparing between two cultivars, where one of them has more odor than the other, can also result in findings of genes reponsible for the characteristics of the Durian fruit.
![bild](https://github.com/ralfcat/Durian_fruit_genomeanalysis/assets/37572934/ef7d920e-e0a6-40cf-a0c9-49892895bf24)

Here, only four genes were upregulated and five downregulated with the rest being not significant. The reason that such few genes are up/downregulated is that its the same tissue being compared. It is not likely that the genes expressed in the arils between the cultivars differs at a great level, in contrast to the previous analysis where the gene expression levels in the leaf and aril can differ a great deal.   

#### Heatmap of 10 Most Significant Genes

![bild](https://github.com/ralfcat/Durian_fruit_genomeanalysis/assets/37572934/38251b99-fb7b-4784-abde-f18f9ad90b0e)
The heatmap shows the ten most significant genes when comparing arils between the Musang King and Monthong culitvar. The rows in the heatmap represent a given gene and the columns represents the specific sample (see *Metadata.csv* for information regarding samples). See Biological Interpretation for further analysis of the significant genes.
### PCA
There were eight samples in total, each of them containing around 1300 genes with a significant gene count. This is a large dataset, which can be incrediby difficult to work with. By using PCA as dimensionality reduction, the samples can be compared to each other in gene expression levels. 

![bild](https://github.com/ralfcat/Durian_fruit_genomeanalysis/assets/37572934/dc30a04d-c024-4062-a4ef-a731c8dd7ca3)
The PCA plot visualizes the patterns in the gene expression data. It does this by reducing it to the two most informative components (PC1 and PC2). These components captures the greatest variance in the dataset with PC1 capturing 57% of the variability and PC2 capturing 31% of the variability among the samples. PC1 is thus the most significant source of variation among the samples, followed by PC2. 

There are some clear clusters of samples, indicating similarity in gene expression levels. Most of the aril samples tend to cluster to lower right of the PCA plot, with the exception of one of the aril samples from the Monthong cultivar. The reason behind this could be because of the way the samples were harvested. The outlier could have been potentially harvested while not ripe/over-ripe, which could explain the significant difference in the PCA plot. RNA-seq data in general is difficult to analyze, especially several samples of the same thing, since it requires the samples to have been gathered under the same conditions.

There is also a clear difference between arils and the other tissues. The other tissues are clustered in the top right, while all aril samples are on the lower end of the PC2 axis (y-axis). This can be attributed to the different functions of the tissues, which also affects gene expression levels.
