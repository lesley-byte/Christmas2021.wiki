# 1. " I updated the code.py file and then it stopped working"

    * Open code.py in Mu
    * Check to code.py for any red highlighted lines
    * Check formatting
    * Open 'Serial'/'REPL'
    * Hit 'Save' and see what shows at the bottom in the CircuitPython REPL box.

![image](https://user-images.githubusercontent.com/60296103/147365779-817b0b7f-9e1d-482f-97f8-8ecc9e1cbdc5.png)
Above picture is an example of a formatting/syntax error.  Do you see it?  
 * the repl tells you to look at line 22
 * the red highlight at line 22
 * ```` key_output1 = "email@email.com ````  should be ```` key_output1 = "email@email.com" ````

![image](https://user-images.githubusercontent.com/60296103/147366026-e008a0fb-47cc-4206-86f2-e659e1abf2fb.png)
Above picture is another example of a formatting/syntax error. Do you see it?
* the repl tells you its in line 31... but actually its not
* there is no highlight
* answer:
 ```` 
key_output2 = """
Dear ,
It has come to my attention that you are in need of additional suppies for the confrence room.
John has been notified and this matter will be resolved quickly.
- Your Name  
````

### should really be:

````
key_output2 = """
Dear ,
It has come to my attention that you are in need of additional suppies for the confrence room.
John has been notified and this matter will be resolved quickly.
- Your Name
"""   
````  
*its missing the second set of triple quotes*

![image](https://user-images.githubusercontent.com/60296103/147366371-d6d596c9-acf3-46c5-84ba-0394ae06745f.png)
The above error is really tricky. Its a name error. Do you see it?

* The repl mentions line 22 but also that 'keycode' is not defined.
* Answer:  ```` keycode ```` should be ```` Keycode ````

# 2. It just shows as a usb drive and I somehow deleted everything
    * Time to reflash it.  You may have lost some code but you can repair it and start over.
# 3. It doesn't show as a usb drive
    * Time to reflash it.  You may have lost some code but you can repair it and start over.
# 4. "I completely messed up code.py and I'm frustrated"
    * Call me
    * Or just replace the contents of your code.py file with the contents of the code.py file 
in the main folder of this github and start again