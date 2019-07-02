# Rate player drawing (server)
## Event
```
lobbyPlayerRateDrawing
```
## Argument
- Rating : *array*
	- 0: Rating player ID : *int*
	- 1: Rated player ID : *int*
	- 2: Like/Dislike ID : *int*
		- `0`: Like
		- `1`: Dislike
## Example
```JSON
[
	"lobbyPlayerRateDrawing",
	[
		123,
		124,
		0
	]
]
```