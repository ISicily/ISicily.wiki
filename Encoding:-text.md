# Text

## Textparts and sections

For bi- and multilingual texts, we add multiple textpart divisions, each with its corresponding `@xml:lang`. Recommended values of `@subtype` are ‘section’ for textual fragments and ‘fragment’ for physical fragments. <br>

For denoting physical divisions in an otherwise running text, we use `<cb/>` for columns and `<milestone/>` for blocks etc.; in the edition we print “Col.” and the value of `@n` when we have columns; the values of `@unit`, a pipe (|) and `@n` when we have milestones. <br>
 
In the case of a non-Greek/-Latin text where traditionally a transliteration in Latin script is given, we put the original in `<div type=”edition”>` and the transliteration in a `<div type=”edition” subtype=”transliteration”>` on the same level (not as a textpart child of the main div).

![Transliteration division](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/div_transliteration_parts.png)
<br>

For texts broken into several physical fragments where the metadata is split into `@msPart`s, cf. https://github.com/ISicily/ISicily/wiki/Encoding:-metadata#msparts for description and examples.
<br><br>

## Expansions
_**NB! Further details to follow.**_ <br>
* cf. ISic0754, (duorum) vv(irorum): duorum goes in `<supplied reason=”subaudible”>`
<br><br>

## Numerals

Numbers written out as words do get tagged with `<num>`, alongside numbers expressed with Greek or Latin letters.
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
_**NB! Further details to follow.**_ <br>
<br><br>

## Verse
_**NB! Further details to follow.**_ <br>
<br><br>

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
* libertinatio (for former owner of freedman/woman)
* idionym (general term for the ordinary Greek (or other) single personal name)
* secondName (Sicilian practice of second name which is not a patronymic)
* epithet (for divinities)
<br>

Ethnics – tag with `<placeName type=”ethnic”>` BUT within the main `<persName>` tag for the individual: <br>

![persName + ethnic](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/persName_ethnic.png)<br>
_(Example taken from [IGCyr/GVCyr](https://igcyr.unibo.it/).)_ <br><br>

Tribes and other civic/military organisations go in `<orgName>`; some of these can include ethnics pointing to a place: <br>

![orgName with region](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/orgName_placeName.png)<br>
_(Example inspired by [RIB](https://romaninscriptionsofbritain.org/).)_ <br><br>

![orgName with tribe](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/orgName_persName.png)<br><br>

Tag words inside the phrase with <w>, e.g. ‘ὑιός’: <br>

![orgName with word](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/orgName_word.png)<br><br>

When a parent (or other) is mentioned in the name-phrase, tag them in their own `<persName>`: <br>

![persName inside a persName](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/persName_persName.png)<br>
_(Example taken from [IGCyr/GVCyr](https://igcyr.unibo.it/).)_ <br><br>


There are two separate authority files, one for [names](https://github.com/ISicily/ISicily/blob/master/alists/names-list.xml) and one for [persons](https://github.com/ISicily/ISicily/blob/master/alists/persons-list.xml), where we can provide additional information. We point to those from the `<name>` or `<persName>` in the text. <br>

For each person in the persons list we add as many `<idno>` as needed, e.g.:<br>

![person with idnos](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/person_idnos.png) <br><br>

Relationships to other attested people are described in the authority list, in `listBibl/relation` within each `<person>`. We are working with the LAWD ontology, more details to come. <br>

![relation in person record](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/relation_person.png) <br><br>

Categories of persons we keep in the persons list, within separate `<personList>`s with different `@type` values. In the XML files we use @type for attested and divine, and @role for magistrates, priests, emperors/rulers, various professions when they are known, unless the office is part of the person’s name/title.<br>

In the XML files:
* if the office is not part of the naming phrase:

![role attribute on persName](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/role_attribute.png)<br>

* if the office is part of the naming phrase:

![roleName element](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/roleName_element.png)<br>

Currently suggested `@type`s for roleName: imperial, civic, religious, military.<br>
The value of `@role` takes the transliterated English form of the word from the Greek/Latin nominative form.<br>

Inferred professions/offices which come from external sources to the inscription go in the persons list under `<occupation>` rather than in the text in `@role`.<br> 

In the persons list we can also list various professions/offices pertaining to one person in the `<occupation>` element. <br>

There we can also record the person's socio-economic status, in the `<socecStatus>` element, current suggested values:
* imperial (for members of the imperial family)
* slave
* freedperson
* senator
* eques
* citizen
<br>

For offices which have a term of service and can be used for dating, see also the timespans and periods discussion (to be added in the future).

<br><br>

## Dates and periods
_**NB! Further details to follow.**_ <br>
<br><br>
