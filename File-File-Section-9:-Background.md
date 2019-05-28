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
* The next 2 bytes are an unsigned integer representing the total number of background tiles

### 4 bytes: Depth
* The next 4 bytes are an unsigned integer denoting the depth

### 2 bytes: Blank
* This seems to just be `<NULL><NULL>` (i.e., `0x0 0x0`)

### Tiles
* Each background tile has the following components:

#### 2 bytes: Blank
* This seems to just be `<NULL><NULL>` (i.e., `0x0 0x0`)

#### 2 bytes: Destination X
* This is a 2-byte signed integer representing the *x*-coordinate of the target position

#### 2 bytes: Destination Y
* This is a 2-byte signed integer representing the *y*-coordinate of the target position

#### 4 bytes: Unknown 1
* These 4 bytes have unknown function

#### 1 byte: Source X
* This is a 1-byte unsigned integer representing the *x*-coordinate of the source position

#### 1 byte: Unknown 2
* This byte has unknown function

#### 1 byte: Source Y
* This is a 1-byte unsigned integer representing the *y*-coordinate of the source position

#### 1 byte: Unknown 3
* This byte has unknown function

#### 1 byte: Source X2
* This is a 1-byte unsigned integer representing the 2nd *x*-coordinate of the source position

#### 1 byte: Unknown 4
* This byte has unknown function

#### 1 byte: Source Y2
* This is a 1-byte unsigned integer representing the 2nd *y*-coordinate of the source position

#### 1 byte: Unknown 5
* This byte has unknown function

#### 2 bytes: Width
* This is a 2-byte unsigned integer representing the width
* This is normally unused

#### 2 bytes: Height
* This is a 2-byte unsigned integer representing the height
* This is normally unused

#### 1 byte: Palette ID
* This is a 1-byte unsigned integer representing the palette ID

#### 1 byte: Unknown 6
* This byte has unknown function

#### 2 bytes: ID
* This is a 2-byte unsigned integer representing the ID

#### 1 byte: Param
* This is a 1-byte unsigned integer representing "param"

#### 1 byte: State
* This is a 1-byte unsigned integer representing "state"

#### 1 byte: Blending
* This is a 1-byte unsigned integer representing "blending"

#### 1 byte: Unknown 7
* This byte has unknown function

#### 1 byte: Type Trans
* This is a 1-byte unsigned integer

#### 1 byte: Unknown 8
* This byte has unknown function

#### 1 byte: Texture ID
* This is a 1-byte unsigned integer representing the texture ID

#### 1 byte: Unknown 9
* This byte has unknown function

#### 1 byte: Texture ID 2
* This is a 1-byte unsigned integer representing the texture ID 2

#### 1 byte: Unknown 10
* This byte has unknown function

#### 1 byte: Depth
* This is a 1-byte unsigned integer representing the depth
* This is normally unused

#### 1 byte: Unknown 11
* This byte has unknown function

#### 4 bytes: ID Big
* This is a 4-byte unsigned integer representing the ID Big

#### 4 bytes: Source X Big
* This is a 4-byte unsigned integer

#### 4 bytes: Source Y Big
* This is a 4-byte unsigned integer

#### 2 bytes: Blank
* This seems to just be `<NULL><NULL>` (i.e., `0x0 0x0`)