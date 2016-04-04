# RNA-Seq-Pipeline

This script helps run RNA seq analysis for both Single end reads and Paired end reads in different mode.

The required inputs are:

* Read/reads (-r/-r1,-r2)

* Type (-t) to specify which mode (S=Slow, F=Fast, N=Novel)

* Output directory name

* Either index file or ref file to build index specific to the different modes


## Pre Processing Step

This is the first step in the pipeline. If you want to skip this step, you can use the --skippre option.
This steps, runs [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) for Quality Assessment and [Trimmomatic](http://www.usadellab.org/cms/index.php?page=trimmomatic) for Quality Control.

Optional parameters that the user can input are:

* -fk,--fastqck (int) : Set the kmer size for running fastqc [Default=7]

* --phred33|phred64 {phred33,phred64}
  
* --leading quality(int) : Specify the minimum quality to keep a base towards the start of the sequence [Default = 5]
  
* --trailing quality(int) : Specify the minimum quality to keep a base towards the end of the sequence [Default = 5]

* --headcrop length(int) : Specify the number of bases to remove, from the start of the read [Default = 0]
  
* --minlen length(int) : Specify the minimum lengths of read to keep [Default = 0]
  
* --window size(int) : Specify the number of bases to average across for sliding window [Default=0]
  
* --quality quality(int) : Specify the average quality required [Default = 0]
  
* --adapter <path to adapter file> : Specify the adapter file to use to clip from reads

## Indexing And Quantification: 

Depending on what kind of reads you want to process, use the following links:

* [Single End Read](https://bitbucket.org/vaishven/rna-seq-pipeline/wiki/Single%20End%20Read)

* [Paired End Read](https://bitbucket.org/vaishven/rna-seq-pipeline/wiki/Paired%20End%20Read)

## Post Processing:

The post processing step collects metrics from FastQC and alignment information if ran in slow and novel modes and combines them in a pdf along with Duplication Rate Graph for the reads.
You can enable this by using the -p or --post option.

If you want stats on ribosomal contamination, use the --ribosome option to specify the ribosomal bed file in order to calculate statistics of ribosomal content.