[This wiki](http://wiki.xentax.com/index.php/Playstation_TMD) and [this code](https://github.com/rickomax/psxprev/blob/master/Classes/TMDParser.cs) might be a useful reference. Maybe [this code](https://github.com/taedixon/tmd2obj/tree/master/src) too. Actually, [the file linked here](http://www.psxdev.net/forum/viewtopic.php?t=146) is the most helpful.

# Section 1: File Header
A TMD file's header gives general information about the TMD file. It is **12 bytes** in size.

## 4 bytes: Version
* This is an unsigned integer and seems to always equal 65 in Final Fantasy VII

## 4 bytes: Flags
* This is an unsigned integer indicating if addresses are explicit (1) or relative (0)
* This seems to always equal 0 in Final Fantasy VII

## 4 bytes: Number of Objects
* This is an unsigned integer denoting the number of objects in this TMD file
* It seems to always be at most 5,000

# Section 2: Object List
A TMD file's object list stores information about the objects contained within the TMD. Each object has the following structure and is **24 bytes** in size:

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

## 4 bytes: Scale
* This is a signed(?) integer indicating the scale of this object
* It seems to always be 0 in Final Fantasy VII

# TODO