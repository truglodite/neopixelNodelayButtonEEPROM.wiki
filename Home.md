# Quadcopter Neopixels (Pavo Pro example) by Truglodite

This idea may be used on almost any quadcopter, but this document includes details specific to the Betafpv Pavo Pro cinewhoop (with stock FC and frame). For other flight controllers and frames, the changes to firmware, pins to use, and length of LED strip needed may vary. The code in this example is meant for an Arduino Beetle, but other boards can work (for example nano and attiny85 are already in the code). 

## Required Hardware:
- Pavo Pro quadcopter (w/ Betafpv 2-3s 20A aio)

- Arduino Beetle board (easier install): https://www.amazon.com/dp/B01B0IQFU4

 or
- Digispark Attiny85 board (requires mods to work, but can be made smaller/lighter): https://www.amazon.com/AiTrip-Digispark-Kickstarter-Attiny85-Development/dp/B0836WXQQR/

- Addressable Cobb LED strip (WS2812, 5V, 160led/m, 5mm wide... 485mm fits the pavo pro): https://www.amazon.com/dp/B0D174Y9F3

- 5V 2A bec

- 1n4148 diode

## Hardware Installation (Beetle Board)

Wire the hardware as shown below. Before soldering to the LED strip, first peel back the adhesive a little to verify you are soldering to the IN end, not the OUT end. The LEDs won’t light up if you get it backwards. Note the black band on the diode has to be oriented correctly as well.
When installing the circuit on the frame, make sure the beetle board is isolated from nearby CF and metal bolts. Sticking it to the frame with some double sided tape is usually enough. If you have room you can also heatshrink the whole PCB after soldering the wires.

