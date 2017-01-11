Handles player and game creation. Requests should be made over HTTPS and request bodies should be JSON. Joining a game, doing in-game actions, and game state updates from the server are done via the [Socket Messages API](/ktrain/the-ohms/wiki/Socket-Messages-API).

Current HTTP API version: `v1`

## `/players`

### `POST`
Creates a new player.

**Request**: `POST /players`  
```json
{
  "name": "<name>"
}
```
**Response**:  
```json
{
  "player": {
    "id": "<uuid>",
    "name": "<name>"
  }
}
```


## `/games`

### `POST`
Creates a new game.

**Request**: `POST /games`  
**Response**:  
```json
{
  "game": {
    "id": "<uuid>",
    "name": "<randomly generated name>",
    "state": "waiting for players",
    "players": []
  }
}
```

### `GET`
Gets a list of all games.

**Request**: `GET /games`  
**Response**:  
```json
{
  "count": <n>,
  "list": [
    {
        "id": "<uuid>",
        "name": "carnivorous cheetah",
        "state": "waiting for players",
        "etc": "..."
    },
    {
        "etc": "..."
    }
  ]
}
```