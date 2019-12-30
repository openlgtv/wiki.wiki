MICOM (guess, Management Interface Communication?) is an 8bit
microcontroller present in LG TVs.

There are different models, developed by Sanyio, Nec, Renesas (and maybe
others).

Renesas model seems common across Smart TVs.

## Micom Tasks

  - Handles Power Management, even when TV is off (standby). It will run
    as long as the TV is connected to the power outlet
  - Receives the remote combinations from standby and turns TV on
  - Receives RS232 commands in standby. Can turn TV on from RS232
  -  ???

The device interfaces to the OS via I2C.

The firmware can be uploaded by putting the device into programming
mode. This is done by the update routine if the epk file contains a
micom update

On the motherboard you can find a debug connector for MICOM, but it
hasn't been tested yet.

![42LB650B_closeup.jpg](42LB650B_closeup.jpg "42LB650B_closeup.jpg")