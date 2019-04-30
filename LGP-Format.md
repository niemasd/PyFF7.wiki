An [LGP](http://wiki.ffrtt.ru/index.php/FF7/LGP_format) file is split into four sections:
1. File Header
2. CRC Code
3. Actual Data
4. File Terminator

# File Header
The file header contains two parts: (1) a fixed-size header, followed by (2) the table of contents.

## Header
### 12 bytes: File Creator
* This is a "right-aligned" string: strings shorter than 12 characters are left-padded with `<NULL>` (i.e., `0x0`)
* In FF7, it's always `<NULL><NULL>SQUARESOFT`
* In some mods, it's `FICEDULA-LGP` to indicate that the file is an "patch" (i.e., not a complete archive)

### 4 bytes: Number of Files
* This is a 4-byte integer denoting the number of files in the archive

## Table of Contents
There is one Table of Contents entry for each file in the archive (see 