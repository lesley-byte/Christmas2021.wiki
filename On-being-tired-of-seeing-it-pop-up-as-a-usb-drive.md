# Yes...You can get rid of the usb drive...

## This is a more advanced feature.  
* You would end up creating a file called ```` boot.py ````
* And filling it with something like:
````
import storage, usb_cdc
import board, digitalio

# in this example, the button is wired to connect D@ to +V when pushed

button = digitalio.DigitalInOut(board.MOSI)
button.pull = digitalio.Pull.Down

# Disable devices only if MOSI pin is HIGH.
if button.value:
    storage.disable_usb_drive()
    usb_cdc.disable()

````


[John Park Vid](https://www.youtube.com/watch?v=d4Iitpnth5s&list=PLjF7R1fz_OOWFqZfqW9jlvQSIUmwn9lWr&index=8)