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
Name         | Type
-------------|-----------
id           | UUID
name         | string (auto-generated)
players      | array of players
state        | string in ['waiting for players', 'selecting team', 'proposing team', 'voting team', 'running mission', 'revealing mission']
rounds       | `[ { mission: { teamSize: int, numFailsRequired: int } }, ... ]`
currentRound | `{ index: int, team: [player IDs], votes: [ { playerId: UUID, approve: bool }, ... ]`
