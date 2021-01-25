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

Type of inscription is encoded in `<textClass>`; we use the [EAGLE vocabularies](https://www.eagle-network.eu/resources/vocabularies/) and provide links to them; currently under revision by an [epigraphy.info](http://epigraphy.info/) working group.

![Type of inscription](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/textClass_snippet.png)
<br><br>

## Object description

We use the EAGLE vocabularies and provide links to them; we need a hierarchical approach and while we work on streamlining the EAGLE vocabularies and exploring RDF, as a temporary measure we encode the more general term with `@n=”1”` and the more specific term with `@n=”2”`; for alternative interpretations we use `<certainty>`; we use the [Kerameikos database](http://kerameikos.org/) for ceramic vessel shapes, below EAGLE object type 305 (vessel).

![Object type](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/object_material_snippet.png)
<br><br>

## Layout
For type of execution we use the EAGLE vocabularies. <br>
Free text description of the inscribed field.
<br><br>

## Palaeography

Evolving approach to content and detail in view of future Archetype work in Work Package 4 of [Crossreads](https://crossreads.web.ox.ac.uk/).
* `handNote` – split into letter height and interlinear height; allows for description of multiple lines
* Elymian corpus – preliminary palaeographic descriptions of specific letterforms, based on the [Poinikistas tables](http://poinikastas.csad.ox.ac.uk/browseGlyphs.shtml), providing standardised table for reference in the form ‘alpha01’, etc.

![Palaeographic info in handNote](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/handNote_snippet.png)
<br><br>

## Dates
_**NB! Further details to follow.**_ <br>

Dates are recorded both with a free-text description and numerically. The numeric encoding is always expressed as a range between two dates (in the TEI using `<origDate notBefore-custom=”0000″ notAfter-custom=”0000″>`). Although not originally included, newly edited (or re-edited) files will normally incorporate an indication of the basis for the dating decision. This is encoded on the `<origDate>` element, using the attribute `@evidence`.
<br><br>

## Provenance

We record both a high level original geographic attribution of the inscription and more detailed information about provenance, including modern autopsy. <br>
The geographical attribution is recorded under `<origPlace>`, encoding both ancient and modern place names, where these coincide. The former, when it is known, is supplemented by the addition of a reference to the Pleiades URI for that location, with the ancient name in plain text. A Geonames URI is provided on the modern place name, provided there is an equivalent modern placename. The geographical coordinates for a representative point at the approximate centre of that location (drawn from Pleiades by default) are additionally included to facilitate mapping. An internal authority list of this information is maintained in csv (https://github.com/ISicily/ISicily/blob/master/alists/ISicily_places.csv). <br>

For `<provenance>` we are interested in two core events, namely original/first discovery (and so ideally original findspot), and modern autopsy (ideally by a member of the project team). These are therefore the primary focus of any detailed encoding. Intervening history might be recorded simply in free text within the main provenance element. <br>
It is also worth recording modern transfers of note, such as movement from one museum to another. 

* <provenance type="found"> with subtypes “discovered” and “first-seen”
    * Date via @when (or a range with @notBefore and @notAfter): date format YYYY-MM-DD (to the level of detail available) 
    * Place via @placeName, including a Pleiades or geonames reference where available 
    * Specific location/findspot via a <geo> element containing the decimal degree location
* <provenance type="observed" subtype=”autopsied”> with subtypes "identified", "photographed" and "autopsied"
    * @resp (where a member of the team/person encoded in the header?) 
    * @when (standard format YYYY-MM-DD) 
<br>

We can add the `@type=”not-observed”` as an alternative here. Proposed subtypes for this would be: “lost”, “destroyed” and “not-found”. <br>

Specifically for texts generally considered to be lost, current practice to this point has been to note this under `<msIdentifier>` in the `<repository>` / `<settlement>` elements. This should be deprecated and the standard should become: <br>
`<provenance type="not-observed" subtype="lost">Now seems to be lost.</provenance>`

![Provenance info](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/provenance_snippet.png)
<br><br>

## msParts
_**NB! Further details to follow.**_ <br>

If parts of the text/monument have separate description (e.g. dimensions of multiple fragments) or tradition (e.g excavation, publication) we break the relevant information into `<msPart>` elements. However, we keep the information pertaining to the whole object in the main support description and history. <br>

Each `<msPart>` is given an `@xml:id`, which can be referred to from the `div type="edition"` via `@corresp`. Images and bibliography can also use `@corresp` to align with the separate `<msPart>`s, as necessary. 
<br><br>

## File Status

All records are given a ‘status‘, which at this point indicates whether they are simply the unchecked product of the original conversion (‘unchecked’), a file which has been provisionally checked for conversion errors and other basic mistakes or omissions (‘draft’), or a file which has been subject to more comprehensive editing and is in some sense ready (‘edited’).

![File status](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/revisionDesc_snippet.png)
<br><br>

## Encoding Description
_**NB! Further details to follow.**_ <br>
<br><br>

# Text

## Textparts and sections

For bi- and multilingual texts, we add multiple textpart divisions, each with its corresponding `@xml:lang`. Recommended values of `@subtype` are ‘section’ for textual fragments and ‘fragment’ for physical fragments. <br>

For denoting physical divisions in an otherwise running text, we use `<cb/>` for columns and `<milestone/>` for blocks etc.; in the edition we print “Col.” and the value of `@n` when we have columns; the values of `@unit`, a pipe (|) and `@n` when we have milestones. <br>
 
In the case of a non-Greek/-Latin text where traditionally a transliteration in Latin script is given, we put the original in `<div type=”edition”>` and the transliteration in a `<div type=”edition” subtype=”transliteration”>` on the same level (not as a textpart child of the main div).

![Transliteration division](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/div_transliteration_parts.png)
<br><br>

## Expansions
_**NB! Further details to follow.**_ <br>
<br><br>

## Numerals

Numbers written out as words do get tagged with `<num>`, alongside numbers expressed with Greek or Latin letters.
<br><br>

## Ligatures

If a ligature spans across words, we split it by the word and give each part an `@xml:id`. At the end of the text we use the `<link>` element to express the connection.

![Ligature link](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/ligature_link_snippet.png)
<br><br>

## Glyphs and symbols
_**NB! Further details to follow.**_ <br>
<br><br>

## Certainty and precision
_**NB! Further details to follow.**_ <br>
<br><br>

## Verse
_**NB! Further details to follow.**_ <br>
<br><br>

## Named entities
_**NB! Further details to follow.**_ <br>
<br><br>

## Dates and periods
_**NB! Further details to follow.**_ <br>
<br><br>

# Apparatus
_**NB! Further details to follow.**_ <br>
The only Leiden sigla we encode within the apparatus division are underdots and angle brackets.
<br><br>

# Bibliography

The primary bibliography (over 900 items) is maintained in a separate public [Zotero bibliography](https://www.zotero.org/groups/isicily/items/). A copy of the Zotero library is cached locally within the website, in order to enable rapid searching and filtering within the web interface, on the separate bibliography page. In the XML files we refer to the bibliographic item in Zotero. <br>

We have split the bibliography into two `<listBibl>` elements – one for editions and one for mentions of the texts. In addition, we flag the corpora and bulletins specifically, with `@type` and `@n`, where `@type` takes the values ‘corpus’ or ‘bulletin', and the `@n` holds the standard reference, e.g. ‘CIL’. 

![Bibliography encoding](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/bibliography-snippet.png)
<br><br>

# Translation

We aim to provide translations in English and Italian, each in its own `div` with the corresponding `@xml:lang`.
<br><br>

# Commentary
<br><br>
