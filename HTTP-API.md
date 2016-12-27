Handles player and game creation. Requests should be made over HTTPS and request bodies should be JSON.

Current API version: `v1`

## `/players`

### `POST`
Creates a new player.

Request: `POST /players`
```json
{
  "name": "<name>"
}
```
Response:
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

Request: `POST /games`
Response:
```json
{
  "game": {
    "id": "<uuid>",
    "name": "<randomly generated name>"
  }
}
```