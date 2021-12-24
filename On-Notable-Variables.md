# On Notible variables

## Variables that you will change
### key_output1 through key_output10

In section 2 of code.py you may see some variables that look like:
key_output1 = "Hello World \n"

While it is possible to change the name of the variables, it will be easier if you leave the ```` key_output1 = ````  part alone and just change the part that is on the other side of the = symbol.

### You will need to follow some simple formatting rules when changing the key_output1 through key_output10 variables:
- Simple sentences [Link](https://github.com/lesley-byte/Christmas2021/wiki/On-Formatting-whole-sentences)
- Longer Paragraphs or communications [Link](https://github.com/lesley-byte/Christmas2021/wiki/On-Formatted-Passages)
- Single keypresses [Link](https://github.com/lesley-byte/Christmas2021/wiki/Dictionary-of-single-key-presses)
- Simple keypress combos [Link](https://github.com/lesley-byte/Christmas2021/wiki/On-Formatting-Simple-Key-Press-Combos)
- More complex keypress combos for doing things like filling out online forms. [Link](https://github.com/lesley-byte/Christmas2021/wiki/On-Formatting-Complex-Multiple-Key-Presses)

* The variables that determine what each keypress will type out:

|Variable That you will change|FYI: RPi Pico Pins|FYI: RPi addresses|FYI:"buttons" label|FYI: number of times variable used in code.py|
|--------|-----------------------|------------------------|-------------------|-------|
|key_output1|GP0|board.GP0|0|3|
|key_output2|GP1|board.GP1|1|2|
|key_output3|GP4|board.GP4|2|2|
|key_output4|GP5|board.GP5|3|2|
|key_output5|GP6|board.GP6|4|2|
|key_output6|GP7|board.GP7|5|2|
|key_output7|GP9|board.GP9|6|2|
|key_output8|GP10|board.GP10|7|2|
|key_output9|GP12|board.GP12|8|2|
|key_output10|GP14|board.GP14|9|2|


## Variables that you won't need to change
* Some variables should only be messed with if you know what you are doing.  

|Variable|What we are using it to do|How many times its mentioned in code.py|
|---------|-----------|---------------------------------------|
|led|lets us set the address of the led on the pico|1|
|led.direction|lets us set the led as output or input|1|
|led.value|lets us set the led on or off|1|
|keyboard|lets us set this up as a keyboard|1|
|keyboard_layout|lets us set it up with US key options|1|
|pins|Names the pico pins that are attached to the buttons|1|
|buttons|an ordered list that will be used to make it easier to deal with the pico pins|1|
|buttons[i]|defines the buttons as pins|1|
|buttons[i].direction|lets us set the buttons as input or output|1|
|buttons[1].pull|lets us set the resistors inside to pull up or pull down|1|
|button_state|tells the pico if buttons are pressed or not|many|
|key_output|lets us tell the pico which one of the keyoutputs to press|many|
|buttons[button].value|the value coming off the particular GP pin|2 ish|
|buttons_state[button]|part of the debouncing|few times|
|pins[button]|which GP pin is being released|few times|