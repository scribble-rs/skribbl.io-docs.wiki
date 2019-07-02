# Choose word (server)
## Description
This message requests the client to choose a word or notifies such action.
## Event
```
lobbyChooseWord
```
## Argument
- Choosing player : *object*
	- `id`: Player ID : *int*
	- `words`: Words to choose (only defined for drawer) : *array*
		- i: Word : *string*
## Examples
```JSON
[
	"lobbyChooseWord",
	{
		"id": 123
	}
]
```
```JSON
[
	"lobbyChooseWord",
	{
		"id": 123,
		"words": [
			"something",
			"laugh",
			"sad"
		]
	}
]
```