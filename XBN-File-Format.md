**XBN** files are UI Layout specifications. They are un-used by FF4, however the format is identical to the PC port of Final Fantasy 3.

The file is divided into 3 different segments
- File Header (16 bytes)
- Section Data (20 byte blocks)
- Strings

## File Header

The file header is 16 bytes long

| Offset 	| Length 	| Name                               	| Value    	|
|--------	|--------	|------------------------------------	|---------	|
| 0      	| 4      	| Magic ("XBN ")			| `58 42 4E 20`	|
| 4      	| 4      	| Unknown (Always the same)          	| `00 00 01 00` |
| 8      	| 4     	| Section Count                       	| `XX XX XX XX`*|
| 12      	| 4     	| Padding                       	| `00 00 00 00` |

\* Big Endian

## Section Data

Section data consists of 20 bytes repeated by the number of sections specified in the header.

| Offset 	| Length 	| Name                               		| Value    	|
|--------	|--------	|------------------------------------		|---------	|
| 0      	| 4      	| Key  (Offset relative to string section)	| `XX XX XX XX` |
| 4      	| 4      	| Type (00, 01, or 02)          		| `XX 00 00 00`*|
| 8      	| 4     	| Value                       			| `XX XX XX XX` |
| 12      	| 4     	| Child count                       		| `XX XX XX XX`*|
| 16      	| 4     	| Descendant count (children of children, etc)	| `XX XX XX XX`*|

| Type		| Value  Format	|
|--------	|--------	|
| 00 00 00 00 	| null (0x00) 	|
| 01 00 00 00 	| String offset	|
| 02 00 00 00 	| Int * 	|

\* Big Endian

## Strings

Standard C-style ASCII strings (_`\0` terminated_).
If the length is not a multiple of 2, it will be padded with an extra `0x00`.