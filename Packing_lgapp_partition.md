LGAPP partition is CramFS Linear XIP (eXecuted In Place) image packed
with modified LZO.

## LZO

LZO algorythm modification made by LG quite simple. They extended magic
from 1 byte with 0x00 and following 32 bits is size of uncompressed
image. Thus making the famous 5 bytes differing from standard lzo.

Arno moded lzo-2.03 lzopack example and it now decompress and recompress
the "LG way". Sources and binary can be found at
<http://lgmod.free.fr/tools/lgapp/>

## CramFS Linear XIP

Patched mkcramfs utility to make linear zip images:
[source](http://dl.dropbox.com/u/490148/cramfs/mkcramfs.c),
[binary](http://dl.dropbox.com/u/490148/cramfs/mkcramfs), [original
patch](http://linux.1wt.eu/kernel/patches-2.4.18-wt6/notready/cramfs-linear-root-xip-linux-2.4.9-2.diff)

Before make cramfs, XIP files in Linear XIP CramFS image should be
marked with +t, to store it uncompressed and page-aligned.