On PK/PJ plasmas it's not enough to enable DivX HD function in service
menu.

To activate USB video player you need:

1.  Downgrade your firmware to version 3.19 or earlier (you can find it
    [here](LG_Firmware_Updates "wikilink")).
2.  Activate the DivXHD function from the EZ-Adjust service menu.
3.  Install [LGMOD](LGMOD "wikilink")
4.  Modify the 'patch.sh' included in LGMOD with the "devmem" command
    (read \[\[LGMOD Patches for RELEASE|here).
      - If you use usb2lan adapter, you can modify patch.sh via LGMOD
        web interface.
      - You can modify patch.sh using usb stick:
          - create file 'patch.sh' on usb flash stick
          - edit file, write correct "devmem" command in
          - plug usb stick in TV, and reboot TV
      - You can edit patch.sh with serial cable:
          - connect to TV shell
          - edit file /mnt/lg/user/lgmod/patch.sh using vi
5.  Enjoy\!\!