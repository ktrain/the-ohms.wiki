Once the user has created a player via the [HTTP API](/ktrain/the-ohms/wiki/HTTP-API), joining a game, in-game actions, and game state updates from the server are handled via WebSocket messages.

The socket connection request requires a player ID to be specified in the query string. The following has worked in testing:
```javascript
const socketClient = require('socket.io-client')(
    socketUrl,
    { query: `playerId=${player.id}` }
);
```

Current Socket API version: `v1`

## Client-to-server messages

All socket messages should be in JSON. Each client-to-server message requires an API `version` and a `type`. Most messages also require a `payload` object.

### `joinGame`
Joins a game.
```json
{
  "version": 1,
  "type": "joinGame",
  "payload": {
    "gameId": "<gameId>"
  }
}
```

### `startGame`
Triggers the start of the game with ID `gameId`. Will only take effect if the player is in the game and the game is in `waiting for players` state. The game ID is required because the server has no way of finding a game by player ID.
```json
{
  "version": 1,
  "type": "startGame",
  "payload": {
    "gameId": "<gameId>"
  }
}
```

### `deleteGame`
Deletes the game that the player is currently in. Any players also in the game will be sent back to the lobby.
```json
{
  "version": 1,
  "type": "deleteGame"
}
```

### `selectTeam`
Selects a mission team for the players to vote on. Will only have an effect if the player is currently the leader and the current game state is `selecting team`.
```json
{
  "version": 1,
  "type": "selectTeam",
  "payload": {
    "team": ["<playerId0>", "<playerId1>", "<...>"]
  }
}
```

### `approveTeam`
Signifies an approval vote for the currently selected mission team. Will only take effect if the current game state is `voting on team`.
```json
{
  "version": 1,
  "type": "approveTeam"
}
```

### `rejectTeam`
Signifies a rejection vote for the currently selected mission team. Will only take effect if the current game state is `voting on team`.
```json
{
  "version": 1,
  "type": "rejectTeam"
}
```

### `succeedMission`
Signifies the player wishing for the current mission to succeed. Will only take effect if the player is on the selected team and the current game state is `executing mission`.
```json
{
  "version": 1,
  "type": "succeedMission"
}
```

### `failMission`
Signifies the player wishing for the current mission to fail. Will only take effect if the player is on the selected team and the current game state is `executing mission`.
```json
{
  "version": 1,
  "type": "failMission"
}
```


## Server-to-client messages
Each server-to-client message will have an API `version` and a `type`.

### `gameDeleted`
Sent when the game the player is currently in is deleted.
```json
{
  "version": 1,
  "type": "gameDeleted"
}
```

### `clientUpdate`
Whenever a game state transition occurs, the server will send a `clientUpdate` message to each client, containing the full game state.
```json
{
  "version": 1,
  "type": "clientUpdate",
  "payload": {
    "players": [],
    "state": "<state>",
    "rounds": [],
    "currentRound": {
      "index": <int>,
      "team": [],
      "votes": [],
    }
  }
}
```