![alt](https://github.com/truglodite/neopixelNodelayButtonEEPROM/blob/main/images/beetleLEDs.jpg)

## Hardware Installation (ATTINY85 board):
The Attiny85 Digispark board has a built in LED connected to pin P1, which acts as a pulldown on the LED mode output. This LED must be removed (see image) to prevent issues with controlling mode from the TX. When cutting off the USB part to save space/weight (as shown in the image above), be careful not to cut the traces and vias near the cutting line. After cutting off the USB plug you may still want a way to connect to usb for future uploads. The easy solution is to use a Betafpv USB-C adapter that comes with many of the newer Betafpv quads (including the Pavo series… by now most FPVers have one of 2 of these to spare). The best way to install the adapter is with a 4-pin JST-SH harness to the Digispark board as shown below; 5V is wired to the 5V pad, ground to the GND pad, P4 to D+, and P3 to D-. Now when you want to flash new LED firmware, just plug the cable in to the adapter (ensure the battery and FC usb are not plugged in while doing this). Optionally you could remove the bulky 7805 regulator IC from the Digispark board to save additional weight, since it not powerful enough for LED strips, thus it is bypassed on this circuit.

![alt](https://github.com/truglodite/neopixelNodelayButtonEEPROM/blob/main/images/digisparkATTINY85leds.jpg)


## Modifying Betaflight (Pavo AIO specific)

Control of the LED’s is done through betaflight pinio. The Pavo Pro fc should come already configured with a USER1 mode, which toggles the TX6 pin on/off. This pin is already prepared for toggling the pin on the beetle board which will turn the LEDs on and off. You need to add a USER2 for mode control via transmitter. In betaflight CLI enter the lines (for the betafpv 2-3s 20A aio only!):

```	resource SERIAL_RX 6 none
	resource PINIO 3 c07
	set pinio_box = 40,41,255,255
	save
```
Next in the betaflight modes tab, select ranges for both USER1 and USER2, using different channels on your Tx. Verify that you can individually enable/disable USER1 and USER2 from your tx switches. Note in the above image the User2 logic is shown backwards; it’s actually high = lock pattern, and low = change pattern.

Once it’s all wired up, and both betaflight pinio’s are working properly, the LED strip should now be fully functional. If you would like to modify colors, change speed of patterns, use LED strips with more or less LEDs, read the sections below.

## For Other FC's & FW

It is possible to use this project with other flight controllers running Betaflight. The user must determine if there are enough free pins available to support 2x PINIO outputs, and remap/configure them accordingly.

This project can be used with iNav as well. If iNav supports USER1 and USER2 functions, you are in luck and can have both on/off and pattern control in flight. If iNav has only USER1, you can use that for either on/off or modes, and install a hardware switch for the other function. As of writing this, iNav unfortunately does not support resource remapping to reconfigure unused pins (UART for example) for use as USERX functions.

Lastly, you could skip using an FC and just use a switch for on/off and a button for modes, for full manual control.

## Customizing the Code

To modify colors, speeds of patterns, or LED count, Arduino IDE is needed to compile and flash the code to the MCU. Download and install the latest Arduino IDE: https://www.arduino.cc/en/software

Open Arduino IDE, copy the code at the end of this document, and paste it into the coding window. Make sure the user configuration part at the top has “#define BEETLE” with a “//” in front of the other board options, then hit CTL+S to save.

Go to Tools/Board/Arduino AVR Boards, and select “Arduino Leonardo”. 
Go to Sketch/Include Library/Manage Libraries, and install the “Adafruit NeoPixel” library by Adafruit. 

Hit the ‘verify’ button with a check on it to compile the code. You should see no errors and some info about % of program storage space and % dynamic memory if successful. If it’s OK, continue. 

Plug the beetle into a USB port on your PC. 

Go to Tools/Port, and select the com port created by the beetle. 

Click the upload button with a forward arrow on it, and shortly you will see a flash successful message. Congrats… you’re ready to rock your new style!

## Changing Colors

To change colors, you need to edit some numbers in the code, and upload the changes to the beetle. These color numbers can be found at the bottom of the code, in the section starting at line 465. Here you will find chunks of code for each pattern, represented by “case X:”. In some of these patterns calls, you will see one or more lines with `strip.Color( R, G, B)`. This example shows the emergency pattern with red and blue: 

`emergency(strip.Color(255, 0, 0),strip.Color(0, 0, 255), 100); `

This is where the code tells the MCU how much to light up each color used in the pattern, with whole number values ranging from 0 for full off, to 255 for full on. Find the pattern that you would like to edit, and change the RGB numbers as desired. If you don’t know what numbers you need to get a specific color, this a website calculator can be used: https://www.google.com/search?q=rgb+color+picker

Note neopixel LED’s aren’t high quality OLED monitors, so they won’t reproduce certain colors well. For example browns will look orangish. Use the tips below if you aren’t getting the color you wanted from the above website.

## Changing Speeds

To change the speed of patterns, use the info from the above “Changing Colors” section to find the pattern call you want to edit. All pattern calls start with colors, and end with frame periods, in milliseconds. For example in the ‘emergency’ pattern:

`emergency(strip.Color(255, 0, 0),strip.Color(0, 0, 255), 100); `

This means the pattern gets updated every 100 milliseconds. To speed the pattern up, decrease this number. To slow it down, increase the number. Technically the value can range from 0 to 4,294,967,295, but I haven’t played with extreme values. There may be limits to how fast the neopixels can update etc. So extreme values may cause unexpected behavior. The defaults are a good starting point though.

## Bonus tips for editing patterns:
Note it’s a good idea to test/check colors and other changes before heading out to fly. As soon as changes are uploaded the code will start running giving immediate visual feedback on changes. No battery is needed as the USB will supply power to the beetle and the FC. When rapid testing edits, you don’t have to verify every time, since ‘upload’ will also recompile if any changes are made. It helps to first “lock” the pattern you want to edit with the TX first. This will make the program start up the edited pattern right after flashing (without having to cycle through patterns to see it).

## More/Less LED's
This example has been focused on the Pavo Pro, but this code can be used with many other airframes. To change the number of LED's in code to match your desired length of LED strip, simply edit the `LED_COUNT`. It's sometimes not easy to count each LED. Fortunately if you're off a little the code will still run, but some patterns may not work the way you want them to unless LED_COUNT exactly matches the number of LEDs on your strip. To get LED_COUNT just right, connect your LEDs while compiling, start low with a low LED_COUNT value so some LEDs at the end of the strip do not light up. Then edit using a higher value and compile/upload. Work your way up/down until the last LED lights up.











