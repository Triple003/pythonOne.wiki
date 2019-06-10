# Input and Ouput
## Printing stuff and reading input
```
printit(value)
read_input()
```
```printit(value)``` prints ```value``` to the console.<br>
```read_input()``` reads the input from the console (like Python's ```input()```)
## Saving and Restoring
```
save_setting(key, value)
load_setting(key, var, default_value='""')
```
```save_setting()``` saves ```key``` and ```value``` into your drive.<br>
```load_setting(key, var, default_value='""')``` loads the value of ```key```into ```var```. If ```key``` doesn't exist the ```default_value``` will be loaded into ```var```.
## An example
### # 1
```
from pythonOne import *

program = Program("py")
program.set_current_program()

with start():
    printit(str_("Type something:"))
    new_var("stuff", str_type(), read_input())
    save_setting(str_("some_stuff"), "stuff")
program.build()
```
First, as always, we import pythonOne, create a program, and ```start()```:
```
from pythonOne import *

program = Program("py")
program.set_current_program()

with start():
```
Next, we print ```Type something``` to the console