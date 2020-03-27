The mechanism of action (MoA) of OSM-S-106 is not known, and this is under active investigation. Though it has been challenging to find analogous compounds that are biologically active, the promise of the series is significantly increased if OSM-S-106 were to possess a novel MoA.

Clues may be gleaned from the [surrounding chemical space](https://github.com/OpenSourceMalaria/Series3/wiki/The-Surrounding-Chemical-Space), but a possible MoA, based on the general similarity of OSM-S-106 to other known active compounds, is the inhibition of one or more kinases. [Early predictive modeling](https://github.com/OpenSourceMalaria/OSM_To_Do_List/issues/503) suggested several targets (CLK1/CLK3, PKA-R, thymidylate kinase, PfPK5) over others (Sir2a, PI3K, PI4K-3B). [Additional modelling](https://github.com/OpenSourceMalaria/OSM_To_Do_List/issues/549) further supported PKA as a promising target. It was concluded that the compounds may have a promiscuous role _vs._ several kinase targets, but the docking studies were consistent with the experimental observations that small structural changes, of the kinds that had been experimentally investigated, would negatively impact binding (explaining the low number of active analogs discovered to date). (A control compound, OSM-S-123, lacking the sulfonamide and which is inactive vs. the parasite, [has been used to investigate other potential kinases](https://github.com/OpenSourceMalaria/OSM_To_Do_List/issues/503#issuecomment-309237321) and can be used as a check for any binding hypotheses). 

[Subsequent production of two relevant proteins](https://github.com/OpenSourceMalaria/OSM_To_Do_List/issues/573) (Pf CLK1 and PKA-R) was successful. The below molecules (high, medium, low potency _vs._ Pfal) [were sent to the relevant laboratory in Kansas State University](https://github.com/OpenSourceMalaria/OSM_To_Do_List/issues/573#issuecomment-436491932) for evaluation against these proteins ([alongside a known, relevant kinase inhibitor, sunitinib](https://github.com/OpenSourceMalaria/OSM_To_Do_List/issues/573#issuecomment-427534496)). A known, structurally related compound [caboxamycin](http://www.chemspider.com/Chemical-Structure.27024217.html) was [suggested](https://github.com/OpenSourceMalaria/OSM_To_Do_List/issues/573#issuecomment-434079778) for these experiments, and given the expense, the synthesis [has been started](https://github.com/OpenSourceMalaria/OSM_To_Do_List/issues/573#issuecomment-490451980).

<a href="url"><img src="https://github.com/OpenSourceMalaria/Series3/blob/master/Wiki%20Files/UNC%20and%20KSU%20Nov%202018.png" align="centre" height="160" ></a>

[The same molecules were sent to the University of North Carolina for screening against a broader range of kinases](https://github.com/OpenSourceMalaria/Series3/issues/17) ([shipment](https://github.com/OpenSourceMalaria/OSM_To_Do_List/issues/573#issuecomment-436491932); experiments courtesy of Carrow Wells in David Drewry's lab; [data](https://au-mynotebook.labarchives.com/share/Tha%2520OSM%2520Series%25203/NTU2LjR8MjcwNjkvNDI4LTIwNjUvVHJlZU5vZGUvMzU3MTU3NzYxMHwxNDEyLjM5OTk5OTk5OTk5OTk=)). The preliminary results suggested several possible targets for OSM-S-106 (2 non-mutant human kinases TYK2 ([1](https://www.ncbi.nlm.nih.gov/pubmed/25762719), [2](https://www.ncbi.nlm.nih.gov/pubmed/26359499)) and MAP3K19; and PfCDPK1), OSM-S-137 (WEE1 but may be a false positive) and OSM-S-126 (relatively narrow spectrum human FLT3 inhibitor). Kd determinations are ongoing. A [SwissTarget prediction report](https://cloud.githubusercontent.com/assets/3164942/26369310/4b480842-3fc2-11e7-893d-48e8b03cd818.jpg) was also carried out and showed kinases as the likely target. [Chris Swain verified this with other prediction packages](https://www.macinchem.org/reviews/bioactivities/bioactivities.php)

[There is experimental evidence from resistant mutant generation by the MalDA consortium that OSM-S-106 inhibits Pfal asparagine tRNA ligase](https://github.com/OpenSourceMalaria/Series3/issues/12). This is a potentially interesting, unique target, e.g. [here](https://www.nature.com/articles/ncomms9775). Several experiments were then scheduled to validate this finding:

a) Marcus Lee (Sanger) is doing Cas9 validation and Jacquin Niles (MIT) is doing conditional knock-downs.

b) Stuart Ralph (Uni Melbourne) is happy to investigate by using radiolabelled amino acids +/- OSM-S-106 to see if protein synthesis is affected (as predicted), and to see if the IC50 alters in the presence of excess asparagine. The former experiment is something that Sabine Ottilie in Elizabeth's lab is also happy to do.

c) Ho Leung has built a homology model of the target, and has started docking of ligand and target. He is happy to express the protein in his lab if helpful towards a biophysics or co-crystal structure validation. Protein expression has also been volunteered by the SGC (Al Edwards, offline suggestion to Mat Todd).

d) Valentina Garcia in Joe DeRisi's lab at UCSF have conducted [cell-free translation inhibition experiments that appeared to show OSM-S-106 does not inhibit translation](https://github.com/OpenSourceMalaria/Series3/issues/15), but this is not inconsistent with inhibition of Arg-tRNA ligase.

e) [Metabolomics experiments on OSM-S-106](https://github.com/OpenSourceMalaria/OSM_To_Do_List/issues/524) by Darren Creek et al. had been inconclusive, with a "general death" profile observed.

f) Carbonic anhydrase [has also been raised as a potential target worthy of further investigation multiple times](https://github.com/OpenSourceMalaria/OSM_To_Do_List/issues/561). Claudiu T. Supuran and his team from Uni of Florence ran an inhibition assay of OSM-S-106 and OSM-S-123 against PfηCA. [Our lead compound looks like a promising inhibitor of PfηCA.](https://github.com/OpenSourceMalaria/Series3/issues/14) 

Here (https://doi.org/10.1016/j.ijpddr.2017.01.003) 31 primary sulfonamide compounds sourced from the GlaxoSmithKline (GSK) Tres Cantos antimalarial set (TCAMS) were investigated for their ability to selectively inhibit the in vitro growth of Plasmodium falciparum asexual stage malaria parasites. As the PS moiety is known to inhibit carbonic anhydrase (CA) enzymes from many organisms, the PS compounds were assessed for recombinant P. falciparumCA (PfCA) mediated inhibition of CO2 hydration. The PfCA inhibition activity did not correlate with antiplasmodial potency.

Benzenesulfonamides bearing various substituted (hetero)aryl rings in the para-position were evaluated as human carbonic anhydrase (hCA, EC 4.2.1.1) inhibitors against isoforms hCA I, II, IX, and XII. Most of the prepared sulfonamides showed low inhibition against hCA I isoform, whereas the other cytosolic isoenzyme, hCA II, was strongly affected. (DOI: 10.1021/acs.jmedchem.5b01771)



<h1> Similar looking molecules <h1/>

The commercially available ATP competitive pan-clk inhibitor TG003 bears some structural resemblance to OSM-S-106:

![tg003](https://github.com/OpenSourceMalaria/Series3/blob/master/Wiki%20Files/114581.jpg)

OSM-S-106 also looks rather similar to the natural product cAMP competitive phosphodiesterase inhibitor ca(r)boxamycin:

 
![cmycin](https://github.com/OpenSourceMalaria/Series3/blob/master/Wiki%20Files/cmycin.png)
