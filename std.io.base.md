
## interface Closeable
fn void close

## interface Readable Closable
fn void read byte* p memory size  
fn bool ready

## interface Writable Closable
fn void read byte* p memory size

## class IOException Exception
this string message