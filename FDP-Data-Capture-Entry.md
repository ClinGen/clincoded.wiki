Coming soon...

# Entering Variant and Data Source Information 

# _Example_

![](https://drive.google.com/uc?id=1aggNoI3Cd6xNj86-7DOVo0qeXUZyVIJ-)


## Variant ID

### ClinVar Variation ID (ClinVar ID)
### ClinGen Canonical Allele ID (CaID)

* Required: either or (both are preferable)
* ClinVar Variation IDs are available only for variants that have been submitted to ClinVar and can be found [here](https://www.ncbi.nlm.nih.gov/clinvar/)
* ClinGen CaID's can be found [here](http://reg.clinicalgenome.org/redmine/projects/registry/genboree_registry/landing)

Note: CaIDs may not be available for certain types of variants such as CNVs; in such cases, the ClinVar ID (only) may be used 

### Canonical Allele HGVS Notation
* Required: Corresponding RefSeq
* Required: "c." or "g." ("p." is optional)


****Comments:**** 
The ClinVar ID or CaID are used as the primary variant identifiers; they are required for the data to be presented within the VCI and are necessary for data storage and data querying purposes. 

Gene and HGVS notation details are not used by the VCI but will be stored in the FDRepo database and are helpful for curators to more easily identify/recognize their data entries.
