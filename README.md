# Computational Exploration of EGFR–Erlotinib Interactions

A structure-based analysis of how the cancer drug erlotinib binds the EGFR kinase domain, using PDB entry 1M17, Python and Biopython.

## Research question
Which residues of EGFR contact erlotinib, and what types of interactions hold the drug in the binding pocket?

## Background
[Write 4–5 sentences from UniProt entry P00533: what EGFR does, where it sits in the cell, why it matters in cancer, and why erlotinib targets it.]

## Data sources
- RCSB Protein Data Bank, entry 1M17 (X-ray crystallography, resolution [x.x Å]). Accessed 27 Dec 2026.
- UniProt, entry P00533 (human EGFR). Accessed 27 Dec 2026.

## Methods
- Structure downloaded from RCSB and parsed with Biopython.
- Binding pocket: protein residues with any atom within 4.0 Å of erlotinib (ligand code AQ4).
- Hydrogen-bond candidates: ligand N/O atoms within 3.5 Å of protein donor atoms (backbone N and selected side-chain donors). Water was excluded.
- Hydrophobic contacts: ligand carbon within 4.0 Å of a side-chain carbon of a hydrophobic residue.
- Visualization with py3Dmol.
- Residue numbers follow the 1M17 file (add 24 for UniProt numbering).

## Key findings
- 15 residues lie within 4 Å of erlotinib.
- Hinge hydrogen bond: Met769 backbone NH to ligand N2 (2.70 Å), the typical kinase-inhibitor binding mode.
- A second candidate, Gly772 N to ligand O4 (3.24 Å), needs angle validation.
- Hydrophobic contacts are concentrated on Leu694 (5 atom pairs), Met769, Ala719, Leu764, Leu768 and Leu820.

| Type | Residue | Contacts |
|---|---|---|
| H-bond candidate | Met769 | 1 |
| H-bond candidate | Gly772 | 1 |
| Hydrophobic | Leu694 | 5 |
| Hydrophobic | Met769 | 2 |
| Hydrophobic | Ala719, Leu764, Leu768, Leu820 | 1 each |

## Limitations
- One static crystal structure, so protein flexibility is not captured.
- Distance cutoffs only: no hydrogens or bond angles, so H-bonds are candidates, not confirmed.
- Water-mediated contacts (for example with the gatekeeper Thr766) are not captured.
- Contact counts are not binding energies.
- No docking or energy calculations.

## How to run
```
pip install biopython py3Dmol pandas requests
jupyter notebook egfr_project.ipynb
```
Run the cells from top to bottom.

## References
- [Original 1M17 paper: authors, title, journal, year. Find it on the RCSB 1M17 page.]
- RCSB PDB: https://www.rcsb.org
- UniProt: https://www.uniprot.org
- Biopython and py3Dmol documentation.

## Acknowledgements
Project structure inspired by an educational post on research-project workflows. AI assistance was used for guidance and code explanations; the analysis and results were checked by me.
