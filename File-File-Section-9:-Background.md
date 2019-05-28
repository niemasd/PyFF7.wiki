The Background section stores the actual background. [This wiki](http://wiki.ffrtt.ru/index.php/FF7/Field/Background) is a useful reference for the Background section. [This code](https://github.com/niemasd/Cosmo/blob/master/cosmobackground.pas#L65) may also help. I think [this Makou Reactor code](https://github.com/myst6re/makoureactor/blob/master/core/field/BackgroundIO.cpp#L125) will be most useful in reverse engineering it. All offsets referenced in this section do not include the Section Length. This section is not complete and will be updated soon.

Final Fantasy VII stores its backgrounds in a rather complex format. Basically, there are three sections:
1. The **palette**, which is basically just a list of colors
2. The **background sprites** (or tiles), which are just references to other bits of data
3. The **raw image data**, which is palettized grayscale data

Each background sprite represents a 16x16 pixel block on the finished background. The sprite essentially contains the following information:
* The **target block**, i.e., where on the background to draw this 16x16 square
* The **source block**, i.e., where on the raw image data to take the pixels from
* The **palette page**, i.e., which 256-color palette block to apply to the raw image data

This is a very efficient way to store the image. On one hand, it's in 16-bit colour, far better than just palettizing the whole image (i.e., 256 colors over the *whole* background). On the other hand, each 16x16 pixel block takes much less space than if you'd stored it directly in 16-bit color format. It isn't, however, easy to decode or (especially) encode.

The image source data is split up into 256x256 pixel pages; that's why, as well as a source X and Y, you also have a source page (which 256x256 block to take data from). On the other hand, the destination background is stored as one big bitmap with no limits on size, so there, you just have a target X/Y position which can be used directly.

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

## 4 bytes: Palette Size
* The next 4 bytes are an unsigned integer representing the palette size

## 2 bytes: PalX
* The next 2 bytes are an unsigned integer representing PalX

## 2 bytes: PalY
* The next 2 bytes are an unsigned integer representing PalY

## 2 bytes: Width
* The next 2 bytes are an unsigned integer representing the palette width

## 2 bytes: Height
* The next 2 bytes are an unsigned integer representing the palette height

## 12 bytes: Colors
* Next are **6 colors**, each composed of **2 bytes**
* From leftmost bit to rightmost bit:
    * The first bit denotes alpha (1: alpha = 255; 0: alpha = 0)
    * The next 5 bits are an unsigned integer for Blue
    * The next 5 bits are an unsigned integer for Green
    * The next 5 bits are an unsigned integer for Red
    * In other words: `ABBBBBGG GGGRRRRR` (`A` = Mask, `B` = Blue, `G` = Green, `R` = Red)

# Subsection 2: Background Tiles
## 4 bytes: "BACK"
* The first 4 bytes of this subsection are the string `BACK`

## 2 bytes: Width
* The next 2 bytes are an unsigned integer representing the background width

## 2 bytes: Height
* The next 2 bytes are an unsigned integer representing the background height

## Background Tiles Layer 1
### 2 bytes: Number of Background Tiles in Layer 1
The next 2 bytes are an unsigned integer representing the total number of background tiles. Each background tile has the following components:

### 2 bytes: ZZ1
* This is a 2-byte signed integer with unknown function

### 2 bytes: X
* This is a 2-byte signed integer representing the *x*-coordinate of the target position
* It seems to usually be 0

### 2 bytes: Y
* This is a 2-byte signed integer representing the *y*-coordinate of the target position
* It seems to usually be 0

### 4 bytes: ZZ2
* This is two 2-byte signed integers with unknown function

### 2 bytes: Source X
* This is a 2-byte signed integer representing the *x*-coordinate of the source position

### 2 bytes: Source Y
* This is a 2-byte signed integer representing the *y*-coordinate of the source position

### 8 bytes: ZZ3
* This is four 2-byte signed integers with unknown function

### 2 bytes: Palette
* This is a 2-byte signed integer representing which palette page to use

### 2 bytes: Flags
* This is a 2-byte unsigned integer indicating special effects in some way
* This is not really understood
     * It seems to always be equal to Palette

### 6 bytes: ZZ4
* This is three 2-byte unsigned integers with unknown function
* The middle number seems to always be 4,095

### 2 bytes: Page
* This is a 2-byte signed integer representing which image source page to use
* It seems to always be 0

### 2 bytes: SFX
* This is a 2-byte signed integer potentially representing more special effects?
* This is not really understood
    * It seems to always be 0

### 4 bytes: NA
* This is a 4-byte signed integer with unknown function
* It seems to always be 0

### 2 bytes: ZZ5
* This is a 2-byte signed integer with unknown function
* It seems to always be 1

### 4 bytes: Offset X
* This is a 4-byte signed integer with unknown function
* It seems to always be 0

### 4 bytes: Offset Y
* This is a 4-byte signed integer with unknown function

### 2 bytes: ZZ6
* This is a 2-byte signed integer with unknown function

## Background Tiles Layer 2
### 2 bytes: Number of Background Tiles in Layer 2
The next 2 bytes are an unsigned integer representing the total number of background tiles 2. Each background tile 2 has the same components as a background tile.