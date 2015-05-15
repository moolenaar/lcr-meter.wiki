My develop environment is as follows:

AVR Studio 6.1
--------------
This program only runs on windows. I'm using it in a virtualbox with Windows 7. Virtualbox has the advantage that I can pause and save the virtual machine.
I do not have a debugger, but the simulator has proven to be very handy.
AVR studio runs in a virtual machine on my Linux Mint system. I would like to switch over to a full open source development environment.

GEDA schema
-----------
The electronic drawings are made in GEDA.

GIMP
----
I'm using GIMP to create the fonts used in the LCR-Meter. I created the characters using open office and use GIMP to manually convert the font to a back and white iamge.

Python 2.7
----------
LCR-Meter uses a 128 x 32 graphic LCD screen. The Python program img2c converts the bitmap created with GIMP to a c file.

