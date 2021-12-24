Sometimes it's important to press a single specific key.  For example the tab button, you can't just type the word 'tab' and get that key press. You have to change the variable associated with one of the keys to read like this:

````
key_output2 = Keycode.TAB

````
The above code would make button number 2 into a tab over button.  Thats all it would do.  There are many keys that you can do this with. See the guide on variables to learn which ones you can change without feeling anxiety. [variables](https://github.com/lesley-byte/Christmas2021/wiki/On-Notable-Variables)

*note: 'keycode' isn't the same as 'Keycode'*

Here is a dictionary of keypresses to use:

# Letters:

|letter| code     ||letter|code|
|------|----------|-|-----|----------|
|a     | Keycode.A||n     | Keycode.N|
|b     | Keycode.B||o     | Keycode.O|
|c     | Keycode.C||p     | Keycode.P|
|d     | Keycode.D||q     | Keycode.Q|
|e     | Keycode.E||r     | Keycode.R|
|f     | Keycode.F||s     | Keycode.S|
|g     | Keycode.G||t     | Keycode.T|
|h     | Keycode.H||u     | Keycode.U|
|i     | Keycode.I||v     | Keycode.V|
|j     | Keycode.J||w     | Keycode.W|
|k     | Keycode.K||x     | Keycode.X|
|l     | Keycode.L||y     | Keycode.Y|
|m     | Keycode.M||z     | Keycode.Z|

# Numbers:

|number| code         | |keypad number| code|
|------|--------------|--|-------------|-----|
|0     | Keycode.ZERO ||0      |Keycode.KEYPAD_ZERO|
|1     | Keycode.ONE  ||1      |Keycode.KEYPAD_ONE |
|2     | Keycode.TWO  ||2      |Keycode.KEYPAD_TWO |
|3     | Keycode.THREE||3      |Keycode.KEYPAD_THREE|
|4     | Keycode.FOUR ||4      |Keycode.KEYPAD_FOUR|
|5     | Keycode.FIVE ||5      |Keycode.KEYPAD_FIVE|
|6     | Keycode.SIX  ||6      |Keycode.KEYPAD_SIX|
|7     | Keycode.SEVEN||7      |Keycode.KEYPAD_SEVEN|
|8     | Keycode.EIGHT||8      |Keycode.KEYPAD_EIGHT|
|9     | Keycode.NINE ||9      |Keycode.KEYPAD_NINE|

# More Keypad Keys:

|key|Code|
|---|---|
|KEYPAD NUMLOCK| Keycode.KEYPAD_NUMLOCK|
|KEYPAD FORWARD_SLASH| Keycode.KEYPAD_FORWARD_SLASH|
|KEYPAD ASTERISK| Keycode.KEYPAD_ASTERISK|
|KEYPAD MINUS| Keycode.KEYPAD_MINUS|
|KEYPAD PLUS| Keycode.KEYPAD_PLUS|
|KEYPAD ENTER| Keycode.KEYPAD_ENTER|
|KEYPAD PERIOD| Keycode.KEYPAD_PERIOD|
|KEYPAD BACKSLASH| Keycode.KEYPAD_BACKSLASH|
|KEYPAD EQUALS| Keycode.KEYPAD_EQUALS|

# Function Keys:

|key  | code | | key| code |
|-----|-----------|-|---|---|
|F1 | Keycode.F1| |F13| Keycode.F13|
|F2 | Keycode.F2| |F14| Keycode.F14|
|F3 | Keycode.F3| |F15| Keycode.F15|
|F4 | Keycode.F4| |F16| Keycode.F16|
|F5 | Keycode.F5| |F17| Keycode.F17|
|F6 | Keycode.F6| |F18| Keycode.F18|
|F7 | Keycode.F7| |F19| Keycode.F19|
|F8 | Keycode.F8| |F20| Keycode.F20|
|F9 | Keycode.F9| |F21| Keycode.F21|
|F10| Keycode.F10| |F22| Keycode.F22|
|F11| Keycode.F11| |F23| Keycode.F23|
|F12| Keycode.F12| |F24| Keycode.F24|

# MISC CHARACTERS 
(punctuation, math operands, symbols):

|key|code|
|---|----|
|backslash|Keycode.BACKSLASH|
|comma|Keycode.COMMA|
|equals|Keycode.EQUALS|
|forward slash|Keycode.FORWARD_SLASH|
|grave accent|Keycode.GRAVE_ACCENT|
|left bracket|Keycode.LEFT_BRACKET|
|minus|Keycode.MINUS|
|period|Keycode.PERIOD|
|pound|Keycode.POUND|
|quote|Keycode.QUOTE|
|right bracket|Keycode.RIGHT_BRACKET|
|semicolon|Keycode.SEMICOLON|

# Modifier keys 
(Advanced use keys may not work with the code at this time. However, these do exist.)

|key|code|comments|
|---|----|--------|
|alt|Keycode.ALT| normal use|
|caps lock|Keycode.CAPS_LOCK| normal use|
|command|Keycode.COMMAND| advanced use|
|control|Keycode.CONTROL| advanced use|
|gui|Keycode.GUI| advanced use|
|left alt|Keycode.LEFT_ALT| normal use|
|left control|Keycode.LEFT_CONTROL| normal use|
|left gui|Keycode.LEFT_GUI| advanced use|
|left shift|Keycode.LEFT_SHIFT| normal use|
|right alt|Keycode.RIGHT_ALT| normal use|
|right control|Keycode.RIGHT_CONTROL| normal use|
|right gui|Keycode.RIGHT_GUI| advanced use|
|right shift|Keycode.RIGHT_SHIFT| normal use|
|shift|Keycode.SHIFT| normal use|

# Navigation:

|key|code|
|---|----|
|backspace|Keycode.BACKSPACE|
|delete/forward delete|Keycode.DELETE|
|down arrow|Keycode.DOWN_ARROW|
|end|Keycode.END|
|enter|Keycode.ENTER|
|escape|Keycode.ESCAPE|
|home|Keycode.HOME|
|insert|Keycode.INSERT|
|left arrow|Keycode.LEFT_ARROW|
|page down|Keycode.PAGE_DOWN|
|page up|Keycode.PAGE_UP|
|pause/break|Keycode.PAUSE|
|power|Keycode.POWER|
|print screen|Keycode.PRINT_SCREEN|
|return|Keycode.RETURN|
|right arrow|Keycode.RIGHT_ARROW|
|scroll lock|Keycode.SCROLL_LOCK|
|space|Keycode.SPACE|
|spacebar|Keycode.SPACEBAR|
|tab|Keycode.TAB|
|up arrow|Keycode.UP_ARROW|
|windows|Keycode.WINDOWS|

# Unknown Utility
|key|code|
|---|----|
|application|Keycode.APPLICATION|
|option|Keycode.OPTION|
