> All the information here : http://pulkomandy.tk/wiki/doku.php?id=documentations:basic_internals

# Line format

* 2 bytes : pointer to next line or null for the last line ; base address seems to be `25 a4`
* 2 bytes : line number in big endian format, eg `00 14` for line number 20
* n bytes until 0 : the tokenized line.

# Simple byte tokens

|Opcode|Instruction|
|---|---|
|||
|`9d`|cls|
|||
|`ab`|print|
|||

# Double byte tokens -- ff

|Opcode|Instruction|
|---|---|
|||
|`ff a4`|screen|
|||


# Bibliography

* [GW-BASIC tokenized file](http://fileformats.archiveteam.org/wiki/GW-BASIC_tokenized_file)
* [GW-BASIC tokenised program format](http://www.chebucto.ns.ca/~af380/GW-BASIC-tokens.html)

# Reference material

## Two small programs

**screen capture of the sources**

![image](https://user-images.githubusercontent.com/5870528/188362676-b942c37b-8b0c-432d-b701-befc0e115afa.png)

**Transcript** of _banner.bas_

```bas
10 SCREEN 3,4,4
20 CLS
30 PRINT"CONNEXI5 V1.0"
40 PRINT"(C)2022 DAVID SPORN"
50 PRINT"FREE SOFTWARE - GPL V3"
```

**Transcript** of _banner2.bas_

```bas
10 SCREEN 3,4,4
20 CLS
30 PRINT"Connexi5 v1.0"
40 PRINT"(c)2022 David SPORN"
50 PRINT"Free Software - GPL v3"
```



**Hex dump of the tape image**
```
00000000  01 01 01 01 01 01 01 01  01 01 01 01 01 01 01 01  |................|
00000010  3c 5a 00 10 42 41 4e 4e  45 52 20 20 42 41 53 00  |<Z..BANNER  BAS.|
00000020  00 00 34 01 01 01 01 01  01 01 01 01 01 01 01 01  |..4.............|
00000030  01 01 01 3c 5a 01 68 ff  00 63 25 b1 00 0a ff a4  |...<Z.h..c%.....|
00000040  20 33 2c 34 2c 34 00 25  b7 00 14 9d 00 25 cc 00  | 3,4,4.%.....%..|
00000050  1e ab 22 43 4f 4e 4e 45  58 20 35 20 56 31 2e 30  |.."CONNEX 5 V1.0|
00000060  22 00 25 e7 00 28 ab 22  28 43 29 32 30 32 32 20  |".%..(."(C)2022 |
00000070  44 41 56 49 44 20 53 50  4f 52 4e 22 00 26 05 00  |DAVID SPORN".&..|
00000080  32 ab 22 46 52 45 45 20  53 4f 46 54 57 41 52 45  |2."FREE SOFTWARE|
00000090  20 2d 20 47 50 4c 20 56  33 22 00 00 00 af 01 01  | - GPL V3"......|
000000a0  01 01 01 01 01 01 01 01  01 01 01 01 01 01 3c 5a  |..............<Z|
000000b0  ff 02 00 01 01 01 01 01  01 01 01 01 01 01 01 01  |................|
000000c0  01 01 01 3c 5a 00 10 42  41 4e 4e 45 52 32 20 42  |...<Z..BANNER2 B|
000000d0  41 53 00 00 00 22 01 01  01 01 01 01 01 01 01 01  |AS..."..........|
000000e0  01 01 01 01 01 01 3c 5a  01 68 ff 00 63 25 b1 00  |......<Z.h..c%..|
000000f0  0a ff a4 20 33 2c 34 2c  34 00 25 b7 00 14 9d 00  |... 3,4,4.%.....|
00000100  25 cc 00 1e ab 22 43 6f  6e 6e 65 78 69 35 20 76  |%...."Connexi5 v|
00000110  31 2e 30 22 00 25 e7 00  28 ab 22 28 63 29 32 30  |1.0".%..(."(c)20|
00000120  32 32 20 44 61 76 69 64  20 53 50 4f 52 4e 22 00  |22 David SPORN".|
00000130  26 05 00 32 ab 22 46 72  65 65 20 53 6f 66 74 77  |&..2."Free Softw|
00000140  61 72 65 20 2d 20 47 50  4c 20 76 33 22 00 00 00  |are - GPL v3"...|
00000150  a6 01 01 01 01 01 01 01  01 01 01 01 01 01 01 01  |................|
00000160  01 3c 5a ff 02 00 00 00  00 00 00 00 00 00 00 00  |.<Z.............|
00000170  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
*
00005400
```