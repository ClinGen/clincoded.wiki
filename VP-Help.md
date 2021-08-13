# Variant Prioritization Feature Help Documentation 

## Table of Contents 
1. [Introduction](#1-introduction)
2. [Access](#2-access)
3. [VP Searches](#3-vp-searches)
4. [The Filter View](#4-the-filter-view)
5. [Filters](#5-filters)
6. [Columns](#6-columns)
7. [The VP Data Pipeline](#7-the-vp-data-pipeline)
8. [Data Output](#8-data-output)
9. [Saving Searches](#9-saving-searches)
10. [Loading Searches](#10-loading-searches)

## 1. Introduction 
The Variant Prioritization (VP) is a VCI feature requested by ClinGen Expert Panels curating variants to enable the discovery of prioritized variants for curation through filtering on select variant evidence data. Ultimately we plan that the VP will also support the sorting, updating and batch transfer of prioritized variants for curation at a larger scale within the VCI. 

## 2. Access 
Any user with an active curation interface login can access the VP. The VP can be accessed from both the [demo/test interface](https://curation-test.clinicalgenome.org/) and the [production interface](https://curation.clinicalgenome.org). Select VP features for saving searches are restricted to users logged in as an affiliation. 

To access the VP from within the interfaces, click on the “Variant Prioritization” button in the top right of the screen. 

![](https://drive.google.com/uc?id=1qao5Vmc3YKzSCq2vsc_VVS4bfKobsA2Z)


## 3. VP Searches 
Searches on the VP are currently based on the HGNC gene name. A list of all supported genes is displayed under the search bar on the search page. The VP will return all variants for the given gene identified to ClinGen’s Allele Registry, along with their associated data. This search process may take a few minutes. 

![](https://drive.google.com/uc?id=1NiH7-9nq1x34QUy-UHUZ1cErkOkep7Ae)

## 4. The Filter View

![](https://drive.google.com/uc?id=1xR-dYGekItxrK4M-0iy-dkVVcGx3B5RE)
The filter view has the following sections: 
a. The search term used for the search
b. The filters applied
c. Toggle the "columns" section to control the data displayed in the "Selection" section.
d. Use the "Add Filter" button to add new filters 
e. The filter progress bar shows how many variants were initially selected for, how many match and don't match the applied filters, and how many variants are actively selected in the selection section.
f. The selection section displays the data for filtered upon variants and enables specific variant selection. 

## 5. Filters
The VP supports the following filters:ClinVar Aggregated Clinical Significance, ClinVar Review Status, Molecular Consequences (limited to MANE select transcripts), gnomAD v.2.1.1 (subpopulations, total, male and female, and population filters for both exome and genomes), REVEL scores, VCI interpretation status.

Filters can be added using the "+ add filter" button, and the filter options are expanded using the right-handed arrow. Applied filters are displayed in the filter view. 

![](https://drive.google.com/uc?id=1_ud7WYn9sVap5rbBUtTxSeGYjnBKZvAn)

## 6. Columns 

## 7. The VP Data Pipeline
The data in the VP originates from multiple sources, specifically: Ensembl, MANE, gnomAD, myvariant.info, ClinVar and the VCI itself. ClinGen-built tools such as the ClinGen Allele Registry, the Linked Data Hub, the Data Ingest Service and the ClinGen Data Streaming Service, along with a streaming microservice pull and collate the data for users in the VP to search, filter, and prioritize variants on. 

![](https://drive.google.com/uc?id=1QfKuMJptokjNFjl6tjNlHU4fclUx2a82)

## 8. Data Output

## 9. Saving Searches

## 10. Loading Searches 
Previously saved affiliation VP searches can be loaded from the search page using the blue "View my saved searches" button, or from filter view using the blue "load" button near the search bar. 

