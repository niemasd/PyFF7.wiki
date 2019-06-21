[This wiki](http://wiki.xentax.com/index.php/Playstation_TMD) and [this code](https://github.com/rickomax/psxprev/blob/master/Classes/TMDParser.cs) might be a useful reference.

# Section 1: File Header
A TMD file's header gives general information about the TMD file.

## 4 bytes: Version
* This is an unsigned integer and seems to always equal 65 in Final Fantasy VII

## 4 bytes: Flags
* This is an unsigned integer indicating if addresses are explicit or relative
* This seems to always equal 0 in Final Fantasy VII

## 4 bytes: Number of Objects
* This is an unsigned integer denoting the number of objects in this TMD file
* It seems to always be at most 5,000