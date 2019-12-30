## Table of Commands

Using \[lg-tv-command\](:

`for i in a b c d e f g h i j k l m n o p q r s t u v w x y z; do \`
`  for j in a b c d e f g h i j k l m n o p q r s t u v w x y z; do \`
`    echo -n "$i $j : "; \`
`    LG_DEVICE=/dev/tty.KeySerial1 ./lg-tv-command "$i$j" | head -n 1; \`
`  done;`
`done`

|    |                      |                                  |
| -- | -------------------- | -------------------------------- |
| ab | 49344 (0xC0C0)       | tool option 1 (undocumented)     |
| ac | 39178 (0x990A)       | tool option 2 (undocumented)     |
| af | 3697 (0xE71)         | tool option 3 (undocumented)     |
| ag | 55246 (0xD7CE)       | tool option 4 (undocumented)     |
| ah | 2 (0x02)             | (undocumented)                   |
| aj | 10 (0x0A)            | (undocumented)                   |
| ak | 1 (0x01)             | (undocumented)                   |
| an | 39146305 (0x2555341) | (undocumented)                   |
| jp | 8 (0x08)             | ISM method                       |
| jq | 4 (0x04)             | energy saving                    |
| ju | (no response)        | auto configuration               |
| ka | 1 (0x01)             | power                            |
| kb | 8 (0x08)             | (undocumented)                   |
| kc | 2 (0x02)             | aspect ratio                     |
| kd | 0 (0x00)             | screen mute                      |
| ke | 1 (0x01)             | volume mute                      |
| kf | 0 (0x00)             | volume control                   |
| kg | 95 (0x5F)            | contrast                         |
| kh | 50 (0x32)            | brightness                       |
| ki | 60 (0x3C)            | color                            |
| kj | 50 (0x32)            | tint                             |
| kk | 25 (0x19)            | sharpness                        |
| kl | 1 (0x01)             | osd select                       |
| km | 0 (0x00)             | remote lock                      |
| kr | (no response)        | treble                           |
| ks | (no response)        | bass                             |
| kt | (no response)        | balance                          |
| kz | 0 (0x00)             | (undocumented)                   |
| ma | (no response)        | channel tuning                   |
| mb | 0 (0x00)             | channel add/delete               |
| mc | (no response)        | remote key                       |
| md | 0 (0x00)             | (undocumented)                   |
| me | 0 (0x00)             | (undocumented)                   |
| mf | 0 (0x00)             | (undocumented)                   |
| mg | 0 (0x00)             | control backlight (undocumented) |
| pq | 255 (0xFF)           | (undocumented)                   |
| pr | 0 (0x00)             | (undocumented)                   |
| pw | 65280 (0xFF00)       | (undocumented)                   |
| xb | 144 (0x90)           | input select                     |
| xu | 50 (0x32)            | color temperature                |
| xz | 0 (0x00)             | (undocumented)                   |
| zc | 255 (0xFF)           | (undocumented)                   |
| zm | 255 (0xFF)           | (undocumented)                   |