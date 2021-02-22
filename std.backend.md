# Backend for library.
fn int puts string str  
fn void exit int exitCode 
fn void contextRestore ContextData context --longjmp
fn int contextSave ContextData context --setjmp
fn void file_close void* file 
fn int execute string cmd  
fn void* realloc void* p ulong size  
fn void* file_open string name string mode  
fn void free void* p  
fn memory file_read void* file byte* p memory size
fn memory file_write void* file byte* p memory size  
fn bool file_eof void* file
fn int file_flush void* file
fn int file_setBuffer void* file byte* buffer int mode memory size
fn bool contextSave Context context #saves function context to context
fn void contextRestore Context context #restores function context
void* stderr
void* stdin
void* stdout
## cstruct ContextData
Implementation defined.
## mode arguments for file_setBuffer 
int IO_NO_BUFFER  #disables buffer  
int IO_FULL_BUFFER #buffer is flushed when full  
int IO_LINE_BUFFER #buffer is flushed on new_line  