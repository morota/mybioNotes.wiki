Whole genome sequencing 

# General work flow

* DNA sequencing 
* quality control
* mapping
* variants and Indel calling

## Mapping

### BWA 
BWA-0.7 comes with BWA-backtrack、BWA-SW、and BWA-MEM. 

### Variants and Indel calling
Most of mappers produce aligned reads in SAM/BAM format. 
Given these files, variant discovery software output VCF. 
