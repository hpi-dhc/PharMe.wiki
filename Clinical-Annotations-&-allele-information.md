### Information from APIs

#### [PharmGKB](https://api.pharmgkb.org/swagger/#/)

- [fetch clinical annotation](https://api.pharmgkb.org/swagger/#/data/get_data_clinicalAnnotation) e.g. by related chemical or gene variant symbol → array of `data` objects
- phenotype category in `data.type`
- `type` is a list of categories in `{'Dosage', 'Efficacy', 'Metabolism/PK', 'Toxicity', 'Other'}`
- implied (by us) meaning of categories
    - `Metabolism/PK`: info about change in metabolism, no concrete clinical action / conclusion mentioned
    - `Dosage`: suggestion about relative dosing and reasoning
    - `Efficacy`: efficacy-related clinical outcomes i.e. increase / decrease
    - `Toxicity`: analogous to efficacy
- `data.relatedDiseases?` may describe possible adverse events / symptoms (listed on PharmGKB-website as 'Phenotypes', see [example](https://www.pharmgkb.org/clinicalAnnotation/1451282440))
- `data.allelePhenotypes` is array of objects including `allele` (e.g. `*1`), `limitedEvidence` (`bool`) and `phenotype` (elaborate medical description not suitable for patients)
- `data.score` is score as described below
    - `data.scoreDetails` lists individual contributing variant annotations and their scores and IDs
    -  IDs can be used to [query variant annotation](https://api.pharmgkb.org/swagger/#/data/get_data_variantAnnotation__id_) and retrieve study parameters (e.g. `p`-value, number of cases / controls, biographical groups, study types, references, etc)

#### [CPIC](https://documenter.getpostman.com/view/1446428/Szt78VUJ?version=latest)

- look up star allele / haplotype / diplotype function (e.g. `no | decreased | normal | increased function`, `normal | ultrarapid | ... metabolizer`)

### Resources

- [PharmGKB clinical annotation curation process](https://cpicpgx.org/wp-content/uploads/2021/04/CA-scoring-CPIC-presentation.pdf)
    - *Variant annotation* is a single finding from a single paper; variant annotations include study data
    - *Clinical annotation* is a summary of all curated information on a single variant-drug pair
- [PharmGKB annotation scoring process](https://s3.pgkb.org/attachment/34216021.pdf)
    - categories are added by curators

### Other findings / ideas

- `data.allelePhenotypes.phenotype` descriptions within one clinical annotation are largely equal
    - NLP could focus on difference between star allele annotations
- combine phenotype categories (PharmGKB) and allele function categories (CPIC) for risk evaluation