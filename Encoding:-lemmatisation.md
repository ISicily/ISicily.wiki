## Background
Our approach to the linguistic annotation of the I.Sicily material has inevitably evolved and changed over the course of several years, partly due to changing solutions to specific technical challenges in data integration, and partly due to changes in personnel (key work throughout has been undertaken by Robert Crellin and Victorial Fendel, with additional support from Dmitry Dundua). The lemmatisation incorporated into the I.Sicily epidoc files marks the current stable endpoint of this process (although still itself a work-in-progress and not yet complete). Richer linguistic annotation can be found in the work of Robert Crellin (at[https://github.com/rsdc2](https://github.com/rsdc2)), and especially his treebank annotator tool ([https://github.com/rsdc2/syntax-treebank-annotator](https://github.com/rsdc2/syntax-treebank-annotator)) and Victoria Fendel (who created an I.Sicily sketch engine corpus with 723 early imperial funerary texts ([https://doi.org/10.5334/johd.258](https://doi.org/10.5334/johd.258)). Here we detail the specific steps taken to incorporate lemmatisation on the I.Sicily files.

Lemmatisation will, among other things, underpin the text searching facility on the new I.Sicily website, going live in 2026. 

## Lemmatisation in the I.Sicily EpiDoc files
In order to keep the text edition in the EpiDoc files reasonably human-readable, for the purposes of future editing, we have sought to limit the level of mark-up on the actual text edition. To that end, we have applied token IDs to the key content elements in the text edition (`<w> <gap> <orig> <g> <space>`), using the `n="00"` attribute. The use of `n` was an arbitrary choice, rather than the `xml:id` attribute, determined by an older more extensive tokenisation practice which did use `xml:id`, which we are in the process of deprecating. The value of `n` consists of an integer, normally ascending in increments of 5, in order to leave space for future editing and potential division/multiplication of elements in the text. The purpose of putting IDs on the tokenising elements is to facilitate stand-off annotation (i.e. put additional mark-up in a separate location, but referencing back to the specific token in the file). Specifically in the case of lemmatisation (and potentially future linguistic Part-of-Speech tagging), this is done through the creation of a second text division, with sub-type "simple-lemmatized", where each token in the main text div is referenced and repeated togther with its lemma, as in the example below:

![Screenshot of text divs of ISic000001](https://github.com/user-attachments/assets/a22dc0e9-04f5-42ac-89f8-e073a51c6220)

### lemmatisation principles
* loanwards, particularly Latin loanwords in Greek, are lemmatised in their original language to enable easy cross-linguistic searching; this includes Latin calendrical terms, such as month-names and words such as 'kalendae'.
* specific case of Latin official positions involving a numeral, such as 'duumvir', when presented as 'IIvir' will have the numeral encoded as a form of abbreviation, with the complete sequence lemmatised as 'duumvir'.
* Greek dialect forms and personal names: 1) for personal names use the form provided in LGPN where possible; (2) for all other terms, align with LSJ. Where LGPN (rarely) has both a Doric and an Ionic-Attic form, e.g. Ἡρακλείδας vs. Ἡρακλείδης, the Doric one was employed; otherwise, names not in LGPN in a Doric form are in Ionic-Attic form, if attested (not all names are attested).

### Some preliminary statistics (as at 13.03.2025)
Document count:                         4734
  - of which lemmatisable (tokens > 0): 4019
Date range:                             700 BCE--1830 CE
Token count:                            36837
  - of which names (% tokens):          9850 (26.7%)
Abbreviations:                          4595
  - of which suspensions (% abbrs.):    4343 (94.5%)
    -- of which names (% susp.):        1351 (31.1%)
    -- of which names (% names):        1351 (13.7%)
  - name abbreviations (% names):       1418 (14.4%)
    -- in:                              687 docs (14.5% total docs)

Note however that lemmatisation is currently in progress, and has not yet been applied to the full set of c.4,000 nominally lemmatizable files.