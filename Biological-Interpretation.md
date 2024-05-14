## Important Genes
Two differential analysis were run, each identifying the ten most significant genes. By cross-matching these genes with the functional annotations from eggnogmapper, the function and role of the genes can be infered.


![Skärmavbild 2024-05-14 kl  18 23 42](https://github.com/ralfcat/Durian_fruit_genomeanalysis/assets/37572934/3c1aa6a3-cc89-4705-b319-f00f63d7cd02)

The table above shows the ten most significant genes in the tissue comparison in the Musang King cultivar.

![Skärmavbild 2024-05-14 kl  18 24 57](https://github.com/ralfcat/Durian_fruit_genomeanalysis/assets/37572934/dfb460b7-edeb-4757-8a75-99e814a6d6b7)

This table shows the ten most significant genes in the aril comparison between the Musang King and Monthong cultivar.

The "Genes" column is the unique names given by Braker and eggnogmapper to the gene. It is not something that is searchable and universal for each gene, it is simply included to allow for recognition of the gene in the heatmap. The "E-value" is a measure of significance, how likely it is find a similar match by chance with A low E-value score being prefered. "eggNog OGs" specifies the accession number used for Orthologus Groups (OGs) in the eggNOG database. The "Function" column specifies the function of the gene and was fetched from the eggNOG database by searching the OG-number. "Involved in sulfur processes", is rather self explanitory. It simply states wether the gene is known to participate in processes involving sulfur, mainly having the GO term "Sulfur compound metabolism". The final column, "Involved in ethylene processes", also states wether the gene is known to participate in ethylene related processes

## Sulfur and Ethylene Related Genes
According to the reference paper, sulfur and ethylene related pathways is what gives rise to the specific odor of the Durian fruit. More specifically, these are known to contribute to the production of volatile sulfur compounds (VSCs) which are what gives the fruit its odor. The eggNOG database provides a lot of collected information gathered from several databases, making it a good place to start looking for the function of the genes found. Each OG number for the significant genes were searched in the eggNOG database to find the function. Several genes, as can be seen in the table, did not have a known function assigned.

By checking the "functional profile" in the eggNOG database, more information regarding the function of the gene could be infered. This list all the GO terms the gene is involved in and also the frequency which they are involved. If a gene had a GO term related to sulfur or ethylene it got marked as "yes" in that specific column. As can be seen in the table, several genes were either related to sulfur pathways, ethylene pathways or both.

The most interesting gene to look at is gene "2603_t", also known as CBF1, since this gene is both related to sulfur and ethylene pathways. Its primary function in the eggNOG database is also noted as "ethylene-activated signaling pathway", which is what the reference paper mentions in relation to the production of VSCs. Looking at the heatmap created from the tissue comparison, it can be seen that "2603_t" is significantly downregulated in samples *SRR6040097* and *SRR6040094*. Looking at the metadata, it can be seen that these two samples are both from the aril and the Musang King cultivar. Intially, this makes no sense, since it would be expected that the sulfur and ethylene related genes to be upregulated in the aril. However, this could imply that the gene instead is involved in inhibiting these pathways and therefore inhibiting the production of VSCs. This would explain the level of downregulation in these samples, as well as explain the upregulation since these samples are either from a different cultivar or a different tissue.

As mentioned in the paper, ethylene production is connected to the ripening process of the durian fruit and its odor produciton. Meaning that if the samples were collected during different times in the ripening process, gene expression levels will naturally differ. This would make hard, if not impossible, to determine the genes responsible behind the odor production of the durian fruit. The paper also explicitly mentions the gene methionine gamma-lyas (MGL) as a prime associate of VSCs. None of the most significant genes could be linked to MGL in any apparent way.

## Overlap of Significant Genes
Both of the analysis were designed to find genes that are significantly over/underexpressed in the tissue/cultivar in relation to each other. Interestingly, there were no overlap of significant genes between the aril comparison and the tissue comparrison. This might seem counter intuitive, but it is important to remember that the odor of the durian fruit is not the only thing seperating the leaf tissue from the aril tissue etc. These tissues serve highly different purposes and therefore the gene expression levels are prone to be very different. However, looking at the heatmap, it can be seen that the samples *SRR6040097* and *SRR6040094* (both from Musang King and the aril) differ in some gene expression levels. As previously mentioned, this could be due to the samples being gathered at different stages of the ripening of the fruit.  

## Heatmap Analysis
For both heatmaps, there is a clear boundary line between the samples and up-downregulation. In the tissue comparison in the Musang King cultivar, there is a clear "inversion" of the expression of the genes between the aril samples (*SRR6040097* and *SRR6040094*) and the samples coming from leaf, root and stem. The same can be seen in the aril comparison, then between the aril samples from Musang King in relation to the aril samples from the Monthong cultivar. 

## Discepancies Between Project and Paper

The results were not the same in comparison with the reference paper. This is because the entire pipeline from denovo assembly to differential expression can vary greatly depending on software, flags used and by pure chance. 

## Conclusion
In conclusion, no gene was found to be deterministictly linked to the characteristic odor of the durian fruit. Some candidates were found, with the CBF1 gene being the most likely candidate due to its association with both sulfur and ethylene related pathways. However, more research would have to be done on this specific gene to draw any conclusion which is out of the scope of this project. The main contributor to the odor of the durian fruit was MGL according to the paper, however, this gene was not found to be significantly expressed in any of the samples provided. Though, it is worth noting that the article only postulates a possible relationship between MGL and VSCs and specifically mentions that further investigations has to be done to conclude anything.

FORTSÄTT SKRIVA OM GENERNA JAG HITTADE I HEATMAPSEN. GÖRA TVÅ TABELLER MED GENERNA DÄR JAG SPECIFICERAR TYP EVALUE, FUNCITON ETC. SEDAN SKRIVA MER OM VAD DOM HITTADE I REFERENS-ARTIKELN OCH SEN FÖRSÖKA MATCHA DET MED VAD JAG HITTADE. SKRIVA OM "VCF"(?) . SKRIVA OM GENE ONTHOLOGY PROCESSERNA KANSKE?  

VARFÖR HITTADE JAG INTE DET DOM HITTADE: ANALYSERADE BARA EN KROMOSOM (KROMOSOM 10), OM JAG SKULLE ANALYSERAT ALLT SKULLE JAG KANSKE FÅTT ETT MER NYANSERAT RESULTAT. 