# Handling of deprecated files 

We attempt to maintain a unique number for each inscription; and we hold to the idea that each autonomous text gets its own identifier, even if they are both on the same support (obviously, even here there may be grey areas, but we'll debate those when we come to them). Inevitably, we encounter occasions when a text has been recorded and numbered twice; when multiple texts have originally been recorded under a single number; when two different fragments recorded separately turn out to be parts of a single inscription; and vice versa; etc. 

## Some basic principles: 

1. for URIs that become obsolete for any of the above reasons (because duplicate, merged with another file, etc.), we keep the (old) file, but it takes on the **@status="deprecated"**; the `<revisionDesc>` element will additionally have an **@change** attribute which will cross-reference the relevant `<change>` element via an xml:id of **“#deprecation”**. E.g.: 
`<revisionDesc status="deprecated" change="#deprecation"> `

2. the reason for deprecation will be stated in a (usually the final) `<change>` element (e.g. 'deprecated because duplicate of ISic1234'), which will carry an **xml:id=”deprecation”**. This change element will reference any files/ISic numbers which supersede the deprecated file. E.g.: 
`<change xml:id="deprecation" when="2021-03-02" who="#JP" target="http://sicily.classics.ox.ac.uk/inscription/ISic000862">Jonathan Prag merged the file with <ref target="http://sicily.classics.ox.ac.uk/inscription/ISic000862">ISic000862</ref>, of which this is one fragment</change>` 

3. deprecated files will be kept in the dataset, but will by default be filtered out from any display, search, data download, etc. (the option to include them or search them will exist); 

4. if you search for the URI, or seek to display the html page of that URI it will therefore be findable and will display, but with a very clear warning under **‘status’** at the top of the page that it is a deprecated file/number. 

5. On those occasions when a file is to be split into multiple texts, or combined with one or more other files to create a wholly new edition, new files/numbers will be created, unless there is a clear reason why one of the original/old files had some primary place in the existing record. So, e.g., a record which contained two texts treated as a single text will be deprecated and two new records will be created in its place; on the other hand a record which turns out to have another previously unmentioned text on its reverse will persist, and a new record will be created for the text on the reverse; equally if two essentially equal fragments are combined into one, then one new record will replace the old ones; but if a small fragment is added to a substantial existing text, it would be reasonable to maintain the more substantial one as the record going forward and simply deprecate the smaller fragment's record. 

6. We will not maintain an automatic redirect on deprecated records, but there will be a clear statement of the new numbers, etc. 