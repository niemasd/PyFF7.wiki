TODO Fill this in (refer to [this wiki](http://wiki.ffrtt.ru/index.php/FF7/LZSS_format) for info). Most implementations seem to stem from [this code](https://oku.edu.mie-u.ac.jp/~okumura/compression/lzss.c). [This code](https://github.com/cebix/ff7tools/blob/master/ff7/lzss.py) might be helpful too.

[Lempel–Ziv–Storer–Szymanski (LZSS)](https://en.wikipedia.org/wiki/Lempel%E2%80%93Ziv%E2%80%93Storer%E2%80%93Szymanski) is a lossless data compression algorithm used to compress many files in Final Fantasy VII. Some LZSS-compressed files in Final Fantasy VII do not have a file extension, and some have the extension `.lzs` (likely to have exactly 3 characters in the extension), but note that LZSS compression is *not* the same as [LZS compression](https://en.wikipedia.org/wiki/Lempel%E2%80%93Ziv%E2%80%93Stac).

# Section 1: File Header (4 bytes)
An LZSS-compressed file's header is only **4 bytes**, and it is a 4-byte unsigned integer denoting the original decompressed size of the compressed file.

# Section 2: Compressed Data
The rest of the LZSS-compressed file is the actual compressed data split into blocks.

## LZSS Compression Blocks
Each block in the LZSS-compressed file is *9 bytes*: one Control Byte and 8 Data Bytes.

### Control Byte
The Control Byte indicates how much of the block is uncompressed ("literal data") and how much is compressed ("references"): 0 = "reference" and 1 = "literal". You read the bits of the Control Byte LSB-first (LSB = Least Significant Bit, i.e., right-to-left). For example, a Control Byte of 11100000 indicates that the first 6 bytes of the block are "references" (11**000000**) and the last 2 bytes of the block are "literal data" (**11**00000).

### Literal Data
"Literal data" just uncompressed bytes. Simply output each byte of "literal data" as-is.

### References
Each reference consists of **2 bytes** in the format `OOOOOOOO OOOOLLLL`: the first 12 bits represent the Offset (where to find the data in existing decompressed data), and the last 4 bits represent the Length.

#### Length
The length consists of the 4 least significant (i.e., rightmost) bits of the second byte of the reference + 3. For example, if the 4 bits of the length were `0000`, this would represent a length of 0 + 3 = 3, and if the 4 bits of the length were `1111`, this would represent a length of 15 + 3 = 18. Thus, the length must be in the range [3,18]. This is because, if the length were less than 3, it would be more efficient to just output as uncompressed data.

#### Offset
The first byte of the reference is the 8 least significant (i.e., rightmost) bits of the offset. The 4 most significant (i.e., leftmost) bits of the second byte of the reference contain the 4 most significant (i.e., leftmost) bits of the offset.

# Summary
* **File Header**
    * 4 bytes (Decompressed Filesize)
* **Actual Compressed Data**
    * All remaining bytes (Compressed Data)