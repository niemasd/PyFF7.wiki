The Lookup Table information needs to be updated with what I found in [this thread](http://forums.qhimm.com/index.php?topic=8641.0) and [this script](https://github.com/Vgr255/LGP/blob/master/lgp.py). [This package](http://sithlord48.github.io/ff7tk/annotated.html) ([source](http://www.blackchocobo.com/ff7tk/_lgp_8cpp_source.html)) may be helpful too.

# Section 1: File Header
## 12 bytes: File Creator
* This is a "right-aligned" string: strings shorter than 12 characters are left-padded with `<NULL>` (i.e., `0x0`)
* In FF7, it's always `<NULL><NULL>SQUARESOFT`
* In some mods, it's `FICEDULA-LGP` to indicate that the file is an "patch" (i.e., not a complete archive)

## 4 bytes: Number of Files
* This is a 4-byte integer denoting the number of files in the archive

# Section 2: Table of Contents
There is one entry for each file in the archive (see [Number of Files](#4-bytes-number-of-files)). Each entry is **27 bytes** and contains the following sections:

## 20 bytes: Filename
* This is a "left-aligned" string: strings shorter than 20 characters are right-padded with `<NULL>` (i.e., `0x0`)

## 4 bytes: Data Start Position
* This is a 4-byte integer denoting the position in this LGP archive where the data for this file starts

## 1 byte: Check Code
* It's unclear what this is, but it seems to be some form of a "check code" (e.g. file attribute?)
* It normally seems to be 14, but it varies

## 2 bytes: Conflict Table Index
* This is a 2-byte short indicating the (1-based) index in the Conflict Table that corresponds to this filename
    * If this filename is unique, the Conflict Table Index is 0, and it doesn't show up in the Conflict Table

# Section 3: Lookup Table
The Lookup Table is always **3,600 bytes**. It is a hash table with 900 entries, where each entry is composed of two 2-byte items (ToC index followed by file count). Every filename can be hashed to a Lookup Table index using just its first two characters. For the *i*-th slot of the Lookup Table, the first 2-byte integer denotes the earliest ToC index of all files hashing to slot *i*, and the second 2-byte integer denotes the total number of files hashing to slot *i*.

Given a filename `name`, the corresponding (0-based) Lookup Table index is computed as follows (note that this is not correct for files with a period in the first 2 characters; need to figure it out):

```
MAX_LOOKUP_HASH = 30

hash(c):
    v = lower(c) # convert v to lower-case
    if '0' <= v <= '9':
        v += ('a' - '0')
    if v == '_':
        v = 'k'
    else if v == '-':
        v = 'l'
    return ASCII value of v - 'a'

index(filename):
    hash(filename[0]) * MAX_LOOKUP_HASH + hash(filename[1]) + 1
```

Below are some notes I took to help me figure out how to interpret it.

```python3
# Conflicts explained, courtesy of Aali:
# the last 2 bytes of each ToC entry state the amount of conflicts
# for each of those there are 2 other bytes that tell you
# how many subdirectories there are for each conflict;
# and THEN, we need to read a 128-byte string (the name of the subdirectory)
# then there are two bytes that tell us the ToC index it corresponds to
```

Perhaps it's the [HashTable](https://github.com/niemasd/FF7-Switch-Modding/blob/master/tools/ulgp/src/ff7/lgp.cpp#L84) object in ulgp? I will try to learn more and reimplement.

```c++
struct HashVal // HashVal is 2 (index) + 2 (count) = 4 bytes
{
  uint16_t index; // uint16_t is 2 bytes
  uint16_t count; // uint16_t is 2 bytes
};


constexpr size_t const hashChars = 30; // hashChars (size_t) is 8(?) bytes, it's constant at value 30


using HashTable = std::array<HashVal, hashChars * hashChars>; // HashTable is an array containing hashChars (30) * hashChars (30) = 900 HashVal objects, so total size is 900 * 4 = 3600 bytes

// Archive is a std::unordered_map<std::string, File_p, Hasher>
//    * One key per 
// Hasher is a std::size_t(&)(std::string const&)
// File_p is a std::unique_ptr<File>
auto make_meta(Archive const& archive)
{
  uint16_t index{};
  Toc toc;
  HashTable table{};
  Paths paths;
  for (Archive::size_type i = 0; i < archive.bucket_count(); ++i) { // bucket_count() is # of slots in hash map
    std::unordered_map<string_view, std::vector<Path>> bucket_paths;
    if (archive.bucket_size(i))
      table[i].index = index + 1;
    for (auto it = archive.begin(i); it != archive.end(i); ++it, ++index) {
      ++table[i].count;
      auto path = split_path(it->first);
      toc.emplace_back(path.second);
      bucket_paths[path.second].emplace_back(path.first, index);
    }
    for (auto& path : bucket_paths)
      if (path.second.size() > 1) {
        for (auto const& p : path.second)
          toc[p.index].path = static_cast<uint16_t>(paths.size() + 1);
        paths.push_back(std::move(path.second));
      }
  }
  return std::make_tuple(toc, table, paths);
}
```

# Section 4: Conflict Table
The first **2 bytes** are an integer designating the number of conflicts (i.e., the number of entries in the Conflict Table). Each entry starts with a **2 byte** integer designating the number locations this entry corresponds to (i.e., how many files have this exact filename, but in different folders). For each of these locations, we have **128 bytes** designating the full path to the corresponding folder as a "left-aligned" string (right-padded with `<NULL>`, i.e., `0x0`), followed by a **2 byte** integer designating the corresponding 0-based index in the Table of Contents.

# Section 5: File Data
There is one entry for each file in the archive (see [Number of Files](#4-bytes-number-of-files)). Note that there can be dummy space between the entries, so it is safer to go directly off the positions listed in the Table of Contents instead of iteratively going byte-by-byte. Each entry is **24+*n* bytes** and contains the following sections:

## 20 bytes: Filename
* This is a "left-aligned" string: strings shorter than 20 characters are right-padded with `<NULL>` (i.e., `0x0`)

## 4 bytes: File Length
* This is a 4-byte integer denoting the length of this file

## *n* bytes: File Data
* This is the actual data of this file, and its length is specified in the previous section of the entry ([File Length](#4-bytes-file-length))

# Section 6: Terminator
The terminator is the remaining content following the end of the last data entry. It's a string that is terminated by `EOF` (as opposed to `NULL`). For all official LGP archives, it's `FINAL FANTASY7`.

# Summary
* **File Header**
    * 12 bytes (File Creator)
        * Default: `<NULL><NULL>SQUARESOFT`
    * 4 bytes (Number of Files, *n*<sub>F</sub>)
* **Table of Contents** (*n*<sub>F</sub> entries)
    * *File 1*
        * 20 bytes (Filename)
        * 4 bytes (Data Start Position, 0-based)
        * 1 byte (Check Code?)
        * 2 bytes (Conflict Table Index)
    * ...
    * *File n<sub>F</sub>*
        * ...
* **Lookup Table** (900 entries)
    * *Entry 1*
        * 2 bytes (Index)
        * 2 bytes (Count)
    * ...
    * *Entry 900*
        * ...
* **Conflict Table** (*n*<sub>C</sub> entries)
    * 2 bytes (Number of Conflicts, *n*<sub>C</sub>)
        * Nothing else in Conflict Table if *n*<sub>C</sub> = 0
    * *Conflict 1*
        * 2 bytes (Number of Locations, *n*<sub>L</sub>)
        * *Location 1*
            * 128 bytes (Full Path to Folder)
            * 2 bytes (Table of Contents Index)
        * ...
        * *Location n<sub>L</sub>*
            * ...
    * ...
    * *Conflict n<sub>C</sub>*
        * ...
* **File Data** (*n*<sub>F</sub> entries)
    * *File 1*
        * 20 bytes (Filename)
        * 4 bytes (File Size, *s*)
        * *s* bytes (File Data)
* **File Terminator**
    * Remaining bytes until `EOF`
    * Default: `FINAL FANTASY7`