Movement is an action taken by all [[Rubber Ducks]] at least once per turn.

## Original Board Game
To make [[Rubber Ducks]] move, [[Players]] secretly select a [[Ducky Movement Card]] from their hand and reveal the cards simultaneously at the beginning of the round.

Ducks move in order from lowest to highest card number.

Ducks move on the board based on the [pattern](Ducky-Movement-Card#Patterns) on the card. Ducks always move forward in the direction they are facing.

If a duck movement makes them collide with the edge of the board, another duck, or the drain (when they don't have three tokens), the ducks "bonk". When ducks bonk they stop moving and spin around to face away from whatever they bonked.

If a duck crosses a [Buoy Space](https://github.com/sorainsm/HybridGames-DuckDuckGo/wiki/Tiles#Buoy-Spaces) during their movement, they get that buoy's associated [Buoy Token](Gameplay-Components-Tokens#Buoy.md). If a duck ends their movement on a Buoy Space, the Player must immediately play another Ducky Movement Card.

If a duck crosses a [Starting Space](https://github.com/sorainsm/HybridGames-DuckDuckGo/wiki/Tiles#Starting-Spaces) during their movement, they are teleported to another Starting Space of their choosing. The Player can choose which direction their Duck faces on the new Starting Space. Player movement ends when teleported.

## Business Use Cases Related to Movement (Based on Original Board Game)

| <a name="buc-mv1">BUC-MV1</a> | Player moves their Duck |
| ----------------------------- | -------------------------|
| Trigger Event | Player turn |
| Procedure | 1. [Player](Players) reads their [[Ducky Movement Card]] <br/> 2. (Opt) If the [movement pattern](Ducky-Movement-Card#Patterns) has a choice, the Player selects their path <br/> 3. Player moves the Duck based on their pattern and path <br> 4. Player [discards their card](Card-Mechanics#buc-card6) |

| <a name="buc-mv2">BUC-MV2</a> | Player gets extra move |
| ----------------------------- | ----------------------- |
| Trigger Event| Player ends movement on a Buoy |
| Procedure | 1. [Player](Players) [plays additional card](Card-Mechanics#buc-card5)  <br/> 2. [Player moves their duck](#buc-mv1) |

| <a name="buc-mv3">BUC-MV3</a> | Duck bonks |
| ----------------------------- | ---------- |
| Trigger Event | Duck hits an obstacle (i.e. Edge of Game board, Other Player Duck, or Drain) |
| Procedure | 1. Player rotates Duck 180 degrees <br/> 2. Player stops movement |

| <a name="buc-mv4">BUC-MV4</a> | Duck teleports |
| ----------------------------- | -------------- |
| Trigger Event | Player crosses Starting Space during Movement |
| Procedure | 1. Player selects another Starting Space <br/> 2. Player selects Duck orientation <br/> 3. Player places Duck at selected Starting Space in selected orientation.

## Ideas for Hybridizing
* [BUC-MV3](#buc-mv3) is a candidate for entirely automating (becoming a product use case)
* 
