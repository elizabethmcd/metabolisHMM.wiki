While you can use curated HMM markers from curated databases such as the KofamKOALA KEGG distribution, TIGRFAM, etc., sometimes you may want to make your own HMM for a specific marker. This may be for a couple reasons: 

1. There isn't a publicly available curated HMM marker for the protein of your interest.
2. The existing HMM marker has underlying issues that may complicate your specific analyses. This could be due to a couple things: 
     - The reference proteins used to make the HMM contain more diverse proteins than you want. For example, a protein could be part of a larger family of proteins, and those proteins could be included in the references used to build the HMM. 
     - Related to the above, the reference proteins used to make the HMM could originate from more diverse taxa than you would like. If you are interested in a specific marker within a specific phylogenetic distribution, you might want to check this. 
     - If the function you are interested in isn't very well characterized experimentally or can oftentimes be mis-annotated as a related homolog, you will want more manual curation. 

