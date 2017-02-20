Any time that game data changes, the server will send an `clientUpdate` message to each client with the updated data.

## State: `waiting for players`
When a game is first created, it enters the `waiting for players` state. Players join the game by opening a socket connection with the game ID. When the players are ready to start, the `startGame` message should be sent by the player who joined the game least recently.

### Exit conditions and actions
- `leaveGame` message is received from the only player in the game.
  - Game is deleted.
- `startGame` message is received from the "oldest" player.
  - The game's `rounds` array should be populated according to the number of players, as described [here](https://github.com/ktrain/the-ohms/wiki/Data-Specifications#rounds).
  - The spies are randomly selected, populating the game's `spyIndices` array (can we easily avoid broadcasting this info?).
  - The game's `currentRoundIndex` is set to 0.
  - A player is selected randomly to be the first leader (`rounds[0].leaderIndex`).
  - **Game enters `selecting team` state**.


## State: `selecting team`
The team leader selects which players should go on the mission. Once the players have been selected, the leader's client should send the `selectTeam` message, containing an array of the selected players' IDs.

### Exit conditions and actions
- `selectTeam` message is received from the leader.
  - The game's `rounds[i].team` array is populated with the player IDs from the message.
  - **Game enters `voting on team` state**.


## State: `voting on team`
All players vote to approve or reject the proposed team by sending to the server an `approveTeam` or `rejectTeam` message. The `rounds[i].votes` array is populated with the votes. Once all votes have been received, the votes are tallied and the game enters either the `selecting team` or `executing mission` state.


### Exit conditions and actions
- An `approveTeam` or `rejectTeam` message is received from each player.
  - If *more than half* are `approveTeam`, then the team is approved and the **game enters the `executing mission` state**.
  - Otherwise, the team is rejected.
    - `numRejections` is incremented; if meets the limit of 5, then the **game enters the `spies win` state**.
    - Otherwise, the next player becomes the leader and the **game enters the `selecting team` state**.
    - Note: as of now, data pertaining to rejected teams and their votes is not saved. 


## State: `executing mission`
The players on the mission team should send to the server a `succeedMission` or `failMission` message. As each mission message is received, the `rounds[i].mission` object is populated. Once a message from each mission team player has been received, the game enters the `ohms win`, `spies win`, or `selecting team` state.

### Exit conditions and actions
- A `succeedMission` or `failMission` message is received from each player on the mission team
  - If the number of `failMission` messages meets or exceeds `rounds[i].numFailsRequired`, then the mission fails.
    - If the game's `numFails` hits 3, then the **game enters the `spies win` state**.
    - Otherwise, the player to the left of the current leader becomes the new leader and the game enters the `selecting team` state.
  - Otherwise, the mission succeeds.
    - If the game's `numSuccesses` hits 3, then the **game enters the `ohms win` state**.
    - Otherwise, the next player becomes the leader and the **game enters the `selecting team` state**.


## State: `ohms win`/`spies win`
Either the ohms or the spies have won.