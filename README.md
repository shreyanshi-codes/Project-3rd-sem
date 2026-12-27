# Computational Exploration of EGFR–Erlotinib Interactions

A structure-based analysis of how the cancer drug erlotinib binds the EGFR kinase domain, using PDB entry 1M17, Python and Biopython.

## Research question
Which residues of EGFR contact erlotinib, and what types of interactions hold the drug in the binding pocket?
![Erlotinib in the EGFR pocket](pocket.png)

## Background
The epidermal growth factor receptor (EGFR) is a receptor tyrosine kinase found in the cell membrane. When a growth factor such as EGF binds its extracellular region, EGFR forms dimers and its intracellular kinase domain phosphorylates tyrosine residues, activating signalling pathways such as RAS–MAPK and PI3K–AKT that control cell growth, survival and proliferation. Overactive EGFR, through overexpression or activating mutations, is implicated in several cancers, including non-small cell lung cancer. Erlotinib is an ATP-competitive inhibitor that binds the kinase domain's ATP pocket and blocks this signalling. The structure analysed here (PDB 1M17) is the EGFR kinase domain in complex with erlotinib.

## Data sources
- RCSB Protein Data Bank, entry 1M17 (X-ray crystallography, resolution 2.60 Å). Accessed 27 Dec 2026.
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
- Stamos J, Sliwkowski MX, Eigenbrot C. Structure of the epidermal growth factor receptor kinase domain alone and in complex with a 4-anilinoquinazoline inhibitor. J Biol Chem. 2002;277(48):46265–46272.
- RCSB PDB: https://www.rcsb.org
- UniProt: https://www.uniprot.org
- Biopython and py3Dmol documentation.

## Acknowledgements
Project structure inspired by an educational post on research-project workflows. AI assistance was used for guidance and code explanations; the analysis and results were checked by me.
