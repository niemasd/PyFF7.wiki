The Field Files in Final Fantasy VII are found in the `FLEVEL.LGP` file, and they are always [LZSS-compressed](LZSS-Format). You must first decompress an LZSS-compressed Field File (e.g. using [lzss_decompress.py](../blob/master/lzss_decompress.py)) before you can play with it. [This wiki](http://wiki.ffrtt.ru/index.php/FF7/Field_Module#Field_Format_.28PC.29) is a useful reference for the general structure of the Field File. It is broken down into the following 9 sections:

* [Field Script](Field-File-Section-1%3A-Field-Script)
* [Camera Matrix](Field-File-Section-2%3A-Camera-Matrix)
* [Model Loader](Field-File-Section-3%3A-Model-Loader)
* [Palette](Field-File-Section-4%3A-Palette)
* [Walkmesh](Field-File-Section-5%3A-Walkmesh)
* [Tile Map](Field-File-Section-6%3A-Tile-Map) (unused)
* [Encounter](Field-File-Section-7%3A-Encounter)
* [Triggers](File-File-Section-8%3A-Triggers)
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
This is a placeholder. Information has been moved to [Field Script](Field-File-Section-1%3A-Field-Script).

# Section 2: Camera Matrix
This is a placeholder. Information has been moved to [Camera Matrix](Field-File-Section-2%3A-Camera-Matrix).

# Section 3: Model Loader
This is a placeholder. Information has been moved to [Model Loader](Field-File-Section-3%3A-Model-Loader).

# Section 4: Palette
This is a placeholder. Information has been moved to [Palette](Field-File-Section-4%3A-Palette).

# Section 5: Walkmesh
This is a placeholder. Information has been moved to [Walkmesh](Field-File-Section-5%3A-Walkmesh).

# Section 6: Tile Map
This is a placeholder. Information has been moved to [Tile Map](Field-File-Section-6%3A-Tile-Map).

# Section 7: Encounter
This is a placeholder. Information has been moved to [Encounter](Field-File-Section-7%3A-Encounter).

# Section 8: Triggers
This is a placeholder. Information has been moved to [Triggers](File-File-Section-8%3A-Triggers).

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