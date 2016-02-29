# 7. NGS Processing: QC, Mapping, etc
## Getting data in

You can data in Galaxy using one of five ways:

 1. [From your local computer](https://vimeo.com/120901536) | This works best for small files.
 2. [From FTP](https://vimeo.com/120972739) | The FTP mechanism allows transferring large collections of files. This is the preferred mechanism for uploading large datasets to Galaxy.
 3. [From the web](https://vimeo.com/120973708) | Upload from the web works when URL (addresses) of data files are known
 4. [From EBI short read archive)](https://vimeo.com/121187220) | This is the best way to upload published datasets deposited to EBI SRA. The problem is that not all datasets are available from EBI. #5 below explain how to deal with NCBI SRA datasets
 5. [Fooling NCBI SRA to produce fastq on the fly](https://vimeo.com/121190377) | A tricky but reliable way to get few datasets from NCBI SRA

### Fastq manipulation and quality control | [Video](https://vimeo.com/123453134) | [History](https://test.galaxyproject.org/u/anton/h/fastqc)

One of the first steps in the analysis of NGS data is seeing how good the data actually is. [FastqQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is a fantastic tool allowing you to gauge the quality of fastq datasets (and deciding whether to blame or not to blame whoever has done sequencing for you). 

 A. Excellent | B. Hmmm...OK
:--|:---
![](https://galaxyproject.org/ngs101/good_fq.png) | ![](https://galaxyproject.org/ngs101/bad_fq.png)

Here you can see FastQC base quality reports (the tools gives you many other types of data) for two datasets: **A** and **B**. The **A** dataset has long reads (250 bp) and very good quality profile with no qualities dropping below [phred score](http://www.phrap.com/phred/) of 30. The **B** dataset is significantly worse with ends of the reads dipping below phred score of 20. The **B** reads may need to be trimmed for further processing. 

### FastQ has many faces

[FastQ](http://en.wikipedia.org/wiki/FASTQ_format) is not a very well defined format. In the beginning various manufacturers of sequencing instruments were free to interpret fastq as they saw fit, resulting in a multitude of fastq flavors. This variation stemmed primarily from different ways of encoding quality values as described [here](http://en.wikipedia.org/wiki/FASTQ_format). Today, [fastq Sanger](http://www.ncbi.nlm.nih.gov/pubmed/20015970) version of the format is considered to be the standard form of fastq. Galaxy is using fastq sanger as the only legitimate input for downstream processing tools and provides [a number of utilities for converting fastq files](http://www.ncbi.nlm.nih.gov/pubmed/20562416) into this form (see `NGS: QC and manipulation` section of Galaxy tools). 

## Mapping your data

Mapping of NGS reads against reference sequences is one of the key steps of the analysis. Basic understanding of how mapping works is just as important as knowing the effects of temperature and magnesium concentration on PCR reaction performance. Below is a list of key publications highlighting basic principles of current mapping tools:

Year | Publication 
----:|:------------
2009 | How to map billions of short reads onto genomes? - [Trapnell & Salzberg](http://www.nature.com/nbt/journal/v27/n5/full/nbt0509-455.html)
2009 | Bowtie 1 - [Langmead et al.](http://genomebiology.com/content/10/3/R25)
2012 | Bowtie 2 - [Langmead and Salzberg](http://www.nature.com/nmeth/journal/v9/n4/full/nmeth.1923.htm)
2009 | BWA - [Li and Durbin](http://bioinformatics.oxfordjournals.org/content/25/14/1754.long)
2010 | BWA - [Li and Durbin](http://bioinformatics.oxfordjournals.org/content/26/5/589)
2013 | BWA-MEM - [Li](http://arxiv.org/abs/1303.3997)
2014 | Bioinformatics Algorithms - [Compeau and Pevzner](http://bioinformaticsalgorithms.com)

### Mapping against a pre-computed genome index | [Video](https://vimeo.com/123102338) | [History](https://test.galaxyproject.org/u/anton/h/mapping-wbwa)

Mappers usually compare reads against a reference sequence that has been transformed into a highly accessible data structure called genome index. Such indices should be generated before mapping begins. Galaxy instances typically store indices for a number of publicly available genome builds. For example, the image below shows indices for `hg38` version of the human genome. You can see that there are actually three choices: (1) `hg38`, (2) `hg38 canonical` and (3) `hg38 canonical female`. The `hg38` contains all chromosomes as well as all unplaced contigs. The `hg38 canonical` does not contain unplaced sequences and only consists of chromosomes 1 through 22, X, Y, and mitochondria. The 
`hg38 canonical female` contains everything from the canonical set with the exception of chromosome Y. 

![](https://galaxyproject.org/ngs101/cached_genome.png)

### What if pre-computed index does not exist? | [Video](https://vimeo.com/123108417) | [History](https://test.galaxyproject.org/u/anton/h/my-genome)

If Galaxy does not have a genome you need to map against, you can upload your genome sequence as a FASTA file and use it in the mapper directly as shown on the right (**Load reference genome** is set to `History`). In this case Galaxy will first create an index from this dataset and then run mapping analysis against it:

![](https://galaxyproject.org/ngs101/uploaded_genome.png)

## Understanding and manipulating SAM/BAM datasets

The [SAM/BAM](https://samtools.github.io/hts-specs/SAMv1.pdf) format is an accepted standard for storing aligned reads (it can also store unaligned reads and some mappers such as BWA are accepting unaligned BAM as input). The binary form of the format (BAM) is compact and can be rapidly searched (if indexed). In Galaxy BAM datasets are always indexed (accompanies by a .bai file) and sorted in coordinate order.

### Read groups

One of the key features of SAM/BAM format is the ability to label individual reads with readgroup tags. This allows pooling results of multiple experiments into a single BAM dataset. This significantly simplifies downstream logistics: instead of dealing with multiple datasets one can handle just one. Many downstream analysis tools such as variant callers are designed to recognize readgroup data and output results on per-readgroup basis. 

One of the best descriptions of BAM readgroups is on [GATK support site](http://gatkforums.broadinstitute.org/discussion/1317/collected-faqs-about-bam-files). We have gratefully stolen two tables describing the most important readgroup tags -- ID, SM, LB, and PL -- from GATK forum and provide them here:

![](https://galaxyproject.org/ngs101/rg.png)

As further described in the GATK forum:"_A concrete example may be instructive. Suppose I have a trio of samples: MOM, DAD, and KID. Each has two DNA libraries prepared, one with 400 bp inserts and another with 200 bp inserts. Each of these libraries is run on two lanes of an Illumina machine, requiring 3 x 2 x 2 = 12 lanes of data. When the data come off the sequencer, I would create 12 bam files, with the following @RG fields in the header_":

![](https://galaxyproject.org/ngs101/rg_example.png)

The [following screencast](https://vimeo.com/123102338#t=1:40) shows how to add readgroups to a BAM dataset in Galaxy using Picard's [AddOrReplaceReadGroups](http://broadinstitute.github.io/picard/command-line-overview.html#AddOrReplaceReadGroups) tool.

### BAM manipulation | [Video](https://vimeo.com/123113197) | [History](https://test.galaxyproject.org/u/anton/h/bam-tweaking)

We support four major toolsets for processing of SAM/BAM datasets:

 * [DeepTools](https://deeptools.github.io/) - a suite of user-friendly tools for the visualization, quality control and normalization of data from deep-sequencing DNA sequencing experiments.
 * [SAMtools]([http://www.htslib.org/) - various utilities for manipulating alignments in the SAM/BAM format, including sorting, merging, indexing and generating alignments in a per-position format.
 * [BAMtools](https://github.com/pezmaster31/bamtools/wiki/Tutorial_Toolkit_BamTools-1.0.pdf) - a toolkit for reading, writing, and manipulating BAM (genome alignment) files.
 * [Picard](http://broadinstitute.github.io/picard/) - a set of Java tools for manipulating high-throughput sequencing data (HTS) data and formats.

| Bam manipulation in Galaxy |
|:---------------------------|
|Here we filter a BAM dataset based on [mapping quality](http://genome.sph.umich.edu/wiki/Mapping_Quality_Scores) (#1), make sure that it is properly paired (#2), and only retain those reads that map to mitochondrial DNA (#3, `chrM`). |
|![](https://galaxyproject.org/ngs101/bam_tweaking.png)|

[This video](https://vimeo.com/123113197) highlight de-duplication, filtering, and cleaning of a BAM dataset using BAMtools and Picard tools. 