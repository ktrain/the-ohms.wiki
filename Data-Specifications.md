## Players

On connection, each user must create a player.

### Schema
Name   | Type  
-------|---------
id     | UUID
name   | string


## Games

A game consists of a list of players, and the game state.

### Schema
Name              | Type
------------------|-----------
id                | UUID
name              | string (auto-generated)
players           | [[player](#players)]
state             | string in `['waiting for players', 'selecting team', 'voting on team', 'executing mission', 'game over']`
rounds            | [[round](#rounds)]
roundIndex        | int
spyIndices        | [int]
numSuccesses      | int
numFails          | int

## Rounds

Rounds exist only in the `game.rounds` array.

### Schema
Name              | Type
------------------|-----------
teamSize          | int
numFailsRequired  | int
team              | [[player](#players)]
votes             | object mapping player IDs to `true|false`
numRejections     | int
mission           | object mapping player IDs to `true|false`