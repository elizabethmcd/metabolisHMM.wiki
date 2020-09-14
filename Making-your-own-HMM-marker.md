# Making your own HMM Marker

While you can use HMM markers from curated databases such as the KofamKOALA KEGG distribution, TIGRFAM, etc., sometimes you may want to make your own HMM for a specific marker. This may be for a couple reasons: 

1. There isn't a publicly available curated HMM marker for the protein of your interest.
2. The existing HMM marker has underlying issues that may complicate your specific analyses: 
     - The reference proteins used to make the HMM contain more diverse proteins than you want. For example, a protein could be part of a larger family of proteins, and those proteins could be included in the references used to build the HMM. 
     - Related to the above, the reference proteins used to make the HMM could originate from more diverse taxa than you would like. If you are interested in a specific marker within a specific phylogenetic distribution, you might want to check this. 
     - If the function you are interested in isn't very well characterized experimentally or can oftentimes be mis-annotated as a related homolog, you will want more manual curation, such as only including reference proteins that have been experimentally verified to have the function of interest related to the given marker. 

The "easiest" way to create your own robust, curated HMM is if you can find literature examples of experimentally verified reference proteins for your marker of interest. However, you can construct the HMM of a broader collection of proteins through BLAST, however you will have to be more careful with the results. To demonstrate an example of making your own HMM from experimentally verified references, I'll walk through making an HMM of the HgcA protein that was used for [Exploring the Phylogenetic Diversity and Metabolic Flexibility of Mercury-Methylating Microorganisms](https://msystems.asm.org/content/5/4/e00299-20) which was published in _mSystems_. 

Tyler Barnum also has a good [blog post](https://tylerbarnum.com/2018/06/22/searching-uncultivated-bacteria-and-archaea-uba-genomes-for-important-genes/) on constructing your own HMM marker and then searching for that marker in large metagenomic datasets. 

## Collecting Reference Proteins 

For collecting experimentally verified reference proteins to go into your HMM model, you will have to dig into the literature for your specific protein. For this example, we made an HMM marker for the HgcA protein to screen for microorganisms that have the potential to methylate mercury. The _hgcAB_ genes were previously [shown to be required for mercury methylation activity](https://science.sciencemag.org/content/339/6125/1332/tab-figures-data), and had been [experimentally verified](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5893877/) in a panel of strains containing _hgcAB_. Using an HMM marker of the HgcA protein had been [previously used to search for the presence of the marker in reference genomes and assembled contigs from metagenomes](https://advances.sciencemag.org/content/1/9/e1500675). We created our own marker to extend this analysis to all publicly available isolate genomes and metagenome-assembled genomes (MAGs) in Genbank as of August 2019, and our own collection of MAGs from freshwater lakes. 

Once you have your collection of reference proteins in a single FASTA file, which should look like such: 
```
>651580713_ZP_08626185_CO_dehydrogenase/acetyl-CoA_synthase_gamma_subunit_(corrinoid_Fe-S_protein)-like_protein_[Acetonema_longum_DSM_6540_Contig00231:_NZ_AFGF01000214]
MEKGPAAGGCSCSCGETQNSETHCCNQRPMANISEKPMPWIIGEIETSIG
KIPQVSTEYASSDRFGSWKARWGIGRIDYKIPPGLYGVGNPDADSLVLVS
ANYKMSFDRLRSELKGLNLWILVLDTKGINVWCAAGKGTFGTDELVNRIN
QVKLPEIVTHRTLVVPQLGAPGVSVHTVLKLSGFKVVYGPVRAADIPAFI
SAGLKATAAMREVRFDMFDRLVLAPFELVSTIKPALILIAVLFLVNLTAG
KEGVDLRVVSHTLADFIPFLGAILTGTVLVPLFLPYIPGPAFAWKGWLLG
LLWAGAYVWYIASPLSGIHELFYFLILPPIASYLAMNFTGCSTYTSLSGV
AKEMNFAIPAQIISAVGGIALLAGGLFLGF
>2515862843_CO_dehydrogenase/acetyl-CoA_synthase_gamma_subunit_(corrinoid_Fe-S_protein)_[Desulfovibrio_oxyclinae_DSM_11498_:_B149DRAFT_scaffold_10.11]
METPAGTVPRISSKIRFKDHFGTFLVRTGFIRTNYRVTPGVHAVGNPGPD
SPVIVTANYKLTFDVVRRDLACTDVWLLVIDTRGINVWCAAGKSLFSTDE
VIRKIRSSGLEKLVGHRSVILPQLGAPGVAAHEVRKATGFKVKYGPVRSS
DLKAFIENGLKTTDDMRAVSFTLKERAELIPIEIVMAWRWILLALLLFVL
LGGIGPWGYDVHAAWSRGWDAFLTGLAGFLGGTALAPLLMSRLPGRMFWL
HGALLGAIAAACTAFMVASGPGPVLIGTAAGSFMMMNFTGSTPFTSPTGV
EHEMKRGIPFQLVTALLGLALWIVMPFITGGA
>2520069246_CO_dehydrogenase/acetyl-CoA_synthase_delta_subunit_[Dehalobacter_sp._CF_:_CP003870]
MGEISFDPNQNNQNANKKVELKMFAPQPCCCGDDSLAGSVTVYDTECGWI
TGEIKTPAGLVPQISTNLTALDILGGWKARWGINRMNYKINPGLYAVGNP
```

Create an alignment of your reference proteins. I like to use MUSCLE personally, but there are other alignment programs you can use. 
```
muscle -clwstrict -in all_hgcA_reference_proteins.faa -out hgcA_references.aln
```

Importantly, when going through the literature for experimentally verified references for your protein of interest, you will want to check if there is mention of conserved protein domains that are important for function. For HgcA, an enzymatic study reported that the cap-helix domain signature [G(I/V)NVWCAAGK] is important for methylation function. Therefore in downstream searches using this HMM, we required that all hits contained this domain in order to keep the hit. You can look at alignment positions using an alignment viewer program such as AliView. Here is an alignment of the reference proteins used to create the HMM for HgcA: 

![](https://github.com/elizabethmcd/MEHG/blob/master/files_and_results/annotations/hgcA_refs_alignment.png)
