# Images 

## General information

As a general principle, we aim to take our own new images of every object, where possible. Under the terms of our convention with the Assessorato regionale dei beni culturali e dell'identità siciliana, we have permission to place these online; for inscriptions from the Christian tombs and catacombs on the island, we likewise have permission from the Pontificia Commissione di Archeologia Sacra of the Vatican, to place these images online. We capture images using a high resolution DSLR, generally as both RAW and JPG; we aim to store the images as JPG and TIFF in our offline archive. Selected images are then prepared for online publication in the corpus (technical details of the image server below). As a minimum, we aim to make available a good image of the text itself. Where possible, we will add further images of the object as a whole, from as many angles/perspectives as possible. A scale is included on the image whenever possible. Users should understand that practical constraints frequently limit the accessibility of the objects, and so images are obtained on a 'best effort' principle. There is a general delay in transferring images from archive to online presentation due to limited human resources.<br>

## Image names and referencing in the TEI files
Images are referenced in the TEI files under `<facsimile>`. We use the `<surface>` element to describe which face of the text-bearing object the image relates to, with attribute @type and values "front", "rear", "top", "base", "left", "right". Pixel dimensions are added as attribute and value on the `<graphic>` element. Some basic metadata and indication of the image permission are included in the `<desc>` element (but most core metadata is to be found in the EXIF tags of the image itself).<br>

Basic example:
![image](https://github.com/ISicily/ISicily/assets/25080386/022537e4-781a-43a5-9c33-8445b097a683)

**Image file names** (public images): the primary image of the text will normally be named with the ISic number, e.g. "ISic000001.jpg"; further images are named using additional suffixes, on the following pattern:
"ISic000001_copy2.jpg" = a second (etc.) version of the primary image of the text-bearing surface.
"ISic000001_left.jpg" = image of the left face of the text-bearing object (other values include: right, top, base, rear, leftthreequarter, rightthreequarter).
"ISic000001_detail.jpg" = detail of part of the text (numbers can be added)


## technical set-up
_**NB revised details to follow, pending new infrastructural developments.**_ <br>

Current technical model: images are served with the [IIP Image Server](http://iipimage.sourceforge.net/documentation/server/). They are viewed in the browser using the [Open Sea Dragon](https://openseadragon.github.io) javascript viewer. <br>
<br>
IIIF model in development.
<br>
