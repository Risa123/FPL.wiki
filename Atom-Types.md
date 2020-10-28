## Identificator
An Identificator is any atom which is not of another type.
## String
Text inside of double quotes. Currently only ascii chars are allowed.
## Character
In format $character. This includes control characters.
## Numbers
Floating point number without type character is literal of type double. Only allowed type character for floating point numbers is F for float literals (1.0F).
Integer number without type char is literal of type uint or if signed sint.  
Type characters for integer numbers:  
type character;signed;unsigned  
B sbyte ubyte  
S sshort ushort  
L slong ulong
Hexadecimal Numbers are supported.

## Special Atoms
Special atoms are ARGS_END and ARG_SEPARATOR reprsented by ; and , respectivelly.
0.0.5 introduces a new one CLASS_SELECTOR represented by : .
