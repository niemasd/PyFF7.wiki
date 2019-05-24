TIM is a standard image file format for the Sony PlayStation. The file structure closely mimics the way textures are managed in the frame buffer by the GPU. TIM files are little endian-based. Much of the information from this section was pulled from [this wiki](http://wiki.ffrtt.ru/index.php/PSX/TIM_format). [This code](https://github.com/myst6re/vincent-tim/blob/master/TimFile.cpp#L33) and [this code](https://github.com/cebix/ff7tools/blob/master/tim2png) might also help me decode it.

A TIM file is made up of three conceptual blocks: the **file header**, the **color lookup table (CLUT)**, and the **image data**. The CLUT block and the image data block have the same basic layout and are also treated the same way when loading a TIM file into the PlayStation frame buffer. Also, the CLUT block is optional and technically does not need to be present, even when the image data consists of color indices. Such image data is assumed to refer to some color lookup table, but not necessarily one stored in the same TIM file. In almost all cases, however, the CLUT is included in the same TIM file as the image data using it and can thus be assumed to be applicable.

# Section 1: File Header
A TIM file's header gives general information about the TIM file.

## 4 bytes: Tag
* This is exactly `0x10 0x00 0x00 0x00` for all valid TIM files

## 2 bytes: Bits Per Pixel (BPP) Flags
* Each BPP flag is 2 bits, so this chunk has (2 bytes * 8 bits/byte)/(2 bits) = **8 BPP flags**
* Each BPP flag denotes the bit depth of the image data, according to the following values:
    * 00 = 4-bit (color indices)
    * 01 = 8-bit (color indices)
    * 10 = 16-bit (actual colors)
    * 11 = 24-bit (actual colors)

# Summary
* **File Header**
    * 1 byte (Tag)
        * Always `0x10`
    * 1 byte (Version)
        * Seemingly always 0