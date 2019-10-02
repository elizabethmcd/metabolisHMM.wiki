So you have a set of reconstructed genomes from a metagenomic experiment you performed form your favorite environment. In addition to assigning phylogenetic classifications to your set of population genomes and performing functional annotations to describe broad metabolic guilds, you may possibly have some specific biological question in mind or a specific biogeochemical cycle that you are super interested in. This example workflow uses a set of publicly available metagenome-assembled genomes (MAGs) from a subsurface aquifer system in Anantharaman et al. 2016 ["Thousands of microbial genomes shed light on interconnected biogeochemical processes in an aquifer system."](https://www.nature.com/articles/ncomms13219) These genomes are used to explore the Wood-Ljungdahl pathway for carbon fixation through constructing phylogenies and making presence/absence matrices. This example and all of the metabolisHMM workflows assume that you have a set of population genomes that you have performed quality statistics and curation on, and have preliminary or defined phylogenetic classifications through using an automatic classification tool or manual approach. This tool does not check the quality or validate the phylogenetic assignment of your MAGs/SAGs/genomes, but rather facilitates downstream analyses for your specific biological question. 

## Downloading Publicly Available Genomes 

For this example, all bacterial and archaeal genomes from the subsurface aquifer study were downloaded using [ncbi-genome-download](https://github.com/kblin/ncbi-genome-download). These steps for downloading and reformatting genome files can also be found in the [genomes-MAGs-database](https://github.com/elizabethmcd/genomes-MAGs-database) repository. In addition to analyzing your own genomes, you may want to download genomes from other metagenomic experiments or reference isolates to compare against. `ncbi-genome-download` is a great tool for downloading genomes from NCBI through the Refseq and/or Genbank databases. To download genomes from a specific sequencing project, go to the corresponding BioProject page and click "Download":

<img align="center" width="800" src="https://github.com/elizabethmcd/metabolisHMM/blob/master/data/bioproject-download.png">
<br>

Take this file and make a list of genbank accessions with `awk '{print $1}'PRJNA288027_AssemblyDetails.txt | tail -n +3 > aquifer-accessions.txt`. The accession list file looks like:

```
GCA_001766905.1
GCA_001766895.1
GCA_001766875.1
GCA_001766955.1
GCA_001766965.1
GCA_001766975.1
GCA_001766985.1
GCA_001768595.1
GCA_001767145.1
GCA_001767035.1
...
```

Then pass this file to `ncbi-genome-download` with the command:

```
ncbi-genome-download -s genbank -F fasta -A aquifer-accessions.txt -o aquifer-genomes -m aquifer-genomes-metadata.txt all
```

The files may need a little reformatting. Additionally, I would recommend having a set of the raw nucleotide files and a set of the predicted protein files. Although metabolisHMM will perform this step for you if you provide nucleotide files, it's good practice to have those files for yourself. To reformat the downloaded genomes and get protein fasta files, run this entire script: 

```
#! /bin/bash
# Reformat and call genes on all sequences, outputting the protein files

# unzip downloaded files
gunzip */*.gz
echo Unzipped all files

# rename based on directory name
for filename in */*.fna; do mv $filename ${filename%/*}/${filename%/*}.fna; done
echo Renamed all files

# call genes with Prodigal and output proteins
for file in */*.fna; do 
    N=$(basename $file .fna);
    prodigal -i $file -a $N/$N.faa;
done
```

You are now ready to run the metabolisHMM workflows on your genomes. Move either all of the .fna or .faa into one directory. Additionally, if you want to keep your bacterial and archaeal genomes separate for making ribosomal phylogenies, create separate directories of copies of those specific files. 

## Single Marker Phylogeny 

## Ribosomal Phylogeny 

## Broad Metabolic Summaries 

## Wood-Ljungdahl Pathway Characterization