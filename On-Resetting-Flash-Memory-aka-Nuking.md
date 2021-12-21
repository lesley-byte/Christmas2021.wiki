# Or Oopsie Daisy! I killed it!

*Don't Panic* This can most likely be fixed.

## Per official documentation: 

"Pico’s BOOTSEL mode lives in read-only memory inside the RP2040 chip, and can’t be overwritten accidentally. No matter what, if you hold down the BOOTSEL button when you plug in your Pico, it will appear as a drive onto which you can drag a new UF2 file. There is no way to brick the board through software. However, there are some circumstances where you might want to make sure your Flash memory is empty. You can do this by dragging and dropping a special UF2 binary onto your Pico when it is in mass storage mode."

The UF2 file can be downloaded from:  https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html#software-development

After resetting the flash memory, you can have your keyboard back by performing the following steps:
1. Downloading and Flashing the latest circuitpython UF2 file to it
2. Downloading the CircuitPython Libraries to your computer
3. Dragging the Adafruit Hid library from the CircuitPython library to the 'lib' folder on the Circuitpy drive
4. Copy code.py on this github to the code.py file on the Circuitpy drive
5. Save and alter