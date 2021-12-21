This is for Combos

* If you need to include two buttons pressed then use brackets like this: ````  [Keycode.LEFT_CONTROL, Keycode.A] ````

* If you need the key to enter two different keys at the same time then you may replace the Key Sequence for that Key with something that follows the pattern of:
```` [ Keycode.LEFT_CONTROL, Keycode.C ] ```` (this would make it a copy button)  Please note that in this example the order of the key presses may matter.

*Note* Keycode.CONTROL is *not* Keycode.LEFT_CONTROL

(Keycode.CONTROL is a more advanced feature that has not yet been added in a useful way to this code.)