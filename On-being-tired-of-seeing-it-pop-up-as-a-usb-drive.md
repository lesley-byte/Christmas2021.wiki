# Yes...You can get rid of the usb drive...

## This requires that you remember what you did to get rid of the usb...which button or pin is supposed to be held down and so forth.

*if you forget then you may be stuck nuking it and starting over*  https://github.com/lesley-byte/Christmas2021/wiki/On-Resetting-Flash-Memory-aka-Nuking

* You would end up creating a file called ```` boot.py ````
* And filling it with something like:
````
import storage, usb_cdc
import board, digitalio

# in this example, if you restart or plug the board in without holding the GP14 button down then it will not show as a usb.  

button = digitalio.DigitalInOut(board.GP14)
button.pull = digitalio.Pull.UP

# Disable devices only if GP14 is low...
if button.value:
    storage.disable_usb_drive()
    usb_cdc.disable()
````
* and then saving it under the main CIRCUITPY drive

see youtube video for indepth explaination:
[John Park Vid](https://www.youtube.com/watch?v=d4Iitpnth5s&list=PLjF7R1fz_OOWFqZfqW9jlvQSIUmwn9lWr&index=8)