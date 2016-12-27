All ws messages should be JSON. The outermost layer is referred to as the envelope. Each envelope requires the user's player ID.

## Envelope schema
```json
{
  "type": <string>,
  "playerId": <string>,
  "payload": <object>
}
```

## State transition messages
Whenever a game state transition occurs, the server will send an update message to each client, containing the full game state.

### Schema
```json
{
  "type": "stateUpdate",
  "payload": {
    "players": [],
    "state": <string>,
    "rounds": [],
    "currentRound": {
      "index": <int>,
      "team": [],
      "votes": [],
    }
  }
}
```