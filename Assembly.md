This genome assembly follows a denovo approach with long PacBio WGS reads complemented with short Illumina WGS reads. The entire genome was not assembled, only scaffold 10 of the durian genome. The PacBio reads were assembled using Flye, with the Illumina short reads later being mapped to the PacBio assembly. Furthermore, Pilon and repeatmasker was used to finalize the assembly and to create a masked genome.

## Illumina FastQC Quality Control
FastQC was used to determine the quality and viability of the Illumina WGS reads. The reads provided were already trimmed and the adapters had been removed, however, it is still appropriate and important to check the quality of the reads. 
This is the command used for running FastQC:

### Command
*fastqc $input_file -o $output_directory -t 2*

The input file was a fastq file containing the reads, the flag "-o" specifies the output directory and "-t 2" specifcies that its using 2 threads/cores.

![bild](https://github.com/ralfcat/Durian_fruit_genomeanalysis/assets/37572934/526aec90-add7-469f-8a7e-6acb81191c22)

Looking at the image, it can be seen that the sequence quality per base is very good and the reads are appropiate to use in downstream analysis.

## Pacbio assembly Flye
To get a good genome assembly, both long reads from PacBio and short reads with Illumina will be used. For assembly of the long reads, *Flye* is used. Flye works by first filtering out contaminants and bad reads. Then it creates a very rough initial assembly using a de Brujin graph approach. de Brujin graphs breaks the reads down to a fixed k-mer size and portrays each k-mer as a node in a graph. If a k-mer is followed by a different k-mer in a read, than a line is drawn between those two nodes (directed edge). Visiting every node exactly once creates the de Bruijn graph. Flye uses a relative long k-mer size since it works with assembly of long reads. The next step for Flye is to map the repeats and use this to connect the disjoint contigs created in the first rough assembly with the de Brujin graph.

### Command

flye --pacbio-raw /home/victoe/Genome_analysis/Data/RawData/PacBio/SRR6037732_scaffold_10.fq.gz \
     --out-dir /home/victoe/Genome_analysis/Data/Assembly/PacBioAssembly \
     --threads 4  
The flag "-pacbio-raw" specifies that the long reads are raw from PacBio, "-out-dir" specifies the output directory and "-threads" specifies how many threads/cores to use.

By looking at the length of the contigs in the output file, it could be determined that the Flye assembly was successful. Longer contigs suggests a better assembly. The length of longest contig was 2915226 bases.


## Short reads mapping BWA
To get a more complete genome assembly, the short reads from Illumina were mapped to the PacBio assembly created by Flye.

### Command
*bwa mem -t 2 $ASSEMBLY_PATH $READ1 $READ2 | \
samtools view -@ 2 -bu - | \
samtools sort -@ 2 -o $BAM_FILE

samtools index $BAM_FILE*

"mem" specifies the algorithm which BWA uses, which is usually suitable for 70bp to 1Mbp according to their documentation, "-t" is the number of threads/cores used.

BWA creates a SAM file as its output which can be very large. To adress this, samtools was used to first compress the SAM file into a BAM file. In further downstream analysis, the BAM file needs to be sorted and indexed which was also handled with samtools as can be seen in the command. This produces an indexed BAM, i.e. a BAI file.

## Assembly polishing Pilon
After mapping the Illumina WGS reads to the PacBio Flye assembly, the resulting BAI file was put into *Pilon*. Pilon improves the genome assembly by correcting bases, misassemblies and filling gaps using the mapped reads.

### Command
java -Xmx14G -jar $PILON_HOME/pilon.jar \
    --genome $ASSEMBLY_PATH \
    --frags $BAM_DIR \
    --output $OUT_DIR/pilon_polished \
    --threads 2 \
    --changes
This command was used with Pilon/1.24. The flag "-XmX14G" specifies the memory allocated for Java being 14 G, "-jar" is used for specifying in which directory Pilon is contained, "-genome" specifies the path to the PacBio assembly obtained from Flye, "-frags" specifies the directory of the sorted BAM files obtained after the BWA alignment, "-output" is the output directory, "-threads" is how many threads/cores is being used and finaly "-changes" creates an additional output file that states all the changes Pilon made to the assembly. The command could be run without the "-changes" flag, but the additional output could potentially be of use for logging purposes if something goes wrong further down the line.

## Assembly evaluation Quast
Checking the quality of the assembly is a crucial step to ensure that the denovo assembly of the genome has been done correctly. Quast evaluates the quality of the genome by calculating metrics such as the number of contigs, the total length of all contigs, the largest contig size, N50 (a statistical measure of average contig size), and L50 (the smallest number of contigs that make up half of the genome size).

### Command
quast.py $POLISHED_ASSEMBLY_PATH  -o $OUT_DIR

Here, "$POLISHED_ASSEMBLY_PATH " is the path to the Pilon assembly and "-o" is the specified output directory. Quast can take reference genomes as well for better evaluation, however, since this project involves denovo assembly of the Durian fruit genome, no reference genome was used.

![bild](https://github.com/ralfcat/Durian_fruit_genomeanalysis/assets/37572934/7ca6b086-81d0-4153-93dd-79011a5c4a0d)
![bild](https://github.com/ralfcat/Durian_fruit_genomeanalysis/assets/37572934/6f17eb40-e43e-4769-88c6-c2f2b1d8ee9d)

The main takeaway from the table is the total number of contigs, longest contig, N50 and L50. Generally, a low number of contigs is prefered since its desirable to have the genome as "complete" as possible. The reads provided were from a single chromosome, thus making it possible, though implausible, to have a single contig. However, 488 contigs does not equal a bad assembly. It could be that some contigs just contains very little information. Therefore, looking at the N50 and L50 values is more suitable. The N50 statistic is defined as the length of the shortest contig which 50% of the entire assembly is contained in contigs of that length or longer. Put in simpler terms: Arrange the contigs in descending order of length. Calculate the cumulative sum of the lengths. The last contig that adds up to 50% of the total genome size is the N50 value. As can be seen in the table, the N50 value amounted to 525172, which shows that even though the number of contigs was high, the N50 value is still relativly large, which is an indicator of a good assembly

The L50 value is the smallest number of contigs that make up 50% of the total genome size. Coincidentally, the size of the smallest contig in the L50 is the N50 value.The L50 value was 14, meaning that at least 14 contigs out of the 488 was needed to make up 50% of the genome. This is also a relativly small number, further proving that the high number of contigs do not neccesairly indicate a poor assembly. A small L50 value points towards a good assembly.

## Remove repeats Repeatmasker
To remove repeat sequences in the assembly, Repeatmasker was used. 

### Command
RepeatMasker -pa 4 -dir $out_path $assembly_path

Here, "-pa 4" specifies the number of threads/cores, "assembly_path" is the path to the assembly obtained from Pilon and "out_path" specifies the output directory.

Repeatmasker identifies the repeat sequences and "masks" them by substituing them with 'N'. This is important later in the annotation state since only the CDS are desirable. 



