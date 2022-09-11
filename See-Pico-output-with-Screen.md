You can see pico output in Mac Terminal using screen!

To find the device as your Mac sees it:

	ls /dev/tty* > before.txt

Plug your pico into your laptop, then:

	ls /dev/tty* > after.txt
	diff before.txt after.txt

The output shows the path to the device:

	2a3
	> /dev/tty.usbmodem14201


To see the Pico output in Terminal:

	screen screen /dev/tty.usbmodem14201


To stop screen, you kill the screen process with control AK.