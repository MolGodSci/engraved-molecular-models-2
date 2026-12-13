# Engraved molecular models (part 2)

The collection is split across repositories because of the GitHub size limit. Other parts: [part 1](https://github.com/MolGodSci/engraved-molecular-models).
Each molecule is in exactly one part.

Free, 3D-printable ball-and-stick models of real molecules, with the **element symbol engraved on every atom**.
A student holding the model can read which atom is which and how the atoms are connected, without a colour key and even
from a single-colour print. The models are made for chemistry teachers, students and makers.

Project page: https://molgod.org/engraved-molecular-models/

## What is in this repository

```
models/<CAS>/<name>.stl          the printable mesh (binary STL, coordinates in angstrom)
models/<CAS>/<name>-render.png   a preview render of the same mesh
models/<CAS>/metadata.json       CAS number, name, formula, PubChem CID, SHA-256 of the STL, citation DOI, Commons URL
```

- Geometry comes from PubChem computed 3D conformers; atomic coordinates and connectivity are not changed.
- Each STL is byte-for-byte the same file as the one on Wikimedia Commons (the SHA-256 in `metadata.json` lets you check it).
- **Scale before printing:** STL has no unit and these files are in angstrom, so scale them (for example 10x) in your slicer.
- New molecules are added over time; this list is regenerated on every update.

## Licence

All models, renders and metadata are licensed under **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)**,
see [LICENSE](LICENSE). Credit "MolGod.org", link to the original and to the licence, say what you changed, and share
adaptations under the same licence. Suggested attribution:

> "<Molecule> 3D model by MolGod.org, https://molgod.org/engraved-molecular-models/, CC BY-SA 4.0"

## How to cite

Please cite the **Zenodo concept DOI** of each molecule (column "Cite" below). It always resolves to the latest version of the
record. This repository has no DOI of its own; it is a mirror for convenient download, not a separate dataset.
`CITATION.cff` describes the collection.

Themed collections of the same models are also deposited in research repositories (B2SHARE, OSF); they are linked from the
project page above.

## Models (40)

