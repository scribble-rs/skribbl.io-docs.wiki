# 42 : Rate player drawing (server)
## Key : *string*
- `lobbyPlayerRateDrawing`
## Value : *array*
- Rating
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