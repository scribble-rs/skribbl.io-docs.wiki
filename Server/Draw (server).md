# Draw (server)
## Description
This message contains commands for drawing
## Event
```
drawCommands
```
## Argument
- Draw command : *array*
	- i: Stroke data : *array*
		- 0: [Tool index](Drawing%20tools) : *int*
		- 1: [Color index](Colors) : *int*
		- 2: Brush size : *float*
		- 3: [From X](Canvas) : *int*
		- 4: [From Y](Canvas) : *int*
		- 5: [To X](Canvas) : *int*
		- 6: [To Y](Canvas) : *int*
## Example:
```JSON
[
	"drawCommands",
	[
		[0, 2, 4, 182, 372, 182, 372],
		[0, 2, 4, 182, 372, 181, 372]
	]
]
```