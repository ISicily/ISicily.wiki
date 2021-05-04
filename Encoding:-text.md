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
