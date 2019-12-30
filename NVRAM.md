EEPROM NVM OFFSETS (from nvm.h):

`(data block name)       hex offset      dec off dec size`
`NVM_HEADER_BASE :       0x0             0       16`
`TNVM_MAGIC_BASE :       0x10            16      4`
`SYS_DB_BASE :           0x14            20      376`
`ANA_DB_BASE :           0x18c           396     896`
`TOOL_OPTION_DB_BASE :   0x50c           1292    128`
`FACTORY_DB_BASE :       0x58c           1420    256`
`UI_DB_BASE :            0x68c           1676    (11492*2)`
`UI_EXPERT_DB_BASE :     0x6054          24660   (6372*2)`
`CH_DB_BASE :            0x921c          37404   41472`
`BT_DB_BASE :            0x1341c         78876   3200`
`EMP_DB_BASE :           0x1409c         82076   128`
`ACAP_DB_BASE :          0x1411c         82204   902`
`THX_DB_BASE :           0x144a2         83106   128`

`(MICOM_DB_SIZE :                                128)`
`NVRAM_SIZE :            0x14521         83233 ?`

NVRAM partition OFFSETS:

`NVM_HEADER_BASE :       0x2`
`TNVM_MAGIC_BASE :       0x12`
`SYS_DB_BASE :           0x16`
`ANA_DB_BASE :           0x194`
`TOOL_OPTION_DB_BASE :   0x522`
`FACTORY_DB_BASE :       0x5a4`
`UI_DB_BASE :            0x6a8`
`UI_EXPERT_DB_BASE :     0x61d6`
`CH_DB_BASE :            0x9466`
`BT_DB_BASE :            0x138ee`
`EMP_DB_BASE :           0x145a0`
`ACAP_DB_BASE :          0x14622`
`THX_DB_BASE :           0x149b6`

`NVRAM_SIZE :            0x14a37 ?`

`NVM content size:`
`              (size on NVRAM partition in hex) (in dec)        (size in EEPROM)`
`NVMDRV_TOTAL_SIZE :             0x20800         133120          131072 (128KB)`

Data on nvram partition is segmented with 128 byte blocks + 2 byte block
header before:

`0x01 0x00 128 bytes of data 0x01 0x00 128 bytes of data ...`

If data block is empty (full of 0x00) then header block is 0x00 0x00,
for example:

`0x01 0x00 128 bytes of not empty data 0x00 0x00 128 bytes of 0x00, then next block header, etc...`

Offsets and sizes in eeprom do not cover data segmentation.

NVM data in NVRAM partition ends at 0x20800 offset then there's 4-byte
CRC32 (MPEG2 variant in reverse byte order) from 0x00 to 0x20800 block
(whole content as is including segmentation block headers) stored as
hex.

For example CRC32_MPEG2: AABBCCDD: 0xAA 0xBB 0xCC 0xDD is stored as
0xDD 0xCC 0xBB 0xAA

Example NVRAM partition start:

<b>`00000000 `</b><b style="color:red">`01 00`</b>` `<b style="color:green">`FF FF │ FF FF FF FF │ FF FF FF FF │ FF FF FF FF │ FF FF `</b><b style="color:blue">`18 01 │ 10 20 `</b><b>`AC 68 │ 49 77 00 00 │ 00 00 00 00`</b>
<b>`00000020 00 00 00 00 │ 00 00 00 00 │ 00 00 00 00 │ 00 00 00 00 │ 00 00 00 00 │ 00 00 00 00 │ 00 00 00 00 │ 00 00 00 00`</b>
<b>`00000040 00 00 00 00 │ 00 00 00 00 │ 00 00 00 00 │ 00 00 00 00 │ 00 00 00 00 │ 00 00 00 00 │ 00 00 00 00 │ 00 00 00 00`</b>
<b>`00000060 00 00 00 00 │ 00 00 00 00 │ 00 00 00 00 │ 00 00 00 00 │ 00 00 00 00 │ 00 00 00 00 │ 00 00 00 00 │ 00 00 00 00`</b>
<b>`00000080 00 00 `</b><b style="color:red">`01 00`</b><b>` │ 00 00 00 00 │ 00 00 00 00 │ 00 00 00 00 │ 00 00 00 00 │ 00 00 00 00 │ 00 00 00 00 │ 00 00 00 00`</b>
`...`