# Database format

language: **EN** [RU](Format.RU)

|Size|Caption|
|---|---|
|3|A control word that confirms the authenticity of the file. It is always equal to DIT|
|1|Unpack format for header size reading|
|1 or 4|Header size (L)|
|1|Iptool format version|
|1|Registers count (RC)|
|4|Size of main database unpack format (F)|
|F|Main database unpack format|
|4|Size of registers unpack formats (RF)|
|RF*(RC+1)|Registers unpack formats|
|1024|Index of first octets|
|?|Database of intervals|
|?|Database of Register 1|
|?|Database of Register 2|
|...|...|
|?|Database of Register RC|
|4|Unixstamp of database creation time|
|128|Author|
|?|Database license|
