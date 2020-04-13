# PythonHelper.modifiedTools

## Description

This module contains modified, preexisting python functions. The modifications add a few features to already existing python functions.

***

# pythonHelper.modifiedTools.Input(quitWord)

## description

A modified `input` function that allows you to add functions that will automatically run if they are encountered.

#### example

###### input
```python3
import PythonHelper

def Purplefunc(input): #function is passed the value of the input function
    print("AIR IS PURPLE")

Inputer = PythonHelper.modifiedTools.Input("quit") #assign quit() to the word "quit"
Inputer.addFunction("purple",Purplefunc) #assign the Purplefunc function to the word "Purple"

while True: #a loop that uses the modifiedTools.Input() function
    Inputer.input("input: ")
```

###### output

```python
>>input: Purple
>>AIR IS PURPLE
>>input: quit
#file has quit(I don't remember the actually quit message it gives in vs code)
```

## functions

### pythonHelper.modifiedTools.Input().input(*args)

This function works just like the default `input()` function except for when it has gotten the user input. After collecting input from the user it checks to see if it can find a match in a list of names. When it finds a match it will run the function associated with the name.

### pythonHelper.modifiedTools.Input().addFunction(name, function)

This will allow you to add to a list of names and functions. This list will be iterated over when calling the ``pythonHelper.modifiedTools.Input().input(*args)``.

***

