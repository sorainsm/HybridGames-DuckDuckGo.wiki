Movement is an action taken by all ducks at least once per turn.

## Original Board Game
To make ducks move, [Players](../Stakeholders/Players.md) secretly select a [Ducky Movement Card](../Cards/Gameplay-Components-Ducky-Movement-Card.md) from their hand and reveal the cards simultaneously at the beginning of the round.

Ducks move in order from lowest to highest card number.

Ducks move on the board based on the [pattern](../Cards/Gameplay-Components-Ducky-Movement-Card#Patterns.md) on the card. Ducks always move forward in the direction they are facing.

If a duck crosses a [Buoy Space](Gameplay-Components-Tiles.md#Buoy) during their movement, they get that buoy's associated [Buoy Token](../Tokens/Gameplay-Components-Tokens#Buoy.md). If a duck ends their movement on a Buoy Space, the Player must immediately play another Ducky Movement Card.

If a duck crosses a [Starting Space]() during their movement, they are teleported to another Starting Space of their choosing. The Player can choose which direction their Duck faces on the new Starting Space. Player movement ends when teleported.

## Business Use Cases Related to Movement (Based on Original Board Game)

| <a name="buc-mv1">BUC-MV1</a> | Player moves their Duck |
| ----------------------------- | -------------------------|
| Trigger Event | Player turn |
| Procedure | 1. [Player](../Stakeholders/Players.md) reads their [Ducky Movement Card](../Cards/Gameplay-Components-Ducky-Movement-Card.md) <br/> 2. (Opt) If the [movement pattern](../Cards/Gameplay-Components-Ducky-Movement-Card#Patterns.md) has a choice, the Player selects their path <br/> 3. Player moves the Duck based on their pattern and path |

| <a name="buc-mv2">BUC-MV2</a> | Player gets extra move |
| ----------------------------- | ----------------------- |
| Trigger Event| Player ends movement on a Buoy |
| Procedure | 1. [Player](../Stakeholders/Players.md) selects [Ducky Movement Card](../Cards/Gameplay-Components-Ducky-Movement-Card.md) from their hand <br/>, 2. [Player moves their duck](#buc-mv1) |


| <a name="buc-mv3">BUC-MV3</a> | Duck bonks |
| ----------------------------- | ---------- |
|Trigger Event | Duck hits an obstacle (i.e. Edge of Game board, Other Player Duck, or Drain) |
|Procedure | 1. Player rotates Duck 180 degrees <br/> 2. Player stops movement |

| <a name="buc-mv4">BUC-MV4</a> | Duck Teleports |
| ----------------------------- | -------------- |
| Trigger Event | Player crosses Starting Space during Movement |
| Procedure | 1. Player selects another Starting Space <br/> 2. Player selects Duck orientation <br/> 3. Player places Duck at selected Starting Space in selected orientation. |

## Ideas for Hybridizing
