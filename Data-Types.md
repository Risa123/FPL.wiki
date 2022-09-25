
## void
The void type.
## Numbers
integer numbers
base unsigned signed
byte ubyte sbyte
short ushort sshort
int  uint sint
long ulong slong
All standard operators supported.
Integer numbers have toString method.
Floating point types are float and double.
### since 0.5
Floating point types also have toString. In this case argument can change decimal precision from 1 to 9.   
NAN,POSITIVE_INFINITY and NEGATIVE_INFINITY fields added to floating point numbers.
## bool
Operators !,&&,&,|,||,==,!= are supported.  
fn string toString converts bool to string  
### since 0.5
Tertiary operator (expression)?(expression),(expression) added.
## char
Represents ascii char can be cast to integer numbers and vice-versa.  
Operators == and != are supported.  
fn bool isDigit checks if char is a digit.   
fn bool isControl checks if char is control character.   
fn bool isLetter checks if char is letter.   
fn bool isUpper checks if char is in uppercase.  
fn bool isLower checks if char is in lowercase.  
fn bool isHexDigit checks if char could be part of a hexadecimal digit.  
fn bool isBlank checks if char is space or tabulator.  
fn bool isPunct checks if char is punctuation character.  
fn char toLower converts char to a lowercased one.  
fn char toUpper converts char to uppercased one.
fn bool isLower checks if character is upper case  
fn bool isUpper checks if character is lower case    
fn string toString converts char to string
### since 0.5
toLower renamed to toLowerCase  
toUpper renamed to toUpperCase  
isLower renamed to isLowerCase  
isUpper renamed to isUpperCase  
## pointers
Declared in format (type)* * is part of type name. Supports pointer arithmetic. 
Can be cast to string.
method drf used for dereference if the pointer is functional, it is used as a function call
## memory
Represents memory address or size.
## all classes
fn memory getInstanceSize
returns memory size of instance  
fn type* alloc  
Allocates for one value of type and returns pointer to it.  
fn type* alloc[] memory size   
Allocates memory for array of type values and returns pointer to it.  
## instance types
getObjectSize
return memory size of object
## enum types
Methods == and != to compare instances.  
Method id returns ubyte value of instance.  
## interface types
### since 0.5
getObjectSize returns object size.