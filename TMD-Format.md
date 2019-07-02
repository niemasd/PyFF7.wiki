The TMD format contains 3D modeling data which is compatible with the PlayStation expanded graphics
library (libgs). The data in a TMD file is a set of graphics primitives⁠—polygons, lines, etc.⁠—that make up a 3D object. A single TMD file can contain data for one or more 3D objects.

[This wiki](http://wiki.xentax.com/index.php/Playstation_TMD) and [this code](https://github.com/rickomax/psxprev/blob/master/Classes/TMDParser.cs) might be a useful reference. Maybe [this code](https://github.com/taedixon/tmd2obj/tree/master/src) too. Actually, [the file linked here](http://www.psxdev.net/forum/viewtopic.php?t=146) is the most helpful.

# Section 1: File Header
A TMD file's header gives general information about the TMD file. It is **12 bytes** in size.

## 4 bytes: Version
* This is an unsigned integer and seems to always equal 65 (i.e., `0x41`) in Final Fantasy VII

## 4 bytes: Flags
* This is an unsigned integer indicating if addresses are explicit (1) or relative to the start (0)
* This seems to always equal 0 in Final Fantasy VII

## 4 bytes: Number of Objects
* This is an unsigned integer denoting the number of objects in this TMD file
* It seems to always be at most 5,000

# Section 2: Object Table
A TMD file's object table stores information about the objects contained within the TMD. Each object has the following structure and is **28 bytes** in size:

## 4 bytes: Vertex List Start Offset
* This is an unsigned integer indicating the start offset of the vertex list for this object

## 4 bytes: Vertex List Length
* This is an unsigned integer indicating the number of vertices in the vertex list for this object

## 4 bytes: Normal List Start Offset
* This is an unsigned integer indicating the start offset of the normal list for this object

## 4 bytes: Normal List Length
* This is an unsigned integer indicating the number of normals in the normal list for this object

## 4 bytes: Primitive List Start Offset
* This is an unsigned integer indicating the start offset of the primitive list for this object

## 4 bytes: Primitive List Length
* This is an unsigned integer indicating the number of primitives in the primitive list for this object

## 4 bytes: Scaling Factor
* This is a signed integer, and 2 raised to its value is the scale value
    * If this is 0, the scaling value is 2<sup>0</sup> = 1
    * If this is 2, the scaling value is 2<sup>2</sup> = 4
    * If this is -1, the scaling value is 2<sup>-1</sup> = 0.5
* It seems to always be 0 in Final Fantasy VII

# Section 3: Primitive Data
TODO

# Section 4: Vertex Data
Each vertex has the following structure and is **8 bytes** in size:

## 2 bytes: X Coordinate
* This is a signed integer denoting the X coordinate of this vertex

## 2 bytes: Y Coordinate
* This is a signed integer denoting the Y coordinate of this vertex

## 2 bytes: Z Coordinate
* This is a signed integer denoting the Z coordinate of this vertex

## 2 bytes: Padding
* This is unused padding

# Section 5: Normal Data
Each normal has the following structure and is **8 bytes** in size:

## 2 bytes: X Coordinate
* This is a signed integer denoting the X coordinate of this normal

## 2 bytes: Y Coordinate
* This is a signed integer denoting the Y coordinate of this normal

## 2 bytes: Z Coordinate
* This is a signed integer denoting the Z coordinate of this normal

## 2 bytes: Padding
* This is unused padding

# Summary
* **File Header**
    * 4 bytes (Version)
    * 4 bytes (Flags)
    * 4 bytes (Number of Objects, *n*<sub>O</sub>)
* **Object Table** (*n*<sub>O</sub> entries)
    * *Object 1*
        * 4 bytes (Vertex List Start)
        * 4 bytes (Vertex List Length, *n*<sub>V</sub>)
        * 4 bytes (Normal List Start)
        * 4 bytes (Normal List Length, *n*<sub>N</sub>)
        * 4 bytes (Primitive List Start)
        * 4 bytes (Primitive List Length, *n*<sub>P</sub>)
        * 4 bytes (Scaling Factor)
    * ...
    * *Object n<sub>O</sub>*
        * ...
* **Primitive Data**
    * *Primitive 1*
        * TODO
    * ...
* **Vertex Data**
    * *Vertex 1*
        * 2 bytes (X Coordinate)
        * 2 bytes (Y Coordinate)
        * 2 bytes (Z Coordinate)
        * 2 bytes (Padding)
    * ...
* **Normal Data**
    * *Normal 1*
        * 2 bytes (X Coordinate)
        * 2 bytes (Y Coordinate)
        * 2 bytes (Z Coordinate)
        * 2 bytes (Padding)
    * ...