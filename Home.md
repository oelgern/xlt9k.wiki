# eXtreme Light Timer 9000

This repository contains the Arduino sketch for a high-precision light timer.

<img src="https://github.com/oelgern/xlt9k/wiki/images/done.jpg" width=480>

Timer display shown with a recorded illumination time

---

## Why

Have you ever needed a high precision light timer to measure how long an LED flashlight can shina a light? Of course you have!

The growing scientific field of battery-life measurement--by means of measuring the time an LED flashlight can produce a certain intensity of light using a fresh battery--has given rise to the need of a light timer. The eXtreme Light Timer 9000 meets the requirements of scientists measuring battery-life in this manner:
 * Configurable start and stop intensities
 * Autonomous time measurement
 * Cheap
 * Open source
 * Uses readily-available parts
 * Easy to use

---

## Usage

The XLT9K is simple to use.

1. Power-on the XLT9K using a Type B Female connector connected to the Arduino board. Note: A high-quality power supply with clean (little ripple) voltage might be required as a "dirty" power supply's noise can interfere with the light level detector.

2. Confirm the flashlight switch is in the off position.

3. Install a fresh battery into the flashlight.

4. Place the flashlight's business-end into the shroud.

5. Confirm a "Ready" message on the XLT9K's display. Note: This will take about a second to appear after applying power to the XLT9K or resetting it.

<img src="https://github.com/oelgern/xlt9k/wiki/images/ready.jpg" width=480>

XLT9K ready to begin timing

6. Without disturbing the position of the flashlight relative to the shroud, transition the flashlight switch to the on position. Note: The "Timing" message should appear on the XLT9K's display, and a running timer should be incrementing.

7. Wait for the timer to stop. This is indicated with a "Done" message on the XLT9K's display and the time remaining as a static value. Note: Depending on the threshold set when programming, the flashlight model, and the battery characteristics, this could be minutes, hours, or even possibly days.

8. Record the displayed time, along with all other pertinent data.

9. To run another trial, press the "Reset" button and start back at step 2.

---

## Construction

### Parts needed

 * Arduino board; example part: https://www.amazon.com/Arduino-A000066-ARDUINO-UNO-R3/dp/B008GRTSV6
 * RTC (real-time clock)/data-logger Arduino shield; example part: https://www.amazon.com/gp/product/B00PI6TQWO
 * Character display Arduino shield; example part: https://www.amazon.com/gp/product/B00OGYXN8C
 * Photodiode; example part: https://www.taydaelectronics.com/tops-030-photo-transistor-900nm-3mm-radial-tops-030tb2.html
 * 1 mega-ohm resistor; example part: https://www.taydaelectronics.com/resistors/1-8w-metal-film-resistors/r-1m-ohm-1-8w-1-metal-film-resistor.html
 * Connecting wire; example part: https://www.taydaelectronics.com/awg-24-blue-hook-up-wire-1ft-30cm-solid.html
 * Male connector; example part: https://www.taydaelectronics.com/connectors-sockets/wafer-housing-crimp-terminal/serie-2500-2-54mm/wafer-connector-2-54mm-14-pins-right-angle.html
 * Female connector; example part: https://www.taydaelectronics.com/connectors-sockets/wafer-housing-crimp-terminal/serie-2500-2-54mm/housing-connector-2-54mm-4-pins.html
 * 4 × Crimp terminals; example part: https://www.taydaelectronics.com/connectors-sockets/wafer-housing-crimp-terminal/serie-2500-2-54mm/crimp-terminal-connector-2-54mm.html
 * 2 × 1/2", Schedule 40 PVC pipe caps; available at your local hardware/home improvement store
 * 2-part epoxy

<img src="https://github.com/oelgern/xlt9k/wiki/images/shields.jpg" width=480>

Arduino board, shields, and flashlight shroud

### RTC modification

The real-time clock/data-logger shield will need to be modified to work with the sketch software as written.

1. Solder the male connector to shield such that the female connector can be attached from the side.

2. Solder a jumper between the Ground (A1 port) and the connector lead that'll be connected to the photodiode's anode (long lead).

