# Mix it up!

* complex commands! we make a list of dictionary entries for each command
 each line has 'keys' which is either a single key, a list of keys, or a string
 then the 'delay' is in seconds, since we often need to give the computer a minute
 before doing something!
 this will open up a notepad in windows, and ducky the user:
````
key_output5 = (
   {'keys': Keycode.GUI, 'delay': 0.1},
   {'keys': "notepad\n", 'delay': 1},  # give it a moment to launch!
   {'keys': "YOU HAVE BEEN DUCKIED!", 'delay': 0.1},
   {'keys': (Keycode.ALT, Keycode.O), 'delay': 0.1},  # open format menu
   {'keys': Keycode.F, 'delay': 0.1},  # open font submenu
   {'keys': "\t\t100\n", 'delay': 0.1},  # tab over to font size, enter 100
)
````