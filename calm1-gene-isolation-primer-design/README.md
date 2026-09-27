# CALM1 Gene Isolation and Primer Design

## Identification

The unknown mollusc was identified using the provided **cytochrome c oxidase subunit I (COI)** sequence. The sequence was analysed using **BLASTN** against the NCBI Nucleotide collection, with the search restricted to the phylum *Mollusca* and the **Highly similar sequences (megablast)** algorithm selected.

The search returned 100 sequences with **98–100% query coverage**, **E-value 0**, and **95.05–96.28% sequence identity**. All matching sequences represented COI sequences from different isolates of *Ruditapes philippinarum*.

Because the sequence identity was not sufficient for a reliable species-level assignment, the unknown organism was assigned to the genus **_Ruditapes_**.

## CALM1 sequence selection

Calmodulin gene sequences were searched in **NCBI Gene**. Searches were initially performed using the most specific available taxonomic level and were broadened when no suitable record was found. For example, after searching within the genus, the query `(calmodulin) AND Veneridae` was used.

For each selected record, the corresponding **NCBI Nucleotide / GenBank** entry was opened and the annotated **CDS** region was retrieved.

Ten CALM1 coding sequences from related organisms were selected. All selected organisms belong to the class **Bivalvia**, as does *Ruditapes philippinarum*. The closest selected organism was *Mercenaria mercenaria*, which also shares the order **Venerida** and family **Veneridae** with *Ruditapes philippinarum*.

The sequences used for the analysis are provided in [`sequences.fasta`](sequences.fasta).

## Multiple sequence alignment

The selected CALM1 coding sequences were aligned using **Clustal Omega**. Conserved regions in the alignment were then identified as candidate regions for degenerate primer design.

The complete multiple sequence alignment is provided in [`alignment.aln`](alignment.aln).

## Primer design

Degenerate primers were designed from conserved regions of the multiple sequence alignment. Primer selection considered both sequence conservation and the degree of degeneracy, together with properties relevant to PCR such as primer length, GC content, melting temperature, self-complementarity, hairpin formation and specificity for the selected region.

| Primer | Sequence (5′ → 3′) |
| --- | --- |
| **CALM1_F_deg** | `ATGATGGCVMGDAARATGAA` |
| **CALM1_R_deg** | `TCRTCHACYTCYTCRTCYGT` |

The forward primer is **20 nt** long and has a GC content of approximately **30–50%**, depending on the degenerate variant. Several closely related primer sequences could be designed in this conserved region, including variants with potentially more favourable properties such as a higher GC content or a G/C nucleotide at the 3′ end. The selected primer was preferred because it had the lowest degeneracy, corresponding to **36 possible variants**.

Its melting temperature was estimated as **44–52 °C** from GC content and length, **38–47 °C** when salt effects were included, and **56.55–64.88 °C** using the nearest-neighbour method.

The reverse primer is also **20 nt** long and has a GC content of approximately **35–65%**. Its melting temperature was estimated as **46–58 °C** from GC content and length, **41–53 °C** with salt correction, and **57.11–70.30 °C** using the nearest-neighbour method.

For further work, the melting-temperature ranges obtained using the nearest-neighbour method were used. The expected PCR product length is **158 bp**.

## PCR conditions

**Phusion Hot Start Flex DNA Polymerase** was selected as a possible polymerase for amplification. Its high fidelity is suitable because the amplified sequence could subsequently be used for approaches such as **genome walking** or **RACE**. The hot-start format can also reduce non-specific primer annealing.

Because the degenerate primer variants differ in their properties, some non-specific amplification may still occur. The following thermocycler programme was proposed according to the manufacturer's recommendations for the selected polymerase and primer conditions:

| Step | Temperature | Time |
| --- | ---: | ---: |
| Initial denaturation | 98 °C | 30 s |
| Denaturation | 98 °C | 5 s |
| Primer annealing | 57 °C | 10 s |
| Extension | 72 °C | 15 s |
| Final extension | 72 °C | 5 min |

The denaturation, annealing and extension steps were proposed for **30 cycles**. If non-specific products were observed or amplification was unsuccessful, the annealing temperature could be further optimised using a temperature gradient.

## Conclusion

The unknown mollusc was assigned to the genus *Ruditapes* based on COI sequence similarity. Ten CALM1 coding sequences from related bivalves were retrieved and aligned to identify conserved regions suitable for primer design.

A pair of degenerate primers was selected as a compromise between sequence conservation, degeneracy and PCR-related properties. The proposed primer pair is expected to amplify a **158 bp** CALM1 fragment and can serve as a starting point for experimental isolation of the gene from the unknown mollusc.

## References

- Layton, K., Martel, A., & Hebert, P. (2014). Patterns of DNA Barcode Variation in Canadian Marine Molluscs. *PLoS ONE*, 9, e95003. https://doi.org/10.1371/journal.pone.0095003
- Liu, J., Li, Q., Kong, L., Yu, H., & Zheng, X. (2011). Identifying the true oysters (Bivalvia: Ostreidae) with mitochondrial phylogeny and distance-based DNA barcoding. *Molecular Ecology Resources*, 11, 820–830. https://doi.org/10.1111/j.1755-0998.2011.03025.x
