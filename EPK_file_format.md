## 2009 year models EPK file structure

If you look at epak.py, and u-boot sources (include/swu.h and
common/cmd_swu.c).

An epk file is just a concatenation of pak file(s) + a header. Take care
all number are little endian (reverse order to human reading)

This header is from 0x00 to 0xcf (208 bytes in total), here is those of
3.15 LH3xxx epk :

`65 70 61 6b ca f0 3a 01 08 00 00 00 d0 00 00 00 `
`84 d0 04 00 54 d1 04 00 a6 34 21 00 fc 05 26 00 `
`28 b5 66 00 24 bb 8c 00 84 a0 37 00 a8 5b c4 00 `
`84 20 03 00 2c 7c c7 00 84 10 40 00 b0 8c 07 01 `
`84 00 30 00 34 8d 37 01 68 64 03 00 00 00 00 00 `
`00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 `
`00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 `
`00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 `
`00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 `
`00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 `
`00 00 00 00 00 00 00 00 00 00 00 00 00 15 03 00 `
`48 45 5f 44 54 56 5f 47 50 5f 4d 5f 41 41 41 41 `
`41 42 41 41 00 00 00 00 00 00 00 00 00 00 00 00 `

65 70 61 6b = magic string "epak" for tools to recognize format of file
I suppose

ca f0 3a 01 = 0x013af0ca the file size (without header)

08 00 00 00 = 0x08 means 8 pak(s) in epak

After that for each pak then we have adress and size :

d0 00 00 00 = pak 1 start at 0xd0

84 d0 04 00 = pak 1 size is 0x04d084 bytes

We can see there all start adress and size for the 8 paks and that there
is room for 20 paks

After that we have :

00 15 03 00 = 00.03.15.00 epak version

And finally the model name or mdel family name for TV sets for which
epak applicable:

48 45 5f 44 54 56 5f 47 50 5f 4d 5f 41 41 41 41 41 42 41 41 =
HE_DTV_GP_M_AAAAABAA

Then the remaining space if filled by 0x00.

So doing an epak from pak(s) is quite easy, the hard part is doing pak.

## 2010 year models EPK file structure

It's encrypted