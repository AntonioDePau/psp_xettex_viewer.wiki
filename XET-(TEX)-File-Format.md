# Header structure

(Example from TITLE.XET)
![xet_header](https://user-images.githubusercontent.com/23122727/93706134-392a8c80-fb1b-11ea-8964-883d46bf9237.png)

|  Offset       |  Byte length  | Example value | Converted value        |  Information  |
| :------------ | :-----------: | :-----------: | ---------------------- | ------------- |
| 0x00          | 4             | 5845 542E     | .TEX                   | File format   |
| 0x04          | 4             | 0100 0000     | 1                      | File version  |
| 0x08          | 2             | 0500          | 5                      | File count    |
| 0x0A          | 2             | 0500          | 5                      | File count bis|
| 0x0C          | 4             | 0000 0000     | 0                      | Unknown value or padding |
| 0x10          | 4             | 8054 0700     | 480384                 | Offset to list of files (and their bpp, file number and data offset) |
| 0x14          | 4             | 7055 0700     | 480624                 | Offset to files' info (bpp and palettes' offsets) |
| 0x18          | 4             | A055 0700     | 480672                 | Offset to files' names |

The rest is padding up to and including 0x2F

# File list structure
(Example from TITLE.XET)
![filelist_format](https://user-images.githubusercontent.com/23122727/93706477-72b0c700-fb1e-11ea-83e9-fe3de740aa8c.png)

|  Offset       |  Byte length  | Example value | Converted value        |  Information  |
| :------------ | :-----------: | :-----------: | ---------------------- | ------------- |
| 0x075480      | 4             | 0500 0000     | 5                      | BPP (5 => 8bpp, 4 => 4bpp)   |
| 0x075484      | 4             | 0000 0000     | 0                      | File number (starting at 0)  |
| 0x075488      | 4             | 0000 0000     | 0                      | Unknown value    |
| 0x07548C      | 4             | 3004 0200     | 132144                 | File info offset |

The next file is at 0x075490 and so on.

The file list is followed by a padding that seems to be: File list length + (16 null bytes * 2 * File count)