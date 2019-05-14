The Background section stores the actual background. [This wiki](http://wiki.ffrtt.ru/index.php/FF7/Field/Background) is a useful reference for the Background section. [This code](https://github.com/niemasd/Cosmo/blob/master/cosmobackground.pas#L65) may also help. I think [this Makou Reactor code](https://github.com/myst6re/makoureactor/blob/c0c1435f9dff5970d394b67da7af51185f0b24af/core/field/BackgroundIO.cpp#L125) will be most useful in reverse engineering it. All offsets referenced in this section do not include the Section Length. This section is not complete and will be updated soon.

## 4 bytes: Section Length
* This is a 4-byte unsigned integer denoting the total length (in bytes) of this section

## Important Variables
* The background width is a **2-byte** unsigned integer starting at offset 40 (i.e., `0x28`)
* The background height is a **2-byte** unsigned integer starting at offset 42 (i.e., `0x2A`)