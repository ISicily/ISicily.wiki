# Text

## Edition sub-types
 
The transcribed text of any edition is placed within a `<div type="edition">` and, for a typical Greek or Latin text, this will be the only `<div type="edition">`. However, in some epigraphic traditions it is common to present the edition using a transliteration in a more or less standardised Latin script. In some cases, e.g. in Punic epigraphy, this is commonly the only form of a transcription presented (although it was common to use the Hebrew alphabet in older editions, that practice has now been largely abandoned; but Punic scholars generally do not employ the Phoenicio-Punic unicode font either). By contrast, in the case of Sikel and Elymian the situation is less clear-cut, and so it seems desirable to present editions in both the Greek (Sikel/Elymian) and Latin alphabets. Wherever a transliterated transcription is provided, this is presented in a `<div type="edition" subtype="transliteration">`.
It is to be noted that the `xml:lang` attribute on such an edition division will record the language used for the transliteration (e.g. `xml:lang="xpu-Latn"`, i.e. Punic written in Latin script), NOT the language actually used in the original inscription, which is recorded in the `<textLang>` element in the TEI header.
This means that in some cases there will be two instances of `<div type="edition">`, one with `subtype="transliteration"` and one without. Consequently, in order to indicate to any processing software (including our own palaeographic annotation platform) which one is to be given priority, we have added the further subtype of "primary" to all files. Because multiple values are not permitted on `subtype` here, editions are therefore either presented as `<div type="edition" subtype="primary">` (where transliteration is not employed or is not primary) or as `<div type="edition" subtype="transliteration-primary">` where transliteration is employed and is also the primary edition (in the case of Punic texts).


<br><br>


## Textparts, sections, faces and columns

We use `div` elements with the `@type="textPart"` to encode (a) physically discrete, non-contiguous fragments and (b) semantically distinct sections of a text, whether this is two or more clearly distinct sections of an inscription or the linguistically distinct parts of a bi- or multi-lingual text. We use closed milestone elements to encode physical divisions in an otherwise continuous text (either `<cb/>` for columns, or `<milestone/>` for blocks, faces, etc.). Line numbering restarts from "1" in a new `textPart` but is continuous across milestones. A new `<div type="textPart">` can of course coincide with a milestone such as `<cb/>`, marking the start of a semantically distinct section at the beginning of a new column, or similar, in which case both forms of coding will be used in parallel (and the line-numbering will restart at "1"). Examples are provided below in the fuller presentation. <br>

Texts preserved in non-contiguous discrete physical fragments are encoded in separate `div` elements with the `@type="textpart"` and `@subtype="fragment-physical"`. Fragments are numbered with lower case Latin letters in `@n`. <br>

For texts broken into several physical fragments where the metadata is split into `@msPart`s, cf. https://github.com/ISicily/ISicily/wiki/Encoding:-metadata#msparts for description and examples. <br>

