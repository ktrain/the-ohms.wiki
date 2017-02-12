Once the user has created a player via the [HTTP API](/ktrain/the-ohms/wiki/HTTP-API), he or she should join or create a game by establishing a socket connection. In-game actions and game state updates from the server are handled via messages over that socket connection.

**Current Socket API version: `1`**

## Connecting

The socket connection request requires a player ID to be specified in the query string, and takes an optional game ID. The following has worked in testing:
```javascript
const socketClient = require('socket.io-client')(
    socketUrl,
    { query: `playerId=${player.id}&gameId=${gameId}` }
);
```

If `gameId` is specified, then the player will be added to that game. Otherwise, a new game is created and the player is added it.

## Client-to-server messages

All socket messages should be in JSON. Each client-to-server message requires an API `version` and a `type`. Most messages also require a `payload` object.

### `leaveGame`
Removes player from the game it is currently in. If the player is the last one in the game, then the game will be deleted.
```json
{
  "version": 1,
  "type": "leaveGame"
}
```

### `kickPlayer`
Removes a target player from the game. Will only take effect if the messaging player has joined the game least recently and the game is in the `waiting for players` state.
```json
{
  "version": 1,
  "type": "kickPlayer",
  "payload": {
    "playerId": "<playerId>"
  }
}
```

### `startGame`
Triggers the start of the game that the player is in. Will only take effect if the player has joined the game least recently and the game is in `waiting for players` state.
```json
{
  "version": 1,
  "type": "startGame"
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

### `clientUpdate`
Whenever a game state transition occurs, the server will send a `clientUpdate` message to each client, containing the full game state. See the [Data Specifications](/ktrain/the-ohms/wiki/Data-Specifications) page for the full game and round specs. 
```json
{
  "version": 1,
  "type": "clientUpdate",
  "payload": {
    "players": [],
    "state": "<state>",
    "rounds": [],
    "currentRoundIndex": 0
  }
}
```