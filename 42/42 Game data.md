# 42 : Game data
Game data is used to synchronize players.

Data is sent as a JSON array.

The first element is the key, which is always a string, and the type of the second element depends on the first entry, which doesn't have to be always defined.

In this documentation the first entry will be called "Key" and the second entry will be called "Value", if it exists.