3. Solder a jumper between the A2 port and the connector lead that'll be connected to the photodiode's cathode (short lead).

4. Solder one side of the 1 mega-ohm pull-up resistor to the A2 port.

5. Solder a jumper between 5V (A3 port) and the other side of the resistor.

6. Solder a jumper between the DS1307's square-wave port (marked as SQ on the board) and 5V (A3 port).

See the illustrations below for additional help.

<img src="https://github.com/oelgern/xlt9k/wiki/images/rtc_front.jpg" width=480>

Front of the RTC shield

<img src="https://github.com/oelgern/xlt9k/wiki/images/rtc_back.jpg" width=480>

Back of the RTC shield

### Shroud construction

A shroud is used to control for the ambient light so it doesn't interfere with the light intenside measurements. The following shroud will work with many flashlight types that use a single AA or AAA battery. Note that the inside diameter of a 1/2" PVC cap is about 13/16 inches (21.3 mm). PVC caps have the advantages of being easy to work with, low-cost, and readily available. Different-sized PVC caps might be substituted for differently-sized flashlights.

1. Crimp pins on two leads.

2. Insert the pins inside the female connector. Do this according to which of these are supposed to be for the cathode and anode of the photodiode, and keep track of them for the next steps.

3. Drill a small hole through one of the 1/2" PVC caps.

4. Insert the wires through the outside of the cap to the inside and tie a knot in the wires leaving enough room to solder the photodiode to the wires.

5. Put 2-part epoxy into the bottom of the inside of the 1st cap to keep the wire from slipping in and out of the cap.

6. Allow the epoxy to set.

7. Solder the photodiode to the wires noting the correct polarity and allowing the correct amount of spacing to fit the diode into the 2nd cap.

8. Drill a hole in the 2nd PVC cap and adjust the wire (bending and shaping it) such that it will allow to top of the photodiode to extend just inside the 2nd cap.

9. Using PVC primer and glue, primer and glue both caps together, and hold them together until they are set.

<img src="https://github.com/oelgern/xlt9k/wiki/images/barrel.jpg" width=480>

Looking inside the barrel of the constructed shroud

### Final assembly

Note: Be careful when assembling the shields together as the pins can be easily bent. The pins might be bent when shipped. They will likely require a bit of work to bend them so that the shields go together without further damaging the pins.

1. Connect the RTC/data-logger shield to the top of the Arduino board.

2. Connect the display shield to the top of the RTC/data-logger shield.

3. Connect the shroud assembly's female connector to the male connector on the RTC/data-logger shield.

---

## Program

1. Download and install Adafruit's RTClib from https://github.com/adafruit/RTClib

2. Download the XLT9K Arduino sketch from https://raw.githubusercontent.com/oelgern/xlt9k/master/xlt9k.ino

3. Optionally, the START_LEVEL and STOP_LEVEL might need to be modified before uploading. These are the light levels that start the timer and stop the timer. In the upper-right corner of the display you'll find the current light level that can be used for experiementation to help determine the desired start and stop levels.

4. Connect the computer to the timer.

5. Open the sketch in the Arduinon IDE.

6. Upload the sketch to the Arduino.

Your XLT9K is now ready to be used. See the "Usage" section above for an example procedure.

---

## Improvements

While precise, the RTC seems to not be accurate. This could be due to a low-quality timing crystal, or it could be due to the crystal not being properly tuned with low-quality capacitors. If one wanted to improve the accuracy of the timer, one might consider getting higher quality (with lower tolerances) tuning crystals. If one was really serious, they might consider using an OCXO (Oven-Controlled Crystal Oscillator). Note that this would require changes to the code.

Anecdotal evidence also suggests that precision of the timer is overstated and is probably closer to a millisecond rather than the displayed tenth of a millisecond. The author's guess is that this is due to the time it takes to update the display. If one wanted to improve that, the quick and dirty way of doing so would be not display an incrementing elapsed time (showing only the "Timing" message). With this solution, the author speculates that one could get one or two additional digits of precision, perhaps even to the microsecond resolution.
