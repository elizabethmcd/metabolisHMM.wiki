## Why make your own marker?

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

## Making an Alignment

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

## Important Considerations

Importantly, when going through the literature for experimentally verified references for your protein of interest, you will want to check if there is mention of conserved protein domains that are important for function. For HgcA, an enzymatic study reported that the cap-helix domain signature [G(I/V)NVWCAAGK] is important for methylation function. Therefore in downstream searches using this HMM, we required that all hits contained this domain in order to keep the hit. You can look at alignment positions using an alignment viewer program such as AliView. Here is an alignment of the reference proteins used to create the HMM for HgcA: 

![](https://github.com/elizabethmcd/MEHG/blob/master/files_and_results/annotations/hgcA_refs_alignment.png)

At around position 160 you can see the conserved [G(I/V)NVWCAAGK] domain of interest. When applying your HMM model to other genomes of interest, you will want to check for conserved proteins to be confident in your hit. 

## Construct and Test your HMM

Going back to constructing the HMM, then you can use `hmmbuild` to construct the HMM from your alignment: 
```
hmmbuild hgcA.hmm hgcA_references.aln
```

Once you have your HMM model, you can start testing it on your references and other genomes/assembled contigs. My personal process for testing an HMM:
1. I start with an e-value cutoff of 1e-50. I don't have a good reason for this e-value, it just seems to be used as a first step in other examples and the literature. 
2. I then inspect the hits and see where the TC (threshold cutoff) scores fall. 
3. I manually inspect the alignment and pull out hits that don't contain conserved domains. 
4. Go back to 1 and repeat until you get an alignment where all the hits contain your conserved domain. Then I look at the TC scores and pick that for implementing with future HMM searches of broader sets of genomes. 

This is a very iterative approach and can take a bit of time to find the right threshold cutoff score. I like to use TC cutoffs better than e-values as they seem to give me back things that are true hits than the e-value. Additionally, the metabolisHMM workflows require that your HMM has a TC score included. When I run the constructed HgcA HMM against the set of reference proteins for example, using this command: 
```
hmmsearch -E 1e-50 --tblout hgcA.test hgcA.hmm hgcA_references.faa
```
Here is what the output looks like for the first few hits (listed from top to bottom with highest to lowest e-value score in this case):
```
                                            --- full sequence ---- --- best 1 domain ---- --- domain number estimation ----
# target name                                                                                                                                                                accession  query name           accession    E-value  score  bias   E-value  score  bias   exp reg clu  ov env dom rep inc description of target
#                                                                                                                                                        ------------------- ---------- -------------------- ---------- --------- ------ ----- --------- ------ -----   --- --- --- --- --- --- --- --- ---------------------
2507427874_AFM01083_CO_dehydrogenase/acetyl-CoA_synthase_gamma_subunit_(corrinoid_Fe-S_protein)_[Desulfitobacterium_dehalogenans_JW/IU-DC1,_ATTC_51507_:_Desde_Contig64.1]   -          hgcA                 -           5.6e-163  533.3   2.5  6.2e-163  533.1   2.5   1.0   1   0   0   1   1   1   1 -
2512921981_CO_dehydrogenase/acetyl-CoA_synthase_gamma_subunit_(corrinoid_Fe-S_protein)_[Desulfitobacterium_sp._PCE1,_DSM_10344_:_DesPCE1DRAFT_Scaffold1.1]                   -          hgcA                 -           5.6e-163  533.3   2.5  6.2e-163  533.1   2.5   1.0   1   0   0   1   1   1   1 -
2520954802_CO_dehydrogenase/acetyl-CoA_synthase_delta_subunit_[Dehalobacter_sp._11DCA_:_CP003869]                                                                            -          hgcA                 -           1.4e-161  528.7   2.9  1.6e-161  528.5   2.9   1.0   1   0   0   1   1   1   1 -
2520069246_CO_dehydrogenase/acetyl-CoA_synthase_delta_subunit_[Dehalobacter_sp._CF_:_CP003870]                                                                               -          hgcA                 -           1.5e-161  528.6   2.8  1.8e-161  528.4   2.8   1.0   1   0   0   1   1   1   1 -
2510121322_CO_dehydrogenase/acetyl-CoA_synthase_gamma_subunit_(corrinoid_Fe-S_protein)_[Dehalobacter_restrictus_DSM_9455_:_Dehre_Contig93.1]                                 -          hgcA                 -           1.4e-160  525.4   4.3  1.6e-160  525.3   4.3   1.0   1   0   0   1   1   1   1 -
2508509747_CO_dehydrogenase/acetyl-CoA_synthase_gamma_subunit_(corrinoid_Fe-S_protein)_[Desulfosporosinus_youngiae_JW/YJL-B18,_DSM_17734_:_DesyoDRAFT_DYB.1]                 -          hgcA                 -           5.5e-159  520.2   4.5  6.1e-159  520.0   4.5   1.0   1   0   0   1   1   1   1 -
2507126055_CO_dehydrogenase/acetyl-CoA_synthase_gamma_subunit_(corrinoid_Fe-S_protein)_[Desulfosporosinus_acidophilus_SJ4,_DSM_22704_:_Desaci_Contig243.1]                   -          hgcA                 -             1e-158  519.3   1.4  1.1e-158  519.2   1.4   1.0   1   0   0   1   1   1   1 -
2507244055_CO_dehydrogenase/acetyl-CoA_synthase_gamma_subunit_(corrinoid_Fe-S_protein)_[Desulfitobacterium_metallireducens_853-15A,_DSM_15288_:_Desme_Contig76.1]
```
Looking at the score column next to the E-value column, this gives us TC scores, which I say as "threshold cutoff" but also stands for "trusted cutoff." This score is what I modify when running iterative HMM searches looking for the conserved domain before I decide on a final TC to report in the methods with the published paper and publicly available HMM. The `hmmsearch` flag that will look for the TC score to give you final hits is `--cut_tc`. This is the flag that all metabolisHMM workflows require to run. The KofamKOALA KEGG distribution of HMMs and TIGRFAM, and most publicly available, curated sets of HMMS, will come with a TC that was previously tested. Your HMM file with a TC score line added should look like this: 

```
HMMER3/f [3.1b1 | May 2013]
NAME  hgcA
LENG  339
ALPH  amino
RF    no
MM    no
CONS  yes
CS    no
MAP   yes
DATE  Fri Jun 22 17:18:26 2018
NSEQ  52
EFFN  1.107666
CKSUM 3974772405
TC    300 300;
STATS LOCAL MSV      -11.1168  0.70035
STATS LOCAL VITERBI  -12.0513  0.70035
STATS LOCAL FORWARD   -5.7950  0.70035
```

Where the TC is a trusted cutoff threshold range. To get all sequences above a certain score, just repeat the number twice. For the HgcA HMM, I chose a TC of 300 after going through the alignment several times of all hits and manually looking for conserved domains as mentioned above. 

Happy searching!


