
## interface Closeable
fn void close

## interface Readable Closeable
fn void read byte* p memory size  
fn bool ready

## interface Writable Closeable
fn void write byte* p memory size

## class IOException Exception
this string message  

## class DataReader Readable  
fn void close
fn void byte* p memory size   
fn char readChar  

## class DataWriter Writable   
fn void close   
fn void writeString String str  
### since 0.5
writeString renamed to write

