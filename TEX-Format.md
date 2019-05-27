TEX is a texture format and is used throughout Final Fantasy VII. The TEX format consists of a header, an optional palette, and bitmap data. Usually, data are stored as a palletized picture, with bitmap pixels referencing the palette. The color #000000 is often used to denote transparency (but not always; it depends on the color key status; more info later). The TEX format is very flexible and can take almost any non-paletted format as long as it is described properly in the header. [This wiki](http://wiki.ffrtt.ru/index.php/FF7/TEX_format) might help decode the format.

# Section 1: File Header
A TEX file's header gives general information about the TEX file.

## 4 bytes: Version
* This is an unsigned integer and must always equal 1 for Final Fantasy VII to load

## 4 bytes: Unknown 1
* The next 4 bytes have unknown function

## 4 bytes: Color Key Flag
* This is an unsigned integer