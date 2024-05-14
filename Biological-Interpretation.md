## Important Genes
Two differential analysis were run, each identifying the ten most significant genes. By cross-matching these genes with the functional annotations from eggnogmapper, the function and role of the genes can be infered.


![Skärmavbild 2024-05-14 kl  16 57 19](https://github.com/ralfcat/Durian_fruit_genomeanalysis/assets/37572934/84ae2565-8506-42af-9565-c51e76178b00)
-a4fb-7c8f34fc6a59)

The table above shows the ten most significant genes in the tissue comparison in the Musang King cultivar.

![Skärmavbild 2024-05-14 kl  17 04 00](https://github.com/ralfcat/Durian_fruit_genomeanalysis/assets/37572934/5da833f3-fd2d-4087-9eea-9b10d6a6e580)

This table shows the ten most significant genes in the aril comparison between the Musang King and Monthong cultivar.

The "Genes" column is the unique names given by Braker and eggnogmapper to the gene. It is not something that is searchable and universal for each gene, it is simply included to allow for recognition of the gene in the heatmap. The "E-value" is a measure of significance, how likely it is find a similar match by chance with A low E-value score being prefered. "eggNog OGs" specifies the accession number used for Orthologus Groups (OGs) in the eggNOG database. The "Function" column specifies the function of the gene and was fetched from the eggNOG database by searching the OG-number. The last column, "Involved in sulfur processes", is rather self explanitory. It simply states wether the gene is known to participate in processes involving sulfur, mainly having the GO term "Sulfur compound metabolism".

According to the reference paper, sulfur related processes is what gives rise to the specific odor of the Durian fruit. The eggNOG database provides a lot of collected information gathered from several databases, making it a good place to start looking for the function of the genes found. Each OG number for the significant genes were searched in the eggNOG database to find the function. Several genes, as can be seen in the table, did not have a known function assigned.

By checking the "functional profile" in the eggNOG database, more information regarding the function of the gene could be infered. This list all the GO terms the gene is involved in and also the frequency which they are involved. If a gene had the GO term "Sulfur compound metabolism" and the frequency was above one percent, it got marked as "yes" in that specific column in the tables above.

As can be seen in the tables, only one gene seemed to be significantly involved in sulfur compound metabolism. 

FORTSÄTT SKRIVA OM GENERNA JAG HITTADE I HEATMAPSEN. GÖRA TVÅ TABELLER MED GENERNA DÄR JAG SPECIFICERAR TYP EVALUE, FUNCITON ETC. SEDAN SKRIVA MER OM VAD DOM HITTADE I REFERENS-ARTIKELN OCH SEN FÖRSÖKA MATCHA DET MED VAD JAG HITTADE. SKRIVA OM "VCF"(?) . SKRIVA OM GENE ONTHOLOGY PROCESSERNA KANSKE?  

VARFÖR HITTADE JAG INTE DET DOM HITTADE: ANALYSERADE BARA EN KROMOSOM (KROMOSOM 10), OM JAG SKULLE ANALYSERAT ALLT SKULLE JAG KANSKE FÅTT ETT MER NYANSERAT RESULTAT. 