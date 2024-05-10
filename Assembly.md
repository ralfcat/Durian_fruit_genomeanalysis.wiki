## Illumina FastQC Quality Control
FastQC was used to determine the quality and viability of the Illumina WGS reads. The reads provided were already trimmed and the adapters had been removed, however, it is still appropriate and important to check the quality of the reads. 
This is the command used for running FastQC:

*fastqc $input_file -o $output_directory -t 2*

The input file was a fastq file containing the reads, the flag "-o" specifies the output directory and "-t 2" specifcies that its using 2 threads/cores.

![bild](https://github.com/ralfcat/Durian_fruit_genomeanalysis/assets/37572934/526aec90-add7-469f-8a7e-6acb81191c22)

Looking at the image, it can be seen that the sequence quality per base is very good and the reads are appropiate to use in downstream analysis.

## Pacbio assembly Flye
To get a good genome assembly, both long reads from PacBio and short reads with Illumina will be used. For assembly of the long reads, *Flye* is used. Flye works by first filtering out contaminants and bad reads. Then it creates a very rough initial assembly using a de Brujin graph approach. de Brujin graphs breaks the reads down to a fixed k-mer size and portrays each k-mer as a node in a graph. If a k-mer is followed by a different k-mer in a read, than a line is drawn between those two nodes (directed edge). Visiting every node exactly once creates the de Bruijn graph. Flye uses a relative long k-mer size since it works with assembly of long reads. The next step for Flye is to map the repeats and use this to connect the disjoint contigs created in the first rough assembly with the de Brujin graph.

The command for running Flye was:

flye --pacbio-raw /home/victoe/Genome_analysis/Data/RawData/PacBio/SRR6037732_scaffold_10.fq.gz \
     --out-dir /home/victoe/Genome_analysis/Data/Assembly/PacBioAssembly \
     --threads 4  
The flag "-pacbio-raw" specifies that the long reads are raw from PacBio, "-out-dir" specifies the output directory and "-threads" specifies how many threads/cores to use.

By looking at the length of the contigs in the output file, it could be determined that the Flye assembly was successful. Longer contigs suggests a better assembly. The length of longest contig was 2915226 bases.


## Short reads mapping BWA
To get a more complete genome assembly, the short reads from Illumina were mapped to the PacBio assembly created by Flye. This was done using BWA with this command:

*bwa mem -t 2 $ASSEMBLY_PATH $READ1 $READ2 | \
samtools view -@ 2 -bu - | \
samtools sort -@ 2 -o $BAM_FILE

samtools index $BAM_FILE*

"mem" specifies the algorithm which BWA uses, which is usually suitable for 70bp to 1Mbp according to their documentation, "-t" is the number of threads/cores used.

BWA creates a SAM file as its output which can be very large. To adress this, samtools was used to first compress the SAM file into a BAM file. In further downstream analysis, the BAM file needs to be sorted and indexed which was also handled with samtools as can be seen in the command. This produces an indexed BAM, i.e. a BAI file.

## Assembly polishing Pilon
The BAI file from the short reads mapping with BWA was then put into Pilon for further polishing. 

## Assembly evaluation Quast


## Remove repeats Repeatmasker



