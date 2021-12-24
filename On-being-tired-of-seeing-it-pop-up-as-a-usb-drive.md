# Yes...You can get rid of the usb drive... as far as I know...but I've never tried it with a pico and you would have to figure that out for yourself.

## This is a more advanced feature.  
* You would end up creating a file called ```` boot.py ````
* And filling it with something like:
````
import storage, usb_cdc
import board, digitalio

# in this example, the button is wired to connect D@ to +V when pushed...note this is NOT for the pico.  the pico doesn't have a MOSI address

button = digitalio.DigitalInOut(board.MOSI)
button.pull = digitalio.Pull.UP

# Disable devices only if MOSI pin is HIGH.
if button.value:
    storage.disable_usb_drive()
    usb_cdc.disable()

````


[John Park Vid](https://www.youtube.com/watch?v=d4Iitpnth5s&list=PLjF7R1fz_OOWFqZfqW9jlvQSIUmwn9lWr&index=8)