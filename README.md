# VaData

A manually curated, species-resolved database of microRNA findings in vascular dementia (VaD), its animal models (2VO, BCCAO, BCAS, multiple microinfarction) and the wider vascular cognitive impairment spectrum.

**Explore the database:** https://aloush-ali-gharib.github.io/VaData/

Each record is one *finding*: one miRNA, in one species and sample, in one comparison, with the direction of change versus controls, the evidence tier (0 in silico prediction to 3 expression + validated target + functional rescue), the evidence type, and the supporting sentence quoted from the paper.

## Release

**Release 1, 16 November 2026**: 72 included studies, 262 findings, 207 distinct miRNA names. Literature search: PubMed, 16 October 2026.

## Download

| File | Content |
|---|---|
| [`downloads/VaData_findings.csv`](downloads/VaData_findings.csv) | 262 curated findings |
| [`downloads/VaData_studies.csv`](downloads/VaData_studies.csv) | 72 included studies with DOI and PMID; joins to findings by `paper_id` |
| [`downloads/VaData.xlsx`](downloads/VaData.xlsx) | Both tables and the data dictionary in one workbook |
| [`downloads/VaData_data_dictionary.csv`](downloads/VaData_data_dictionary.csv) | Description of every column |
| [`downloads/SHA256SUMS.txt`](downloads/SHA256SUMS.txt) | Checksums to verify the downloads |

## How to cite

Gharib AG, et al. VaData: a manually curated, species-resolved database of microRNAs in vascular dementia and chronic cerebral hypoperfusion. Manuscript in preparation, 2026. Please also state the release you used (Release 1).

A machine-readable citation is in [`CITATION.cff`](CITATION.cff).

## Licence

Data and website are released under the Creative Commons Attribution 4.0 International licence (CC BY 4.0). See [`LICENSE`](LICENSE).

## Contact

Department of Computational Sciences, Central University of Punjab, Bathinda, India.

VaData is for research use and is not a clinical resource.
