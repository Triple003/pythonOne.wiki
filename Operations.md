# Operations
An operation combines two input values to produce an output. To use an operation use the ```op``` function:
```
op(val1, op, val2)
```
```op``` (the argument, not the function) can be ```+```, ```-```, ```*```, ```/```, ```==```, ```!=```, ```>```, or ```<```.<br>
```+``` adds ```val1``` and ```val2```. Note ```val1``` or ```val2``` can be strings.<br>
```-``` subtracts ```val1``` and ```val2```.<br>
```*``` multiplies ```val1``` and ```val2```.<br>
```/``` divides ```val1``` and ```val2```.<br>
```==``` evaluates to "True" if ```val1``` and ```val2``` are equal.<br>
```!=``` evaluates to "True" if ```val1``` and ```val2``` are _not_ equal.<br>
```>``` evaluates to "True" if ```val1``` is greater than ```val2```.<br>
```<``` evaluates to "True" if ```val1``` is less than ```val2```.<br>
Example usage: ```op(int_(1), "+", int_(1))``` (1 + 1)
## An example
```
from pythonOne import *

program = Program("py")
program.set_current_program()

with start():
    new_var("one_plus_one", int_type(), op(int_(1), "+", int_(1))) # 2
    new_var("two_times_point_five", float_type(), op(float_(2), "*", float_(0.5))) # 1
    new_var("hello_world", str_type(), op(str_("hello"), "+", str_("world"))) # helloworld
    new_var("less_than", bool_type(), op(int_(-1), "<", int_(1))) # True
    new_var("equals", bool_type(), op(int_(0), "==", int_(1))) # False

program.build()
```