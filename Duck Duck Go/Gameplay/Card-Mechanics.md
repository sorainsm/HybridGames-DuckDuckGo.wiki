This page captures all mechanics that have to do with the [[Ducky Movement Card]].

## Original Board Game

Cards are stored in either decks (i.e. a set of cards not yet accessible to the player) or a player's hand (i.e. the set of cards the player can access).

There are two decks in the game:
- <b>Draw Deck</b>: holds cards that Players use to refill their hand during play
- <b>Discard Pile</b>: holds cards that have been used by Players

At the beginning of the game, all of the [[Ducky Movement Card]] are shuffled into the Draw Deck. [[Players]] are then dealt a number of cards from the Draw Deck based on the game variant (three for Beginners, and four for Advanced). The initial cards dealt to each Player is their Hand.

For each round in the game, Players start by selecting a [[Ducky Movement Card]] and playing it face down in front of them. Once all Players have played a card, everyone simultaneously reveals their cards. The players then take turns moving their [[Rubber Ducks] in the order of lowest numerical value card to highest numerical value card. Once every player has moved, everyone draws back up to a three card hand.

## Business Use Cases Related to Cards (Based on Original Board Game)
| <a name="buc-card1">BUC-CARD1</a> | Player shuffles Cards into Draw Deck |
| ----------------------------- | -------------------------|
| Trigger Event | Start of Game OR Draw Deck is empty |
| Procedure | 1. (Opt) Collect all [[Ducky Movement Card]] from the Discard Pile <br> 2. [Player](Players) shuffles [[Ducky Movement Card]] into Draw Deck |

| <a name="buc-card2">BUC-CARD2</a> | Player deals initial Hand from Draw Deck |
| ----------------------------- | -------------------------|
| Trigger Event | Start of Game AND [Deck is shuffled](#buc-card1) |
| Procedure | 1. Deal three [[Ducky Movement Card]] to each [Player](Players) from Draw Deck |

| <a name="buc-card3">BUC-CARD3</a> | Player draws a Card from Draw Deck |
| ----------------------------- | -------------------------|
| Trigger Event | End of Round AND Player has fewer than 3 cards |
| Procedure | 1. [Player](Players) takes one [[Ducky Movement Card]] from Draw Deck <br> 2. (Opt.) Repeat [BUC-CARD3](#buc-card3) if Player does not have 3 cards in hand. |

| <a name="buc-card4">BUC-CARD4</a> | Player plays a Card from Hand |
| ----------------------------- | -------------------------|
| Trigger Event | Beginning of Round |
| Procedure | 1. [Player](Players) chooses one [[Ducky Movement Card]] from hand <br> 2. Player places card face down. |

| <a name="buc-card5">BUC-CARD5</a> | Player plays additional Card from Hand |
| ----------------------------- | -------------------------|
| Trigger Event | Player [movement](Movement-Mechanics) ends on Buoy |
| Procedure | 1. [Player](Players) chooses one [[Ducky Movement Card]] from hand <br> 2. Player reveals card to table. |

| <a name="buc-card6">BUC-CARD6</a> | Player discards Card|
| ----------------------------- | -------------------------|
| Trigger Event | End of Player Turn |
| Procedure | 1. [Player](Players) places all used [[Ducky Movement Card]] into Discard Pile. <br> 2. (Opt) If it is the last player, [players redraw from the deck](#buc-card3) |

| <a name="buc-card7">BUC-CARD7</a> | Player reveals Card |
| ----------------------------- | -------------------------|
| Trigger Event | All Players have [played a card](#buc-card4) |
| Procedure | 1. [Player](Players) flips their [[Ducky Movement Card]] face up. |

| <a name="buc-card8">BUC-CARD8</a> | Movement order determined |
| ----------------------------- | -------------------------|
| Trigger Event | All Players have [revealed a card](#buc-card7) |
| Procedure | 1. [Player](Players) reads out the number on their revealed [[Ducky Movement Card]]. <br/> 2. Player turn order is determined in ascending order.|


## Ideas and Notes
- Some of these BUCs are generic to all card games
- Players noted that they like the thinking/reasoning that they are doing with the tangible cards. This involved turning cards to assist with spatial reasoning.