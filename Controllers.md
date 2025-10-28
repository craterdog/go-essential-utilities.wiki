<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
A controller is an object that implements a finite state machine that can be
used to control the processing of events.

![State Machine](https://raw.githubusercontent.com/wiki/craterdog/go-essential-utilities/docs/images/StateMachine.jpg)

This example shows a state machine consisting of three (valid) states with three
event types, showing the possible state transitions caused by each event.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-essential-utilities/docs/images/ControllerClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the use
of controller agents.

```go
package main

import (
	fmt "fmt"
	uti "github.com/craterdog/go-essential-utilities/v8"
)

const (
	invalid uti.State = iota
	available
	processing
	completed
)

const (
	none uti.Event = iota
	message
	result
	reset
)

func main() {
	// Define the set of possible events.
	var events = []uti.Event{message, result, reset}

	// Define the possible state transitions.
	var transitions = map[uti.State]uti.Transitions{
		available:  uti.Transitions{processing, invalid, available},
		processing: uti.Transitions{invalid, completed, available},
		completed:  uti.Transitions{invalid, invalid, available},
	}

	// Create a new controller using the events and transitions.
	var controller = uti.Controller(events, transitions)

	// Process various events.
	fmt.Println("Initial state:", controller.GetState())
	fmt.Println("Processing 'message' event transitions to state:", controller.ProcessEvent(message))
	fmt.Println("Processing 'result' event transitions to state:", controller.ProcessEvent(result))
	fmt.Println("Processing 'reset' event transitions to state:", controller.ProcessEvent(reset))
}
```
