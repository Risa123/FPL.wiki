# (variable)
Represent variables. Can use "variable methods". 
"variable methods"
= <expression> redefines variable
& returns pointer to variable
Number variables have +=,-=,*=,/=,++,-- and postfixed p+ and p-. (As of 0.5 there is no difference between postfix and prefix due to bug) If integer, they also have %=. Pointers have drf= aka. Dereference and define variable method. If not followed by END_ARGS next identifier will be considered method call. 

# (class)
Used for instance declarations. Except that : (CLASS_SEPARATOR) is used for accessing static fields.
Instance variable declaration:  
(class) (variable name) optionally init (arguments for constructor)    
All classes have these static methods:
 size returns type's size
 new dynamically allocates new instance
# (type)
Used for variable declaration. Arguments are (type)  (va1) (optional definition);(var2) (optional defintion)..
Native variables cannot have definition.

# (function)
Represents declared functions.

# &(function)
Used to get function pointers.