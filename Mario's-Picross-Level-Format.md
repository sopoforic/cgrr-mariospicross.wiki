# ROM Layout #

The Game Boy ROM for Mario's Picross is 256KB. The puzzle data begins at offset
0x92b0 and ends at offset 0xb2d0. Each puzzle takes 32 bytes, for a total of 257
puzzles in 8224 bytes.

The first puzzle is the tutorial puzzle. Modifying this will break the tutorial.

# Puzzle Format #

## Overall Format ##

The format of each puzzle is:

|  data  | length  |
|--------|---------|
| row 1  | 2 bytes |
| row 2  | 2 bytes |
| row 3  | 2 bytes |
| row 4  | 2 bytes |
| row 5  | 2 bytes |
| row 6  | 2 bytes |
| row 7  | 2 bytes |
| row 8  | 2 bytes |
| row 9  | 2 bytes |
| row 10 | 2 bytes |
| row 11 | 2 bytes |
| row 12 | 2 bytes |
| row 13 | 2 bytes |
| row 14 | 2 bytes |
| row 15 | 2 bytes |
| width  | 1 byte  |
| height | 1 byte  |

No matter the puzzle size, each row is 2 bytes long, and each puzzle contains 15
rows. If the size is specified as smaller than 15x15, then only the first
`width` bytes of each row and only the first `height` rows will be used.

Valid values for `width` and `height` are 1-15. Numbers outside this range will
cause the game to malfunction.

If some squares are marked outside the range specified by `width` and `height`,
then the game will include them in the clues, and require them for the puzzle to
be solved, but the player will not be able to move the pointer to them, so the
puzzle will be unsolvable.

Nonsquare puzzles are valid. The displayed grid will still be either 5x5, 10x10,
or 15x15, but the unusued rows will not have clues listed, and the player will
not be able to move the pointer outside the area set by `width` and `height`.

## Row Format ##

Each row is 16 bits long. Each bit corresponds to one square in the puzzle. If
the bit is set (equal to 1), the corresponding square is on. Otherwise the
square is off.

If the 16th bit is set, the game will consider the corresponding (inaccessible)
square to be required and include it in the clues, but since the player cannot
mark it, the puzzle will be unsolvable.

# Sample Puzzle #

A sample 5x5 puzzle displaying the letter C:

```
XXXXX
X....
X....
X....
XXXXX
```

is represented in the ROM as:

```
1111100000000000 - row 1
1000000000000000 - row 2
1000000000000000 - row 3
1000000000000000 - row 4
1111100000000000 - row 5
0000000000000000 - row 6  (empty)
0000000000000000 - row 7  (empty)
0000000000000000 - row 8  (empty)
0000000000000000 - row 9  (empty)
0000000000000000 - row 10 (empty)
0000000000000000 - row 11 (empty)
0000000000000000 - row 12 (empty)
0000000000000000 - row 13 (empty)
0000000000000000 - row 14 (empty)
0000000000000000 - row 15 (empty)
0000010100000101 - width (5) and height (5)
```

Notice that the final 'row' is two 8-bit integers.

# Credit #

Killa B wrote [a very helpful document][1] laying out many of the details.
Thanks!

[1]: http://www.zophar.net/fileuploads/3/21546xutra/picrossleveldata.txt
