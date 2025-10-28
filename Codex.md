[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
Often binary data needs to be encoded into text strings for easier transport and
storage, and then decoded back into its original binary form.  The
encoding/decoding utilities provided by this package handle the following base
conversions:
 * Base 16 (hexadecimal): `'0'..'9' 'a'..'f'`
 * Base 32: `'0'..'9' 'A'..'D' 'F'..'H' 'J'..'N' 'P'..'T' 'V'..'Z'`
 * Base64: `'A'..'Z' 'a'..'z' '0'..'9' '+' '/'`

Note that the base 32 mapping eliminates four vowels to reduce the likelihood of
generating an offensive string of characters.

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
	// Generate some random bytes.
	var bytes = uti.RandomBytes(6)

	// Encode and decode the bytes using base 16.
	var base16 = uti.Base16Encode(bytes)
	fmt.Printf("Base16: %s\n", base16)
	bytes = uti.Base16Decode(base16)
	fmt.Printf("Bytes: %v\n\n", bytes)

	// Encode and decode the bytes using base 32.
	var base32 = uti.Base32Encode(bytes)
	fmt.Printf("Base32: %s\n", base32)
	bytes = uti.Base32Decode(base32)
	fmt.Printf("Bytes: %v\n\n", bytes)

	// Encode and decode the bytes using base 64.
	var base64 = uti.Base64Encode(bytes)
	fmt.Printf("Base64: %s\n", base64)
	bytes = uti.Base64Decode(base64)
	fmt.Printf("Bytes: %v\n\n", bytes)
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/MwJnVuT99Vp)
