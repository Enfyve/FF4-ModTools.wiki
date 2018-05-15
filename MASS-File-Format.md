**MASS** Files are archives that store multiple like-files as a single unit. They do not use any compression, but the individual files usually are compressed. Dcimals are stored in big-endian format

Normally the extension for MASS files is `.dat`

## File Signature

The file signature is consists of a 4 byte magic: `SSAM` as well as a 4 byte file count. 

The file count determines the size of the header. Each file definition is 40 bytes in length

## File Header

The file header consists of 40 byte blocks repeated 'file count' amount of times.

| offset 	| Length 	| Name                               	| Type    	|
|--------	|--------	|------------------------------------	|---------	|
| 0      	| 4      	| Offset (Relative to End of Header) 	| Decimal 	|
| 4      	| 4      	| File Length                        	| Decimal 	|
| 8      	| 32     	| Filename                           	| ASCII   	|

The file name spans a constant 32 bytes. If it is shorter, the remaining bytes are filled with 0x00.

If the file name is longer than 32 bytes it simply gets truncated.

**EX:** `extra_long_filename.with.extensions` becomes `extra_long_filename.with.extensi`

## File Data

The file data generally immediately follows the end of the file data with no padding.

It can be found at the offset **8 + file_count * 40 + relative_offset**