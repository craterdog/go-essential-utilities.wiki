[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
The file system utilities provided by the native `os` package are very flexible
and return an `error` result along with any expected results.  But in well
designed code, file system errors are rare and generally require some user
intervention to resolve.  Also, the native file system functions work only with
bytes when we often deal with the contents of files as strings.

The file system utilities in this package work with strings instead of bytes and
remove the `error` result—and instead issue a `panic()` with any resulting file
system error that occurs.  Here are some examples showing their use:

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the use
of this utility.
```go
package main

import (
	fmt "fmt"
	uti "github.com/craterdog/go-essential-utilities/v8"
)

func main() {
	var directory = uti.HomeDirectory() + "uti-test/"
	var filename = directory + "Hello.txt"

	// Make sure the directory exists.
	if !uti.PathExists(directory) {
		uti.MakeDirectory(directory)
	}

	// Create a new file in that directory.
	var contents = "Hello World!\n"
	uti.WriteFile(filename, contents)

	// Read the contents of the file.
	contents = uti.ReadFile(filename)

	// Remove the file.
	uti.RemovePath(filename)

	// Recreate the directory with no files or subdirectories in it.
	uti.RemakeDirectory(directory)
}
```
