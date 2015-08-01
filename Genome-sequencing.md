Whole genome sequencing 

# General work flow

1. DNA sequencing 
2. quality control
3. de novo assembly  
4. read mapping
5. variants and Indel calling
6. annotation

## DNA sequencing
A common output file format after running DNA sequencing machines is FASTQ or FASTA file. While FASTQ format contains quality value associated with each base, there is no such requirement for FASTA format. 

## Adapter trimming & Quality control
FasTQC is a tool to overview sequence quality and find potential adapter contaminations. Quality trimming is usually not needed as the majority of modern aligners do 'soft-clip' poor quality reads.

Adapter trimming software includes 
* cutadapt
* Sickle
* ConDeTri
* clean_reads
* FastX-Toolkit（fastxclipper)
* tagDust
* tagcleaner

## De novo assembly
Genome assembler software.
* Velvet
* [Minia](http://minia.genouest.org/)
* ALLPATHS-LG
* ABySS
* Bambus2 
* CABOG (Celera Assembler pipeline revised for 454 data)
* Celera Assembler
* MSR-CA
* Newbler (454 GS-series)
* Ray
* SGA
* SOAPdenovo
* SPAdes

Review papers
* El-Metwally et al. (2013) [Next-Generation Sequence Assembly: Four Stages of Data Processing and Computational Challenges](http://www.ploscompbiol.org/article/info:doi/10.1371/journal.pcbi.1003345). PLoS Comput Biol. 



## Mapping
Majority of aligners read FASTQ files and spit [SAM](http://samtools.github.io/hts-specs/SAMv1.pdf) files that store sequences coupled with positions with respect to a given reference genome. Gapped aligners are suited for Indel detection. 

In a nutshell, contigs join reads and scaffolds join contigs.

### BWA 
BWA-0.7 comes with BWA-backtrack、BWA-SW、and BWA-MEM (75 base pairs or longer). 

## Variants and Indel calling
Most of mappers produce aligned reads in SAM/BAM format. 
Given these files, variant discovery software output VCF. Some well-known variant detectors are
* GATK
* SAMtools
 1. bcftools
* FreeBayes
* VariantTools
* vcflib
  1. vcffilter

Marking duplicate errors (e.g., artifacts from the PCR amplification) is usually only required for variant calling. This can be done with tools, such as Picard or SAM Blaster.

## Annotation
SIFT, PolyPhen, and snpEff perform identification of functional missense mutation. They evaluate potential consequence of a SNV or an amino acid substitution on protein function. 

* ANNOVAR
* QuickAnnotator
* SAMtools
 1. bcftools
* VEP
* GEMINI