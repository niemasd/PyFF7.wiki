The save slots in Final Fantasy VII save files have identical structure between various platforms, but the save file headers/footers and number of save slots per file differ between platforms. [Black Chocobo](http://www.blackchocobo.com) is an excellent resource for learning more about Final Fantasy VII save files.

# Section 1: File Header
The save file begins with a file header. The format of this header differs between the game platforms (see [Version/Format Differences](#versionformat-differences)).

# Section 2: Save Slot(s)
After the header, the save file contains the save slot(s). Note that the PlayStation and PlayStation Vita formats only have a single save slot, whereas all others explored in this write-up have 15.

## Save Slot Header
With the exception of the PC version of Final Fantasy VII, all save slots start with a **512 byte** header, the contents of which I don't know. The PC version has no save slot headers.

## Save Slot Data
All versions of Final Fantasy VII store the core save slot data in the same format, and it is always exactly **4,340 bytes** in size. All of the following offsets are given such that `0x00` denotes the start of the Save Slot Data.

## Save Slot Footer
With the exception of the PC version of Final Fantasy VII, all save slots end with a **3,340 byte** footer, the contents of which I don't know. The PC version has no save slot footers.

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
* **Save Slot(s)**
    * *Save Slot 1*
        * 0 or 512 bytes (Save Slot Header)
        * 4,340 bytes (Save Slot Data)
            * TODO
        * 0 or 3,340 bytes (Save Slot Footer)
    * ...