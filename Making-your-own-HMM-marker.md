# Making your own HMM Marker

While you can use curated HMM markers from curated databases such as the KofamKOALA KEGG distribution, TIGRFAM, etc., sometimes you may want to make your own HMM for a specific marker. This may be for a couple reasons: 

1. There isn't a publicly available curated HMM marker for the protein of your interest.
2. The existing HMM marker has underlying issues that may complicate your specific analyses: 
     - The reference proteins used to make the HMM contain more diverse proteins than you want. For example, a protein could be part of a larger family of proteins, and those proteins could be included in the references used to build the HMM. 
     - Related to the above, the reference proteins used to make the HMM could originate from more diverse taxa than you would like. If you are interested in a specific marker within a specific phylogenetic distribution, you might want to check this. 
     - If the function you are interested in isn't very well characterized experimentally or can oftentimes be mis-annotated as a related homolog, you will want more manual curation, such as only including reference proteins that have been experimentally verified to have the function of interest related to the given marker. 

The "easiest" way to create your own robust, curated HMM is if you can find literature examples of experimentally verified reference proteins for your marker of interest. However, you can construct the HMM of a broader collection of proteins through BLAST, however you will have to be more careful with the results. To demonstrate an example of making your own HMM from experimentally verified references, I'll walk through making an HMM of the HgcA protein that I used for [Exploring the Phylogenetic Diversity and Metabolic Flexibility of Mercury-Methylating Microorganisms](https://msystems.asm.org/content/5/4/e00299-20) which I published in _mSystems_. 

# Collecting Reference Proteins 


