# Release 12 (2017-08-31)
## Added functionality and features

### Sitewide
* Homepage text updated for both test and production interfaces
* Updated text on landing page for unregistered users that have gone through Auth0 process
* HPO browser link added to free text part of disease modal (where HPO terms is an option)

### Gene Curation Interface (GCI)
* Added additional score options of 0.1 and 0.25 to Individual (proband) forms for "Score" and "Review"
* Prevent (gray out) option to "Score" when checkbox not checked in Experimental
* Require curator to select Case Information Type once they have selected Score as status
* OLS links removed from Experimental sections

### Variant Curation Interface (GCI)
* REVEL data now available via MyVariant.info API (instead of from PredictVar API, which is no longer accessible)
* Fixed broken link to HumanSplicingFinder
* BP6 and PP5 criteria have now been made not editable
* Evidence Summary free text box added to Summary
* ClinVar Interpretations tables relabeled on Basic Info tab
* Highest MAF text updated in Population tab
* ExAC Population data now sorted by descending allele frequency
* "Segregation/Case" tab renamed to "Case/Segregation"
* Links to ExAC coverage region now provided for variants not found in ExAC

### Bug Fixes
* Fixed bug where curators unable to save Family when no variant added
* Fixed Copy disease from Associated Family button which appears after deleting disease from proband when no Family disease
* AWS test instances failure fixed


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