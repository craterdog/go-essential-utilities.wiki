[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
The string utilities provided with this package provide a canonical way to
format any type of value defined in Go.  It handles hierarchies of values by
indenting each level by four spaces.  This is something the Go native `Stringer`
interface cannot do since the `String()` method takes no arguments that can be
used to figure out its context within the hierarchy.

The utilities also handle some of the tedious higher-level string manipulations
that are needed when doing template-based code generation.

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the use
of this utility.
```go
package main

import (
	fmt "fmt"
	uti "github.com/craterdog/go-essential-utilities/v8"
)

// Create all types of values.
var booleanFalse = false
var booleanTrue = true
var byte16 = byte(16)
var rune1024 = rune(1024)
var uint85 = uint8(5)
var int13 = 13
var float = 1.23e10
var complex4 = 4 + 0i
var complex5i = 5i
var greeting = "Hello World!"
var array = []int{1, 2, 3}
var mapOfAny = map[string]any{
	"false":     booleanFalse,
	"true":      booleanTrue,
	"byte":      byte16,
	"rune":      rune1024,
	"imaginary": complex5i,
	"int":       int13,
	"uint":      uint85,
	"float":     float,
	"real":      complex4,
	"string":    greeting,
	"array":     array,
}

func main() {
	// Format the nested map values.
	fmt.Printf(
		"Map[any]: %s\n\n",
		uti.Format(mapOfAny),
	)

	// Generate the plurals of different types of words.
	var plural = uti.MakePlural("cat")
	fmt.Printf("The plural of cat: %s\n", plural)

	plural = uti.MakePlural("mess")
	fmt.Printf("The plural of mess: %s\n", plural)

	plural = uti.MakePlural("box")
	fmt.Printf("The plural of box: %s\n", plural)

	plural = uti.MakePlural("quiz")
	fmt.Printf("The plural of quiz: %s\n", plural)

	plural = uti.MakePlural("dish")
	fmt.Printf("The plural of dish: %s\n", plural)

	plural = uti.MakePlural("sky")
	fmt.Printf("The plural of sky: %s\n", plural)

	plural = uti.MakePlural("wolf")
	fmt.Printf("The plural of wolf: %s\n\n", plural)

	// Transform a mixed case word into different cases.
	var mixedCase = "helloWorld"
	var lowerCase = uti.MakeLowerCase(mixedCase)
	fmt.Printf("The lowercase of helloWorld: %s\n", lowerCase)

	var snakeCase = uti.MakeSnakeCase(mixedCase)
	fmt.Printf("The snake-case of helloWorld: %s\n", snakeCase)

	var upperCase = uti.MakeUpperCase(mixedCase)
	fmt.Printf("The UpperCase of helloWorld: %s\n", upperCase)

	var allCaps = uti.MakeAllCaps(mixedCase)
	fmt.Printf("The ALLCAPS of helloWorld: %s\n\n", allCaps)

	// Define a template.
	const template = `
	<mixedName>
	<mixedName_>
	<~mixedName>
	<~mixed-name>
	<MixedName>
	<~MixedName>
	<~MIXED_NAME>
`

	// Replace all instances of a person's name in a template with its corresponding case.
	var result = uti.ReplaceAll(template, "mixedName", "derkNorton")
	fmt.Printf("The template filled in with 'derkNorton: %s\n", result)

	// Replace all instances of a type name in a template with its corresponding case.
	result = uti.ReplaceAll(template, "mixedName", "string")
	fmt.Printf("The template filled in with 'string: %s\n", result)
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/P-MLFCxBm-S)
