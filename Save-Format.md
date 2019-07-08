The save slots in Final Fantasy VII save files have identical structure between various platforms, but the save file headers/footers and number of save slots per file differ between platforms. [Black Chocobo](http://www.blackchocobo.com) is an excellent resource for learning more about Final Fantasy VII save files.

# Section 1: File Header
The save file begins with a file header. The format of this header differs between the game platforms (see [Version/Format Differences](#versionformat-differences)).

# Version/Format Differences
| Format      | File (bytes) | Header (bytes) | Slots | Slot Header (bytes) | Slot Footer (bytes) |
| :---------: | -----------: | -------------: | :---: | ------------------: | ------------------: |
| DEX         |      134,976 |         12,096 |    15 |                 512 |               3,340 |
| Mem Card    |      131,072 |          8,192 |    15 |                 512 |               3,340 |
| PC Version  |       65,109 |              9 |    15 |                   0 |                   0 |
| PSP Version |      131,200 |          8,320 |    15 |                 512 |               3,340 |
| PSV Version |        8,324 |            132 |     1 |                 512 |               3,340 |
| PSX Version |        8,192 |              0 |     1 |                 512 |               3,340 |
| VGM Version |      131,136 |          8,256 |    15 |                 512 |               3,340 |

# Summary
* **File Header**