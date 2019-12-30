Danish Translation: (by whitetigerdk)

Aktiver USB Video Player på PK/PJ (Saturn 6) Plasmas Følg dette:

1\. Du skal bruge et USB-stick formatteret til FAT16/FAT32. Skal være
skrivbar (fjern evt. lås).

2\. opret mappen LG_DTV i roden af USB drevet fra punkt 1.

3\. Installer firmware 3.28. Placer EPK filen i LG_DTV mappen på drevet
(Download
her  http://openlgtv.org.ru/wiki/index.php/Firmware_versions_history_(Saturn_6_models)\#v._3.28
)

4\. Sluk for TV'et og sæt USB i TV. Tænd herefter TV'et igen og du vil
blive spurgt om du vil opgradere.

5\. Tag USB ud af TV og sæt i PC. Lav i roden af drevet filen patch.sh
(brug Notepad i Windows). Filen skal indeholde følgende:

`devmem 0x70F8380 32 0x34420001`
`devmem 0x70F8384 32 0x34840003`
`devmem 0x70F9C28 32 0x00000000`
`devmem 0x70F9C34 32 0x00000000`

6\. Herefter skal du installere nyeste version af LGMOD. Samme
fremgangsmåde som i pkt.
3. http://openlgtv.org.ru/forum/viewtopic.php?f=5\&t=8

Når LGMOD er installeret vil TV'et genstarte. Tilslut USB drevet til PC
og tjek om patch-filen har skiftet navn til patch.sh_used. Hvis dette
er tilfældet, er alt gået efter planen og nu skulle Divx være aktiv.
Hvis patch.sh_used er der, men der ikke er DivX, skal du blot slukke og
tænde for tv'et via fjernbetjeningen og så skulle det virke.