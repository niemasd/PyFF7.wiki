The Background section stores the actual background. [This wiki](http://wiki.ffrtt.ru/index.php/FF7/Field/Background) is a useful reference for the Background section. [This code](https://github.com/niemasd/Cosmo/blob/master/cosmobackground.pas#L65) may also help. I think [this Makou Reactor code](https://github.com/myst6re/makoureactor/blob/master/core/field/BackgroundIO.cpp#L125) will be most useful in reverse engineering it. All offsets referenced in this section do not include the Section Length. This section is not complete and will be updated soon.

# 4 bytes: Section Length
* This is a 4-byte unsigned integer denoting the total length (in bytes) of this section

# Header
## 2 bytes: Unknown 1
* The first 2 bytes are an unsigned integer with unknown value
* It seems to always be 0

## 2 bytes: Depth
* The next 2 bytes are an unsigned integer denoting the depth
* It seems to almost always be 1
    * I did see a file (`blin67_4`) that had 2 for this value

## 1 byte: Unknown 2
* The next byte is an unsigned integer with unknown value
* It seems to always be 1

# Subsection 1: Palette
[This Makou Ractor code](https://github.com/myst6re/makoureactor/blob/master/core/field/PaletteIO.cpp#L56) might help decode the palette subsection.

## 7 bytes: "PALETTE"
* The first 7 bytes of this subsection are the string `PALETTE`

## 24 bytes: Palette Data
* I don't know how to interpret this
* It seems to be all either `0x00` or `0x01`

# Subsection 2: Background Tiles
## 4 bytes: "BACK"
* The first 4 bytes of this subsection are the string `BACK`

## 2 bytes: Width
* The next 2 bytes are an unsigned integer representing the background width

## 2 bytes: Height
* The next 2 bytes are an unsigned integer representing the background height

## 2 bytes: Number of Background Tiles
* The next 2 bytes are an unsigned integer representing the total number of background tiles