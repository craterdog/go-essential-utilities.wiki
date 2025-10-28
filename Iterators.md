[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
An iterator is an object that operates on an array of values. It has a ratchet
based system that locks into the slots between the values in the array. At each
slot the `Iterator[Value]` has access to the _previous_ value and _next_ value
in the array (assuming they exist). The slot at the start of the collection has
no previous value, and the slot at the end of the collection has no next value.

![Slots](https://raw.githubusercontent.com/wiki/craterdog/go-essential-utilities/docs/images/Slots.jpg)

Each slot can be assigned a numeric label that specifies the number of values
that appear in the array prior to that particular slot. The label for the
slot before the first value in the array is always 0. The label after the last
value in the array is assigned the number of values in the array.

![Empty](https://raw.githubusercontent.com/wiki/craterdog/go-essential-utilities/docs/images/Empty.jpg)

For an empty array, both the starting and ending slots are assigned a label
of 0 since _neither_ slot has any values appearing before it in the array.

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of an `Iterator[Value]`.

```go
package main

import (
	fmt "fmt"
	uti "github.com/craterdog/go-essential-utilities/v8"
)

func main() {
	// Create an interator from an array.
	var iterator = uti.Iterator[string](
		[]string{"foo", "bar", "baz"},
	)

	// Iterate over the values in order.
	fmt.Println("The array values in order:")
	for iterator.HasNext() {
		var value = iterator.GetNext()
		fmt.Println("    value:", value)
	}
	fmt.Println()

	// Go to a specific value in the array.
	iterator.SetSlot(2)
	var value = iterator.GetPrevious()
	fmt.Println("The second value in the array is:", value)
	fmt.Println()

	// Iterate over the values in reverse order.
	fmt.Println("The array values in reverse order:")
	iterator.ToEnd()
	for iterator.HasPrevious() {
		var value = iterator.GetPrevious()
		fmt.Println("    value:", value)
	}
	fmt.Println()
}
```
The resulting output is:
```
The array values in order:
    value: foo
    value: bar
    value: baz

The second value in the array is: bar

The array values in reverse order:
    value: baz
    value: bar
    value: foo

```
[Try it out in the Go Playground...](https://go.dev/play/p/7QYnzLvvIS3)
