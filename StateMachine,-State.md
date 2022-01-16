# StateMachine Overview
The StateMachine node implements a state machine where it's child nodes represent the states.  The script for the child nodes must also derive from the State class.

## Properties
### Debug
If true, then state machine activity is printed to the output.
### Disabled
If true, the state machine is disabled.
### Host Node
The host node is given to the state nodes.  If this node is not set, then the host is taken as the parent node to the StateMachine node.
## Functions
### change_state(state_name: String)
Changes state to the given state.

# State Overview
The State node implements a state machine state.  To use it, add the State node under a StateMachine node, rename it to the state name, and then extend the State script creating a new script to implement the new state.  Override the functions listed below to implement the state.

# Properties
## Is Starting State
At least one state must be marked at the starting state.
## Non-exported Properties
### state_machine
Reference to the containing StateMachine node.
### host
Reference to the host node.  By default this is the parent node to the StateMachine node, but can be set to some other node via a StateMachine node property.

# Function
## Base Functions (do not override)
### change(state(state_name)
Causes the state machine to change state.  It's the same as calling state_machine.change_state().
## Implementation Functions (override these)
### init(state_machine, host)
Called one time during initialization.  Be sure to call the base init function.
### enter()
Called each time the state is changed to.
### exit()
Called each time the state is changed from.
### physics_process(delta: float)
Called each physics frame.  Note the lack of an underscore at the beginning!!
## unhandled_input(event: InputEvent)
Called when an unhandled input happens.

