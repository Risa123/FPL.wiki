
## void
The void type.
## Numbers
integer numbers
base unsigned signed
byte ubyte sbyte
short ushort sshort
int  uint sint
long ulong slong
All standart operators supported.
Integer numbers have toString method.
Floating point types are float and double.

## bool
Operators !,&&,&,|,||,==,!= are supported.  
fn string toString converts bool to string  
## string
fn char set <int i char c> sets character.  
fn char get <int i> returns character at i index.    
fn uint getLength returns length of string.     
fn bool ==<string str> compares string to another.    
fn string +<string str> concatiates this and str and returns new resulting string.  
## char
Represents ascii char can be casted to integer numbers and vice-versa.  
Operators == and != are supported.  
fn bool isDigit checks if char is digit.   
fn bool isControl checks if char is control character.   
fn bool isLetter checks if char is letter.   
fn bool isUpper checks if char is in uppercase.  
fn bool isLower checks if char is in lowercase.  
fn bool isHexDigit checks if char could be part of hexadecimal digit.  
fn bool isBlank checks if char is space or tabulator.  
fn bool isPunct checks if char is punctuation character.  
fn char toLower converts char to lowercased one.  
fn char toUpper converts char to uppercased one.  
fn string toString converts char to string
## pointers
Declared in format (type)* * is part of type name. Supports pointer arithmetic. 
Can be cast to string.
method drf used for dereference if pointer is functional  it is used as function call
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