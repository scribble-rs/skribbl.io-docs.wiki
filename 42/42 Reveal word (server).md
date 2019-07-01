# 42 : Reveal word (server)
## Description
This messages notifies that the current word has been revealed
## Key : *string*
- `lobbyReveal`
## Value : *object*
- Reveal word data
	- `reason`: Reason : *string*
		- `AG`-> Everyone have guessed
		- `TP` -> Timeout
	- `word`: Word : *string*
	- `scores`: Scores : *array*
		- i \* 2: Player ID : *int*
		- (i \* 2) + 1: Score : *int*
## Example
```JSON
[
	"lobbyReveal",
	{
		"reason": "AG",
		"word": "laugh",
		"scores": [
			509, 2465,
			511, 3335,
			517, 3125,
			524, 4790,
			527, 1470,
			528, 1175,
			529, 1035,
			531, 395
		]
	}
]
```