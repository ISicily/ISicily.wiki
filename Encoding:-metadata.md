# Metadata
## Identifiers

The I.Sicily number is a unique identifier, of the form ISic000298, which in turn forms the tail of the http URI that is assigned to the full record of each text (e.g. sicily.classics.ox.ac.uk/inscription/ISic000298). The number is marked up with `<idno type=”filename”>` in the TEI. This number does not change if the record is updated, and will persist as an identifier even when, e.g., two previously unconnected fragments are joined. The numbers are assigned sequentially to inscriptions as they are added to the dataset, and carry no other significance. Ordinarily, a number is assigned to an individual inscription. On rare occasions where two clearly independent texts are inscribed on the same object they will normally be assigned separate identifiers, but particularly with fragmentary texts complete consistency is impossible. All inscriptions in I.Sicily are also recorded in [Trismegistos](www.trismegistos.org), which also provides a unique identifier (I.Sicily and Trismegistos collaborate, so new texts will eventually be assigned numbers in both systems). 

![Identifiers ](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/idno_snippet.png)
<br><br>

## Language of text

Main language of text listed in textLang; in the encoding description we document our taxonomy for flagging the use of combinations of scripts and dialects, using the `@ana` attribute; for languages, we reference the list of languages in langUsage; for alternative main language, when we cannot with any certainty assign a preferred one, we employ `<certainty>`.

![Main language of text](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/textLang_snippet.png)
<br><br>

A full list of the languages represented in the project can be found further down in the header.

![List of languages](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/langUsage_snippet.png)
<br><br>

## Inscription type

