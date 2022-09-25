Basic module imported automatically into all modules.

# class Thread 
## this string name
## void setName string name 
## string getName  
## setExceptionHandler ExceptionHandlerType exceptionHandler  

# ExceptionHandlerType   
Function pointer type.

# class String
## this
## this char* p uint len bool allocated
## since 0.5
Constructs new String instance p characters len length. Last argument determines whatever p will be freed in destructor or not.
### this uint len
Calls this char:alloc[] len, len, true  
## fn char get uint index
Returns character at index.   
## fn void set uint index char c
Puts character at index.  
## fn bool ==   
## fn char* toCString  
Allocates new C string from this one at returns pointer.  
## since 0.5
It was made final.
### fn bool isEmpty
Checks if string is empty.
### fn bool isBlank
Checks if string is blank.
### fn bool isEmptyOrBlank
Checks if string is empty or blank.
### fn char* getData
Returns pointer pointing to memory where characters in this string are located.
### fn bool contains char c
Checks if string contains character (c).
### fn bool contains String str
Checks if string contains (str).
### fn bool isAllocated
Checks if characters in string are allocated in dynamic memory.
### fn bool endsWith String str
Checks if string ends with (str).
### fn bool startsWith String str
Checks if string starts with (str).
### fn String strip
Returns string without all leading and trailing whitespaces.
### fn String substring uint endIndex
Returns substring with ending with (inclusive) endIndex.
### fn String uint startIndex uint endIndex
Returns substring starting with startIndex (inclusive) and ending with endIndex (inclusive).
# class Exception 
## this string message
## virtual string getMessage
## void throw
## since 0.5
This class and all its children have static method throw(String message). This method throw instance of given class with error message (message).
# fn realloc void* p memory newSize
Attempts to resize a block of memory allocated by malloc.
# fn malloc memory size
Allocate a block of memory.  
# fn void print String str  
Prints str to stdout.
# fn void print char c
Prints c to stdout.
# fn int getCStringLen
Returns length of cstring.
## since 0.5
Return type changed to uint.
# since 0.5
## class NumberFormatException
Generic exception thrown by Number:parse methods.
## class IllegalStateException
Generic exception throw when method cannot be successfully called on given instance.
