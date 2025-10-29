[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
Cryptographically secure random numbers are used in many security applications.
The random number generation utilities provided by this package are able to
generate the following:
 * Booleans
 * Ordinal Numbers in the Range `[1..maximum]`
 * Probabilities in the Range `(0.0..1.0]`
 * Bytes as a Byte Array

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
	// Generate a random boolean value.
	var boolean = uti.RandomBoolean()
	fmt.Printf("Random Boolean: %v\n", boolean)

	// Generate a random ordinal number [1..maximum].
	var maximum uint = 100
	var ordinal = uti.RandomOrdinal(maximum)
	fmt.Printf("Random Ordinal: %v\n", ordinal)

	// Generate a random probability (0.0..1.0].
	var probability = uti.RandomProbability()
	fmt.Printf("Random Probability: %v\n", probability)

	// Generate a random byte array.
	var bytes = uti.RandomBytes(8)
	fmt.Printf("Random Bytes: %v\n", bytes)
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/rXCyEv-kObD)
