# 42 : Draw (client or server)
## Description
This message contains commands for drawing
## Key : *string*
- `drawCommands`
## Value : *array*
- i: Stroke data : *array*
	- 0: Tool ID : *int*
		- `0`: Pen
		- `1`: Eraser
		- `2`: Flood fill
	- 1: Color ID : *int*
		- `0`: #FFFFFF
		- `1`: #000000
		- `2`: #C1C1C1
		- `3`: #4C4C4C
		- `4`: #EF130B
		- `5`: #740B07
		- `6`: #FF7100
		- `7`: #C23800
		- `8`: #FFE400
		- `9`: #E8A200
		- `10`: #00CC00
		- `11`: #005510
		- `12`: #00B2FF
		- `13`: #00569E
		- `14`: #231FD3
		- `15`: #0E0865
		- `16`: #A300BA
		- `17`: #550069
		- `18`: #D37CAA
		- `19`: #A75574
		- `20`: #A0522D
		- `21`: #63300D
	- 2: Brush size : *float*
	- 3: From X : *int*
	- 4: From Y : *int*
	- 5: To X : *int*
	- 6: To Y : *int*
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