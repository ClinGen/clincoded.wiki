# Release 12 (2017-08-31)
## Added functionality and features

### Sitewide
* Homepage text updated for both test and production interfaces
* Updated text on landing page for unregistered users that have gone through Auth0 process
* HPO browser link added to free text part of disease modal (where HPO terms is an option)

### Gene Curation Interface (GCI)
* Added additional score options of 0.1 and 0.25 to Individual (proband) forms for "Score" and "Review"
* Require curator to select Case Information Type once they have selected Score as status
* OLS links removed from Experimental sections
* Prevent (gray out) option to "Score" when checkbox not checked in Experimental

### Variant Curation Interface (VCI)
* Evidence Summary free text box added to Summary
* Highest MAF text updated in Population tab
* ExAC Population data now sorted by descending allele frequency
* Links to ExAC coverage region now provided for variants not found in ExAC
* REVEL data now available via MyVariant.info API (instead of from PredictVar API, which is no longer accessible)
* Fixed broken link to HumanSplicingFinder
* BP6 and PP5 criteria have now been made not editable
* ClinVar Interpretations tables relabeled on Basic Info tab
* Segregation/Case tab renamed to Case/Segregation

### Bug Fixes
* Fixed bug where curators unable to save Family when no variant added
* Fixed Copy disease from Associated Family button which appeared after deleting disease from proband when no Family disease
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

# Release 10 (2017-02-20)
## Added functionality and features
### Gene Curation Interface (GCI)
* HPO fields: the HPO entry fields have now been increased in size to allow the display of many HPO IDs; additionally, this entry box can now be expanded even further if more room is needed (user request)
* Model Systems HPO fields: per the request of curators, the HPO fields in this experimental evidence category allow more than one HPO term to be entered
* Modify Classification pull-down: the calculated classification value (e.g. "Limited") for a Summary has been removed from the Modify classification pull-down to eliminate confusion
* Modify Classification pull-down: the term "No Reported Evidence" has been added to the Modify Classification pull-down so curators can choose this when they save a Classification that has only Experimental evidence comprising its score
* The phrase "No reported evidence," initially used to indicate a Summary had not been saved, has been removed from the header and replaced with the word "None" to eliminate confusion (user request)
* Orphanet colons: Orphanet terms can now be entered with or without a colon separating ORPHA from the id number (e.g. a user can now enter ORPHA15 or ORPHA:15) to make it easier to copy/paste terms directly from the Orphanet (user request)

### Variant Curation Interface (VCI)
* gnomAD data: although gnomAD data is not yet available for download or via API, we have included a gnomAD section with links to gnomAD data for a variant wherever possible as well as a link to the gnomAD home page (user request)
* ExAC "mis Z" (corrected missense Z) and "syn Z" (corrected synonymous Z) scores (for "All ExAC," "Non-psych," and "Non-TCGA" datasets) have been added to the gene-centric tab (user request)
* Orphanet colons: Orphanet terms can now be entered with or without a colon separating ORPHA from the id number (e.g. a user can now enter ORPHA15 or ORPHA:15) to make it easier to copy/paste terms directly from the Orphanet site (user request)

## Known Limitations
### Gene Curation Interface (GCI)
* A second curator cannot curate evidence from a PMID added to the Gene:Disease record by another curator
* A second curator currently can’t choose to count a LOD score added by another curator

## Bug Fixes
### Gene Curation Interface (GCI)
* Fixed user-reported issue where adding an additional PMID to a Gene:Disease record duplicated the proband score

### Variant Curation Interface (VCI)
* Fixed user-reported issue that Interpretations were not displaying correctly in the interface
* Fixed user-reported issue that gene-centric tab stalled for a specific variant

# Release 09 (2016-11-06)
## Added functionality and features
## Sitewide
* Update to Auth0 authentication system because Persona is shutting down
* Update of authentication/login information in Help Document
* “Demo Login” feature that allows user to explore demo/test version of interface with registering their email and password.
* PubMed modal now returns citation for user to verify before adding to either Gene-Disease record or Variant Interpretation record
* Update to mode of inheritance list to provide only “core” modes of inheritance to be used for both gene and variant curation

### Gene Curation Interface (GCI)
* Restructuring of data model to support new scoring system
* Addition of Case-Control entry form
* Allows curator to add information about a Case Cohort side-by-side with a Control Cohort
* Provides ability to capture fields needed to evaluate & score the strength of the Case-Control Study
* Updates to the Family page
* Required updates to fields to support the capture of information needed for consideration of Segregation and the capture of published LOD scores or calculation of estimated LOD scores, necessary for new scoring framework
* Addition of fields to capture zygosity, necessary for new scoring framework
* Direct link to Evidence View in the Variant Curation Interface for variants associated with the Family
* Direct link to “Curate Variant” page for variants
* Updates to fields in Demographics section
* Updates to Individual page
* Addition of fields to capture zygosity, necessary for new scoring framework
* Direct link to Evidence View in the Variant Curation Interface for variants associated with the Individual
* Direct link to “Curate Variant” page for variants
* Addition of ability to indicate whether proband will be scored, needs review, or provides evidence that contradicts the gene-disease association
* Updates to “Curate Variant” page
* Addition of ability to select gene impact of variant, required for scoring
* Direct link to Evidence View for variant in the Variant Curation Interface
* Removal of certain fields no longer needed
* Removal of assessment of Segregation and Variant according to new scoring framework

### Variant Curation Interface (VCI)
* ClinVar and ClinGen Allele Registry links on Select Variant page now open in new tab/window
* Updates to ClinGen’s Allele Registry that return GRCh37 and GRCh38 allele representations allow for the return of Population and Predictive evidence for novel variants registered using either GRCh37 or GRCh38 allele representations.
* Bug fixes

## Known Limitations
### GCI
* Scores are not yet calculated for Case Level evidence as this is still somewhat in flux; Experimental evidence scoring will be updated at same time as Case Level
* Summary View is not yet available as it requires solidified scoring algorithm, which was still in flux at time of this release
* Gene Curation Interface supports entry of one or two ClinVar VariationIDs or one CinVar VariationID and a non-ClinVar variant using any reasonable representation of that allele (CA IDs strongly encouraged).  Right now, we are not able to support the addition of two non-ClinVar VariationIDs.  When entering one ClinVar variant and a second non-CinVar variant, please enter the ClinVar variant first using its ClinVar VariationID and then add the second non-ClinVar allele.  This and the ability to programmatically add a CA ID (as in the VariationID) will be addressed in the next release.  The ability to capture zygosity is also affected by this issue when the first (or only) variant is a non-ClinVar variant. This issue is also a high priority issue that will be addressed in the next release.
