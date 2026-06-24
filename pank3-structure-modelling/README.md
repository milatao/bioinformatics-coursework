# Structural Modelling of Human PANK3

## Identification

The analysed protein was identified using BLAST as human **PANK3**, pantothenate kinase 3. It catalyses the phosphorylation of pantothenate to 4'-phosphopantothenate, which is the first committed step in coenzyme A synthesis.

## Information for modelling

PANK3 is subject to allosteric regulation and exists in two conformational states. The inactive **open** conformation is stabilized by acetyl-CoA binding, while the active **closed** conformation is associated with ATP binding. These states differ in the spatial arrangement of protein domains.

The protein functions as a homodimer. Both protomers are cooperatively connected and their conformational changes occur simultaneously.

Residues **192, 195 and 207** form the acetyl-CoA binding site, while residue **138** participates in catalysis as a proton acceptor in the active site.

The protein does not contain a signal peptide, so the full sequence was used for modelling.

Possible post-translational modifications were identified in databases, including ubiquitination at lysines **46, 50, 71, 248 and 286**, and phosphorylation at **Ser283**. However, these annotations originate from large-scale data and their functional significance for PANK3 structure and activity has not been confirmed. Testing the inclusion of phosphorylation at Ser283 did not lead to significant changes in the global protein structure, so these modifications were not considered further during modelling.

## Modelling

### SWISS-MODEL

![](./assets/figure-01.png)

*Figure 1. Homology model of PANK3 generated using SWISS-MODEL, coloured by confidence gradient. Blue regions indicate higher confidence, while red regions indicate lower confidence.*

The model was created using SWISS-MODEL based on template **3SMS** (SMTL ID: `3sms.1`), which is a structure of human pantothenate kinase 3 in complex with a substrate analogue. One model corresponding to a homodimer was obtained and covered residues **11-368**. The region around residues **102-108** showed reduced confidence.

The model contains the ligands **ADP** and a pantothenate analogue (**RNH**) in both protomers. High values of **GMQE = 0.88** and **QMEANDisCo = 0.83 +/- 0.05** indicate high model quality.

### AlphaFold2

![](./assets/figure-02.png)

*Figure 2. PANK3 structure predicted using AlphaFold2/ColabFold, coloured by pLDDT. Dark blue indicates very high confidence, cyan confident regions, green/yellow lower confidence and red very low confidence.*

The structure of the protein was further predicted using AlphaFold2 implemented in ColabFold. The model includes the full protein sequence, residues **1-370**.

The resulting model shows high confidence across most of the structure, as indicated by pLDDT values. Lower confidence was observed mainly in loop regions, around residues **102-108**, and at the N-terminal end.

### AlphaFold3

![](./assets/figure-03.png)

![](./assets/figure-04.png)

*Figure 3. AlphaFold3 model of PANK3 in complex with ATP, coloured by prediction confidence. AlphaFold3 confidence colour scale: dark blue = very high, cyan = confident, yellow = low, orange = very low.*

![](./assets/figure-05.png)

*Figure 4. AlphaFold3 model of PANK3 in complex with ADP, coloured by prediction confidence using the same colour scale.*

The structure of the protein was also modelled using AlphaFold3 in two variants: in complex with ATP and in complex with ADP. ATP was selected as a biologically relevant ligand corresponding to the active state of the enzyme, while the model with ADP was created for direct comparison with SWISS-MODEL, which contains ADP in the template structure. Both models, ATP and ADP, showed identical **pTM = 0.94** and **ipTM = 0.94** values.

Both models showed high prediction confidence and very similar global arrangement. As with AlphaFold2, lower prediction confidence was observed at the N-terminus and around residues **102-108**. In this region, differences were observed in loop length and secondary-structure character between the ATP and ADP models.

![](./assets/figure-06.png)

*Figure 5. AlphaFold3 model of PANK3 with phosphorylation at Ser283 in complex with ADP, coloured by prediction confidence. The phosphorylated residue is highlighted in pink.*

Including phosphorylation at **Ser283** did not lead to significant changes in the global structure of the protein. The observed differences mainly involved the orientation of N-terminal regions, which still showed low prediction confidence.

## Structural alignment

![](./assets/figure-07.png)

*Figure 6. Structural alignment of PANK3 models generated using SWISS-MODEL, AlphaFold2 and AlphaFold3. SWISS-MODEL is shown in yellow, AlphaFold2 in red and AlphaFold3 in blue.*

A structural comparison of the models obtained using SWISS-MODEL, AlphaFold2 and AlphaFold3 was performed using Mol\* Viewer. The overall alignment of all three models showed a high degree of agreement in the global arrangement of the protein.

Visual comparison showed a higher degree of agreement between the SWISS-MODEL and AlphaFold3 models than between these models and AlphaFold2. The AlphaFold2 model showed slightly larger deviations, especially in the precise arrangement of secondary-structure elements, where some structural elements were spatially shifted.

![](./assets/figure-08.png)

![](./assets/figure-09.png)

![](./assets/figure-10.png)

*Figure 7. Pairwise structural comparisons of the models. From top to bottom: SWISS-MODEL-AlphaFold2, SWISS-MODEL-AlphaFold3 and AlphaFold2-AlphaFold3.*

![](./assets/figure-11.png)

*Figure 8. Comparison of ADP position in SWISS-MODEL and AlphaFold3 PANK3 models. Protein structures are shown in yellow for SWISS-MODEL and blue for AlphaFold3; ADP is shown in orange for SWISS-MODEL and purple for AlphaFold3.*

The position of the ADP ligand was compared in the SWISS-MODEL and AlphaFold3 models. The ADP position was consistent in both models.

![](./assets/figure-12.png)

![](./assets/figure-13.png)

*Figure 9. Detailed structural comparison of the region around residues 102-108 in PANK3 models. Top: alignment of the regions in all three models — AlphaFold2 in dark blue, SWISS-MODEL in green and AlphaFold3 in pink. Bottom: comparison of the regions in SWISS-MODEL and AlphaFold3, shown in green and pink.*

Detailed comparison of the region around residues **102-108** showed increased variability between the individual models. When all three models were aligned, this region showed different conformations and differences in secondary-structure character.

## Conclusion

Human pantothenate kinase 3 (PANK3) was identified and structurally analysed. Modelling using SWISS-MODEL, AlphaFold2 and AlphaFold3 showed high agreement in the global arrangement of the protein.

However, local differences were observed, especially at the N-terminal end and around residues 102-108, which showed reduced confidence in both prediction models and experimental structures.

The N-terminal region is often missing in crystal structures. It is not included in the SWISS-MODEL model, while in AlphaFold models it is predicted as a low-confidence loop.

Similarly, the region around residues 102-108 is not clearly defined in most available experimental PANK3 structures. Exceptions are mainly structures containing acetyl-CoA, such as 2I7P and 3MK6, while structures with nucleotide ligands or ATP/ADP analogues, such as 3SMS, 5KPR, 5KPT, 9D2O and 7UEY, often lack this region or part of it. Since the modelled state contains ADP, increased uncertainty in this region is expected. This may be related to the high flexibility of the region and low electron density, which prevents its unambiguous determination in X-ray crystallographic structures.

AlphaFold3 and SWISS-MODEL showed a higher degree of agreement than AlphaFold2. The AlphaFold2 model showed slight deviations in the spatial arrangement of secondary-structure elements, which may be related, among other factors, to the absence of a ligand during modelling. The position of the ADP ligand was consistent between models that explicitly included it.

## Sequence

The sequence used for this project is provided in [`sequence.fasta`](./sequence.fasta).
