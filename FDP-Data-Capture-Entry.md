Coming soon...

# Part 1: Entering Variant and Data Source Information 

# _Example_

![](https://drive.google.com/uc?id=1uHGfsfAo968bqAs2hmt1zrZQQy7yAmBr)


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
* Required: Affiliation code and label

Note: For users affiliated with a ClinGen Variant Curation Expert Panel (VCEP) or Working Group, affiliation code and labels can be found here. 

### Associated Condition
* indicates disease/phenotype context under which the variant is being evaluated (this is ultimately determined by the curator entering the data, who makes this judgment using the information in the data source (PMID/DOI))
* Required: use of ontology code and label
* Please use a [MONDO ID term](https://www.ebi.ac.uk/ols/ontologies/mondo) 

Note: The associated condition entered is not required for the VCI; however, it is stored in the FDRepo database for potential downstream querying purposes.



# Part 2: Entering Experimental Methods, Materials, and Effects


# _Example_

![](https://drive.google.com/uc?id=1QEdpwuJWSsfP9XlNXEdex4fK7s-R5yCk)

Ontology terms must be used in describing the method(s), material(s) and effect(s); this facilitates a much more controlled and consistent (i.e. reusable) vocabulary when describing these key functional assay elements. These ontologies are also useful for data querying purposes. 

Ontology terms can be found by using the Ontology Lookup Service webpage. We provide some examples of useful ontologies below; however, curators may use whatever is most appropriate for their data/field of study. 


![](https://drive.google.com/uc?id=1VmEYJBk4kHFRusr-ggntslI7N5mALtn8)

Note: To ensure appropriate ontologies are being used we suggest they are chosen by (or in coordination with) ClinGen VCEPs or experts who have familiarity with the aggregate functional assay literature for their respective gene/disease pairs. 

## Method

* Required: use of ontology term code and label
  
