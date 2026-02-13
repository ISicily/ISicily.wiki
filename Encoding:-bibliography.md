# Bibliography

The project bibliography is maintained in a separate public [Zotero bibliography](https://www.zotero.org/groups/isicily/items/). A copy of the Zotero library is cached locally within the website, in order to enable rapid searching and filtering within the web interface, on the separate bibliography page.<br>

In the XML files themselves, we incorporate a minimum reference, with the author, date and specific page reference or equivalent for the inscription. A `<ptr>` element provides the link to the full bibliographic record in Zotero. <br>

Because Zotero is, technically, not a permanently stable resource, we additionally align the I.Sicily Zotero bibliography with the [FAIR Epigraphy bibliography platform](https://biblio.inscriptiones.org/), and include a `<ptr>` reference to the FAIR Epigraphy URI in addition within the EpiDoc files.<br>

We have split the bibliography into two `<listBibl>` elements – one with `type="edition"` and one with `type="discussion"`. We prioritise actual editions, or at least works which publish the text in some form. We do not aim to include a comprehensive bibliography of every work that ever mentioned the inscription. We do aim to include all previous editions. Items cited in the 'discussion' list will generally only be those of significance for the reading / understanding of the text. In addition, within the bibliographic listing in EpiDoc, we distinguish the corpora (CIL, IG, etc.) and bulletins (SEG, AE, BE, and NSA), with `@type` and `@n` on the `<bibl>` element, where `@type` takes the values ‘corpus’ or ‘bulletin', and the `@n` holds the standard abbreviation, e.g. ‘CIL’. 

![Bibliography encoding](https://github.com/ISicily/ISicily/blob/master/documentation/screenshots/bibliography-snippet.png)
<br><br>
