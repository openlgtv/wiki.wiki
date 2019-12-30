Here is how patching RELEASE with LGMOD1.5.4 patch.sh script :

LGAPP fs is unlzo in RAM at adress 0x7100000

RELEASE is aligned on second page of RAM of this area, kernel page size
is 0x1000

In 50PK250 3.14 firmware FR (french) country feature offset is 0xAD30AC

Thus the RAM adress to patch is

0x7100000 + 0x1000 + 0xAD30AC = 0x7BD40AC

We can read the value this way: devmem 0x7BD40AC 32 (32 because it is a
32 bits value)

The default value is 0x1F8230B4

## Add autoscan cable/antenna menu

If I want to add autoscan cable/antenna menu (bit 18) i do : 0x1F8230B4
| 0x00040000 = 0x1F8630B4

And thus the line to put in patch.sh script is : devmem 0x7BD40AC 32
0x1F8630B4

Patch to add DVB-T/C autoscan for Ukraine and Russia

Firmware version 3.55

Russia: devmem 0x7B63208 32 0x0F8430A5

Ukraine: devmem 0x7B63298 32 0x0F8430A5

Firmware version 3.67

Russia: devmem 0x7B69218 32 0x0F8430A5

Ukraine: devmem 0x7B692A8 32 0x0F8430A5

Bulgaria: devmem 0x7B69158 32 0x0F8430A5

## Disable the preview window navigation player

3.55: devmem 0x74048CC 32 0x00000000

3.67: devmem 0x7404E0C 32 0x00000000

3.14 pk: devmem 0x07429AA8 32 0x00000000

`Will describe what patch do.`
`In _EMF_MovieListItemWinHandler + 0x94c (this offset for 3.55. It's may differ in other version):`
`LOAD:007038A4 addiu $s1, $sp, arg_3B4`
`LOAD:007038A8 move $a0, $s1`
`LOAD:007038AC jalr $t9`
`LOAD:007038B0 addiu $a1, $sp, arg_3C`
`LOAD:007038B4 lw $v1, arg_3C($sp)`
`LOAD:007038B8 bnez $v1, loc_703898`
`LOAD:007038BC lw $gp, arg_20($sp)`
`LOAD:007038C0 lw $t9, off_1026A234 # API_EME_PreviewDivx`
`LOAD:007038C4 lw $a1, arg_4C($sp)`
`LOAD:007038C8 lw $a2, arg_50($sp)`
`LOAD:007038CC jalr $t9`
`LOAD:007038D0 move $a0, $s1`
`I simple replace jalr $t9 (call API_EME_PreviewDivx) with nop.`