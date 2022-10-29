# if
Arguments are if (condition) (block) (optional else block or another if)
# while
Arguments are while (condition) (block)
# nil
Returns null pointer.
# true and false
Return their respective boolean values.
# return
Used in functions for returning.
# (modifier)
Arguments are (modifier) (block or function expression). Applies modifier.
# var
Used for variable declaration. Arguments are var (variable name) (expression). Type is inferred from expression. Declarations of individual variables are separated by END_ARGS.
# fn
Used for function declaration. Arguments are fn (return type) (name)(optional (:list of attributes)) (list of arguments in format (type) (name))(block/= expression).
# fpointer
Declares function pointer type arguments are fpointer (return type) (name) (function arguments)
The last argument is optional if certain modifiers are applied.
# use
Used for module importing. Arguments are use (block of statement lists with module names or list of module names on one line).
# class
Declares class. Can contain fields and methods and constructor. All methods have this variable to access instance fields.
Arguments for function are class (name) (optional: ;(template type arguments);) (optional: parent type and or list of interfaces to implement).
## template
declaration of template class:  
class (name);(names of template arguments){  

}  
to inherit:
class (name);(names of template arguments; (parents){  
}   
## this
Used to write constructor same as fn without name and return type. Cannot be native. If arguments are ended by ARGS_END they can be followed by call to
constructor of parent type.  
Example:
 this (arguments);(parent constructor arguments) (optional block)

# []
Declares static array. Arguments are [] (type) (name) (optional definition). Currently, declares a pointer.

# interface
Declares interface. An interface can only declare methods which are automatically abstract, so there is no need to do so explicitly.

# main
Used to declare main function. Can only be used in main module. Requires int as return.  
If it doesn't contain return, then it implicitly returns zero. Variables (int argc) and (String* args) are available to access program arguments.
# struct
Declares structure. 
Usage: struct (identifier) (optionaly: align number of bytes for memory alignment or no argument){  
 (attribute declaration)  
}    
Has the same abilities as class, but it cannot inherit or have virtual methods.
# compIf (condition) (value)
Compiles statement/block if is condition is true. When condition name begins is ! condition is inverted.
## since 0.5
Can have else and else-if block in same manner regular if does.
## flag 
Compiles if flag is present.    
## isPrimitive (type)  
Compiles if type is primitive.
## isInstance (type)  
Check if type is instance type.  
## os (os name)
Check if program is being compiled on (os name). Valid os names are windows, linux, osx, solaris
## arch (name)
Checks if programs is being compiled on (arch name). Valid architecture names are x86, x64 and ia64.
# alias (name) (function)  
Creates alias (name) for (function).   
# typedef (name) (original type / [] (len) (original type))  
Creates new type from (original type).   
# try-catch-finally
Usage:   
try{     
}catch (exception type or nothing when catch all exceptions)    
 Exceptions are stored in variable ex.    
}finally{   
  
} (optional)     
## since 0.5 
Exception variable is a pointer.
# asm "(line of assembly code)"   
Inline assembler. Doesn’t support multiline code.  
# since 0.5
## for (variable name, number of iterations)
For loop. Number of iterations will be stored in (variable name) and will go for (number of iterations).