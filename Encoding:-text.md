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

Names and persons we encode according to the EpiDoc guidelines, with a few project-specific adjustments.<br>

Partially preserved names: inside the <name> tag we put a <seg> with the @part, indicating which part of the name is preserved; possible values are: I (initial), M (middle), F (final), Y (fragmented, unknown part). <br>

`<name><seg part="F">ius</seg></name>` <br>

There are two separate authority files, one for [names](https://github.com/ISicily/ISicily/blob/master/alists/names-list.xml) and one for [persons](https://github.com/ISicily/ISicily/blob/master/alists/persons-list.xml), where we can provide additional information. We point to those from the `<name>` or `<persName>` in the text. <br>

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
Example taken from [IGCyr/GVCyr](https://igcyr.unibo.it/). <br>

Tribes and other civic/military organisations go in `<orgName>`; some of these can include ethnics pointing to a place: <br>

![orgName with region](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/orgName_placeName.png)<br>
Example inspired by [RIB](https://romaninscriptionsofbritain.org/). <br>

![orgName with tribe](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/orgName_persName.png)<br>

Tag words inside the phrase with <w>, e.g. ‘ὑιός’: <br>

![orgName with word](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/orgName_word.png)<br>

When a parent (or other) is mentioned in the name-phrase, tag them in their own `<persName>`: <br>

![persName inside a persName](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/persName_persName.png) <br>





<br><br>

## Dates and periods
_**NB! Further details to follow.**_ <br>
<br><br>
