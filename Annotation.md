## FastQC on RNA-seq

## Trimmomatic RNA-seq

## RNA mapping Star
Before the genome could be annotated, the RNA seq reads was mapped to the masked genome produced by repeatmasker. *Star* is a software that can map these reads to the genome. Initially, the genome has to be indexed with Star, so the run time of the mapping is not too great. The mapped RNA seq data will later be used in *Braker* for the annotation of the genome.

### Command
STAR --runThreadN 8 \
     --runMode genomeGenerate \
     --genomeDir $GENOME_DIR \
     --genomeFastaFiles $GENOME_FASTA_FILES \
The command above generates the indexed genome. "runThreadN 8" specifies the threads/cores to 8, "runMode genomeGenerate" sets the mode to create genome indices, "genomeDir" is the output path and "genomeFastaFiles" is the path to the masked genome.

STAR --runThreadN 8 \
     --genomeDir $GENOME_DIR \
     --readFilesIn $read1 $read2 \
     --readFilesCommand zcat \
     --outFileNamePrefix $OUTPUT_DIR/${sample_name}_ \
     --outSAMtype BAM SortedByCoordinate
This command performs the actual mapping of the RNA seq data to the masked genome. "--readFilesIn $read1 $read2" specifies the input files containing the RNA seq reads, where read1 and read2 are placeholders for the forward and reverse reads respectively. "readFileCommand zcat" specifies that the input files are compressed and needs to be decompressed using zcat. "outFileNamePrefix" sets the specific outfile name. Finally, "outSAMtype BAM SortedByCoordinate" specifies the format of the output file to be in BAM format, aswell as it should be sorted by genomic coordinates. Having the output file in BAM format instead of SAM is highly appropriate when dealing with large genomic files, since BAM files are more compressed than SAM files.

## Annotation using Braker
To annotate the genome, *Braker* was used. 

## Functional annotation Eggnogmapper

