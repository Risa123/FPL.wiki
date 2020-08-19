## class FileHandler Closeable
protected void* handle  
this string name string mode  
fn void close

## class FileWriter FileHandler Writable
this string name  
fn void write byte* p memory size

## class FileReader FileHandler Readable
this string name  
fn void read byte* p memory size  
fn bool ready

## interface Closeable
fn void close

## interface Readable
fn void read byte* p memory size  
fn bool ready

## interface Writable
fn void read byte* p memory size