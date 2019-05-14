The Field Files in Final Fantasy VII are found in the `FLEVEL.LGP` file, and they are always [LZSS-compressed](LZSS-Format). You must first decompress an LZSS-compressed Field File (e.g. using [lzss_decompress.py](../blob/master/lzss_decompress.py)) before you can play with it. [This wiki](http://wiki.ffrtt.ru/index.php/FF7/Field_Module#Field_Format_.28PC.29) is a useful reference for the general structure of the Field File. It is broken down into the following 9 sections:

* Field Script
* Camera Matrix
* Model Loader
* Palette
* Walkmesh
* TileMap (unused)
* Encounter
* Triggers
* Background

# File Header
A Field File's File Header is essentially just a table storing information about where the other sections are located in the file.

## 2 bytes: `<NULL>` Bytes
The first **2 bytes** of the File Header are just `<NULL>` (i.e., `0x0`).

## 4 bytes: Number of Sections
The next **4 bytes** of the File Header list the number of sections in the file. It should be **9**.

## 36 bytes: Section Start Positions
The first **4 bytes** are an unsigned integer representing the start position of Section 1, the next 4 bytes representing the start of Section 2, etc.

# Section 1: Field Script
The Field Script section holds the Field Script logic and Dialog data for the Field File. [This wiki](http://wiki.ffrtt.ru/index.php/FF7/Field/Field_Script#Section_1:_Dialog_and_Event_.28Halkun.2C_Lasyan.2C_Qhimm_and_Ficedula.29) is a useful reference for the Field Script section.

## 4 bytes: Section Length
* This is a 4-byte unsigned integer denoting the total length (in bytes) of this section

## Section Header
### 2 bytes: Version
* It is [not known](http://wiki.ffrtt.ru/index.php/FF7/Field/Field_Script#Section_1_Header) what these 2 bytes mean, but it seems like it's a [version](https://github.com/niemasd/ff7tools/blob/master/ff7/field.py#L107), and it's always `0x0502`.

### 1 byte: Number of Actors
* This is a 1-byte unsigned integer denoting the number of actors (characters)

### 1 byte: Number of Models
* This is a 1-byte unsigned integer denoting the number of models

### 2 bytes: String Table Offset
* This is a 2-byte unsigned integer denoting the offset of the string table

### 2 bytes: Number of Akao and Tutorial Blocks
* This is a 2-byte unsigned integer denoting the number of Akao or Tutorial blocks/offsets

### 2 bytes: Scale of Field
* This is a 2-byte unsigned integer denoting the scale of the field
* It is used in movement/talking calculations (9-bit fixed point?)

### 6 bytes: `<NULL>` Bytes
* Just 3 bytes of `<NULL>` (i.e., `0x0`)

### 8 bytes: Field Creator (never shown)
* This is a "left-aligned" string: strings shorter than 8 characters are right-padded with `<NULL>` (i.e., `0x0`)

### 8 bytes: Field Name (never shown)
* This is a "left-aligned" string: strings shorter than 8 characters are right-padded with `<NULL>` (i.e., `0x0`)
* This will likely be the same as the filename

### Actor Names
* For each actor (see [Number of Actor](#1-byte-number-of-actor)), there is an actor name that is **8 bytes**
    * This is a "left-aligned" string: strings shorter than 8 characters are right-padded with `<NULL>` (i.e., `0x0`)

### Akao and Tutorial Block Offsets
* For each Akao/Tutorial Block offset (see [Number of Akao and Tutorial Blocks](#2-bytes-number-of-akao-and-tutorial-blocks)), there is a **4-byte** unsigned integer representing its offset

### Actor Scripts
* For each actor (see [Number of Actor](#1-byte-number-of-actor)), there is a list of **32** actor script pointers, each a **2-byte** unsigned integer
    * Each pointer refers to the first command of the current script

## Script Code
The Script Code consists of all bytes starting from right after the Actor Scripts pointers table until just before the the [String Table Offset](#2-bytes-string-table-offset).

## String Table
### String Table Header
* The String Table starts at the [String Table Offset](#2-bytes-string-table-offset)
* The first **2 bytes** are an unsigned integer denoting the total number of strings
    * For each of these strings, there are **2 bytes** representing an unsigned integer denoting the offset of the string

### Actual Strings
* For each of the offsets in the String Table Header, read all bytes from the offset until the first `0xFF`

### Padding
For some reason, the end of the String Table is padded with `<NULL>` (i.e., `0x0`). Generally speaking, this seems to typically be the way to compute the number of `<NULL>` bytes you need after your last string and before the Akao/Tutorial Block:

```
end_of_string_table = string_table_offset + len(string_table)
if end_of_string_table % 4 != 0: # not 32-bit aligned
    number_of_pad_bytes = 4 - (end_of_string_table % 4)
```

## Akao and Tutorial Block
* The data between each of the offsets in the Akao and Tutorial Block Offsets list is an Akao or Tutorial Block
    * The last one is from the last offset until the end of Section 1

# Section 2: Camera Matrix
The Camera Matrix section defines the camera matrix. For the camera matrix, you need a vector for axis *x*, a vector for axis *y*, and a vector for axis *z*, as well as a position for the camera in world space. The vectors for the *x*, *y*, and *z* axes are defined in world space, and they have magnitude 1 in camera space. For example, the *x* axis might be defined as vector `(0.176, -0.512, 0.840)` in world space, but in camera space, it is simply `(1, 0, 0)`. [This wiki](http://wiki.ffrtt.ru/index.php/FF7/Field/Camera_Matrix) is a useful reference for the Camera Matrix section.

## 4 bytes: Section Length
* This is a 4-byte unsigned integer denoting the total length (in bytes) of this section

## Camera Matrix

#### Format of the whole Camera Matrix
| Offset | Size (bytes) |       Description        |
| :----: | :----------: | :----------------------- |
|    0   |      38      | Camera 1                 |
|   38   |      38      | Camera 2 (if applicable) |
|  ...   |     ...      | ...                      |

Each entry in this section is exactly **38 bytes**. There is no indicator of the number of entries other than just computing `section_length / 38`.

#### Format of a single entry
| Offset | Size (bytes) |            Description             |
| :----: | :----------: | :--------------------------------- |
|    0   |       6      | *x*-Axis Vector                    |
|    6   |       6      | *y*-Axis Vector                    |
|   12   |       6      | *z*-Axis Vector                    |
|   18   |       2      | *z*-Axis Vector Dimension 3 (copy) |
|   20   |      12      | Position (Camera Space)            |
|   32   |       4      | Blank                              |
|   36   |       2      | Zoom                               |

### Camera Vectors
There is a vector for each of the three axes: *x*, *y*, and *z*. Each vector has **3 dimensions**, and each value in the vector is **2 bytes** (unsigned integer), so the each of the 3 vectors is **6 bytes** total.

According to [this wiki](http://wiki.ffrtt.ru/index.php/FF7/Field/Camera_Matrix), it seems like, for each vector, you need to flip the signs of the 2nd and 3rd dimensions, and all 3 dimensions need to be divided by 4,096.

### *z*-Axis Vector Dimension 3 Duplicate
This is a duplicate of the third dimension (i.e., value) of the *z*-axis vector. I'm not sure what it's for (padding? just a sanity check?).

### Camera Space Position
There is a **4-byte** unsigned integer for each of the three axes (*x*, *y*, and *z*) representing the position of the center of the camera matrix in camera space. You can get the position of the center of the camera matrix in *world* space `(tx,ty,tz)` as follows (where `(px,py,pz)` denotes the Camera Space Position and `vx`, `vy`, `vz` denote the Axis Vectors for axes *x*, *y*, and *z*, respectively):

```python
tx = -(px*vx[1] + py*vy[1] + pz*vz[1])
ty = -(px*vx[2] + py*vy[2] + pz*vz[2])
tz = -(px*vx[3] + py*vy[3] + pz*vz[3])
```

# Section 3: Model Loader
The Model Loader contains model and animation information. [This wiki](http://wiki.ffrtt.ru/index.php/FF7/Field/Model_Loader) is a useful reference for the Model Loader section.

## 4 bytes: Section Length
* This is a 4-byte unsigned integer denoting the total length (in bytes) of this section

## Section Header
### 2 bytes: Blank
* This is always just `<NULL><NULL>` (i.e., `0x0 0x0`)

### 2 bytes: Number of Models
* This is a 2-byte unsigned integer denoting the number of models

### 2 bytes: Scale
* This is a 2-byte unsigned integer denoting the scale ([it may not be used](http://wiki.ffrtt.ru/index.php/FF7/Field/Model_Loader))

## Model Data
For each model (see Number of Models):

### 2 bytes: Size of Model Name String
* This is a 2-byte unsigned integer denoting the size of the model's name string

### Model Name
* This is a variable-length string (see Size of Model Name String) denoting the name of this model
* There do not seem to be any `<NULL>` bytes padding it: its length is exact.

### 2 bytes: Unknown Attribute
* This is a 2-byte unsigned integer denoting an attribute of this model that has [unknown use](http://wiki.ffrtt.ru/index.php/FF7/Field/Model_Loader)
* It seems to sometimes be 0 if the model is playable, 1 otherwise.

### 8 bytes: HRC Name
* This is an 8-byte string denoting this model's HRC file
* It does not seem to be padded with any `<NULL>` bytes: it seems like all HRC filenames are exactly 8 bytes

### 4 bytes: Model Scale
* This is the string representation of a number (e.g. the number 1234 is represented as the string `"1234"`)
* This is a "left-aligned" string: strings shorter than 8 characters (i.e., numbers with fewer than 4 digits) are right-padded with `<NULL>` (i.e., `0x0`)

### 2 bytes: Number of Animations
* This is a 2-byte unsigned integer denoting the number of animations for this model

### 3 bytes: Light 1 Color
* This is three 1-byte unsigned integers representing a color (RGB)

### 6 bytes: Light 1 Coordinates
* This is three 2-byte **signed** integers representing coordinates (*x*, *y*, *z*)

### 3 bytes: Light 2 Color
* This is three 1-byte unsigned integers representing a color (RGB)

### 6 bytes: Light 2 Coordinates
* This is three 2-byte **signed** integers representing coordinates (*x*, *y*, *z*)

### 3 bytes: Light 3 Color
* This is three 1-byte unsigned integers representing a color (RGB)

### 6 bytes: Light 3 Coordinates
* This is three 2-byte **signed** integers representing coordinates (*x*, *y*, *z*)

### 3 bytes: Global Light Color
* This is three 1-byte unsigned integers representing a color (RGB)

### Animations
For each animation (see Number of Animations):

#### 2 bytes: Size of Animation Name String
* This is a 2-byte unsigned integer denoting the size of the animation's name string

#### Animation Name
* This is a variable-length string (see Size of Animation Name String) denoting the name of this animation
* There do not seem to be any `<NULL>` bytes padding it: its length is exact.

#### 2 Bytes: Unknown Attribute
* This is some attribute with [unknown use](http://wiki.ffrtt.ru/index.php/FF7/Field/Model_Loader)
* It seems like the first byte varies and the second byte is always `0x0`, so perhaps it's an unsigned 2-byte integer?

# Section 4: Palette
The Palette contains color data. [This wiki](http://wiki.ffrtt.ru/index.php/FF7/Field/Palette) is a useful reference for the Palette section.

## 4 bytes: Section Length
* This is a 4-byte unsigned integer denoting the total length (in bytes) of this section

## Section Header

### 4 bytes: Section Length
* The exact same section length (not sure why it's included again in the Section 4 Header)

### 2 bytes: PalX
* This is a 2-byte unsigned integer that is always exactly 0
* It's useful for the PlayStation version, but not the PC/Switch versions

### 2 bytes: PalY
* This is a 2-byte unsigned integer that is always exactly 480
* It's useful for the PlayStation version, but not the PC/Switch versions

### 2 bytes: Number of Colors per Page
* This is a 2-byte unsigned integer denoting the number of colors on each page of the palette (always 256)

### 2 bytes: Number of Pages
* This is a 2-byte unsigned integer denoting the number of pages in this palette

## Color Data
* There are "Number of Pages" * "Number of Colors per Page" colors, each represented using **2 bytes**
* From leftmost bit to rightmost bit:
    * The first bit is a mask (alpha?)
    * The next 5 bits are an unsigned integer for Blue
    * The next 5 bits are an unsigned integer for Green
    * The next 5 bits are an unsigned integer for Red
* In other words: `MBBBBBGG GGGRRRRR` (`M` = Mask, `B` = Blue, `G` = Green, `R` = Red)

# Section 5: Walkmesh
The Walkmesh "is a mesh of polygons on which characters move, telling the engine for example how high it is, and using this the character can, for example, cross bridges with the real feeling that in the middle he is at a higher place than on the sides." [This wiki](http://wiki.ffrtt.ru/index.php/FF7/Field/Walkmesh) is a useful reference for the Walkmesh section.

## 4 bytes: Section Length
* This is a 4-byte unsigned integer denoting the total length (in bytes) of this section

## Section Header

### 4 bytes: Number of Sectors
* This is a 4-byte unsigned integer denoting the total number of sectors in this Walkmesh

## Sector Pool
"The pool consists of sectors, which are in fact triangles, each with their vertices position. For each sector there are 3 vertices. Res is always equal to v[0].z (it is just a padding value). The polygons are 'wound' clockwise, this makes determining if a point is within a triangle easier" (see [this wiki](http://wiki.ffrtt.ru/index.php/FF7/Field/Walkmesh)).  Each item in the sector pool is a triangle of 3 vertices. For each sector (see Number of Sectors):

### Sector Pool Triangle
Each triangle in the sector pool has 3 vertices. Each vertex consists of 4 **2-byte** **signed integers** denoting the vector `(x,y,z,res)` (where `res` seems to be some form of padding). In other words, each vertex of of the triangle is 4 * 2 = 8 bytes, so each triangle is 3 * 8 = 24 bytes.

## Access Pool
"The access pool is an array of access data (ID's of triangles in the Mesh) in the mesh, the ID is the triangle you should be in if you cross that edge, where `access1` is for line from vertex 0 to 1, `access2` is for line from vertex 1 to 2, and `access3` is for line from vertex 2 to 0. If the edge value is 0xFFFF, than this edge cannot be crossed (it's blocked). The access pool and sector pool have the same number of entries, thus you use the same index value for both pools of data to access the data for the same triangle. The access data merely informs one that if the PC object crosses this line the object should be in the indentified triangle. FF7 will halt running if you are not in the access specified triangle." For each sector (see Number of Sectors):

### Access Pool Vector
Each vector in the access pool consists of 3 **2-byte** **signed intgers** denoting the vector `(access1, access2, access3)`. In other words, each vector in the access pool is 8 bytes.

# Section 6: Tile Map
The Tile Map stores information about the tiles in Field Files. [This wiki](http://wiki.ffrtt.ru/index.php/FF7/Field_Module/DAT/Tile_Map) is a useful reference for the Tile Map section.

## 4 bytes: Section Length
* This is a 4-byte unsigned integer denoting the total length (in bytes) of this section

## Section Header
### Subsection Offsets
* The first **4 bytes** of this section are an unsigned integer denoting the starting offset of Subsection 2 (Layer 1 Information)
* The next **4 bytes** of this section are an unsigned integer denoting the starting offset of Subsection 3 (Texture Page Data)
* The next **4 bytes** of this section are an unsigned integer denoting the starting offset of Subsection 4 (Sprite Layer Information)
* The next **4 bytes** of this section are an unsigned integer denoting the starting offset of Subsection 5 (Layer 3 Information)
* Note that Subsection 1 (List of Data Structures) begins immediately after this header (at offset 16)

## Subsection 1: List of Data Structures
[This code](https://github.com/myst6re/makoureactor/blob/master/core/field/BackgroundTilesIO.cpp#L446) and my own code might help decode this section. Basically, it's a list of data structures that are either **2 bytes** (composed of one 2-byte unsigned int) or **6 bytes** (composed of three 2-byte unsigned ints):
* The first **2-byte** unsigned integer is a number that indicates some form of "type"
    * Type `0x7FFE` implies a sprite (use Section 3 to find information about the corresponding sprite)
    * Type `0x7FFF` implies "end of layer information data record"
* I'm not to sure how to parse this section: I relied heavily on [this code](https://github.com/myst6re/makoureactor/blob/master/core/field/BackgroundTilesIO.cpp#L446)

## Subsection 2: Layer 1 Tiles
Each entry in this section is **8 bytes** total. To find the number of entries, simply divide the length of subsection 2 (which is subsection 3 offset - subsection 2 offset) by 8. Each entry has the following items:

### 2 bytes: Destination X
* This is a 2-byte **signed** integer

### 2 bytes: Destination Y
* This is a 2-byte **signed** integer

### 1 byte: Tex Page Source X
* This is a 1-byte unsigned integer

### 1 byte: Tex Page Source Y
* This is a 1-byte unsigned integer

### 2 bytes: Tile Clut Data
* This is a 2-byte unsigned integer
* From leftmost (i.e., most-significant) bit to rightmost (i.e., least-significant) bit, it has the following information:
    * The leftmost (i.e., most-significant) **6 bits** represent ZZ1
    * The next **2 bits** represent the Clut Number
    * The rightmost (i.e., least-significant) **6 bits** represent ZZ2

## Subsection 3: Sprite TP Blends
Each entry in this section is **2 bytes** total. To find the number of entries, simply divide the length of subsection 3 (which is subsection 4 offset - subsection 3 offset) by 2. Note that, in the 2 bytes representing an entry, multiple items of information are stored in the bits. Each entry has the following items (in order from left to right, i.e., most-significant bits to least-significant bits):

### 7 bits: ZZ
* This is an unsigned integer comprised of the 7 leftmost (i.e., most-significant) bits of the entry

### 2 bits: Deph
* This is an unsigned integer comprised of the next 2 bits of the entry

### 2 bits: Blending Mode
* This is an unsigned integer comprised of the next 2 bits of the entry

### 1 bit: Page Y
* This is an unsigned integer comprised of the next 1 bit of the entry

### 4 bits: Page X
* This is an unsigned integer comprised of the 4 rightmost (i.e., least-significant) bits of the entry

## Subsection 4: Sprite Data
Each entry in this section is **14 bytes** total. To find the number of entries, simply divide the length of subsection 4 (which is subsection 5 offset - subsection 4 offset) by 14. Each entry has the following items:

### 2 bytes: Destination X
* This is a 2-byte **signed** integer

### 2 bytes: Destination Y
* This is a 2-byte **signed** integer

### 1 byte: Tex Page Source X
* This is a 1-byte unsigned integer

### 1 byte: Tex Page Source Y
* This is a 1-byte unsigned integer

### 2 bytes: Tile Clut Data
* This is a 2-byte unsigned integer
* From leftmost (i.e., most-significant) bit to rightmost (i.e., least-significant) bit, it has the following information:
    * The leftmost (i.e., most-significant) **6 bits** represent ZZ1
    * The next **2 bits** represent the Clut Number
    * The rightmost (i.e., least-significant) **6 bits** represent ZZ2

### 2 bytes: Sprite TP Blend
* This is a 2-byte unsigned integer
* See Section 6 Subsection 3 for information of how information is stored in the Sprite TP Blend

### 2 bytes: Group
* This is a 2-byte unsigned integer
* It seems like it's only the 12 rightmost (i.e., least-significant) bits, implying its value is between 0 and 4,095 (inclusive)

### 1 byte: Parameter
* This is a 1-byte unsigned integer
* It has the following information:
    * The leftmost (i.e., most-significant) **1 bits** represent the Blending
    * The rightmost (i.e., least-significant) **7 bits** represent the Parameter ID

### 1 byte: State
* This is a 1-byte unsigned integer

## Subsection 5: Additional Layer
This subsection looks similar to subsection 4, and it's used for additional layers (not all Field Files use it). Each entry in this section is **10 bytes** total. To find the number of entries, simply divide the length of subsection 5 (which is End of File offset - subsection 5 offset) by 10. Each entry has the following items:

### 2 bytes: Destination X
* This is a 2-byte **signed** integer

### 2 bytes: Destination Y
* This is a 2-byte **signed** integer

### 1 byte: Tex Page Source X
* This is a 1-byte unsigned integer

### 1 byte: Tex Page Source Y
* This is a 1-byte unsigned integer

### 2 bytes: Tile Clut Data
* This is a 2-byte unsigned integer
* From leftmost (i.e., most-significant) bit to rightmost (i.e., least-significant) bit, it has the following information:
    * The leftmost (i.e., most-significant) **6 bits** represent ZZ1
    * The next **2 bits** represent the Clut Number
    * The rightmost (i.e., least-significant) **6 bits** represent ZZ2

### 1 byte: Parameter
* This is a 1-byte unsigned integer
* It has the following information:
    * The leftmost (i.e., most-significant) **1 bits** represent the Blending
    * The rightmost (i.e., least-significant) **7 bits** represent the Parameter ID

### 1 byte: State
* This is a 1-byte unsigned integer

# Section 7: Encounter
The Encounter section contains information about encounters by referencing [battle IDs](http://wiki.ffrtt.ru/index.php/FF7/Battle/Battle_Scenes) and providing probabilities for each type of encounter required. This section always consists of two tables that hold sets of these battle configurations; these tables may be switched between using field scripting. The two encounter tables are contiguous and follow directly after the section's length description. Due to the presence of the two encounter tables, regardless of whether they are used or not, the total table length (including both) is always **48 bytes**. [This wiki](http://wiki.ffrtt.ru/index.php/FF7/Field/Encounter) is a useful reference for the Encounter section.

## 4 bytes: Section Length
* This is a 4-byte unsigned integer denoting the total length (in bytes) of this section

## Encounter Table 1
### 1 byte: Enabled
* The first byte (unsigned integer) of the table provides a switch to signify whether this table is used or not
* If set to 0, encounters will not be used, regardless of the table contents
* 1 signifies the table will be used

### 1 byte: Rate
* The second byte (unsigned integer) signifies the main encounter rate
* This ranges from `0xFF` = 255 (battles occur infrequently) to `0x01` = 1 (battles occur very frequently)
    * If this table is not enabled (see Enabled), this will be 0 (it causes division by 0)

### 20 bytes: Encounters
* Next are 10 encounter structures, are divided into 2 groups ("Standard" and "Special")
    * There are 6 "Standard" encounters and 4 "Special" encounters
* Each encounter is **2 bytes**
    * The 6 leftmost (i.e., most-significant) bits denote the probability of the encounter
        * This is an unsigned integer: the true probability is simply this integer divided by the total of all encounters in the table
    * The 10 rightmost (i.e., least-significant) bits denote the ID of the battle.

### 2 bytes: Padding
* The last **2 bytes** of the table are just padding

## Encounter Table 2
Encounter Table 2 is identical in structure to Encounter Table 1.

# Section 8: Triggers
The Triggers section contains information about triggers. [This wiki](http://wiki.ffrtt.ru/index.php/FF7/Field/Triggers) is a useful reference for the Triggers section.

## 4 bytes: Section Length
* This is a 4-byte unsigned integer denoting the total length (in bytes) of this section

## 9 bytes: Field Name
* The first **8 bytes** are a "left-aligned" string: strings shorter than 8 characters are right-padded with `<NULL>` (i.e., `0x0`)
* The 9th byte is `<NULL>` (i.e., `0x0`)

## 1 byte: Control Direction
* This is a **1-byte** integer
* It's not clear if this is signed or unsigned (but given that it's a "direction," perhaps signed?)

## 2 bytes: Camera Focus Height
* This is a **2-byte** **signed** integer
    * Height = 0 implies normal focus
    * Height > 0 implies focus above
    * Height < 0 implies focus below

## 8 bytes: Camera Range
* The first **2 bytes** designate a **signed** integer representing "left"
* The second **2 bytes** designate a **signed** integer representing "bottom"
* The third **2 bytes** designate a **signed** integer representing "right"
* The fourth **2 bytes** designate a **signed** integer representing "top"
* "Bottom" and "top" might be flipped; it's not known for sure
    * Regardless, the 1st and 2nd 2-byte chunks are negative, the 3rd and 4th are positive, and 1st == negative 3rd and 2nd == negative 4th

## 4 bytes: Unknowns Related to Background Layers 3 and 4
* The first **2 bytes** designate an integer representing some unknown about Layer 3 (maybe)
* The last **2 bytes** designate an integer representing some unknown about Layer 4 (maybe)
* It's not clear if they're signed or unsigned, but they seem to always be either 0, 1, or 256

## 4 bytes: Background Layer 3 Animation Dimensions
* The first **2 bytes** designate a **signed** integer representing the animation width
* The first **2 bytes** designate a **signed** integer representing the animation width
* These values seem to always be 1,024

## 4 bytes: Background Layer 4 Animation Dimensions
* The first **2 bytes** designate a **signed** integer representing the animation width
* The first **2 bytes** designate a **signed** integer representing the animation width
* These values seem to always be 1,024

## 24 bytes: Unknowns Related to Background Layers 3 and 4
* The first **12 bytes** seem to be for Layer 3 (maybe)
* The last **12 bytes** seem to be for Layer 4 (maybe)
* No clue what they mean, but there's lots of `<NULL>` (i.e., `0x0`)

## Gateways
There are **12** gateways, and each is a total of **24 bytes**. For each gateway:

### 6 bytes: Vertex 1 of Exit Line
* The first **2 bytes** are a **signed** integer designating the *x*-coordinate
* The next **2 bytes** are a **signed** integer designating the *z*-coordinate
* The last **2 bytes** are a **signed** integer designating the *y*-coordinate

### 6 bytes: Vertex 2 of Exit Line
* The first **2 bytes** are a **signed** integer designating the *x*-coordinate
* The next **2 bytes** are a **signed** integer designating the *z*-coordinate
* The last **2 bytes** are a **signed** integer designating the *y*-coordinate

### 6 bytes: Destination Vertex
* The first **2 bytes** are a **signed** integer designating the *x*-coordinate
* The next **2 bytes** are a **signed** integer designating the *z*-coordinate
* The last **2 bytes** are a **signed** integer designating the *y*-coordinate

### 2 bytes: Field ID
* This is a **2-byte** unsigned(?) integer designating the Field ID
* Sometimes it's `0x7FFF` (32,767), probably designating something important

### 4 bytes: Unknown
* These are **4 bytes** that are all equal in a given gateway (but they vary between gateways)

## Triggers
There are **12** triggers, and each is a total of **16 bytes**. For each trigger:

### 6 bytes: Vertex of Corner 1
* The first **2 bytes** are a **signed** integer designating the *x*-coordinate
* The next **2 bytes** are a **signed** integer designating the *z*-coordinate
* The last **2 bytes** are a **signed** integer designating the *y*-coordinate

### 6 bytes: Vertex of Corner 2
* The first **2 bytes** are a **signed** integer designating the *x*-coordinate
* The next **2 bytes** are a **signed** integer designating the *z*-coordinate
* The last **2 bytes** are a **signed** integer designating the *y*-coordinate

### 1 byte: Background Group ID (Parameter)
* This is a **1-byte** **signed** integer
* This seems to always be either 1 or -1

### 1 byte: Background Frame ID (State)
* This is a **1-byte** unsigned integer

### 1 byte: Behavior
* This is a **1-byte** unsigned integer that can have a value between 0 and 5:
    * 0 - OnTrigger - ON
    * 1 - OnTrigger - OFF
    * 2 - OnTrigger - ON, AwayFromTrigger - OFF
    * 3 - OnTrigger - OFF, AwayFromTrigger - ON
    * 4 - OnTrigger - ON, AwayFromTriggerOnPlusSide - OFF
    * 5 - OnTrigger - OFF, AwayFromTriggerOnPlusSide - ON

## 12 bytes: Shown Arrows
These are shown arrows on gateway lines, and they are not present in the Japanese version of the game. For each of the 12 gateways you can show an arrow. If shown arrow = 1, a red arrow is displayed in the middle of the corresponding gateway line.

## Arrows:
There are 12 arrows that are each **16 bytes** total, each defined with the following items:

### 4 bytes: Position X
* This is a **4-byte** **signed** integer

### 4 bytes: Position Z
* This is a **4-byte** **signed** integer

### 4 bytes: Position Y
* This is a **4-byte** **signed** integer

### 4 bytes: Type
* This is a **4-byte** unsigned integer
* 0 = disabled, 1 = red, 2 = green

# Section 9: Background
The Background section stores the actual background. [This wiki](http://wiki.ffrtt.ru/index.php/FF7/Field/Background) is a useful reference for the Background section. [This code](https://github.com/niemasd/Cosmo/blob/master/cosmobackground.pas#L65) may also help. I think [this Makou Reactor code](https://github.com/myst6re/makoureactor/blob/c0c1435f9dff5970d394b67da7af51185f0b24af/core/field/BackgroundIO.cpp#L125) will be most useful in reverse engineering it. All offsets referenced in this section do not include the Section Length.

## 4 bytes: Section Length
* This is a 4-byte unsigned integer denoting the total length (in bytes) of this section

## Important Variables
* The background width is a **2-byte** unsigned integer starting at offset 40 (i.e., `0x28`)
* The background height is a **2-byte** unsigned integer starting at offset 42 (i.e., `0x2A`)

# Summary
* **File Header**
    * 2 bytes (`<NULL>`)
    * 4 bytes (Number of Sections = 9)
    * 4 bytes (Section 1 Start Position)
    * ...
    * 4 bytes (Section 9 Start Position)
* **Section 1: Field Script**
    * 4 bytes (Section Length)
    * *Section Header*
        * 2 bytes (unknown)
        * 1 byte (Number of Actors, *n*<sub>A</sub>)
        * 1 byte (Number of Models)
        * 2 bytes (String Table Offset)
        * 2 bytes (Number of Akao/Tutorial Blocks, *n*<sub>B</sub>)
        * 2 bytes (Scale of Field)
        * 3 bytes (`<NULL>` Bytes)
        * 8 bytes (Field Creator)
        * 8 bytes (Field Name)
        * *Actor Names (n<sub>A</sub> entries)*
            * 8 bytes (Actor Name 1)
            * ...
        * *Akao/Tutorial Block Offsets (n<sub>B</sub> entries)*
            * 4 bytes (Akao/Tutorial Block Offset 1)
            * ...
        * *Actor Scripts (n<sub>A</sub> entries)*
            * *Scripts for Actor 1 (32 entries)*
                * 2 bytes (Actor 1 Script 1)
                * ...
            * ...
    * *String Table* (starts at String Table Offset)
        * 2 bytes (Number of Strings, *n*<sub>S</sub>)
        * *String Offsets (n<sub>S</sub> entries)*
            * 2 bytes (String 1 Offset)
            * ...
        * *Strings (n<sub>S</sub> entries)*
            * ? bytes (String 1) (start at String 1 offset, end at first `0xFF`)
            * ...
    * 0-3 bytes (`<NULL>` bytes)
    * *Akao/Tutorial Blocks (n<sub>B</sub> entries)
        * ? bytes (Akao/Tutorial Block 1) (start at Block Offset 1, end at Block Offset 2)
        * ...
* **Section 2: Camera Matrix**
    * 4 bytes (Section Length)
    * *Camera Matrix (n<sub>CM</sub> = (section length / 38) entries)*
        * Camera 1 *x*-Axis Vector
            * 2 bytes (*x*-Axis Vector Dimension 1)
            * 2 bytes (*x*-Axis Vector Dimension 2)
            * 2 bytes (*x*-Axis Vector Dimension 3)
        * Camera 1 *y*-Axis Vector
            * 2 bytes (*y*-Axis Vector Dimension 1)
            * 2 bytes (*y*-Axis Vector Dimension 2)
            * 2 bytes (*y*-Axis Vector Dimension 3)
        * Camera 1 *z*-Axis Vector
            * 2 bytes (*z*-Axis Vector Dimension 1)
            * 2 bytes (*z*-Axis Vector Dimension 2)
            * 2 bytes (*z*-Axis Vector Dimension 3)
        * 2 bytes (Camera 1 *z*-Axis Vector Dimension 3 Duplicate)
        * 4 bytes (Camera 1 *x*-Axis Space Position)
        * 4 bytes (Camera 1 *y*-Axis Space Position)
        * 4 bytes (Camera 1 *z*-Axis Space Position)
        * 4 bytes (Camera 1 Blank)
        * 2 bytes (Camera 1 Zoom)
* **Section 3: Model Loader**
    * 4 bytes (Section Length)
    * *Section Header*
        * 2 bytes (`<NULL>` Bytes)
        * 2 bytes (Number of Models, *n*<sub>M</sub>)
        * 2 bytes (Scale)
        * Model Data (*n*<sub>M</sub> entries)
            * 2 bytes (Size of Model 1 Name, *n*<sub>MN</sub>)
            * *n*<sub>MN</sub> bytes (Model 1 Name)
            * 2 bytes (Model 1 Unknown Attribute)
            * 8 bytes (Model 1 HRC Name)
            * 4 bytes (Model 1 Scale)
            * 2 bytes (Model 1 Number of Animations, *n*<sub>A</sub>)
            * 3 bytes (Model 1 Light 1 Color)
            * 6 bytes (Model 1 Light 1 Coordinates)
            * 3 bytes (Model 1 Light 2 Color)
            * 6 bytes (Model 1 Light 2 Coordinates)
            * 3 bytes (Model 1 Light 3 Color)
            * 6 bytes (Model 1 Light 3 Coordinates)
            * 3 bytes (Model 1 Global Light Color)
            * Model 1 Animations (*n*<sub>A</sub> entries)
                * 2 bytes (Size of Animation 1 Name, *n*<sub>AN</sub>)
                * *n*<sub>AN</sub> bytes (Animation 1 Name)
                * 2 bytes (Animation 1 Unknown Attribute)
                * ...
            * ...
* **Section 4: Palette**
    * 4 bytes (Section Length)
    * *Section Header*
        * 4 bytes (Section Length, again)
        * 2 bytes (PalX)
        * 2 bytes (PalY)
        * 2 bytes (Number of Colors per Page, *n*<sub>C</sub>)
        * 2 bytes (Number of Pages, *n*<sub>P</sub>)
        * Color Data (*n*<sub>C</sub> * *n*<sub>P</sub> entries)
            * 2 bytes (Color 1)
            * ...

* **Section 5: Walkmesh**
    * 4 bytes (Section Length)
    * *Section Header*
        * 4 bytes (Subsection 2 Offset)
        * 4 bytes (Subsection 3 Offset)
        * 4 bytes (Subsection 4 Offset)
        * 4 bytes (Subsection 5 Offset)
    * *Subsection 1*
        * TODO