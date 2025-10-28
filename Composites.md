[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
The low-level Go data structures like arrays, slices and maps are just that:
low-level.  There are built-in language operations that help with copying and
comparing arrays and maps but it often requires multiple steps just to copy one
of them or compare them to see if they are really equal.  Part of the problem is
that the native Go map is not deterministic even across runs with the same
key-value pairs.  This requires some additional care when dealing with them.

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
	// Copy an array and compare.
	var a1 = []int{1, 2, 3}
	var a2 = uti.CopyArray(a1)
	if uti.ArraysAreEqual(a1, a2) {
		fmt.Println("The arrays are equal.")
	}

	// Combine two arrays.
	var a3 = uti.CombineArrays(a1, a2)
	fmt.Printf("The combined arrays are %s\n", uti.Format(a3))

	// Copy a map and compare.
	var m1 = map[string]int{
		"one":   1,
		"two":   2,
		"three": 3,
	}
	var m2 = uti.CopyMap(m1)
	if uti.MapsAreEqual(m1, m2) {
		fmt.Println("The maps are equal.")
	}

	// Combine two maps.
	m2["four"] = 4
	var m3 = uti.CombineMaps(m1, m2)
	fmt.Printf("The combined maps are %s\n", uti.Format(m3))
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/-TVSXaKsIJ5)
