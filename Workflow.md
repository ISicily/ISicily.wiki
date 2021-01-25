# Introduction

Inscriptions are encoded in [EpiDoc](https://sourceforge.net/p/epidoc/wiki/Home/) and stored in an [eXist](http://exist-db.org/exist/apps/homepage/index.html) XML database. The bibliography is stored in a [Zotero library](https://www.zotero.org/groups/382445/isicily/). Museum data is stored in [MySQL](https://www.mysql.com).
<br><br>
 
# Data collection 
The data has been assembled over an extended period of time (since the year 2000) and is drawn from existing publications and a programme of autopsy (or wholly from autopsy, in the case of unpublished material). The data was originally assembled in an Access table. In the process of conversion to TEI-EpiDoc, the data has been cleaned, but also enriched. The process of cleaning and enrichment is ongoing.
<br>

## Museums database 
We have built our own database of museum collections in Sicily (the primary inspiration and all of the data collection and entry was undertaken by Dr Michael Metcalfe). Doing so enables us to include all known collections of relevance (we have attempted to include all museums with an archaeological collection of any description), and in turn to maintain citable URIs for the museums. The database is presented through a web-interface at http://sicily.classics.ox.ac.uk/museums. This can be searched and filtered in the same way as the main inscriptions page, and the table downloaded as a CSV file. <br><br>
The primary piece of information that we aim to include is the inventory number for each inscription.
This information is marked up in the `<msDesc>` section of the TEI header, as per the following example for Palermo archaeological museum: 
<br>

![Museum info](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/museums_snippet.png)

<br> 							
					
Deprecated or alternative inventory numbers will also be recorded under the `<altIdentifier>` element, and any further specific information such as the exact location within the museum (e.g. the particular store-room or gallery) is marked up in the `<additional>` and `<adminInfo>` element of the `<msDesc>` section, as free text.
<br><br>

## Zotero bibliography
Bibliographic items are put in our [group library](https://www.zotero.org/groups/382445/isicily?token=25c0c69a5f2df95df5860ec0c65c7afa). We reference them from the individual xml files. We publish the bibliography on the ISicily website, linking each item to the to the inscriptions in which it is referenced.
<br><br>

## Storage and Data deposit
* GitHub repository for ISicily: https://github.com/ISicily/ISicily 
* Zenodo: https://zenodo.org/record/2556744
* Each file gets a DOI
* Each contributor gets a list of contributions via their ORCID
<br><br>

## Encoding
Following the EpiDoc standard for encoding epigraphic documents in TEI XML. As of 2021 we validate to [EpiDoc Schema 9.2](https://sourceforge.net/p/epidoc/wiki/LatestRelease/). 
<br><br>

## Review
Internal review of files between the team-members via GitHub. 
<br><br>

## Vocabularies and LOD
* _Current use of [EAGLE vocabularies](https://www.eagle-network.eu/resources/vocabularies/), [Pleiades](https://pleiades.stoa.org/) and [Geonames](https://www.geonames.org/)_
* _Involvement in [epigraphy.info](http://epigraphy.info/)_
* _Data visualisation – map on the website generated from `<origDate>`_
<br><br>

## Publishing 
The corpus is published on the project’s website http://sicily.classics.ox.ac.uk/; a description of the website’s features and a user guide can be found at https://isicily.org/data-in-isicily/. 
All XML files can be downloaded from their individual webpage, or the entire corpus can be downloaded in a single .zip file from the link at the foot of the main page.
<br><br>

## Citing 
* An abstract identifier for a text, whether the abbreviated handy reference such as ISic000612, or the full formal URI such as http://sicily.classics.ox.ac.uk/inscription/ISic000612.
* A permanently referenceable, citable edition, retrievable at any point in the future and the work of one or more individuals (as in a paper edition). For this purpose, I.Sicily editions are archived at each revision at Zenodo, with a unique DOI (e.g. http://doi.org/10.5281/zenodo.4021517). The reference details are provided in the current HTML version of any I.Sicily file.
* Further information on https://isicily.org/how-to/#cite. 
<br><br>

## Graph
![Workflow graph](https://github.com/ISicily/ISicily/blob/master/documentation/graphs/Workflow_chart%20-%20New%20frame.jpg)
<br>
 

