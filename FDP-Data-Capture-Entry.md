Coming soon...

# Entering Variant and Data Source Information 

# _Example_

![](https://drive.google.com/uc?id=1aggNoI3Cd6xNj86-7DOVo0qeXUZyVIJ-)


## Variant ID

### ClinGen Canonical Allele ID (CaID) / ClinVar Variation ID (ClinVar ID)

* Required: either or (CaID preferable)
* ClinGen CaID's can be found [here](http://reg.clinicalgenome.org/redmine/projects/registry/genboree_registry/landing)
* ClinVar Variation IDs are available only for variants that have been submitted to ClinVar and can be found [here](https://www.ncbi.nlm.nih.gov/clinvar/)

Note: CaIDs may not be available for certain types of variants such as CNVs; in these cases, the ClinVar ID can be used

### Canonical Allele HGVS Notation
* Required: RefSeq
* Required: "c." or "g." ("p." is optional)


****_Comments:_**** 
The Ca/ClinVar IDs are used as the primary variant identifiers within the FDRepo database; at least one is required for the data to be uploaded to the VCI. These identifiers may also be useful for downstream data querying purposes. Gene and HGVS notation details entered are not needed by the VCI but will be stored in the FDRepo database and are helpful for curators to recognize and track their data entries within the spreadsheet.

## Data Source

### Contribution Source
* indicates where the data is coming from
* Required: "PMID" or "DOI" (PMID preferred if available)

Note: The PMID/DOI requirement helps to ensure that functional data going into the VCI has been peer-reviewed or (at the least) is publically available online, allowing users of the VCI to access the data source if needed.

### Contribution Affiliation
* indicates who is entering this data into the spreadsheet/VCI
