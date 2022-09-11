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

	screen /dev/tty.usbmodem14201

```
Code stopped by auto-reload. Reloading soon.

Adafruit CircuitPython 7.3.2 on 2022-07-20; Raspberry Pi Pico with rp2040
>>> 
```

Hit Ctrl D to reload code.

```
soft reboot

Auto-reload is on. Simply save files over USB to run them or enter REPL to disable.
soft reboot

Auto-reload is on. Simply save files over USB to run them or enter REPL to disable.
code.py output:
Traceback (most recent call last):
  File "code.py", line 18, in <module>
NameError: name 'digitalio' is not defined

Code done running.

Press any key to enter the REPL. Use CTRL-D to reload.
```

To stop screen, you kill the screen process with control AK.