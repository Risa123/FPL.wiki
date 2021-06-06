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
Constructs new String instance p characters len length. Last argument determines whatever p will be freed in destructor or not.  
## fn char get uint index
Returns character at index.   
## fn void set uint index char c
Puts character at index.  
## fn bool ==   
## fn char* toCString  
Allocates new C string from this one at returns pointer.  

# class Exception 
## this string message
## virtual string getMessage
## void throw

# fn realloc void* p memory newSize
Attempts to resize a block of memory allocated by malloc.
# fn malloc memory size
Allocate a block of memory.  
# fn void print String str  
Prints str to stdout.
# fn void print char c
Prints c to stdout.