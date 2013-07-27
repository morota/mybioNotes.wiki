Whole genome sequencing 

# General work flow

* DNA sequencing 
* quality control
* mapping
* variants and Indel calling
* annotation

## DNA sequencing
While FASTQ format contains quality value associated with each base, there is no such requirement for FASTA format. 

## Mapping

### BWA 
BWA-0.7 comes with BWA-backtrack、BWA-SW、and BWA-MEM. 

### Variants and Indel calling
Most of mappers produce aligned reads in SAM/BAM format. 
Given these files, variant discovery software output VCF. Some well-known variant detectors are
* GATK
* SAMtools
* FreeBayes

