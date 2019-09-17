There are four main workflows within metabolisHMM: 

1. single-marker-phylogeny
2. create-genome-phylogeny
3. summarize-metabolism
4. search-custom-markers

Each workflow is written as an independent python script, and the two visualization workflows (summarize-metabolism and search-custom-markers) also run the `make-heatmap.R` script to produce heatmap visualizations of marker presence/absence. For each workflow, you can see the usage and optional arguments with for example `python single-marker-phylogeny.py` or `python single-marker-phylogeny -h`. Although all the workflows together provide a toolkit for summarizing and visualizing metabolic marker phylogenies and presence/absence heatmaps, they are treated as separate workflows. Therefore, when running a different workflow, you should make a different output directory corresponding to that workflow's specific results. If an output directory already exists, say from a previous workflow run, you will get an error that the directory already exists. 

If you have a lot of genomes or markers to run through, or choose the option to construct the tree with RAxML, you can always run the workflow in the background for example with `nohup python single-marker-phylogeny.py <all your options> &` so that the workflow will keep running even if your connection to the remote server is closed or your desktop falls asleep. 

## Single marker phylogeny

Say you have a marker of interest, such as one of the steps in the nitrogen fixation pathway, and you want to understand the distribution and phylogeny of that marker in your set of genomes. To get a list of your genomes that have the specific marker and a resulting phylogeny of that marker for your genomes, run `python single-marker-phylogeny.py`. 

The usage for `single-marker-phylogeny.py` looks as such:

```
usage: single-marker-phylogeny.py [-h] [--input INPUT] [--output OUTPUT]
                                  [--marker MARKER] [--list LIST]
                                  [--phylogeny PHY] [--threads THREADS]

Create phylogeny of single marker

required arguments:
  --input INPUT      Directory where genomes to be screened are held
  --output OUTPUT    Directory to store results and intermediate files
  --marker MARKER    Location of single marker to run analysis on
  --phylogeny PHY    fastree or raxml, choose one

optional arguments:
  --list LIST        Output list of hits locus tags
  --threads THREADS  number of threads for tree making
```

You are required to provide the input and name of your desired output directory, the specific marker you want to run the analysis on, and the phylogenetic tool to construct the phylogenetic tree. The options for FastTree and RAxML are given. It is good practice to run FastTree for preliminary results to see how the tree looks at first and identify any spurious branches, but for best results, it is best to use RAxML to have bootstrap support. If you are on a server with multiple CPUs, you can add the `--threads #` option, where # = the number of threads you want to use, where this is only taken into account for constructing the tree. If you are on a local desktop, FastTree will run quickly, but you are limited by the number of threads you can use for RAxML (usually 4 on a standard laptop), so keep this in mind for computational requirements and time needed to complete the run. 