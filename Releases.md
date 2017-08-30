# Release 12 (2017-08-31)
## Added functionality and features
### Gene Curation Interface (GCI)
* Ability to annotate to Orphanet, Disease Ontology (DO), OMIM, and NCIt (NCI Thesaurus) disease terms present in the Monarch Disease Ontology (MonDO), thus greatly expanding the scope of allowed disease terms (significant data model enhancement required)

# Release 11 (2017-06-15)
## Added functionality and features
### Gene Curation Interface (GCI)
* Ability to annotate to Orphanet, Disease Ontology (DO), OMIM, and NCIt (NCI Thesaurus) disease terms present in the Monarch Disease Ontology (MonDO), thus greatly expanding the scope of allowed disease terms (significant data model enhancement required)
* Mapping and transfer of current annotations from Orphanet terms used in production to their equivalent MonDO disease terms (Orphanet, DO, OMIM, or NCIt)
* Ability of 2 or more curators to curate evidence from the same PMID within a Gene-Disease record
* Addition of free text fields as an alternative to MonDO disease terms, in the event an appropriate term ID cannot be found.  This requires the addition of a free text term name and either HPO term(s) or a definition for the term.
* Addition of free text fields as an alternative for the following ontologies when necessary: GO (Gene Ontology), Uberon, EFO (Experimental Factor Ontology), and CL (Cell Ontology)
* Links to the OLS for various vocabulary searches (MonDO, GO, Uberon, EFO, CL)
* Help document for searching MonDO
* Updated GCI Help document to support use of MonDO disease terms and free text
### Variant Curation Interface (VCI)
* Ability to annotate to Orphanet, Disease Ontology (DO), OMIM, and NCIt (NCI Thesaurus) disease terms found in the Monarch Disease Ontology (MonDO), thus greatly expanding the scope of allowed disease terms (significant data model enhancement required)
* Mapping and transfer of current annotations from Orphanet terms to their equivalent MonDO disease terms (Orphanet, DO, OMIM, or NCIt)
* Addition of free text fields as an alternative to MonDO disease terms, in the event an appropriate term ID cannot be found.  This requires the addition of a free text term name and either HPO term(s) or a definition for the term.
* Addition of a table of ClinVar SCVs on the Basic Info tab
* Reverse the display order of PP3 and BP4 criteria
* Reorder the display of BA1, PM2 and BS1
* Changes to Population tab
* Change "Highest Minor Allele Frequency to "Subpopulation with the Highest Minor Allele Frequency"
* Display this Highest MAF section directly above the ExAC table when in an Interpretation
* Updated VCI Help document to support use of MonDO disease terms and free text
## Known Limitations
### Gene Curation Interface (GCI)
* A second curator currently can’t choose to count a LOD score added by another curator
## Bug fixes
* User reported issue with ExAC data for multi-allelic variants (due to changes in ExAC's file format) was fixed in collaboration with MyVariant.info
* Fix to "Score" pull-down that affected a second curator's permission to score the evidence when changed back to "No Selection" 
## Major Software Updates
* Update to React 15