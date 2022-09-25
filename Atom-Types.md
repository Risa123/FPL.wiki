## Identifier
An Identifier is any atom which is not of another type.
## String
Text inside double quotes. Currently, only ASCII chars are allowed.
## Character
In format $ character. This includes control characters. Space is written as $\s.
## Numbers
Floating point number without type character is literal of type double. The only allowed type character for floating point numbers is F for float literals (1.0F).
An integer number without type char is a literal of type uint or if signed sint.  
Hexadecimal Numbers are supported.
Type characters for integer numbers:  
type character;signed;unsigned  
B sbyte ubyte  
S sshort ushort  
L slong ulong
### since 0.5
D double

## Special Atoms
Special atoms are ARGS_END, ARG_SEPARATOR and CLASS_SELECTOR represented by ; , and : respectively.
