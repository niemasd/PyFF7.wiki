TODO TALK ABOUT FF7 [FIELD FILES](http://wiki.ffrtt.ru/index.php/FF7/Field_Module#Field_Format_.28PC.29)

The Field Files in Final Fantasy VII are found in the `FLEVEL.LGP` file, and they are always [LZSS-compressed](LZSS-Format). You must first decompress an LZSS-compressed Field File (e.g. using [lzss_decompress.py](../blob/master/lzss_decompress.py)) before you can play with it.

# Section 1: File Header
A Field File's File Header is essentially just a table storing information about where the other sections are located in the file.

## 2 bytes: `<NULL>` Bytes
The first **2 bytes** of the File Header are just `<NULL>` (i.e., `0x0`).

## 4 bytes: Number of Sections
The next **4 bytes** of the File Header list the number of sections in the file. It should be **9**.

# Summary
* **File Header**
    * 2 bytes (`<NULL>`)