> Example: [ISic003330](http://sicily.classics.ox.ac.uk/inscription/ISic003330)

Texts which are lacunose (whether on one or multiple joining physical elements), and where the size of the lacuna cannot be determined, resulting in a need to assign line-numbers starting again from 1 to what would, otherwise, be a continuously numbered text, forming a single semantic section, are encoded in separate `div` elements with the `@type="textpart"` and `@subtype="fragment-textual"`. Fragments are numbered with lower case Latin letters in `@n`.

> Example: [ISic001251](http://sicily.classics.ox.ac.uk/inscription/ISic001251)

Texts which have semantically distinct content segments, i.e. related passages but not a running text, are encoded in separate `div` elements with the `@type="textpart"` and `@subtype="section"`. Sections are numbered with lowercase Latin letters in `@n`.  <br>

> Example: [ISic001170](http://sicily.classics.ox.ac.uk/inscription/ISic001170)

In the case of bi- or multilingual texts, the distinct language sections are encoded in separate `div` elements with the `@type="textpart"` and `@subtype="section"`, each with its corresponding `@xml:lang`. <br>

> Example: [ISic002753](http://sicily.classics.ox.ac.uk/inscription/ISic002753)

To encode physical divisions in an otherwise continuous text, we use `<cb/>` for columns and `<milestone/>` for blocks or faces (with `@unit="face"` or `@unit="block"`). Columns and other milestones are numbered with `@n` using Arabic numerals. Line-numbering will be continuous across these milestone elements. In the edition these are displayed as “Col.” and the value of `@n` when we have columns; or with the values of `@unit`, a pipe (|) and `@n` when we have faces or blocks. <br>

> Example of continuous text over a header and 2 columns: [ISic001031](http://sicily.classics.ox.ac.uk/inscription/ISic001031) <br>
> Example of continuous text over two faces: [ISic000784](http://sicily.classics.ox.ac.uk/inscription/ISic000784) <br>
> Example of discrete text sections on two faces: [ISic000508](http://sicily.classics.ox.ac.uk/inscription/ISic000508) <br>
> Example of a complex combination of faces and discrete text sections: [ISic001246](http://sicily.classics.ox.ac.uk/inscription/ISic001246) <br>

<br><br>

## Language and script

The main language of the inscription is encoded in the header (see the [description in Metadata page](https://github.com/ISicily/ISicily/wiki/Encoding:-metadata#language-of-text), but also using the xml:lang attribute on the text division. Where one or more characters are written in a different alphabet, we encode the switch using `<c>` with the xml:lang attribute and the [appropriate language codes](https://epidoc.stoa.org/gl/latest/supp-language.html), e.g. `φεβρουαρία<c xml:lang="grc-Latn">s</c>`.

## Expansions

Expansions of abbreviations are encoded following the standard EpiDoc guidelines. Here is an example of a more complex abbreviation: <br>

(duorum) vv(irorum), cf. [ISic0754](http://sicily.classics.ox.ac.uk/inscription/ISic000754) <br>

`<supplied reason="subaudible">duorum</supplied> <expan><abbr>v<am>v</am></abbr><ex>irorum</ex></expan>`


## Numerals

Numbers are tagged with `<num>` and the value expressed as an attribute, e.g. `<num value="37">`. Numbers written out in full as words also get tagged with `<num>`, alongside numbers expressed with Greek or Latin letters.
<br><br>

## Ligatures

If a ligature spans across words, we split it by the word and give each part an `@xml:id`. At the end of the text we use the `<link>` element to express the connection.

![Ligature link](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/ligature_link_snippet.png)
<br><br>

## Glyphs and symbols

Glyphs, symbols, figures and drawings we encode with `<g>`. 
In the case of symbols and glyphs, we point to our [character declaration](https://github.com/ISicily/ISicily/blob/master/alists/charDecl.xml) with `@ref`. <br>

![glyph](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/glyph_snippet.png) 
<br>

In the case of figures and drawings which accompany the text, these are first described in the `<decoDesc>` in the header from where we point to our [taxonomy](https://github.com/ISicily/ISicily/blob/master/alists/ISicily-taxonomies.xml) with '@ana'; from the text we then add a `@corresp`. <br> 

![decoNote](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/decoNote_snippet.png)<br>

![figure in text](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/figure_corresp.png)
<br><br>

## Certainty and precision
We express (un)certainty in two ways, depending on the type of information about which we are uncertain, and the degree of uncertainty. One option is to use the `@cert` and/or `@precision` in cases of uncertain readings, functions of text, imprecise quantities or dating information (when we are rounding up to a century): <br>

`<origDate datingMethod="#julian" when-custom="0314" precision="medium" evidence="office">c. 314 CE (governor 314)</origDate>` <br>

`<term ana="#function.votive" ref="http://www.eagle-network.eu/voc/typeins/lod/83.html" cert="low">votive</term>` <br>

In cases where there is uncertainty about a decision or an alternative value, we use the `<certainty>` element: <br>

`<textLang mainLang="scx">Sikel<certainty locus="value" match="../@mainLang" assertedValue="grc"><desc>Greek</desc></certainty></textLang>` <br>
In this example we are expressing uncertanty with regards to the language in which the inscritpion is written, giving the two possibilities or Sikel or Ancient Greek.
<br><br>

## Verse
Verse inscriptions are encoded according to the EpiDoc guidelines. We do supply the `@met` attribute with a value describing the meter, e.g. hexameter, but do not currently provide an expression of the realisation of the meter which usually sits in `@real`. <br>
<br><br>


## Words and other tokens

We follow the principles practiced by many EpiDoc projects and layed out here as applied on the [IOSPE](https://iospe.kcl.ac.uk/index.html) project: http://insaphdocumentation.pbworks.com/w/page/11112884/WordTagging. In summary we tag each:<br>

* lexical word in `<w>`
* name in `name`; more on names and persons below 
* mentioned place in `<placeName>`
* number in `<num value="...">` with the value in Arabic numerals where known
* uninterpretable letters in `<orig>`

If a word is only partially preserved, we use the attribute `@part`, indicating which part of it is still present; possible values are: I (initial), M (middle), F (final), Y (fragmented, unknown part). <br>

Months we tag as lexical word but also flag them with `<rs>` like so: `<rs type="month"><w>Δεκεμβρίῳ</w></rs>`. <br><br>
 

## Named entities

Names and persons are encoded according to the EpiDoc guidelines, with a few project-specific adjustments.<br>

Partially preserved names: inside the `<name>` tag we put a `<seg>` with the `@part`, indicating which part of the name is preserved; possible values are: I (initial), M (middle), F (final), Y (fragmented, unknown part). <br>

`<name><seg part="F">ius</seg></name>` <br><br>

Different kinds of names are specified with `@type` on `<name>`. Preliminary list:
* praenomen
* nomen (instead of gentilicium)
* cognomen
* supernomen
    * supernomen.nomen
    * supernomen.cognomen
    * supernomen.agnomen
    * supernomen.signum
* patronym
* matronym
* papponym
* gamonym (spouses)
* libertinatio (for former owner of freedman/woman)
* secondName (Sicilian practice of second name which is not a patronymic)
* epithet (for divinities)
<br>

Ethnics – tag with `<placeName type=”ethnic”>` BUT within the main `<persName>` tag for the individual: <br>

![persName + ethnic](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/persName_ethnic.png)<br>
_(Example taken from [IGCyr/GVCyr](https://igcyr.unibo.it/).)_ <br><br>

Tribes and other civic/military organisations go in `<orgName>`; some of these can include ethnics pointing to a place: <br>

![orgName with region](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/orgName_placeName.png)<br>
_(Example inspired by [RIB](https://romaninscriptionsofbritain.org/).)_ <br><br>

![orgName with tribe](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/orgName_persName.png)<br>

![orgName with phratra](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/orgName_civic.png)<br>
<br>

Tag words inside the phrase with <w>, e.g. ‘ὑιός’: <br>

![orgName with word](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/orgName_word.png)<br><br>

When a parent (or other) is mentioned in the name-phrase, tag them in their own `<persName>`: <br>

![persName inside a persName](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/persName_persName.png)<br>
_(Example taken from [IGCyr/GVCyr](https://igcyr.unibo.it/).)_ <br><br>


There will be two separate authority files, one for [names](https://github.com/ISicily/ISicily/blob/master/alists/names-list.xml) and one for [persons](https://github.com/ISicily/ISicily/blob/master/alists/persons-list.xml), where we can provide additional information. These are automatically generated and at this point should **not** be populated manually. The only piece of information we add manually to the persons authority file is the list of someone's occupations, see below under _Offices and professions_. We point to those files from the `<name>` or `<persName>` in the text. <br>

For each person in the persons list we add as many `<idno>` as needed, e.g.:<br>

![person with idnos](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/person_idnos.png) <br><br>

Relationships to other attested people are described in the authority list, in `listBibl/relation` within each `<person>`. We are working with the LAWD ontology, more details to come. <br>

![relation in person record](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/relation_person.png) <br><br>

Categories of persons we keep in the persons list, within separate `<personList>`s with different `@type` values. <br/>

In the XML files we use `@type` for attested and divine individuals, and propose to use `@role` for magistrates, priests, various professions when they are known and are implied or attested in the current text, unless the office is part of the person’s name/title. </br>
For members of the imperial family we add `@subtype="imperial"` to `<persName>`. <br>

For deified emperors, we only tag as `@type="divine"` if the dedication is made posthumously. If the ‘divus’ is part of a longer naming phrase, e.g. someone being the son/grandson of another emperor (e.g. [ISic000011](http://sicily.classics.ox.ac.uk/inscription/ISic000011)), then we treat that as an attested person only. <br/>

Dis Manibus, θεοῖς πᾶσι etc. are treated both as words and as named entities: `<persName type="divine"><w>Dis</w> <w>Manibus</w></persName>`. We use one main category 'manes' with subcategories for all attested variations of Dis Manibus; all other collectives, e.g. penates, lares, θεοῖς καταχθονίοις etc., are given their own identifiers. <br/>

#### Offices and professions

In the XML files:
Whether an office is named as part of a naming phrase, or independent of a name use `<roleName>` with `<w>`. <br/>

![roleName element](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/roleName_element_w.png)<br>

Provisionally, `<roleName>` will take one of the following `@type` values:
* civic
* civic.religious
* supracivic (e.g.imperial, or royal)
* supracivic.religious
* paracivic (e.g. associations, collegiae)
* paracivic.religious
* military
* military.religious<br/>

This will be followed by a `@subtype` which will be a transliteration in Latin letters of the office, priesthood, etc. A control list of these subtypes will be maintained in a CSV file.<br/>

Where an office is not part of the naming phrase, the attribute `@role` can be added to `<persName>`.<br/>

![role attribute on persName](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/role_attribute.png)<br>

The value of `@role` takes a transliterated (when necessary) form of the Greek/Latin word, e.g. `<persName type="attested" role="consul">`. Inferred profession (i.e. when not explicit elsewhere in the inscription, informed by external evidence, etc.) is encoded in `<occupation>` in the a-list, not in `@role` within `<persName>`. <br> 

In the case of Caesar and its changing role in imperial names, we tag it as `<name>` always BUT if it appears in front of the person’s name right after Imperator, then we additionally tag it as `<roleName>`, e.g. `<roleName><name>Caesar</name></roleName>`. See e.g. [ISic000011](http://sicily.classics.ox.ac.uk/inscription/ISic000011). Augustus will always be tagged as a `<name>`, whether as cognomen or supernomen.<br/>


In the persons list we can also list various professions/offices pertaining to one person in the `<occupation>` element. These can be taken from multiple inscriptions mentioning that individual or supplemented from secondary evidence and further research. <br>

There we can also record the person's socio-economic status, in the `<socecStatus>` element, current suggested values:
* imperial (for members of the imperial family)
* slave
* freedperson
* senator
* eques
* citizen <br>

For offices which have a term of service and can be used for dating, see also the timespans and periods discussion (to be added in the future). <br><br>

