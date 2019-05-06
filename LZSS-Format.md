TODO Fill this in (refer to [this wiki](http://wiki.ffrtt.ru/index.php/FF7/LZSS_format) for info). Most implementations seem to stem from [this code](https://oku.edu.mie-u.ac.jp/~okumura/compression/lzss.c). [This code](https://github.com/cebix/ff7tools/blob/master/ff7/lzss.py) might be helpful too.

[Lempel–Ziv–Storer–Szymanski (LZSS)](https://en.wikipedia.org/wiki/Lempel%E2%80%93Ziv%E2%80%93Storer%E2%80%93Szymanski) is a lossless data compression algorithm used to compress many files in Final Fantasy VII. Some LZSS-compressed files in Final Fantasy VII do not have a file extension, and some have the extension `.lzs` (likely to have exactly 3 characters in the extension), but note that LZSS compression is *not* the same as [LZS compression](https://en.wikipedia.org/wiki/Lempel%E2%80%93Ziv%E2%80%93Stac).

# Section 1: File Header (4 bytes)
An LZSS-compressed file's header is only **4 bytes**, and it is a 4-byte unsigned integer denoting the original decompressed size of the compressed file.

# Section 2: Compressed Data
The rest of the LZSS-compressed file is the actual compressed data. TODO ADD INFO ABOUT HOW TO PARSE

# Summary
* **File Header**
    * 4 bytes (Decompressed Filesize)
* **Actual Compressed Data**
    * All remaining bytes (Compressed Data)