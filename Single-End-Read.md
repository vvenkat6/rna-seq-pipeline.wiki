# Single End Read

## Fast Mode:

This mode runs [Kallisto](https://pachterlab.github.io/kallisto/). In order to run Kallisto for single end mode, it is required to mention the mean fragment length (-l) and standard deviation (-s).

If you do not already have a kallisto index constructed, you can run the pipeline using --kref.

Example:


```
#!bash

./rnaseq.py -t F -r Sample_files/read1.fastq.gz --kref Sample_files/Sample_ref.fa -o kallTestSingle -l 100 -s 2
```
If you already have a kallisto index, you can use the --kindex option.

Example:

```
#!bash

./rnaseq.py -t F -r Sample_files/read1.fastq.gz --kindex ./rnaseq.py -t F -r Sample_files/read1.fastq.gz --kref Sample_files/Sample_ref.fa -o kallTestSingle -l 100 -s 2 -o kallTestSingle -l 100 -s 2
```

Other options that you can specify in this mode are:

* --kkmer kmer-size(int) : Specify the kmer length to be used [Default = 31]

* --kboost num(int) : Specify the number of bootstraps to perform [Default =0]

## Slow Mode
This mode runs [BWA](http://bio-bwa.sourceforge.net) and then quantifies the reads with [eXpress](http://bio.math.berkeley.edu/eXpress/).

If you do not have a BWA ref, you can make one by using the --bref option.

Example:

```
./rnaseq.py -t S -r Sample_files/read1.fastq.gz --bref Sample_files/Sample_ref.fa --out bwaSingleTest
```

If you alread have a BWA ref, you can use the --bindex option.

Example:

```
./rnaseq.py -t S -r Sample_files/read1.fastq.gz --bindex Sample_files/Sample_ref.fa --out bwaSingleTest
```

Other options that you can specify in this mode are:

* --algo {mem,bwasw,sampe} : Specify the algorithm to be used for algorithm [Default = mem]

* --strand {fr-stranded,rf-stranded,f-stranded,r-stranded} : Specify Strand option to run eXpress

## Novel Mode

Use the novel mode if you want to find novel transcripts. This mode uses [TopHat](https://ccb.jhu.edu/software/tophat/index.shtml) and [Cufflinks](http://cole-trapnell-lab.github.io/cufflinks/cufflinks/#fpkm-tracking-format)

The version of TopHat that this pipeline uses, needs a bowtie index. If you already have one, specify the base name of the index with the --bowindex option and run it.

Example:

```
./rnaseq.py -t N -r Sample_files/read1.fastq.gz --bowindex Sample_files/genome.fa --out topSingleTest -g Sample_files/genes.gtf 
```

If you do not already have a bowtie index, use the --bowref option to specify the reference genome and the pipeline will construct one.

Example:

```
./rnaseq.py -t N -r Sample_files/read1.fastq.gz --bowref Sample_files/genome.fa --out topSingleTest -g Sample_files/genes.gtf 
```

Other options that you can specify in this mode are:

* --libtype {fr-unstranded,fr-firststrand,fr-secondstrand,Na} : Specify the library type

* --bowmode {b2-very-fast,b2-fast,b2-sensitive,b2-very-sensitive} : Specify the bowtie mode

* -g,--gtf <path to file> : Enter the GTF file to be used for annotations
  
* -u,--multi-read-correct {True,False} : Use 'rescue method' for multi-reads(more accurate)
  
* -m,--mask-file <path to file> : Ignore all alignment within transcripts in this file
