Every time you update CCDBUG you will send groups of "packets" in action bars.  
These packets are in groups to make messages.
Packets have space splitted arguments.

Making your own debugger can allow more specific control on what is sent, and how text is formatted.  
# CCDBUG
The first argument will be `ccdbug`, otherwise nothing will happen.

An example transaction for a single message would look like
```
ccdbug hello 1200 300
ccdbug var set i
ccdbug var type Dead
ccdbug var set timer
ccdbug var type Number
ccdbug var value 100
ccdbug var set a position
ccdbug var type Location
ccdbug var set value [15, 60, 40, 0, 0]
ccdbug bye
```
## Hello
With the second argument as `hello`
This your message, and CCDBUG if it isn't started.  
You can (optional) also send the plots world X and Z coords, from the corner between the start of code and build.  
For example: `ccdbug hello`, `ccdbug hello -200 50`
## Bye
Completes a group message and will flush the display. **[UNIMPLEMENTED]**  
## Variable
With the second argument as `var` you can update the variable display.  
`ccdbug var` independently will not do anything.  
Examples sequences are
```
ccdbug var set timer
ccdbug var type Number
ccdbug var value 100
```
```
ccdbug var set foo bar
ccdbug var type Dead
```
### Set
Starts setting a variable with the name as all the remaining parameters.  
For example: with a variable named `foo bar` you would send `ccdbug var set foo bar`  
### Type
**After running Set** you set the type, which you can set the value, apart from Dead which means the variable is empty.
These are the types:
- Dead
- Number
- Text
- Location
- Item
- List
- Potion Effect
- Sound
- Particle
- Vector
- Dictionary
Dead will finish the variable so it cannot be set a value or be changed.  
For example: `ccdbug type Potion Effect`, `ccdbug type Dead`
### Value
Apart from the Dead type you can set a string literal for a value.  
They could be anything, but it's recommended to have a nice string conversion of the value.  
Locations will display in the world, sending 3 or 5 numbers split by anything.  
For example: `ccdbug value 5`, for a location `ccdbug value [10.5, 11, 12.52, 13.6, 0]`, another location `ccdbug value 10 12 14`  
This will complete the variable, so it cannot be changed.

# Commands
**[UNIMPLEMENTED]**  
CCDBUG has slash commands, which will send plot commands, all starting with `@ccdbug`
## Start
Requests a ccdbug messages be sent and for debugging to be active.  
The client will send `@ccdbug start`.
## Stop
Requests ccdbug messages to be stopped and debugging to be deactivated.  
The client will send `@ccdbug stop`.
## Variable
Requests ccdbug watch information on a specific variable.  
The client will send `@ccdbug var <name>` replacing `<name>` with the name of the variable. Can contain spaces.
## Remove
Requests ccdbug stops watching information on a specific variable.  
The client will send `@ccdbug remove <name>` replacing `<name>` with the name of the variable. Can contain spaces.
## Clear
Requests ccdbug stops watching information on all variables.  
The client will send `@ccdbubg clear`.