Type of inscription is encoded in `<textClass>`; we use the [EAGLE vocabularies](https://www.eagle-network.eu/resources/vocabularies/) and provide links to them; currently under revision by an [epigraphy.info](http://epigraphy.info/) working group. <br>
We keep a [taxonomy file](https://github.com/ISicily/ISicily/blob/master/alists/ISicily-taxonomies.xml) with the categories of text relevant to ISicily, to which we refer from each file with `@ana`, in the following example pointing to the [honorific text function](https://github.com/ISicily/ISicily/blob/138c135b086058861f87279cdb865fa3c7ea18eb/alists/ISicily-taxonomies.xml#L507).

![Type of inscription](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/textClass_snippet.png)
<br><br>

## Object description

We use the EAGLE vocabularies and provide links to them; we need a hierarchical approach and while we work on streamlining the EAGLE vocabularies and exploring RDF, we have defined a taxonomy of [object types](https://github.com/ISicily/ISicily/blob/138c135b086058861f87279cdb865fa3c7ea18eb/alists/ISicily-taxonomies.xml#L61) and [materials](https://github.com/ISicily/ISicily/blob/138c135b086058861f87279cdb865fa3c7ea18eb/alists/ISicily-taxonomies.xml#L338), to which we refer from each file with `@ana`; for alternative interpretations we use `<certainty>`; the taxonomy file includes links to relevant entries in the [Getty Art & Architecture Thesaurus](https://www.getty.edu/research/tools/vocabularies/aat/index.html); we use the [Kerameikos database](http://kerameikos.org/) for ceramic vessel shapes, below EAGLE object type 305 (vessel).

![Object type](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/object_material_snippet.png) 
<br><br>

![pot example](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/object_material_pot_snippet.png)
<br><br>

In addition, we record the physical conition of the object, referring to our [taxonomy](https://github.com/ISicily/ISicily/blob/138c135b086058861f87279cdb865fa3c7ea18eb/alists/ISicily-taxonomies.xml#L7) file. <br>
![condition](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/condition_snippet.png)
<br><br>

## Layout
For type of execution we refer to the EAGLE vocabularies, plus our own [taxonomy](https://github.com/ISicily/ISicily/blob/138c135b086058861f87279cdb865fa3c7ea18eb/alists/ISicily-taxonomies.xml#L569). <br>

We also record the [condition](https://github.com/ISicily/ISicily/blob/138c135b086058861f87279cdb865fa3c7ea18eb/alists/ISicily-taxonomies.xml#L36) of the text - whether it is complete or not, legible or not etc. These categories are also listed in the taxonomy.<br>

There is also a free-text description of the inscribed field. <br>

If rubrication is present, we record it in a separate `rs` with the possibility to indicate colour and link to further analysis, e.g. checmical composition, at a later stage: <br>
`<rs ana="#execution.chiselled" ref="http://www.eagle-network.eu/voc/writing/lod/1">chiselled</rs>`<br>
`<rs ana="#execution.rubrication.red">rubrication, red colour</rs>`<br>

![layout](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/layout_damage_execution.png)
<br><br>

## Palaeography

Evolving approach to content and detail in view of future Archetype work in Work Package 4 of [Crossreads](https://crossreads.web.ox.ac.uk/).
* `handNote` – split into letter height and interlinear height; allows for description of multiple lines
* Elymian corpus – preliminary palaeographic descriptions of specific letterforms, based on the [Poinikistas tables](http://poinikastas.csad.ox.ac.uk/browseGlyphs.shtml), providing standardised table for reference in the form ‘alpha01’, etc.

![Palaeographic info in handNote](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/handNote_snippet.png)
<br>

In case there are two (or more) distinct hands, we describe each one in its own `<handNote>` and give it `@xml:id`. Then, in the text division we indicate the point at which the hand changes with `<handShift/>`, pointing to the id of the corresponding hand. <br>

![Handshift in text](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/handShift_snippet.png)
<br><br>

## Decoration

In cases where there are drawings, figures or other notable decoration, we can add a `decoDesc` element with a description and sometimes a reference to the [taxonomy](https://github.com/ISicily/ISicily/blob/0285df1ea01e6b1b6b07ef1e8360dd9354af9bf6/alists/ISicily-taxonomies.xml#L693), as appropriate. <br>

![decoNote](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/decoNote_snippet.png) <br>

Cf. https://github.com/ISicily/ISicily/wiki/Encoding:-text#glyphs-and-symbols for decoration references in the text.
<br><br>

## Dates
_**NB! Further details to follow.**_ <br>

Dates are recorded both with a free-text description and numerically. The numeric encoding is always expressed as a range between two dates (in the TEI using `<origDate notBefore-custom=”0000″ notAfter-custom=”0000″>`). Although not originally included, newly edited (or re-edited) files will normally incorporate an indication of the basis for the dating decision. This is encoded on the `<origDate>` element, using the attribute `@evidence`.
<br><br>

## Provenance

We record both a high level original geographic attribution/origin of the inscription and more detailed information about find-spot and provenance, including modern autopsy. <br>

The geographical attribution - by which we mean the origin of the inscription, which naturally may differ substantially from its later findspot - is recorded under `<origPlace>`, encoding both ancient and modern place names, where these coincide. The former, when it is known, is supplemented by the addition of a reference to the Pleiades URI for that location, with the ancient name in plain text. A Geonames URI is provided on the modern place name, provided there is an equivalent modern placename. The geographical coordinates for a representative point at the approximate centre of that location (drawn from Pleiades by default) are additionally included to facilitate mapping. An internal authority list of this information is maintained in csv (https://github.com/ISicily/ISicily/blob/master/alists/ISicily_places.csv).<br>

We add `<region>` to origin, prior to `<origPlace>` in the EpiDoc, in order to enable us to filter at a high level those inscriptions from Sicily, versus those inscriptions, which for various reasons are included in the dataset, but which do not in fact originate from Sicily. Regions currently listed in the corpus are:
* Sicilia
* Melita (including Gaulus)
* Italia (meaning the peninsula/mainland, excluding Sicily and Sardinia)
* Grecia
<br>

For `<provenance>` we are interested in two core events, namely original/first discovery (and so ideally original findspot), and modern autopsy (ideally by a member of the project team). These are therefore the primary focus of any detailed encoding. Intervening history will, where possible, be recorded briefly in free text within the main provenance @type="found" element. <br>
Where possible, this will include reference to modern transfers of note, such as movement from one museum to another. 

* `<provenance type="found">` with principal subtype “discovered” (and principal alternative of “first-seen”).
    * Date via @when (or a range with @notBefore and @notAfter): date format YYYY-MM-DD (to the level of detail available) 
    * Place via @placeName, including a Pleiades or geonames reference where available (rarely included) 
    * Specific location/findspot via a <geo> element containing the decimal degree location (included whenever possible).
* `<provenance type="observed">` with subtype "autopsied"
    * @resp 
    * @when (standard format YYYY-MM-DD)
    * may include a free text reference to the place of autopsy.
<br>

Specifically for texts believed to be lost:<br>
`<provenance type="not-observed" subtype="lost">Lost.</provenance>`<br>
(Previous practice was to record this under the repository information, but this has now been deprecated.)

![Provenance info](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/provenance_snippet.png)
<br>

If the inscription's current location happens to be its findspot, we add `@xml:id="findspot"` on `<provenance type="found">` and a `@corresp="#findspot"` on `<provenance type="observed">`. We also add `@corresp="#findspot"` to the `<origPlace>`, as that points to the ancient name of the place in question. <br>

![findspot](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/findspot_linking.png)
<br><br>

## msParts

If parts of the text/monument have separate description (e.g. dimensions of multiple fragments) or tradition (e.g excavation, publication) we break the relevant information into `<msPart>` elements. However, we keep the information pertaining to the whole object in the main support description and history. <br>

Each `<msPart>` is given an `@xml:id`, which can be referred to from the `div type="edition"` via `@corresp`. Images and bibliography can also use `@corresp` to align with the separate `<msPart>`s, as necessary. <br>

For example, if two fragments of the same monument have different condition, dimensions and provenance, this information is put into `msPart`s, like so: <br>

![msPart, frA](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/msPartA.png) <br>
![msPart, frB](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/msPartB.png) <br>

From the text division: <br>

![div corresp to frA](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/div_frA.png)
<br><br>

## File Status

All records are given a ‘status‘:
* "unchecked": the file has not yet been checked, and is the product of the original automatic generation of the files from an earlier set of metadata, either lacking a text in the text division, or containing an automatically generated text from other sources, which has not been checked
* "draft": a file which has, as a minimum been provisionally checked for conversion errors and other basic mistakes or omissions, but may well have been more fully edited
* "edited": a file which has been subject to more comprehensive editing, either on the basis of existing publication or where possible autopsy.

![File status](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/revisionDesc_snippet.png)
<br><br>

### Deprecated files
We attempt to maintain a genuine URI for each inscription; and we hold to the idea that each autonomous text gets its own identifier, even if they are both on the same support. Inevitably, we encounter occasions when a text has been recorded and numbered twice by mistake, whether by others or ourselves; when multiple texts were originally been recorded under a single number and require separating out; when two different fragments recorded separately are subsequently recognised to be parts of a single inscription; and vice versa; etc. Since URIs should be stable for the long-term, some principles need therefore to be observed: 

* for URIs that become obsolete for any of the above reasons (because duplicate, merged with another file, etc.), we keep the (old) file, but it takes on the @status="deprecated"; the `<revisionDesc>` element will additionally have an @change attribute which will cross-reference the relevant `<change>` element via an @xml:id with the value “#deprecation”. For example:<br> 
`<revisionDesc status="deprecated" change="#deprecation"> `

* the reason for deprecation will be stated in a (usually the final) `<change>` element (e.g. "deprecated because duplicate of ISic123456"), which will carry the attribute xml:id=”deprecation”. This change element will reference any files/ISic numbers which supersede the deprecated file. For example:<br> 
`<change xml:id="deprecation" when="2021-03-02" who="#JP" target="http://sicily.classics.ox.ac.uk/inscription/ISic000862">Jonathan Prag merged the file with <ref target="http://sicily.classics.ox.ac.uk/inscription/ISic000862">ISic000862</ref>, of which this is one fragment</change> `

* deprecated files will be kept in the dataset, but will normally be filtered out from any web-based display, search, data download, etc. They will however be available as part of the full dataset in the GitHub repository, without distinction.

* if you search for the URI, or seek to display the HTML page of that URI it will therefore be findable and will display, but with a very clear warning under "status" at the top of the page that it is a deprecated file/number. 

* on those occasions when a file is to be split into multiple texts, or combined with one or more other files to create a wholly new edition, new files and URIs will be created, unless there is a clear reason why one of the original/old files had some primary place in the existing record. So, e.g., a record which contained two texts treated as a single text will be deprecated and two new records will be created in its place; on the other hand a record which turns out to have another previously unmentioned text on its reverse will persist, and a new record will be created for the text on the reverse; equally if two essentially equal fragments are combined into one, then one new record will replace the old ones; but if a small fragment is added to a substantial existing text, it would be reasonable to maintain the more substantial one as the record going forward and simply deprecate the smaller fragment's record. 

* we do not plan to maintain an automatic redirect on deprecated records, but there would be a clear statement of the new numbers, etc.  


## Encoding Description

In this section we document our encoding principles.<br>

There are also two authorty files which have been merged into each inscription via the xinclude mechanism - our [taxonomy](https://github.com/ISicily/ISicily/blob/master/alists/ISicily-taxonomies.xml) file and our [character declaration](https://github.com/ISicily/ISicily/blob/master/alists/charDecl.xml). 
<br><br>

# Translation

We aim to provide translations in English and Italian, each in its own `div` with the corresponding `@xml:lang`.
<br><br>

# Commentary
<br><br>
