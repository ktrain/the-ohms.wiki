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
players           | array of players
state             | string in ['waiting for players', 'selecting team', 'voting on team', 'executing mission', 'game over']
rounds            | `[ { mission: { teamSize: int, numFailsRequired: int } }, ... ]`
currentRoundIndex | `{ index: int, team: [player IDs], votes: [ { playerId: UUID, approve: bool }, ... ]`
numRejections     | int
numSuccesses      | int
numFails          | int
