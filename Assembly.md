## Illumina FastQC Quality Control
FastQC was used to determine the quality and viability of the Illumina WGS reads. The reads provided were already trimmed and the adapters had been removed, however, it is still appropriate and important to check the quality of the reads. 
This is the command used for running FastQC:

*fastqc $input_file -o $output_directory -t 2*

The flag "-o" specifies the output directory and "-t 2" specifcies that its using 2 threads/cores.

![bild](https://github.com/ralfcat/Durian_fruit_genomeanalysis/assets/37572934/526aec90-add7-469f-8a7e-6acb81191c22)


## Pacbio assembly Flye

## Short reads mapping BWA


## Assembly polishing Pilon


## Assembly evaluation Quast


## Remove repeats Repeatmasker



