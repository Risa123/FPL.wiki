# Backend for library.
fn int puts string str  
fn void exit int exitCode 
fn void contextRestore ContextData context --longjmp
fn int contextSave ContextData context --setjmp
fn void fileClose void* file 
fn int execute string cmd  
fn void* realloc void* p ulong size  
fn void* fileOpen string name string mode  
fn void free void* p  
fn memory fileRead void* file byte* p memory size  
fn memory fileWrite void* file byte* p memory size    
fn bool fileEof void* file  
fn int fileFlush void* file   
fn int fileSetBuffer void* file byte* buffer int mode memory size
fn bool contextSave Context context #saves function context to context
fn void contextRestore Context context #restores function context   
void* stderr  
void* stdin  
void* stdout
## typedef ContextData
Implementation defined.
## mode arguments for fileSetBuffer 
int IO_NO_BUFFER  #disables buffer  
int IO_FULL_BUFFER #buffer is flushed when full  
int IO_LINE_BUFFER #buffer is flushed on new_line  