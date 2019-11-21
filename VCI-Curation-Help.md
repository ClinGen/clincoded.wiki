# Variant Curation Interface Help Doc

## Table of Contents

**REGISTRATION**
1.	[When to Register](#1-when-to-register)
2.	[How to Register](#2-how-to-register)

**LOGGING IN**
1.	[Demo Login](#1-demo-login)
2.	[ClinGen Registered User Login](#2-clingen-registered-user-login)
3.	[Google Login](#3-google-login)
4.	[Login Troubleshooting](#4-login-troubleshooting)

**AFFILIATIONS**
1.	[What is an Affiliation?](#1-what-is-an-affiliation)
2.	[Select Affiliation](#2-select-affiliation)
3.	[Change Affiliation](#3-change-affiliation)
4.	[Affiliation Management](#4-affiliation-management)

**GENERAL NAVIGATION**
1.	[Dashboard View](#1-dashboard-view)

**SELECTING A VARIANT FOR VARIANT CURATION**	
1.	[Begin variant curation](#1-begin-variant-curation)
2.	[Select variant ID](#2-select-variant-id)
3.	[Variant titles](#3-variant-titles)
4.	[Evidence View](#4-evidence-view)

**GENERAL ORGANIZATION OF EVIDENCE (EVIDENCE VIEW PAGE)**
1.	[Evidence tab organization](#1-evidence-tab-organization)
2.	[Subtab organization by variant type](#2-subtab-organization-by-variant-type)

**EVIDENCE AND INTERPRETATION VIEWS**
1.	[Evidence View](#1-evidence-view)
2.	[Interpretation](#2-interpretation)

**MANUALLY ADDING GRANULAR EVIDENCE**
1.	[Case Segregation Data](#1-case-segregation-data)
2.	[Functional Data](#2-functional-data)

**EVALUATING CRITERIA**	
1.	[Criteria placement & organization](#1-criteria-placement--organization)
2.	[Criteria evaluation choices](#2-criteria-evaluation-choices)
3.	[Steps for evaluating a criterion or criteria](#3-steps-for-evaluating-a-criterion-or-criteria)
4. [Criteria bar](#4-criteria-bar)
5. [Calculated Pathogenicity](#5-calculated-pathogenicity)


**ADDING DISEASE & MODE OF INHERITANCE**

1. [Interpretation with Disease Association](#1-interpretation-with-disease-association)
2. [Free text option for Disease](#2-free-text-option-for-disease)
3. [Interpretation with Mode of Inheritance](#3-interpretation-with-mode-of-inheritance)

**EVALUATION SUMMARY**
1. [Viewing an Evaluation Summary](#1-viewing-an-evaluation-summary)

**SAVING AN EVALUATION SUMMARY**
1. [When to Save a Summary](#1-when-to-save-a-summary)
2. [In Progress Status](#2-in-progress-status)
3. [Saving New Summaries](#3-saving-new-summaries)

**SAVING AS PROVISIONAL AND APPROVED**
1. [What do Provisional and Approved mean?](#1-what-do-provisional-and-approved-mean)
2. [Approval Process Workflow](#2-approval-process-workflow)
3. [Saving as a Provisional Interpretation](#3-saving-as-a-provisional-interpretation)
4. [Saving as an Approved Interpretation](#4-saving-as-an-approved-interpretation)
5. [Saving a New Provisional Interpretation After Approval](#5-saving-a-new-provisional-interpretation-after-approval)
6. [Viewing Provisional and Approved Summaries](#6-viewing-provisional-and-approved-summaries)

Feedback / Comments? Please email us at: clingen-helpdesk@lists.stanford.edu


## REGISTRATION

### 1. When to Register

ClinGen curators who would like to access the production version of the ClinGen curation interfaces (https://curation.clinicalgenome.org/) will need to register for production interface (see section 2, below, on how to register).  Data entered into the production interface is permanently saved, so this interface should only be used for “real” curation.

You can explore the ClinGen test/demo curation interfaces (https://curation-test.clinicalgenome.org/) without registering as a ClinGen curator (see ‘Demo Login’ instructions below); however we encourage those who want to explore the interface more thoroughly to register their email with us (see section below for information on how to register).  We recommend curators become familiar with the interface by exploring the test interface before curating “real” evidence into the production interface.

### 2. How to Register

i.	If you are a ClinGen curator, you may request an account by emailing us at clingen-helpdesk@lists.stanford.edu. The ClinGen Variant Curation Interface is available for public use. However, the ClinGen Gene Curation Interface is currently restricted to use by ClinGen curators. If you would like to collaborate on gene curation, please contact ClinGen at clingen@clinicalgenome.org.

ii.	When you write to us please let us know the following:

a.	Your preferred email address (which you will use to log in to the interfaces)

b.	Your preferred display name (first and last name)

c.	Any affiliation you have with [ClinGen](https://www.clinicalgenome.org/)


iii.	We will write back to you to confirm that your email address has been registered and can be used for logging in to the interfaces.


## LOGGING IN

### 1. Demo Login

You can try out the test/demo version of the ClinGen interfaces ([https://curation-test.clinicalgenome.org/](https://curation-test.clinicalgenome.org/)) by simply clicking on the '**Demo Login**' button in the header.

![](https://drive.google.com/uc?id=18W8fl0SQ8d5qC7a_jV-AMJ6rdDCZUDk0)

You will be logged in to the test version of the interfaces under a generic “ClinGen Curator” account. 

![](https://drive.google.com/uc?id=1N9dAmvJarv54jlraixN21yyxCWYOScn8)

### 2. ClinGen Registered User Login

In both the test ([https://curation-test.clinicalgenome.org/](https://curation-test.clinicalgenome.org/)) and production ([https://curation.clinicalgenome.org/](https://curation.clinicalgenome.org/)) versions of the ClinGen curation interfaces users who have registered an email address with us can login by clicking the “**Login**” button in the header.   The Auth0 authentication system will now produce a pop-up login window.

a.	If you are a first time user you will need to go to the “**Sign Up**” tab and enter your registered email address, enter your desired password, and then click “**Sign Up**.” 

![](https://drive.google.com/uc?id=1RJDwH2D7arHkhAfrMjYsvsZ2cEfDfd78)

As a first time user, you will also need to be verified by Auth0. When you sign up you will be sent an email in which you need to click the link in order to verify your account. After doing this you should be able to now “log in” using your email and password.

b.	If you are a returning user accessing the interfaces from a different operating system then you will see the pop-up above, in which case you should re-enter your registered email address and your selected password on the “**Log In**” tab and then click “**LOG IN**.” 

c.	If you are a returning user accessing the interfaces from your usual operating system then your last log in details will likely be saved and you will see the pop-up shown below, in which case you only need to click on your email address to login. 

![](https://drive.google.com/uc?id=1-nql_d6yj8YMzfsGko5HQWDFjPDRFlLY)


### 3. Google Login

You will note that one of the options on the login window is “**LOG-IN WITH GOOGLE**.” 

![](https://drive.google.com/uc?id=1iwCug9PzYm4yPsbTMj-3bx98Qup-D_ws)

You can click this button and log in with a Google email account, however this option is only available for Google emails that have been registered as the preferred email address by a ClinGen curator. You would need to contact us if you wish to change your preferred email to a Google email address.


### 4. Login Troubleshooting

i.	Have you registered your email address by emailing us at clingen-helpdesk@lists.stanford.edu?
ii.	Have you received confirmation from us that your email address has been registered? 


## AFFILIATIONS

### 1. What is an Affiliation?

An Affiliation is any set of people collectively represented in ClinGen resources (e.g. ClinGen Working Groups, ClinGen Expert Panels, Research Labs, Clinical Labs, etc.) that are specified to:
1.	Edit and score/evaluate same piece of evidence
2.	Work on same classification/interpretation
3.	Approve the same classification/interpretation


### 2. Select Affiliation

If a user is not part of any Affiliations then there will be no difference from their current workflow. All actions they take in the interfaces will be attributed to them alone.

If a user is as a member of at least one Affiliation, then after logging in they will be presented with a modal.

![](https://drive.google.com/uc?id=1vsNKQKwAd7KYgACg4XAS5SbwOv9bl75S)

Within the pulldown the user can choose to select 'No Affiliation (User Name)', in which case they can continue to the interfaces with no difference from their current workflow, or they can select one of the Affiliations they are a member of from the list and all actions taken within the interfaces will be attributed to the selected Affiliation.

![](https://drive.google.com/uc?id=1RQVSXKUWHGKOoS4MFgr0TAN0G-22rh8F)

Once an Affiliation has been selected then a dark blue Affiliation banner will appear beneath the header, which will show the Affiliation name. This Affiliation banner will be present on every page during the session.

![](https://drive.google.com/uc?id=1qtyQ02N_SP5W7QiTs9abOy1wPa9kq1iP)

### 3. Change Affiliation

On the dashboard page a user can change Affiliation at any time by clicking on the 'Change Affiliation' button in the Affiliation banner. The Affiliation pop-up modal will re-appear and a new Affiliation can be selected from the pulldown.

![](https://drive.google.com/uc?id=11ucjFtZ8_PgH-vM6c_qdU612-PaRTBkc)

On other pages within the interfaces there is a helpful 'home' button link within the Affiliation banner that will take you back to the dashboard. Once back on the dashboard page, a user can change Affiliation by clicking on the 'Change Affiliation' button in the Affiliation banner and proceed as above.

![](https://drive.google.com/uc?id=1PkCcwRmHnXJ1W1C0vOf8Zl5tm6HdeRLR)

### 4. Affiliation Management

#### i.	Setting up an Affiliation
To request to set up a new Affiliation the Coordinator should email the help-desk at clingen-helpdesk@lists.stanford.edu, and provide the following information:
* Name of the Affiliation
* Name of the Coordinator
* Email address of the Coordinator
* Names of all members of the Affiliation
* Email addresses of all members of the Affiliation (these should be the email addresses used in their interface registration)
* Names of the Approver(s) for the Affiliation (if no Approver(s) are selected then by default all Approvals will be by the Affiliation with no Approver shown)
* Email addresses of the Approver(s)
* Whether the Affiliation will need to submit Interpretations/Classifications to the ClinGen website (clinicalgenome.org)

#### ii.	Managing an Affiliation
All management of the Affiliation should be done by the Coordinator. Including:
* Making sure all members are registered to use the interfaces
* Making sure all members are trained in the demo interface before entering data into the production database
* Making sure all information about the Affiliation is up-to-date

#### iii.	Updating an Affiliation
NOTE: All communication about updating an Affiliation must come via the Coordinator (e.g. new members, removing members, changing the name of the Affiliation, etc.)

## GENERAL NAVIGATION 

### 1. Dashboard view

a. Dashboard home – available from all pages

b. Navigating to “Select Variant for Variant Curation” – available from all pages

c. Navigating to “Create Gene-Disease Record” (described below) – available from all pages

d. Navigating to the online Help documentation – available from all pages

e. Navigating to “Select Variant for Variant Curation”

f. View a list of all Variant Interpretations – This list contains all the Interpretations curated to date, along with their status, creator, date created and date last edited.

g. Navigating to “Create Gene-Disease Record” (described below)

h. View a list of all Gene-Disease Records – This list contains all the Gene-Disease Records curated to date, along with their status, creator, date created and date last edited.

i. View of a curator’s recent history – This section provides a chronological history of all edits made by a curator within both the Gene and Variant Curation Interfaces. A curator only views their own history. Each highlighted text is a direct link to the relevant section of the Gene or Variant Curation Interface a curator was previously curating.

j. View of a curator’s current Variant Interpretation curation records – This section provides a list of edits made by a curator within the Variant Curation Interface. A curator only views their own Interpretations. Each highlighted text is a direct link to the variant a curator was previously curating.

k. View of a curator’s current Gene-Disease curation records – This section provides a list of edits made by a curator within the Gene Curation Interface. A curator only views their own Gene-Disease Records. Each highlighted text is a direct link to the Gene-Disease Record a curator was previously curating.

l. Download the complete or filtered Gene-Disease curation records or Variant Interpretations listed as a .csv file.

m. Logout – available from all pages

n. Filter the Gene-Disease Records or Variant Interpretations by Variant/Gene, disease, or mode of inheritance. 

o. Filter the Gene-Disease Records or Variant Interpretations by curation status. 

![](https://user-images.githubusercontent.com/46766411/69371393-98e2ad80-0c54-11ea-99a2-137c8a418f24.png)  

## SELECTING A VARIANT FOR VARIANT CURATION

### 1. Begin variant curation

Select “Select Variant for Variant Curation” under the “Tools” Section

![](https://drive.google.com/uc?id=11hfgwI11M9-fUC4zzG6WnWlYjw9LllHK)

### 2. Select variant ID
Read instructions carefully on how to select a variant, and then choose whether you want to enter a [ClinVar](https://www.ncbi.nlm.nih.gov/clinvar/) variant using a ClinVar Variation ID or a novel variant that you have registered with Baylor’s [ClinGen Allele Registry](http://reg.clinicalgenome.org/). Select “Add ClinVar ID.”

![](https://drive.google.com/uc?id=1h8zbntW3tg_SQz8PQ5e32PFMnnNROHKP)

Type in the variant ID (ClinVar VariationID or CA ID, depending on selection); click “Retrieve from ClinVar” (or “Retrieve from ClinGen Allele Registry, if you have entered a CA ID).  Once you are convinced the ID you have entered represents the correct variant, select “Save and View Evidence.” 

![](https://drive.google.com/uc?id=1eOiWdsnDAvWoGcb0jZlmpeSbN3VvEw_a)

### 3. Variant titles
HGVS variant titles are determined according to the following preference order:

![](https://drive.google.com/uc?id=1Lmm2ZCWaclrE1k9cUVDaqUcjqL6fwgjq)

A canonical transcript is based on the transcript with the longest translation with no stop codons OR if there’s no translation, the longest non-protein-coding transcript. If a single canonical transcript is not discernible, the HGVS is based on the GRCh38 genomic coordinates. 

If you hover over the “I” to the right of a variant title then text will appear that will explain how a title was derived.

### 4. Evidence View
You will now be in the “Evidence View” for the selected variant (see next section)



## GENERAL ORGANIZATION OF EVIDENCE (EVIDENCE VIEW PAGE)

### 1. Evidence tab organization
Note: The Evidence View is viewable by any logged in curator and includes both aggregated external evidence and evidence curated manually by individual curators (see “Overall Workflow” section for more details).

Once you are in the “Evidence View,” you will see the information and evidence for the selected variant is organized into various tabs.  These include: Basic Information, Population, Variant Type, Experimental, Segregation/Case, and Gene-centric.  Click between the tabs to view different types of information and evidence.  

![](https://drive.google.com/uc?id=13QU7_pSetR_eAybqA05og9gxKKIKvoRs)

 
### 2. Subtab organization by variant type

The Variant Type tab contains subtabs such that you can look at the appropriate evidence and evaluate the appropriate criteria according the to the variant type (Missense, Loss of Function, Silent & Intron, and In-frame indel). 

![](https://drive.google.com/uc?id=1uEinr_FhGS1wV2G_BpyjoqyBC5q40y1b)
 

## EVIDENCE AND INTERPRETATION VIEWS

Once you have selected a variant, there are different viewing modes:
1.	Evidence View (see previous section)
2.	Interpretation
3.	Interpretation with Disease Association
4.	Curation

### 1. Evidence View
(see previous section for tab organization) Note: The Evidence View is viewable by any logged in curator and includes both aggregated external evidence and evidence curated manually by individual curators.

In this mode, you can view all the evidence associated with a variant, clicking between tabs (see above).  The [ACMG criteria](https://www.acmg.net/docs/standards_guidelines_for_the_interpretation_of_sequence_variants.pdf) do not appear in this mode.

The Evidence View mode displays the following types of evidence:

External evidence
The curation interface aggregates evidence from external resources such as [ExAC](http://exac.broadinstitute.org/), [gnomAD](http://gnomad.broadinstitute.org/), [PAGE](https://www.pagestudy.org/), [1000 Genomes](http://www.internationalgenome.org/), [ESP](http://evs.gs.washington.edu/EVS/), [ClinVar](https://www.ncbi.nlm.nih.gov/clinvar/), [dbNSFP](https://sites.google.com/site/jpopgen/dbNSFP), etc.  Each curator logged in to the interface can view this evidence when on the Evidence View pages.

Manually curated evidence
Any evidence a curator enters for a [PubMed](https://www.ncbi.nlm.nih.gov/pubmed/) ID (PMID) when in Interpretation mode (see next section) will be viewable by all curators in the Evidence View.  Note: Evaluations (i.e. PS4 “Met”) and Interpretations are specific to the curator who makes them and are not currently viewable by anyone other than the curator who made them.  See below for information on manually adding [Case Segregation Data](#1-case-segregation-data) and [Functional Data](#2-functional-data) evidence types. 


### 2. Interpretation
Note: An Interpretation is specific to the curator who creates it and can only be viewed or edited by that curator. This means that evaluations of the various criteria codes and the value of the interpretation (e.g. pathogenic) are specific to the curator who makes them and cannot be viewed by other curators.

To begin an Interpretation in which you can evaluate the evidence according to the [ACMG criteria](https://www.acmg.net/docs/standards_guidelines_for_the_interpretation_of_sequence_variants.pdf), select “Interpretation +” (see arrow below).  

![](https://drive.google.com/uc?id=1NVbUI8dvJBKCgFaraZKkQUistywjR8Yf)

Note: if you had previously begun an Interpretation for the variant, you can continue by selecting the pencil icon (see arrow below) next to your previous Interpretation in the ‘All Existing Interpretations’ table in the header.

![](https://drive.google.com/uc?id=189v3B7Oigyvxnk_jaMYJvBxvvJZ6UR7a)

Once you click on “Interpretation +” or the pencil icon if you have previously begun an Interpretation, you will be in Interpretation mode (see next page).  

Note: If another curator(s) has started/completed an Interpretation for the same variant, you will be able to see their name and the status of their Interpretation (In progress, Provisional Classification), but will not be able to view their Interpretation.

Once in Interpretation mode, the following will appear: 

a.	Criteria bar - i) scroll over individual criteria codes to see a description for each criteria and ii) click on individual criteria codes to link to pertinent section in the VCI

b.	Interpretation Progress bar that indicates the strength of criteria met and the calculated pathogenicity

c.	The [ACMG criteria](https://www.acmg.net/docs/standards_guidelines_for_the_interpretation_of_sequence_variants.pdf) evaluations where you can indicate whether an individual criterion is “Met” (see next section, “Evaluating Criteria”)

d.	“Disease +” and “Inheritance +” buttons for associating a Disease and Mode of Inheritance with the variant

e.	“View Summary” button to view a Summary of all the evaluations

![](https://drive.google.com/uc?id=1kPyUceB5sbSUSBk1_emH3M1RCIiSWqk9)

### 3. Curation Checkboxes on Tab Pages
If you have evaluated all the evidence on a particular tab page to your satisfaction, you can click the checkbox at the bottom of the tab page (for the Variant Type tab, this means you have evaluated any relevant subtabs to your satisfaction) and a check will appear on the tab for your reference:

![](https://drive.google.com/uc?id=1t7ZQOkTicYhSmtjdr-ZOhJ2uQkbwb4ge)

This checkbox will remain regardless of which tab you are on in the interface and can be unchecked as well:

![](https://drive.google.com/uc?id=11SQv0X7blorIMo6mZi7ICprO6VoQkYlO)


## MANUALLY ADDING GRANULAR EVIDENCE

### 1. Case Segregation Data

Coming soon...

### 2. Functional Data

Coming soon...


## EVALUATING CRITERIA 

### 1. Criteria placement & organization

Criteria are grouped according to the evidence required for their evaluation and on the appropriate tab page.  

![](https://drive.google.com/uc?id=1lFIpxaRfNu0L4ghlskQA42qwROYOKsrf)

### 2. Criteria evaluation choices:

The pull-downs allow the following criteria evaluation choices:

•	Not Evaluated: The default state of an Evaluation is “Not Evaluated”. This is the appropriate selection when there is no evidence to evaluate or the particular criterion is not applicable for the variant.

•	Met: If the evidence supports application of a criterion, the curator should select “Met”. Curators should provide an explanation note for all Met criteria.

•	Not Met: If the evidence reviewed does not support application of the criterion, the curators should select “Not Met.” Curators should provide an explanation note for all Not Met criteria.

•	_Strong, _Moderate, _Supporting, _Very strong, _Stand-alone: The strength of evaluation for a criterion can be adjusted by selecting one of the above representations of the criterion (e.g. PM2_Supporting would be PM2 evaluated at the “Supporting” level rather than its inherent level, Moderate.  Note: Benign criteria allow _Supporting, _Strong, and _Stand-alone adjustments. Pathogenic criteria allow _Supporting, _Moderate, and  _Strong adjustments (except for PS2, which also allows _Very strong).

Benign pull-down choices – example:
![](https://drive.google.com/uc?id=18glDRi-KpfTruKAUfIiAGUAgMPYea9z6)

Pathogenic pull-down choices – example:
![](https://drive.google.com/uc?id=1awodUBO0wMr0eGH0dJCQtVHdfFpsSp8e)


### 3. Steps for evaluating a criterion or criteria:

•	Examine evidence associated with criteria being evaluated

•	Select an evaluation for all criteria related to the evidence from the pull-down

•	Enter an explanation to support your selection

•	Select Save

•	Note that the button will now change from “Save” to “Update” – if you would like to change an evaluation, change it and be sure to click “Update” after.  The update button appears as a visual clue that the criterion/criteria for that section have already been evaluated.

![](https://drive.google.com/uc?id=1fmx16YZTMx3mJ3uYGmSimCFleZzUcCaJ)

Note: When 2 (or more) criteria are opposites or cannot otherwise be “Met” at the same time, the interface will not allow “Met” to be selected for more than one of the criteria.  

![](https://drive.google.com/uc?id=1lf3Tuv79AbiQ6WKrXi2jf8kl7yqEE7it)

### 4. Criteria bar:

As you Save your evaluations, you will notice that the Criteria bar will indicate which criteria have been “Met” (solid color background with white criteria code), “Not Met” (grey background with colored criteria code), or remain “Not Evaluated” (white background with colored criteria code).

![](https://drive.google.com/uc?id=1_lZzdIxqf9dQxpc1fg0II5USdRvgg0M7)

Clicking on a specific ACMG code will link to the pertinent section in order to evaluate that criterion.


### 5. Calculated Pathogenicity:

As you Save your evaluation, you will notice the Progress bar will indicate the number of criteria met according to the strength of the evaluation and whether they are Benign or Pathogenic.  Additionally, it will automatically calculate the Pathogenicity each time you Save or update an evaluation:

![](https://drive.google.com/uc?id=1ry22f4LNNtrKgPYrXyYfe7tP-ufJh2YR)

For instance, if PM2, PVS1 and PM1 were all met, the Progress bar would appear as follows immediately upon saving the last evaluation:



The Calculated Pathogenicity outcomes are as follows:

1.	Benign

2.	Likely benign

3.	Pathogenic

4.	Likely Pathogenic

5.	Uncertain significance – insignificant evidence: there is not enough evidence to meet any of the above (1-4); there can be conflicting evidence

6.	Uncertain significance – conflicting evidence: there is enough evidence to meet the above (1-4), but some of it is conflicting


## ADDING DISEASE & MODE OF INHERITANCE

### 1. Interpretation with Disease Association

When you are ready to evaluate disease-specific criteria for your Interpretation, you can click the “Disease +” button to add the Orphanet ID for the disease.  Be sure you’ve saved your evaluations before clicking this button.

![](https://drive.google.com/uc?id=10Q3OezJPJVpG2aQaej_XRMvaNtg_EaKB)


After clicking the “Associate with Disease” button, you will see an Add Disease box pop up for entering a disease. Enter the desired ID or, if you are unable to find an appropriate term, free text and click “Save” (note: use of an ontology term is highly recommended). You can find further help on searching MONDO using the MONDO Search Help link in the pop-up that appears - see arrows):

![](https://drive.google.com/uc?id=1VpYDc5RVZpCq4pY52Zmb5X3v3cRumbA-)

After entering an ID and selecting “Retrieve from OLS,” the term name and definition (if one exists) will be returned.  Select “Save” if this is the desired term.

![](https://drive.google.com/uc?id=1WmwrRKx9vwnVEJf1TzKot8wEFx4eGrYq)


Now you will see the disease term under the variant name in the gray title area and in the green “My Interpretation’ section (note: this depicts a different disease than in the example above):

![](https://drive.google.com/uc?id=1OIYMHhgTOIXjkKJKsGVfE3koYnexu97_)


### 2. Free text option for Disease

If there is no MONDO term, a free text term may be entered for the disease.  Note: using a disease identifier if highly recommended.  If you cannot find an appropriate one, please feel free to contact us at clingen-helpdesk@lists.stanford.edu and we will be happy to assist. 

To enter a free text term, verify you click on the checkbox (see arrow below)

![](https://drive.google.com/uc?id=1wvpTVrrordl4YCkXc90q0FZXCHrGmQn6)


This will take you to a page where you can enter a free text term (up to 100 characters in length).   You must also provide either a set of [HPO](http://human-phenotype-ontology.github.io/) terms (preferred) or a Definition for the term you are entering.  You may also provide both.  Please remember that if someone else enters a different phrase for the same ID, the interface will not be able to determine they are equivalent.

![](https://drive.google.com/uc?id=14fzTRkAU_l0kNy4qgK5cMvcYdtUT-tvZ)

### 3. Interpretation with Mode of Inheritance

You can add the mode of inheritance by clicking the “Inheritance +” button.

![](https://drive.google.com/uc?id=1I2oniAYmqtIgPpekTlp6M27NTYf-4hFt)

Select a Mode of Inheritance:

![](https://drive.google.com/uc?id=1h6m49eUO-yKK-gctAa7uId0G3WDZ_xQC)

Select an adjective (the list of adjectives displayed will depend on the selected mode of inheritance):

![](https://drive.google.com/uc?id=1qyyfs1BR4s49egATj4xBOllSOghpACWN)

Now you will see the mode of inheritance term under the variant name in the gray title area:

![](https://drive.google.com/uc?id=1OCv82faUBmP6Kqq6rTnDIWMoXUF5c-sn)


## EVALUATION SUMMARY

### 1. Viewing an Evaluation Summary

If you have evaluated all the evidence to your satisfaction, you can click the “View Summary” button in the grey header to view a Summary of all your evaluations:

![](https://drive.google.com/uc?id=11cXIyV-i25dYRidI439t59SYBhzEH1p2)



Once in the Summary View, the “View Summary” button will change to a “Return to Interpretation” button. This can be used at any time to return to the “Evidence View”.

![](https://drive.google.com/uc?id=1ueyklAqYEqGZZh5XtY42EkDfKTl-hgVq)



At the bottom of the Summary page, all the [ACMG criteria](https://www.acmg.net/docs/standards_guidelines_for_the_interpretation_of_sequence_variants.pdf) are split into three separate tables according their evaluation status: 

1.	Criteria meeting an evaluation strength: for criteria with evidence that supports a positive evaluation of the criteria

![](https://drive.google.com/uc?id=1ktUqnvAGdwd6ftHyftlPCSdFlfd78CNy)


2.	Criteria evaluated as “Not met”: for criteria with evidence that does not support a positive evaluation of the criterion

![](https://drive.google.com/uc?id=1Sl184Is7iCtdJaFTFNI8fooDbqPRErk9)


3.	Criteria “Not yet evaluated”: for criteria which have yet to be evaluated  

![](https://drive.google.com/uc?id=1QFP4WRFpWMdEvRo5HMl0i9vaa_yA3gH9)


These tables summarize the evaluations made for each criterion into the following fields: 

•	B/P: The color of these icons, red for pathogenic and purple for benign, indicates whether each criteria is pathogenic or benign. “Met” criteria have ticks in a circle, “Not met” have crosses in a circle, and “Not evaluated” criteria have an empty circle. 
 
•	Criteria: All of the criteria are listed using their [ACMG criteria](https://www.acmg.net/docs/standards_guidelines_for_the_interpretation_of_sequence_variants.pdf) codes, and their color indicates their pathogenicity on a scale from ‘purple’ benign to ‘red’ pathogenic.

•	Criteria Descriptions: Short descriptions to explain the [ACMG criteria](https://www.acmg.net/docs/standards_guidelines_for_the_interpretation_of_sequence_variants.pdf).

•	Modified: ‘yes’ or ‘no’ indicates whether or not a criterion has been modified. If it has, then ‘purple down arrows’ indicate a benign modification, and ‘red up arrows’ indicate a pathogenic modification.

•	Evaluation Status: Criteria are shown as “Met”, “Not Met” and “Not evaluated”. Additionally, “Met” indicates any modifications: _Strong, _Moderate, _Supporting, _Very strong, _Stand-alone.

•	Evaluation Explanation: This shows the explanation provided by the curator when evaluating each criterion.


Above these Summary tables is an overview of the interpretation so far, including the pathogenicity calculations:

a.	Calculated Pathogenicity – the pathogenicity calculated based on all the evaluations saved so far

b.	Modified Pathogenicity – the pathogenicity selected by the curator 

c.	Disease – shows a disease where one has been associated with the variant

d.	Mode of inheritance – shows inheritance type where one has been associated with the variant

e.	Modify Pathogenicity – pull-down which allows curator to select the pathogenicity

f.	Explain reason(s) for change – allows curators to add free text to explain why they have selected an alternative pathogenicity to the one calculated

g.	Evidence Summary – this free text box allows curators to summarize their evidence and provide a rationale for the clinical significance. This text accompanies the variant classification when submitted to ClinVar. It should include a description of the criterion and why they were met / not met supported by PMIDs or other evidence as appropriate.

h.	Save – must be clicked to save a modification to the pathogenicity and/or a change in the status of the Interpretation

![](https://drive.google.com/uc?id=1utMYT1Atdn6EqQWMcg6cfWRTWkV6K-nC)

If the curator decides to select an alternative pathogenicity to the one calculated, they can do so by selecting an alternative option from the “Modify Pathogenicity” pull-down (e), however they must provide a reason for the change in the free text box (f) provided. The ‘Modified Pathogenicity’ (b) will only change to the new modified pathogenicity when the Save’ button (h) is clicked. 

## SAVING AN EVALUATION SUMMARY
### 1. When to Save a Summary
You will need to Save the Evaluation Summary:
1. if you want to Save any any edits made to the "Modify Pathogenicity", "Explain reason(s) for change", and/or "Evidence Summary" fields
2. if you want the option of making a Provisional Interpretation based on the current evidence/evaluations

Every time a curator updates evidence and/or evaluations they will need to re-click the Save button if they wish to make a Provisional Interpretation based on their new Summary. 

### 2. In Progress Status
The first time an Evaluation Summary is Saved the status of the Interpretation will change to "In Progress". The Interpretation will remain "In Progress" until a Summary is Saved as Provisional.
 
![](https://drive.google.com/uc?id=1WYyG6gWB5AQQY8c9bsY7w58fiHFoWWX_)

### 3. Saving New Summaries
Every time the Save button is clicked in the Evaluation Summary any previous Summary is overwritten and the ‘Interpretation Last Edited’ is appended with a "New Saved Summary" label

![](https://drive.google.com/uc?id=1677ub8BzfSjH4vNsdIzebScfOzlKhJYD)


## SAVING AS PROVISIONAL AND APPROVED

### 1. What do Provisional and Approved mean?

#### Provisional
* Provisional is used by curators to mark their Interpretation as complete
* Provisional Interpretations created by Affiliations are considered ready for their expert review
* The option to save as Provisional appears after saving an Evaluation Summary
 
Note: In future, it is intended that when an Interpretation is Saved as Provisional that it will be viewable by all other users (there will be an opt out) but this feature is not yet in place.

#### Approved
* Provisional Classification has passed the review and approval process
* The option to Save as Approved appears after saving an Interpretation as Provisional
* Some Affiliations may require final ratification by a designated Approver, in which case the curator must select the name of the Approver from a pre-populated pull-down 
* Users working independently can choose to Approve their Interpretations whenever they wish.

Note: In future, it is intended that curators will be able to submit an Approved Interpretation to ClinVar but this feature is not yet available.

### 2. Approval Process Workflow

This diagram, for reference in reviewing the sections below, illustrates the possible Approval process workflows:

![](https://drive.google.com/uc?id=1QovSvoPPlqEghqsDf7y2y5vTPOQd48Yr)


### 3. Saving as a Provisional Interpretation

#### Likely Pathogenic and Pathogenic Warning
NOTE: Likely Pathogenic and Pathogenic Interpretations must have a disease associated with them in order to Save them as Provisional. If you Save an Evaluation Summary for a Likely Pathogenic or Pathogenic Interpretation with no associated disease then the interface will provide you with a warning message to advise you to go back to your Interpretation to add a disease.

![](https://drive.google.com/uc?id=1CQFyAYqyw2s_e-waK83AD9Ix3AvQ7AzQ)


#### How to Save as Provisional
Upon saving a modified pathogenicity and/or changing/updating the Evidence Summary text then the ‘Save’ button will change to an ‘Edit’ button and an orange “Save Interpretation as Provisional” text will appear. 

a.	Edit button – clicking this will allow a curator to make further edits the Evaluation Summmary

b.	ClinGen Affiliation – if the curator is curating as part of an Affiliation then this field will be auto-filled  

c.	Provisional Classification entered by – upon Saving the Provisional Interpretation this field will auto-fill with the name of the curator

d.	Date Reviewed – a curator can optionally enter a review date from the calendar. Note: Dates in the future should never be selected!

e.	Additional Comments – optional field for capturing additional notes about the review process

f.	Preview Provisional – must be clicked in order to initiate the process for Provisionally Saving the Interpretation


![](https://drive.google.com/uc?id=1ddVXZ7oEqVCND04_IK3ikmfhhdHp6HH-)

#### Provisional Preview
NOTE: Once an Interpretation has been Saved as Provisional this action cannot be undone, so when the Preview Provisional is clicked the Provisional panel enters a Preview mode and offers the curator three options:
1. Cancel Provisional - this cancels the Saving as Provisional process
2. Edit - this allows the curator to go back and correct any errors (e.g. in the Additional Comments)
3. Submit Provisional - this will permanently Save the current Interpretation as a Provisional Interpretation

![](https://drive.google.com/uc?id=1ZNGjvxD3QZLbgD-frxhUVxDn9BBPxZsX)


#### Current New Provisional
Upon Saving a new Provisional Interpretation it will appear at the top of the "Saved Provisional and Approved Interpretation(s)". The current Saved Provisional Interpretation will always be marked with a green flag.

![](https://drive.google.com/uc?id=1yTbD7-rlcSom_43mRV6sjNYQkoNttXq5)



#### New Saved Provisional Interpretations
Every time a curator updates an Interpretation (e.g. new evidence, new evaluations, etc.) they can choose to Save the updates by clicking the Save button in the Evaluation Summary. They will then be invited to Save that new Interpretation as Provisional. 

![](https://drive.google.com/uc?id=1NZGJR1HELWh1W2R2nhJ83Dr2NBD8dpTj)


#### Archiving Provisional Interpretations
Upon Saving a New Provisional Interpretation then that will now be the new current Saved Provisional and will appear at the top of the "Saved Provisional and Approved Interpretation(s)" panel and be marked with a green flag. The previous current saved Provisional Interpretation will now become archived, and its green flag will be replaced with a grey archive box.

![](https://drive.google.com/uc?id=1mKfzDLe61RHewBo1Ecyrn6UpcRl1c7pH)



### 4. Saving as an Approved Interpretation

#### How to start Approval Process
When a Provisional Interpretation is Saved then an orange "Approve Interpretation" panel will appear above the "Saved Provisional and Approved Interpretation(s)". This panel enables a curator to begin the process of Approving the current Saved Provisional Interpretation, i.e. the one marked with a green flag

![](https://drive.google.com/uc?id=186dAZ1iIunwVKDZe3eC0SqOsRJVeDW1m)


If a curator navigates away from the Evaluation Summary page, then when they return they will still have the option of starting the Approval process for the current Saved Provisional Interpretation. To do so they should simply click on the orange "Approve this Provisional Interpretation" button found within the current Saved Provisional Interpretation.

![](https://drive.google.com/uc?id=1rU-vBBgVtkbeZaa8Iv6p60WfWfaygf5W)


#### Saving as Approved
All Approvals are processed via the orange Approve Interpretation panel:

a.	ClinGen Affiliation – if the curator is curating as part of an Affiliation then this field will be auto-filled  

b.	Entered by – upon Saving the Provisional Interpretation this field will auto-fill with the name of the curator

c.	Approver - if no Approver(s) have been identified by an Affiliation then by default this field will contain the name of the Affiliation, however if Approver(s) have been identified then the name of an Approver who has agreed the Approval must be selected from a pull-down

d.      Date Approved – a curator can optionally enter an approval date from the calendar. Note: Dates in the future should never be selected!

e.	Additional Comments – optional field for capturing additional notes about the approval process

f.	Preview Approval – must be clicked in order to initiate the process for Approving the Interpretation

g.	Green flag – indicates the current Provisional Interpretation can that be Approved


![](https://drive.google.com/uc?id=1C1ARct6ZcRLMgoRf-bCeySO7zPNCzY_E)


#### Approval Preview
NOTE: Once an Interpretation has been Saved as Approved this action cannot be undone, so when the Preview Approved button is clicked the Approval panel enters a Preview mode and offers the curator three options:
1. Cancel Approval - this cancels the Saving as Approved process
2. Edit - this allows the curator to go back and correct any errors (e.g. in the Additional Comments)
3. Submit Approval - this will permanently Save the current Interpretation as an Approved Interpretation

![](https://drive.google.com/uc?id=1GQw6Qj-mQoFcIXdPr_au_-aPibQz1mDj)


#### New Saved Approved Interpretation
Upon Saving a new Approved Interpretation it will appear at the top of the "Saved Provisional and Approved Interpretation(s)". The current Saved Approved Interpretation will always be marked with a green flag.

![](https://drive.google.com/uc?id=1jD-3NCzRyb920rzXfeNRFZofj7G7tNHx)



### 5. Saving a New Provisional Interpretation after Approval
If there is already an Approved Interpretation when a new Provisional is Saved then it will appear above the Approved Interpretation in the "Saved Provisional and Approved Interpretation(s)" panel, and the interface will provide the option of Approving the New Provisional Interpretation by displaying the Approve Interpretation panel. 

![](https://drive.google.com/uc?id=1nWa3Sdyqr9A8OwW1T1dZwURINok-ObuT)



### 6. Viewing Provisional and Approved Summaries

#### How to View Summaries
Upon saving all Provisional and Approved Interpretations a snapshot of their Evaluation Summary is also saved. A Summary is viewable for each Interpretation from the "Saved Provisional and Approved Interpretation(s)" on the Evaluation Summary page by clicking on the "View Provisional Summary" and "View Approved Summary" buttons. For archived Interpretations these buttons appear gray but they are still active linkouts to the Summaries.

![](https://drive.google.com/uc?id=1uoBv1oYr7YtkK0QEmVAOGPeRlUjw6Ho6)


#### Summaries
A Summary snapshot will contain a Summary table at the top with information about the Interpretation, followed below by the Evidence Summary, and finally the criteria tables underneath.

![](https://drive.google.com/uc?id=1bOFAedOoiQxxEnR4dpnL_KuAgI74AdEK)


#### Printing Summaries
You can print an Interpretation Summary by using the Print PDF button in the footer.

![](https://drive.google.com/uc?id=1Eg1PeMfokMienlrfBlYlLdGA_DlBk0TC)



When printing an Interpretation Summary we recommend the following print settings: 

•	"Landscape" for layout

•	50% for Scale

•	"Minimum" for Margins

•	Select "Background graphics"

You can also use your Print dialogue box to save your Interpretation as a PDF.





