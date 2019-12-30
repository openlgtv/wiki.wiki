Was tested on plasmas but should work on any LG LCD TV too

1\. Switch on your TV, go to the option menu and Set ID to 1.

2\. Connect PC via COM port or USB2COM adapter into RS232 connector on
the TV

3\. Run any terminal program on the PC (hyperterminal for example)

4\. Set following parameters for COM port: speed 9600 flow control:
none. All other leave at the defaults.

5\. In terminal enter: "ab 1 ff" and press enter You should get
following response "01 ok????x", where ???? is the Tool option number.
Remeber it or write on the piece of paper.

6\. To activate Media player enter: "ab 1 6" and press enter.

7\. Switch off/on the TV. Menu submenu USB should appear in the main TV
menu.

If anything goes wrong, just restore the Tool option number.

//lprot