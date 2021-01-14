
## interface Closeable
fn void close

## interface Readable Closeable
fn void read byte* p memory size  
fn bool ready

## interface Writable Closeable
fn void write byte* p memory size

## class IOException Exception
this string message