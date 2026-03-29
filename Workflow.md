# Introduction

Inscriptions are encoded in [EpiDoc](https://sourceforge.net/p/epidoc/wiki/Home/), and maintained in the 'inscriptions' folder of the [ISicily GitHub repository](https://github.com/ISicily/ISicily). Editing is a collaborative activity, with contributions submitted via Pull Requests in GitHub. The bibliography is stored in a [Zotero library](https://www.zotero.org/groups/382445/isicily/), which is in turn kept aligned with the [FAIR Epigraphy Bibliography project](https://biblio.inscriptiones.org/). Museum data was originally maintained in a MySQL database, but is now held in a [XML file](https://github.com/ISicily/ISicily/blob/master/alists/museums.xml) within the I.Sicily GitHub repository. Images are stored in a separate [IIIF](https://iiif.io/) server, hosted by the Faculty of Classics, University of Oxford.
<br><br>
 
# Data collection 
The data has been assembled over an extended period of time (beginning in approximately the year 2000, as part of a PhD project) and is drawn from existing publications and a long-running programme of autopsy and collection cataloguing. The original dataset was assembled in a MS Access table. In the process of conversion to TEI-EpiDoc (2013-2014), the data was cleaned and enriched. Data collection and enrichment is a continuous and ongoing process, with new material being added weekly.
<br>

## Museums database 
We have built our own dataset of museum collections in Sicily (the primary inspiration and all of the data collection and entry was undertaken by Dr Michael Metcalfe). Doing so enables us to include all known collections of relevance (we have attempted to include all museums with an archaeological collection of any description), and in turn to maintain citable URIs for the museums. The dataset is presented through a web-interface at http://sicily.classics.ox.ac.uk/museums. This can be searched and filtered and the results downloaded as a CSV file. <br><br>
The primary piece of information that we aim to include is the inventory number for each inscription.
This information is marked up in the `<msDesc>` section of the TEI header, as per the following example for Palermo archaeological museum: 
<br>

![Museum info](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/museums_snippet.png)

<br> 							
					
Deprecated or alternative inventory numbers will also be recorded under the `<altIdentifier>` element, and any further specific information such as the exact location within the museum will usually be included within the freetext of the EpiDoc file (usually within the provenance data).
<br><br>

## Zotero bibliography
Bibliographic items are put in our [group library](https://www.zotero.org/groups/382445/isicily?token=25c0c69a5f2df95df5860ec0c65c7afa). We reference these directly from the individual xml files. We publish the bibliography on the ISicily website, linking each item to the inscriptions in which it is referenced.
<br><br>

## Storage and Data deposit
* GitHub repository for ISicily: https://github.com/ISicily/ISicily. This contains the current and most up-to-date version of the EpiDoc files and associated authority list files.
* Zenodo: https://doi.org/10.5281/zenodo.2556743. This is the location for an occasional archival deposit of the complete dataset, establishing a 'version of record'.
* Each individual file gets a DOI poiting to an archival deposit in Zenodo; please note that these archival deposits are usually considerably 'behind' the live version of the file and may not be regularly updated.
* Each contributor to a file is documented in the `<respStmt>` in the TEI header and where possible is associated to their [ORCID](https://orcid.org/).
<br><br>

## Encoding
Text encoding follows the EpiDoc standard for encoding epigraphic documents in TEI XML, and should validate to the most [recent release](https://sourceforge.net/p/epidoc/wiki/LatestRelease/). 
<br><br>

## Review
Internal review of files is undertaken by team-members via GitHub. 
<br><br>

## Vocabularies and LOD
* Currently we use the [EAGLE vocabularies](https://www.eagle-network.eu/resources/vocabularies/) for materials, object types, inscription types an execution technique, together with [Pleiades](https://pleiades.stoa.org/) and [Geonames](https://www.geonames.org/) for geographical place names. We are in the process of converting some of our controlled vocabularies to those of the [FAIR Epigraphy Project](https://ontology.inscriptiones.org/).
* Bibliograpy is aligned with the [FAIR Bibliography Project](https://biblio.inscriptiones.org/), as well as our own Zotero library, since the former offers a more stable citeable URI than individual Zotero item keys.
<br><br>

## Publishing 
The corpus is currently published on the project’s website http://sicily.classics.ox.ac.uk/; a description of the website’s features and a user guide can be found at https://isicily.org/data-in-isicily/. This website is now almost 10 years old, and will shortly be replaced by a new site at https://sicily.classics.ox.ac.uk.
All XML files can be downloaded from their individual webpage, or the entire corpus can be downloaded in a single .zip file from the link at the foot of the main page, as well as from the GitHub repository.
<br><br>

## Citing 
* An abstract identifier for a text, whether the abbreviated handy reference such as ISic000612, or the full formal URI such as http://sicily.classics.ox.ac.uk/inscription/ISic000612.
* A permanently referenceable, citable edition, retrievable at any point in the future and the work of one or more individuals (as in a paper edition). For this purpose, I.Sicily editions are archived at each revision at Zenodo, with a unique DOI (e.g. http://doi.org/10.5281/zenodo.4021517). The reference details are provided in the current HTML version of any I.Sicily file.
* Further information on https://isicily.org/how-to/#cite. 
<br><br>

## Graph
![Workflow graph](https://github.com/ISicily/ISicily/blob/master/documentation/graphs/ISicily_workflow.jpg)
<br>
 

