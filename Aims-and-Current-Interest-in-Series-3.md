# Current Series Aims


1. Lead optimisation, to improve solubility and metabolic stability while maintaining potency.

2. Validation of PfAsnRS activity as a mechanism of action via experimental and computational means.

3. To source more chemical and biological inputs from the widest possible community (cross-screening).

# Ongoing now:

**Edited by Yinuo, currently PhD student working on OSM-S3**

## 1. New analogues of OSM-S-106 with single atom replacements:

Based on the current SAR understanding, any small change in geometry will cause a loss in IC50 potency. For more information [2024 OSMS3 paper](https://www.nature.com/articles/s41467-024-45224-z) and [All Analogs Evaluated to Date](https://github.com/OpenSourceMalaria/Series3/wiki/All-Analogs-Evaluated-to-Date).

![image](https://github.com/OpenSourceMalaria/Series3/assets/102600515/b5c03967-cd9f-4e52-9f8c-0832d638b08e)

Making single atom replacements (such as adding pyridine or replacing H with F) is a good start for further modifications. Sulfamate analogues are thermally unstable, so they are a lower priority for synthesis.
  - Rationale 1: There is no interaction with the sulfonamide aromatic ring from docking studies, so we wonder if adding pyridine will lead to new interactions.
  - Rationale 2: 106 showed a very high clearance rate in a mouse model, and one of our collaborators wonders if the metabolic point of 106 is at the 3-position of the aromatic ring. Replacing H with F might affect the metabolism rate.

![image](https://github.com/OpenSourceMalaria/Series3/assets/102600515/1bc1ca0a-f192-4266-8b14-5f2fd573933c)


The current issues with these analogues are mentioned in this [issue](https://github.com/OpenSourceMalaria/Series3/issues/36). The challenge of achieving super low yields in direct borylation on the thienopyrimidine core 4 has received a lot of support from passionate organic chemists on online platforms. See the [LinkedIn Post ](https://www.linkedin.com/feed/update/urn:li:activity:7171502493837815810/). Exploring these ideas and reaction parameters will be carried out using the automated chemistry platform (CAR) at XChem, Diamond Light Source.


## OSM-S-106-amino acid (aa) adducts:

We naturally wondered about the activity of the other 106-aa derivatives of the molecule because we expect all the 106-aa adducts to show activity. The 106-aa adduct will not easily cross membranes, but the schizont stage is quite permeable, so we expect activity in a 72-hour assay. For example, the synthetic 106-Asn adduct was tested against 3D7 and showed an IC value of 120 nM.


OSM-LO-91 (OSM-S-106-Proline adduct, YNW69) showed great inhibition against Pf3D7 and no cytotoxicity against HepG2. The idea to start with Proline came from Leann's group; AMS could generate an AMS-Pro adduct LCMS peak in E. coli. AMS is an adenosine sulfamate that inhibits Pf aa-tRNA synthetase.

<img width="250" alt="Screenshot 2024-05-23 at 13 51 54" src="https://github.com/OpenSourceMalaria/Series3/assets/102600515/e3a124fb-1c92-4b37-96ca-b29045576c25">



