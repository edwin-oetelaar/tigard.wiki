Welcome to the tigard wiki!

This text is written by **#oetelx** based on experience with the Eduino.io version of the board.
The board is supposed to be 100% compatible with the original, so things will apply on original too.

TL;DR for Uart TX to work : 
** Tigard FT2232 respects flow control and CTS needs to be pulled LOW, so connect the CTS pin on the Tigard to Ground level ! **

# First test

- I added an alternative USB connector to make forward progress, the original USB-C connector was delayed.
- The board came online without problems
- Linux reported this with dmesg

```
[2844704.684146] usb 5-1.3: new high-speed USB device number 40 using xhci_hcd
[2844704.832425] usb 5-1.3: **New USB device found, idVendor=0403, idProduct=6010, bcdDevice= 7.00**
[2844704.832429] usb 5-1.3: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[2844704.832431] usb 5-1.3: Product: Dual RS232-HS
[2844704.832433] usb 5-1.3: Manufacturer: FTDI
[2844704.986815] ftdi_sio 5-1.3:1.0: FTDI USB Serial Device converter detected
[2844704.986864] usb 5-1.3: Detected FT2232H
[2844704.987030] usb 5-1.3: FTDI USB Serial Device converter now attached to ttyUSB0
[2844704.987197] ftdi_sio 5-1.3:1.1: FTDI USB Serial Device converter detected
[2844704.987235] usb 5-1.3: Detected FT2232H
[2844704.987425] usb 5-1.3: FTDI USB Serial Device converter now attached to ttyUSB1


```

So this basically means that we now have 2 serial ports on /dev/ttyUSB0 and /dev/ttyUSB1

The first one, ttyUSB0 is connected to the UART connector on the board.

I want to test this using an other UART, so I added a PL2303 low cost USB dongle

```
[2845800.484090] usb 5-1.4: new full-speed USB device number 43 using xhci_hcd
[2845800.633046] usb 5-1.4: **New USB device found, idVendor=067b, idProduct=2303, bcdDevice= 3.00**
[2845800.633051] usb 5-1.4: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[2845800.633054] usb 5-1.4: Product: USB-Serial Controller
[2845800.633056] usb 5-1.4: Manufacturer: Prolific Technology Inc.
[2845800.749098] pl2303 5-1.4:1.0: pl2303 converter detected
[2845800.750275] usb 5-1.4: **pl2303 converter now attached to ttyUSB2**
```

So we can now say that we have another USB serial port. Looks fine.

# Test 2 : Uart connection

**Note**

We do not have the target voltage switch installed so it corresponds to the VTGT position of the switch (the target must supply power/voltage for the level shifters)

![test](https://raw.githubusercontent.com/edwin-oetelaar/tigard/master/IMG_20210102_194803_090.jpg)

use minicom to connect to the serial ports

In one window 
```
minicom -D /dev/ttyUSB0

```

In second window 
```
minicom -D /dev/ttyUSB2
```

Default baud rates jump so 115200 baud, fine with me.

The test: typing stuff in one window and showing up in the other one... works just one way !

Checking LED blinks, the RX LED is blinking, so the PL2303 is sending data and the FT2232 is receiving it fine.
The TX LED is not blinking, this means the FT2232 is not sending data, but why?

We need to investigate, what is the default level of RTS and CTS and does minicom respect flow control?

**Long story short : the FT2232 respects flow control and CTS needs to be pulled LOW, so connect the CTS pin on the Tigard to Ground level ! **

Now it works fine.