| Molecule | CAS | Formula | Cite (Zenodo concept DOI) | Wikimedia Commons | MolGod page | PubChem CID |
|---|---|---|---|---|---|---|
| [(2H14)Methylcyclohexane](models/10120-28-2/metadata.json) | 10120-28-2 | C7H14 | [10.5281/zenodo.23586676](https://doi.org/10.5281/zenodo.23586676) | [Commons](https://commons.wikimedia.org/wiki/File%3A%282H14%29Methylcyclohexane-3D-molecular-model-engraved-CAS-10120-28-2.stl) | [molgod.org](https://molgod.org/molecule/10120-28-2/) | [524602](https://pubchem.ncbi.nlm.nih.gov/compound/524602) |
| [1-(2-Hydroxyethyl)piperazine](models/103-76-4/metadata.json) | 103-76-4 | C6H14N2O | [10.5281/zenodo.23629922](https://doi.org/10.5281/zenodo.23629922) | [Commons](https://commons.wikimedia.org/wiki/File%3A1-%282-Hydroxyethyl%29piperazine-3D-molecular-model-engraved-CAS-103-76-4.stl) | [molgod.org](https://molgod.org/molecule/103-76-4/) | [7677](https://pubchem.ncbi.nlm.nih.gov/compound/7677) |
| [1-Chloro-4-iodobutane](models/10297-05-9/metadata.json) | 10297-05-9 | C4H8ClI | [10.5281/zenodo.23619818](https://doi.org/10.5281/zenodo.23619818) | [Commons](https://commons.wikimedia.org/wiki/File%3A1-Chloro-4-iodobutane-3D-molecular-model-engraved-CAS-10297-05-9.stl) | [molgod.org](https://molgod.org/molecule/10297-05-9/) | [82527](https://pubchem.ncbi.nlm.nih.gov/compound/82527) |
| [1-Ethoxy-2-propanol](models/1569-02-4/metadata.json) | 1569-02-4 | C5H12O2 | [10.5281/zenodo.23953833](https://doi.org/10.5281/zenodo.23953833) | [Commons](https://commons.wikimedia.org/wiki/File%3A1-Ethoxy-2-propanol-3D-molecular-model-engraved-CAS-1569-02-4.stl) | [molgod.org](https://molgod.org/molecule/1569-02-4/) | [15287](https://pubchem.ncbi.nlm.nih.gov/compound/15287) |
| [2,2-Dibromo-3-nitrilopropionamide](models/10222-01-2/metadata.json) | 10222-01-2 | C3H2Br2N2O | [10.5281/zenodo.23586728](https://doi.org/10.5281/zenodo.23586728) | [Commons](https://commons.wikimedia.org/wiki/File%3A2%2C2-Dibromo-3-nitrilopropionamide-3D-molecular-model-engraved-CAS-10222-01-2.stl) | [molgod.org](https://molgod.org/molecule/10222-01-2/) | [25059](https://pubchem.ncbi.nlm.nih.gov/compound/25059) |
| [2-Ethylhexanol](models/104-76-7/metadata.json) | 104-76-7 | C8H18O | [10.5281/zenodo.23670716](https://doi.org/10.5281/zenodo.23670716) | [Commons](https://commons.wikimedia.org/wiki/File%3A2-Ethylhexanol-3D-molecular-model-engraved-CAS-104-76-7.stl) | [molgod.org](https://molgod.org/molecule/104-76-7/) | [7720](https://pubchem.ncbi.nlm.nih.gov/compound/7720) |
| [2-Ethylhexyl vinyl ether](models/103-44-6/metadata.json) | 103-44-6 | C10H20O | [10.5281/zenodo.23629862](https://doi.org/10.5281/zenodo.23629862) | [Commons](https://commons.wikimedia.org/wiki/File%3A2-Ethylhexyl_vinyl_ether-3D-molecular-model-engraved-CAS-103-44-6.stl) | [molgod.org](https://molgod.org/molecule/103-44-6/) | [61004](https://pubchem.ncbi.nlm.nih.gov/compound/61004) |
| [2-Mercaptoethanol](models/60-24-2/metadata.json) | 60-24-2 | C2H6OS | [10.5281/zenodo.23969909](https://doi.org/10.5281/zenodo.23969909) | [Commons](https://commons.wikimedia.org/wiki/File%3A2-Mercaptoethanol-3D-molecular-model-engraved-CAS-60-24-2.stl) | [molgod.org](https://molgod.org/molecule/60-24-2/) | [1567](https://pubchem.ncbi.nlm.nih.gov/compound/1567) |
| [2-Phenyl-1,3-thiazole-5-carbaldehyde](models/1011-40-1/metadata.json) | 1011-40-1 | C10H7NOS | [10.5281/zenodo.23586655](https://doi.org/10.5281/zenodo.23586655) | [Commons](https://commons.wikimedia.org/wiki/File%3A2-Phenyl-1%2C3-thiazole-5-carbaldehyde-3D-molecular-model-engraved-CAS-1011-40-1.stl) | [molgod.org](https://molgod.org/molecule/1011-40-1/) | [2763706](https://pubchem.ncbi.nlm.nih.gov/compound/2763706) |
| [3-Bromo-5-chloro-2-methoxypyridine](models/102830-75-1/metadata.json) | 102830-75-1 | C6H5BrClNO | [10.5281/zenodo.23586744](https://doi.org/10.5281/zenodo.23586744) | [Commons](https://commons.wikimedia.org/wiki/File%3A3-Bromo-5-chloro-2-methoxypyridine-3D-molecular-model-engraved-CAS-102830-75-1.stl) | [molgod.org](https://molgod.org/molecule/102830-75-1/) | [13567751](https://pubchem.ncbi.nlm.nih.gov/compound/13567751) |
| [4-(Piperidin-1-yl)benzaldehyde](models/10338-57-5/metadata.json) | 10338-57-5 | C12H15NO | [10.5281/zenodo.23670669](https://doi.org/10.5281/zenodo.23670669) | [Commons](https://commons.wikimedia.org/wiki/File%3A4-%28Piperidin-1-yl%29benzaldehyde-3D-molecular-model-engraved-CAS-10338-57-5.stl) | [molgod.org](https://molgod.org/molecule/10338-57-5/) | [291354](https://pubchem.ncbi.nlm.nih.gov/compound/291354) |
| [4-Chloro-3-nitroanisole](models/10298-80-3/metadata.json) | 10298-80-3 | C7H6ClNO3 | [10.5281/zenodo.23629773](https://doi.org/10.5281/zenodo.23629773) | [Commons](https://commons.wikimedia.org/wiki/File%3A4-Chloro-3-nitroanisole-3D-molecular-model-engraved-CAS-10298-80-3.stl) | [molgod.org](https://molgod.org/molecule/10298-80-3/) | [25140](https://pubchem.ncbi.nlm.nih.gov/compound/25140) |
| [4-Fluoro-1,3-dihydroxybenzene](models/103068-41-3/metadata.json) | 103068-41-3 | C6H5FO2 | [10.5281/zenodo.23670648](https://doi.org/10.5281/zenodo.23670648) | [Commons](https://commons.wikimedia.org/wiki/File%3A4-Fluoro-1%2C3-dihydroxybenzene-3D-molecular-model-engraved-CAS-103068-41-3.stl) | [molgod.org](https://molgod.org/molecule/103068-41-3/) | [10558640](https://pubchem.ncbi.nlm.nih.gov/compound/10558640) |
| [Acetic acid](models/64-19-7/metadata.json) | 64-19-7 | C2H4O2 | [10.5281/zenodo.23850379](https://doi.org/10.5281/zenodo.23850379) | [Commons](https://commons.wikimedia.org/wiki/File%3AAcetic_acid-3D-molecular-model-engraved-CAS-64-19-7.stl) | [molgod.org](https://molgod.org/molecule/64-19-7/) | [176](https://pubchem.ncbi.nlm.nih.gov/compound/176) |
| [Butyl Acetate](models/123-86-4/metadata.json) | 123-86-4 | C6H12O2 | [10.5281/zenodo.23952904](https://doi.org/10.5281/zenodo.23952904) | [Commons](https://commons.wikimedia.org/wiki/File%3AButyl_Acetate-3D-molecular-model-engraved-CAS-123-86-4.stl) | [molgod.org](https://molgod.org/molecule/123-86-4/) | [31272](https://pubchem.ncbi.nlm.nih.gov/compound/31272) |
| [Cinnamaldehyde](models/104-55-2/metadata.json) | 104-55-2 | C9H8O | [10.5281/zenodo.23670702](https://doi.org/10.5281/zenodo.23670702) | [Commons](https://commons.wikimedia.org/wiki/File%3ACinnamaldehyde-3D-molecular-model-engraved-CAS-104-55-2.stl) | [molgod.org](https://molgod.org/molecule/104-55-2/) | [637511](https://pubchem.ncbi.nlm.nih.gov/compound/637511) |
| [Cyclohexanone](models/108-94-1/metadata.json) | 108-94-1 | C6H10O | [10.5281/zenodo.23838110](https://doi.org/10.5281/zenodo.23838110) | [Commons](https://commons.wikimedia.org/wiki/File%3ACyclohexanone-3D-molecular-model-engraved-CAS-108-94-1.stl) | [molgod.org](https://molgod.org/molecule/108-94-1/) | [7967](https://pubchem.ncbi.nlm.nih.gov/compound/7967) |
| [Decane](models/124-18-5/metadata.json) | 124-18-5 | C10H22 | [10.5281/zenodo.23953195](https://doi.org/10.5281/zenodo.23953195) | [Commons](https://commons.wikimedia.org/wiki/File%3ADecane-3D-molecular-model-engraved-CAS-124-18-5.stl) | [molgod.org](https://molgod.org/molecule/124-18-5/) | [15600](https://pubchem.ncbi.nlm.nih.gov/compound/15600) |
| [Dtdm](models/103-34-4/metadata.json) | 103-34-4 | C8H16N2O2S2 | [10.5281/zenodo.23629812](https://doi.org/10.5281/zenodo.23629812) | [Commons](https://commons.wikimedia.org/wiki/File%3ADtdm-3D-molecular-model-engraved-CAS-103-34-4.stl) | [molgod.org](https://molgod.org/molecule/103-34-4/) | [7648](https://pubchem.ncbi.nlm.nih.gov/compound/7648) |
| [Ethylene](models/74-85-1/metadata.json) | 74-85-1 | C2H4 | [10.5281/zenodo.23751913](https://doi.org/10.5281/zenodo.23751913) | [Commons](https://commons.wikimedia.org/wiki/File%3AEthylene-3D-molecular-model-engraved-CAS-74-85-1.stl) | [molgod.org](https://molgod.org/molecule/74-85-1/) | [6325](https://pubchem.ncbi.nlm.nih.gov/compound/6325) |
| [Formaldehyde](models/50-00-0/metadata.json) | 50-00-0 | CH2O | [10.5281/zenodo.23689864](https://doi.org/10.5281/zenodo.23689864) | [Commons](https://commons.wikimedia.org/wiki/File%3AFormaldehyde-3D-molecular-model-engraved-CAS-50-00-0.stl) | [molgod.org](https://molgod.org/molecule/50-00-0/) | [712](https://pubchem.ncbi.nlm.nih.gov/compound/712) |
| [Glycerol](models/56-81-5/metadata.json) | 56-81-5 | C3H8O3 | [10.5281/zenodo.23838123](https://doi.org/10.5281/zenodo.23838123) | [Commons](https://commons.wikimedia.org/wiki/File%3AGlycerol-3D-molecular-model-engraved-CAS-56-81-5.stl) | [molgod.org](https://molgod.org/molecule/56-81-5/) | [753](https://pubchem.ncbi.nlm.nih.gov/compound/753) |
| [Ibuprofen,](models/15687-27-1/metadata.json) | 15687-27-1 | C13H18O2 | [10.5281/zenodo.23689377](https://doi.org/10.5281/zenodo.23689377) | [Commons](https://commons.wikimedia.org/wiki/File%3AIbuprofen%2C_%28%2B-%29-3D-molecular-model-engraved-CAS-15687-27-1.stl) | [molgod.org](https://molgod.org/molecule/15687-27-1/) | [3672](https://pubchem.ncbi.nlm.nih.gov/compound/3672) |
| [Isophthalic Acid](models/121-91-5/metadata.json) | 121-91-5 | C8H6O4 | [10.5281/zenodo.23952396](https://doi.org/10.5281/zenodo.23952396) | [Commons](https://commons.wikimedia.org/wiki/File%3AIsophthalic_Acid-3D-molecular-model-engraved-CAS-121-91-5.stl) | [molgod.org](https://molgod.org/molecule/121-91-5/) | [8496](https://pubchem.ncbi.nlm.nih.gov/compound/8496) |
| [Maleic Anhydride](models/108-31-6/metadata.json) | 108-31-6 | C4H2O3 | [10.5281/zenodo.23838103](https://doi.org/10.5281/zenodo.23838103) | [Commons](https://commons.wikimedia.org/wiki/File%3AMaleic_Anhydride-3D-molecular-model-engraved-CAS-108-31-6.stl) | [molgod.org](https://molgod.org/molecule/108-31-6/) | [7923](https://pubchem.ncbi.nlm.nih.gov/compound/7923) |
| [Melatonin](models/73-31-4/metadata.json) | 73-31-4 | C13H16N2O2 | [10.5281/zenodo.23718956](https://doi.org/10.5281/zenodo.23718956) | [Commons](https://commons.wikimedia.org/wiki/File%3AMelatonin-3D-molecular-model-engraved-CAS-73-31-4.stl) | [molgod.org](https://molgod.org/molecule/73-31-4/) | [896](https://pubchem.ncbi.nlm.nih.gov/compound/896) |
| [Methane](models/74-82-8/metadata.json) | 74-82-8 | CH4 | [10.5281/zenodo.23718987](https://doi.org/10.5281/zenodo.23718987) | [Commons](https://commons.wikimedia.org/wiki/File%3AMethane-3D-molecular-model-engraved-CAS-74-82-8.stl) | [molgod.org](https://molgod.org/molecule/74-82-8/) | [297](https://pubchem.ncbi.nlm.nih.gov/compound/297) |
| [N-isopropyl-N'-phenyl-p-phenylenediamine](models/101-72-4/metadata.json) | 101-72-4 | C15H18N2 | [10.5281/zenodo.23585791](https://doi.org/10.5281/zenodo.23585791) | [Commons](https://commons.wikimedia.org/wiki/File%3AN-isopropyl-N%27-phenyl-p-phenylenediamine-3D-molecular-model-engraved-CAS-101-72-4.stl) | [molgod.org](https://molgod.org/molecule/101-72-4/) | [7573](https://pubchem.ncbi.nlm.nih.gov/compound/7573) |
| [Neopentyl glycol](models/126-30-7/metadata.json) | 126-30-7 | C5H12O2 | [10.5281/zenodo.23953668](https://doi.org/10.5281/zenodo.23953668) | [Commons](https://commons.wikimedia.org/wiki/File%3ANeopentyl_glycol-3D-molecular-model-engraved-CAS-126-30-7.stl) | [molgod.org](https://molgod.org/molecule/126-30-7/) | [31344](https://pubchem.ncbi.nlm.nih.gov/compound/31344) |
| [Norepinephrine](models/51-41-2/metadata.json) | 51-41-2 | C8H11NO3 | [10.5281/zenodo.23718723](https://doi.org/10.5281/zenodo.23718723) | [Commons](https://commons.wikimedia.org/wiki/File%3ANorepinephrine-3D-molecular-model-engraved-CAS-51-41-2.stl) | [molgod.org](https://molgod.org/molecule/51-41-2/) | [439260](https://pubchem.ncbi.nlm.nih.gov/compound/439260) |
| [P-Toluenesulfonic acid](models/104-15-4/metadata.json) | 104-15-4 | C7H8O3S | [10.5281/zenodo.23670692](https://doi.org/10.5281/zenodo.23670692) | [Commons](https://commons.wikimedia.org/wiki/File%3AP-Toluenesulfonic_acid-3D-molecular-model-engraved-CAS-104-15-4.stl) | [molgod.org](https://molgod.org/molecule/104-15-4/) | [6101](https://pubchem.ncbi.nlm.nih.gov/compound/6101) |
| [Phenethyl Cinnamate](models/103-53-7/metadata.json) | 103-53-7 | C17H16O2 | [10.5281/zenodo.23629884](https://doi.org/10.5281/zenodo.23629884) | [Commons](https://commons.wikimedia.org/wiki/File%3APhenethyl_Cinnamate-3D-molecular-model-engraved-CAS-103-53-7.stl) | [molgod.org](https://molgod.org/molecule/103-53-7/) | [5369459](https://pubchem.ncbi.nlm.nih.gov/compound/5369459) |
| [Phenylacetic Acid](models/103-82-2/metadata.json) | 103-82-2 | C8H8O2 | [10.5281/zenodo.23629939](https://doi.org/10.5281/zenodo.23629939) | [Commons](https://commons.wikimedia.org/wiki/File%3APhenylacetic_Acid-3D-molecular-model-engraved-CAS-103-82-2.stl) | [molgod.org](https://molgod.org/molecule/103-82-2/) | [999](https://pubchem.ncbi.nlm.nih.gov/compound/999) |
| [Propylene](models/115-07-1/metadata.json) | 115-07-1 | C3H6 | [10.5281/zenodo.23670730](https://doi.org/10.5281/zenodo.23670730) | [Commons](https://commons.wikimedia.org/wiki/File%3APropylene-3D-molecular-model-engraved-CAS-115-07-1.stl) | [molgod.org](https://molgod.org/molecule/115-07-1/) | [8252](https://pubchem.ncbi.nlm.nih.gov/compound/8252) |
| [Testosterone](models/58-22-0/metadata.json) | 58-22-0 | C19H28O2 | [10.5281/zenodo.23718905](https://doi.org/10.5281/zenodo.23718905) | [Commons](https://commons.wikimedia.org/wiki/File%3ATestosterone-3D-molecular-model-engraved-CAS-58-22-0.stl) | [molgod.org](https://molgod.org/molecule/58-22-0/) | [6013](https://pubchem.ncbi.nlm.nih.gov/compound/6013) |
| [Tetramethoxypropane](models/102-52-3/metadata.json) | 102-52-3 | C7H16O4 | [10.5281/zenodo.23586688](https://doi.org/10.5281/zenodo.23586688) | [Commons](https://commons.wikimedia.org/wiki/File%3ATetramethoxypropane-3D-molecular-model-engraved-CAS-102-52-3.stl) | [molgod.org](https://molgod.org/molecule/102-52-3/) | [66019](https://pubchem.ncbi.nlm.nih.gov/compound/66019) |
| [Triazabicyclodecene](models/5807-14-7/metadata.json) | 5807-14-7 | C7H13N3 | [10.5281/zenodo.23954218](https://doi.org/10.5281/zenodo.23954218) | [Commons](https://commons.wikimedia.org/wiki/File%3ATriazabicyclodecene-3D-molecular-model-engraved-CAS-5807-14-7.stl) | [molgod.org](https://molgod.org/molecule/5807-14-7/) | [79873](https://pubchem.ncbi.nlm.nih.gov/compound/79873) |
| [Triethanolamine](models/102-71-6/metadata.json) | 102-71-6 | C6H15NO3 | [10.5281/zenodo.23586700](https://doi.org/10.5281/zenodo.23586700) | [Commons](https://commons.wikimedia.org/wiki/File%3ATriethanolamine-3D-molecular-model-engraved-CAS-102-71-6.stl) | [molgod.org](https://molgod.org/molecule/102-71-6/) | [7618](https://pubchem.ncbi.nlm.nih.gov/compound/7618) |
| [Triphenylphosphine](models/603-35-0/metadata.json) | 603-35-0 | C18H15P | [10.5281/zenodo.23969913](https://doi.org/10.5281/zenodo.23969913) | [Commons](https://commons.wikimedia.org/wiki/File%3ATriphenylphosphine-3D-molecular-model-engraved-CAS-603-35-0.stl) | [molgod.org](https://molgod.org/molecule/603-35-0/) | [11776](https://pubchem.ncbi.nlm.nih.gov/compound/11776) |
| [Water](models/7732-18-5/metadata.json) | 7732-18-5 | H2O | [10.5281/zenodo.23751921](https://doi.org/10.5281/zenodo.23751921) | [Commons](https://commons.wikimedia.org/wiki/File%3AWater-3D-molecular-model-engraved-CAS-7732-18-5.stl) | [molgod.org](https://molgod.org/molecule/7732-18-5/) | [962](https://pubchem.ncbi.nlm.nih.gov/compound/962) |

## Source structures

Kim, S., Chen, J., Cheng, T., et al. (2025). PubChem 2025 update. *Nucleic Acids Research*, 53(D1), D1516-D1525.
https://doi.org/10.1093/nar/gkae1059

## Contact

Questions, classroom feedback and requests for a molecule by its CAS number: https://molgod.org/contact/
