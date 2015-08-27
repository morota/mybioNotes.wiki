A major application of RNA-Seq study is to estimate the relative expression level of genes and detect their alternative splicing isoforms. One can expect more biologically meaningful findings through RNA-Seq than microarrays with at least having 10 million reads. A nice interactive literature review is [here](http://blog.sbgenomics.com/interactive-rna-seq-literature-review/).  

# General work flow

1. cDNA sequencing 
2. quality control
3. de novo assembly 
4. [mapping](https://github.com/morota/Bioconductor/wiki/Transcriptome-sequencing#Mapping)
5. estimate the relative abundances of transcripts 
6. differential expression analysis 

A nice [figure](http://figshare.com/articles/Methods_to_Study_Splicing_from_RNA_Seq/679993) summarizing the above steps. 

## Quality control
FasTQC is a tool to overview sequence quality and find potential adapter contaminations. 

1. RSeQC

Adapter trimming software includes cutadapt, FastX-Toolkit（fastxclipper), and tagcleaner. 

## De novo assembly
de novo RNA-Seq assembler software. Ideal world is to have a single contig. 
* Trans-ABySS
* MIRA
* SOAPdenovo-trans
* [Trinity](http://trinityrnaseq.sourceforge.net/)
* Oases


Comparison papers
* Ren et al. (2012) Evaluating de Bruijn Graph Assemblers on 454 Transcriptomic Data. PLOS ONE. 

## Mapping assembly
A spliced read aligner that allows us to map reads over exon/intron junctions is required. A comprehensive list of mappers is well summarized at [HTS mappers](http://wwwdev.ebi.ac.uk/fg/hts_mappers/).

### TopHat
Tophat internally uses Bowtie to align reads. 

Some examples of splice aware aligners are
* TopHat
* MapSplice
* GSNAP
* SpliceMa
* SoapSplice
* STAR. 

## Estimate the relative abundances of transcripts
Software for RNA-seq summarization and to quantify expression for read transcriptome. 
* RSEM
* eXpress
* Cufflinks

See [this](http://seqanswers.com/forums/showpost.php?p=98949&postcount=32&buffer_share=75dad&utm_source=buffer) post. 

## Differential expression analysis
 * baySeq
 * Cuffdiff
 * EBSeq
 * edgeR
 * DESeq
 * limma
 * MAANOVA
 * NBPSeq
 * NOISeq
 * SAM
 * SAMseq
 * ShrinkSeq
 * TSPM
 * voom(+limma)
 * vst(+limma)

Bioconductor Packages
* TCC

Comparison papers
* C Soneson and M Delorenzi (2013). [A comparison of methods for differential expression analysis of RNA-seq data](http://www.biomedcentral.com/1471-2105/14/91). BMC Bioinformatics.
* Seyednasrollah F, Laiho A, Elo LL. (2013) [Comparison of software packages for detecting differential expression in RNA-seq studies](http://bib.oxfordjournals.org/content/early/2013/12/02/bib.bbt086.long). Brief Bioinform. 

# Slides
* [Slide1](http://www.slideshare.net/aubombarely/rnaseq-analysis-19910448)



