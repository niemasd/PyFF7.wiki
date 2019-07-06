The **H**ie**r**ar**c**hy (HRC) format is a plain-text format that stores information about the skeleton of a Final Fantasy VII field character model (i.e., the ones found in `char.lgp`).

# Header Block
HRC files begin with a header block that provide general information about the file. The header seems to be able to be variable length, but it seems to be exactly 3 lines in every Final Fantasy VII HRC file.

## Length of Header Block
The first line of the header block (and thus of the HRC file) designates the number of attributes in the header block. It is of the following format (where `N` denotes the number of attributes):

```
:HEADER_BLOCK N
```

For example, an HRC file with 2 attributes (such as seemingly all HRC files in Final Fantasy VII) would have the following:

```
:HEADER_BLOCK 2
```

## Header Attributes
Recall that the header block length specified the number of header attributes (seemingly always 2 in Final Fantasy VII). For each of these, we have a line in the following format:

```
:KEY VALUE
```

In Final Fantasy VII, the attributes are typically the following:

```
:SKELETON NAME
:BONES N
```
* `NAME` is the name of this skeleton
* `N` is the number of bones in this skeleton