## Mockups

- [Name input, game list, and game lobby](https://xd.adobe.com/view/9a825120-15e8-4987-908d-6c19a43ad0a6/)

## Upon arrival at the app
1. User must enter their name.
1. Once entered and submitted, they see:
  - a list of games, including each game's state and number of players,
  - a method of refreshing the list of games,
  - a method of creating a new game,
  - and a way of clearing out their name.
1. Players can only join games that are in the `waiting for players` state. Once a game has been selected, the user sees the Game Lobby and the [Game Flow](https://github.com/ktrain/the-ohms/wiki/Game) begins.

## Game Lobby
- Players can see:
  - the other players in the game, and view/modify their arrangement
  - who the current leader is
  - if the player is the player who has been in the game the longest, they see a way of kicking unwanted players from the game, and a start button
- When the start button is pressed by the "oldest" player, the game begins and no additional players can join.
  - A random player is selected as the leader.

### Concerns
- How to manage player seating arrangement?

## Revealing roles
- This should be done discreetly and should be reviewable

## Game View

### Pertinent information once the game starts
- What's currently happening
  - Leader is choosing team
  - Players are voting on team
  - Team is executing mission
- Current leader
- Round information
  - How many on the team each round
  - How many fails required for each round for the mission to fail
  - The number of rejected teams this round, and the maximum number of rejections
  - For past rounds, which missions succeeded/failed and how many fails on each
- Past team compositions?
- Past voting information? Maybe just the number of accepts and rejects?

## Team Selection

### Pertinent information during team selection
- How many people must be selected
- Past team composition?

## Team Voting

Sometimes, when there has been much deliberation and one or more players wish for the game to move along, they *force* a vote to occur, i.e., they say, "everyone vote right now: 3, 2, 1." Should this be implemented in the app?

### Pertinent information during team voting
- Team composition
- Past team composition?
- Past voting information? Maybe just the number of accepts and rejects?

## Mission Execution

### Pertinent information during mission execution
- Mission execution history