[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
There are inconsistencies in the Go language with respect to whether or not a
value is defined or not.  Go handles interfaces, pointers and various intrinsic
types differently.  Also, the Go runtime has no awareness of interfaces, only
the method signatures associated with the actual type of an object.  This makes
consistent type checking across different types somewhat problematic.

The reflection utilities provided with this package attempt to address these
issues by defining some functions that use the Go reflect library to define a
simpler mechanism for determining interface type and whether or not a value of
any type is defined.

⚠️  Note: A nil value associated with a specific interface type will lose all
knowledge of the method signatures defined for it when it is passed as an
argument of type any.

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the use
of this utility.
```go
package main

import (
	fmt "fmt"
	uti "github.com/craterdog/go-essential-utilities/v8"
)

// Define an interface type that does nothing much.
type Interface interface {
	DoNothing()
}

// Define a class type that implements the interface.
type Class struct{}

func (v *Class) DoNothing() {
}

func main() {
	// Create a POINTER to the interface (it must be a pointer).
	var target *Interface

	// Create a nil pointer to the interface.
	var pointer Interface // A nil pointer is passed as type "any".
	fmt.Printf(
		"Nil pointer is defined: %v\n",
		uti.IsDefined(pointer),
	)
	fmt.Printf(
		"Nil pointer implements target interface: %v\n\n",
		uti.ImplementsInterface(pointer, target),
	)

	// Create an instance of the class.
	pointer = &Class{}
	fmt.Printf(
		"Class pointer is defined: %v\n",
		uti.IsDefined(pointer),
	)
	fmt.Printf(
		"Class pointer implements target interface: %v\n\n",
		uti.ImplementsInterface(pointer, target),
	)

	// Create some strings.
	var empty string
	var greeting = "Hello World!"
	fmt.Printf(
		"Empty string is defined: %v\n",
		uti.IsDefined(empty),
	)
	fmt.Printf(
		"Greeting string is defined: %v\n\n",
		uti.IsDefined(greeting),
	)

	// Create a nil any pointer.
	var anything any
	fmt.Printf(
		"Anything pointer is defined: %v\n",
		uti.IsDefined(anything),
	)
	fmt.Printf(
		"Anything pointer implements target interface: %v\n\n",
		uti.ImplementsInterface(anything, target),
	)
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/4ZMnzo078tp)
