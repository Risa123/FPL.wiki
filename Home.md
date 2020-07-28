# FPL programming language documentation
Name of this language is FPL(Function processing Language). Reason for this name is, than is was original meant as Lisp dialect. So the syntax can be diveded to lists and atoms. One of problems of lisp is a large amount of parathesises. This language has two types of lists. Block lists and statement lists. The block list is written inside of curly brackets. Statement lit is by new line.
Example:
{ <statement list>}
{
 <statement list>
 <statement list>
}
The reason why this is not a Lisp dialect is that one list does'nt equal one function. When list is translated one atom is taken as function. The function will take its arguents and then the cycle repeats.
