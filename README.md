# VaData

A finding-level, manually curated database of microRNAs in vascular dementia (VaD), its animal models (2VO, BCCAO, BCAS, multiple microinfarction) and the wider vascular cognitive impairment spectrum.

**Explore the database:** https://aloush-ali-gharib.github.io/VaData/

Each record is one *finding*: one miRNA, in one species and sample, in one comparison, with the direction of change versus controls, the evidence tier (0, in silico prediction, to 4, expression + validated target + functional rescue), the evidence type, and the supporting sentence quoted from the paper.

## How to use

Open https://aloush-ali-gharib.github.io/VaData/ in any browser. No login or installation is needed.

- **Search** by miRNA, target gene, model or author. Example: type `miR-143` to get 5 findings from 4 studies. Click a finding to see its details and the sentence quoted from the paper.
- **Filter** by species, scope class, sample, direction, evidence tier and evidence type. Example: set *Species* to Rat and *Evidence tier* to 4 to list the 18 rat findings that have expression, a validated target and functional evidence.
- **Download** the full data as CSV or Excel (see below). The data dictionary explains every column, and `paper_id` joins findings to studies.

## Release

**Release 1, 23 November 2026**: 66 included studies, 250 findings, 203 distinct miRNA names. Literature search: PubMed, 16 October 2026.

## Download

| File | Content |
|---|---|
| [`downloads/VaData_findings.csv`](downloads/VaData_findings.csv) | 250 curated findings |
| [`downloads/VaData_studies.csv`](downloads/VaData_studies.csv) | 66 included studies with DOI and PMID; joins to findings by `paper_id` |
| [`downloads/VaData.xlsx`](downloads/VaData.xlsx) | Both tables and the data dictionary in one workbook |
| [`downloads/VaData_data_dictionary.csv`](downloads/VaData_data_dictionary.csv) | Description of every column |
| [`downloads/SHA256SUMS.txt`](downloads/SHA256SUMS.txt) | Checksums to verify the downloads |

## How to cite

Gharib Gharib A, et al. VaData: a finding-level, manually curated database of microRNAs in vascular dementia and chronic cerebral hypoperfusion. Manuscript in preparation, 2026. Please also state the release you used (Release 1).

A machine-readable citation is in [`CITATION.cff`](CITATION.cff).

## Licence

Data and website are released under the Creative Commons Attribution 4.0 International licence (CC BY 4.0). See [`LICENSE`](LICENSE).

## Contact

Department of Computational Sciences, Central University of Punjab, Bathinda, India.

VaData is for research use and is not a clinical resource.
