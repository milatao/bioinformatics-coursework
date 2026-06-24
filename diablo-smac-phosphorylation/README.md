# Prediction of Protein Phosphorylation: DIABLO/SMAC

## Identification

Based on the provided sequence, BLASTX identified the protein as **DIABLO IAP-binding mitochondrial protein**, also known as **SMAC**, from *Homo sapiens*.

This protein is known for its role in the regulation of apoptosis, where it antagonizes IAPs, meaning inhibitor of apoptosis proteins.

## Detected phosphorylation

Phosphorylation of DIABLO has been described in the PhosphoSitePlus database. Experimentally identified phosphorylation sites include:

- **S6**
- **S9**
- **S11**
- **T13**
- **S67**
- **S126**
- **T220**
- **S230**

All of these sites are supported by at least one reference. The database also often provides additional information, such as the method of *in vivo* characterization, the cell line used, the cell or tissue type in which phosphorylation was detected, and in some cases the corresponding kinase. For example, AKT1 was associated with S67, while MAPK8/JNK1 was associated with S6 and S9.

Positions **Y114** and **G224** listed in PhosphoSitePlus do not have experimental support for the human protein. These positions were inferred from homology with orthologous proteins, for example in rat, through so-called site groups. This may lead to inaccurate mapping onto the human sequence.

Other databases, such as iPTMnet and Metosite, report matching phosphorylation sites. In most cases, they appear to use PhosphoSitePlus as the primary data source.

## Prediction of phosphorylation sites

### ScanProsite

Using ScanProsite, sequence motifs corresponding to kinase phosphorylation sites were identified.

Predicted CK2 kinase motifs (PS00006):

- **S126**
- **T174**
- **T220**
- **S230**

Predicted PKC kinase motifs (PS00005):

- **T144**
- **T182**
- **S201**

### NetPhos

NetPhos 3.1b predicted a total of **27 potential phosphorylation sites** with a score of at least 0.50.

The highest phosphorylation probability was found for positions **S14, S67, S79, S126, T144, S164, S201, T220 and S230**, which had scores above 0.90.

| Score range | Number of sites | Predicted sites |
|---|---:|---|
| 0.50-0.70 | 11 | S9, S36, T47, S90, T101, T104, S112, S119, S145, Y150, T182 |
| 0.70-0.90 | 7 | S6, S69, T87, Y94, T111, Y172, Y235 |
| > 0.90 | 9 | S14, S67, S79, S126, T144, S164, S201, T220, S230 |

### GPS

Prediction of phosphorylation sites was performed using GPS 6.0 with the **medium threshold** setting. A total of **13 potential phosphorylation sites** were identified and assigned to specific kinase groups.

Because different kinases in GPS have different cutoff values, only sites exceeding the relevant cutoff were considered. For each site, the kinase group with the highest prediction score was selected.

| Site | Score (cutoff) | Kinase |
|---|---:|---|
| S6 | 0.8569 (0.5041) | TKL |
| S9 | 0.5715 (0.5041) | TKL |
| S63 | 0.0879 (0.0403) | CMGC |
| S79 | 0.5260 (0.5041) | TKL |
| T85 | 0.0967 (0.0197) | AGC |
| T111 | 0.0934 (0.0197) | AGC |
| S180 | 0.1424 (0.0532) | CK1 |
| T182 | 0.0717 (0.0532) | CK1 |
| S230 | 0.6733 (0.5041) | TKL |
| Y117 | 0.9051 (0.7641) | TK |
| Y150 | 0.9603 (0.7641) | TK |
| Y172 | 0.9787 (0.7641) | TK |
| Y235 | 0.9967 (0.7641) | TK |

## Comparison of results

| Site | Prosite | NetPhos (score) | GPS (score/cutoff) |
|---|---|---|---|
| S6 | no | yes (0.733) | yes (0.8569/0.5041) |
| S9 | no | yes (0.540) | yes (0.5715/0.5041) |
| S11 | no | no (0.455) | no |
| T13 | no | no (0.450) | no |
| S67 | no | yes (0.990) | no |
| S126 | yes | yes (0.992) | no |
| T220 | yes | yes (0.903) | no |
| S230 | yes | yes (0.996) | yes (0.6733/0.5041) |

Based on the comparison of experimentally identified phosphorylation sites with predictions from ScanProsite, NetPhos and GPS, the prediction approaches were able to capture a substantial part of the real phosphorylated positions. However, their performance differed between methods.

Prosite identified only a limited number of sites corresponding to conserved sequence motifs, reflecting its focus on well-defined consensus sequences. NetPhos identified the largest number of potential phosphorylation sites, which suggests higher sensitivity but lower specificity. In contrast, GPS takes kinase specificity and different threshold values into account, which can lead to more selective results.

The highest agreement was observed for **S230**, which was experimentally identified and predicted by all three tools. Other sites, specifically **S6, S9, S126 and T220**, were supported by at least two prediction methods. **S67** was predicted only by NetPhos, but with a high score.

On the other hand, some detected sites, such as **S11** and **T13**, were not captured by any of the prediction tools. These sites probably do not correspond to typical kinase consensus motifs or are located in an unusual sequence context that is not sufficiently recognized by prediction algorithms.

Overall, the results confirm that combining multiple bioinformatics approaches provides a more comprehensive view of potential phosphorylation sites than using a single tool.

## Sequence

The sequence used for this project is provided in [`sequence.fasta`](./sequence.fasta).
