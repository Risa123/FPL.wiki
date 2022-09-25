## class FileHandler Closeable
protected void* handle  
this string name char* mode  
fn void close

## class FileWriter FileHandler Writable
this string name  
fn void write byte* p memory size
### since 0.5
**fn void flush**  
Flushes the buffer.

## class FileReader FileHandler Readable
this string name  
fn void read byte* p memory size  
fn bool ready

## DirectoryStream
this string name
fn String read  
fn long tell  
fn void seek long loc  
fn void reset  
fn bool ready  
fn void close  

## isDirectory String path
## isFile String path