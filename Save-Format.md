The save slots in Final Fantasy VII save files have identical structure between various platforms, but the save file headers/footers and number of save slots per file differ between platforms. [Black Chocobo](blackchocobo.com) is an excellent resource for learning more about Final Fantasy VII save files.

# Section 1: File Header
The save file begins with a file header. The format of this header differs between the game platforms.

# Version/Format Differences
| Format      | File (bytes) | Header (bytes) | Slots |
| :---------: | -----------: | -------------: | :---: |
| DEX         |      134,976 |         12,096 |    15 |
| Mem Card    |      131,072 |          8,192 |    15 |
| PC Version  |       65,109 |              9 |    15 |
| PSP Version |      131,200 |          8,320 |    15 |
| PSV Version |        8,324 |            132 |     1 |
| PSX Version |        8,192 |              0 |     1 |
| VGM Version |      131,136 |          8,256 |    15 | 

# Summary
* **File Header**