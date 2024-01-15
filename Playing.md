# Setup
Once Hearthstone.js is open, the game will ask you if you want to Play, Create a Deck, etc... Type "play" to proceed.

The game will then ask for a deckcode. Consult `decks.json` for a list of decks, or you can make your own in [Making a Deck](https://github.com/LunarTides/Hearthstone.js/wiki/Making-a-Deck).

After this, you mulligan cards. You will see your hand and need to decide which cards to mulligan. The cards in your hand are given a number, top-to-bottom: "1, 2, 3, ...". So if you want to mulligan your top-most card you type `1`. If you want to mulligan your two top-most cards you type `12`. If you want to mulligan your top and third-from-the-top card you type `13`.

# Playing
> Type `help` to see a list of commands if you're lost.

This is what the game looks like. Get used to this screen, you'll be seeing it for the entire game.
![Screenshot 2024-01-15 102958](https://github.com/LunarTides/Hearthstone.js/assets/31688109/29f57845-7d2a-4013-b899-5c73d120f88d)
> Sorry for the bad handwriting

1. _Marked in red_ Header: (Name) V(Version)-(branch) (hash)
2. _Marked in cyan_ Player Stats:
    1. Mana: Current / Max | Opponent's Mana: Current / Max
    2. Health: Current [Armor] / Max | ...
    3. Deck Size: Deck Size & Hand Size | ...
    4. Hero Power: {Cost} Name | ...
3. _Marked in lime green_ Board:
    1. You cards show up under `----- Board (You) -----`
    2. Your opponent's cards show up under `----- Board (Opponent) -----`
4. _Marked in orange_ Hand:
    1. --- (Name) (Class)'s Hand ---
    2. An example card to show how cards look and what the different numbers mean

## Playing a card
After mulliganing, the game begins. You play a card by typing its index which is the left-most number of the card. So the first card in your hand looks something like this `[1] {Cost} Name [Attack / Health] (Description) (Type)`. The `1` is the index which you type to play the card.

## Attacking
> Attack by typing `attack`. You can type `back` to cancel the attack, this works every time the game asks you to select a target.

When you attack, you need to select something to attack with. This will show up a lot throughout the game so you should get used to how it works.

When you attack you can either attack with a minion from your board by typing its index, or attack with your face by typing `face`. After that you need to select a target, which is selected the same way.

## Hero Power
> Use your hero power by typing `hero power`.

When using your hero power, the game tells you what your hero power does, and asks for confirmation. If you confirm, you use your hero power.

## History
> Look at the history by typing `history`. History, at the time of writing this, is a very new feature and might not work completely as expected.

The history tells you _almost_ everything that has happened up this point. It might be a bit difficult to read, but it's a very useful tool.

## Conceding
> Concede by typing `concede`.

If you give up and want to concede, run this command. The game will ask for confirmation, and then ends the game.

## View
> View a minion by typing `view`, then selecting a minion on the board.

This will show information about the minion. This is very outdated and will probably get a rewrite soon.

## Use
> Use a location card by typing `use`, then selecting a location card.

Location cards are a certain type of minion. Location cards can't get selected at all. Location cards get get "used" in order to do something. Using a location card is like playing a minion with `battlecry`.

## Details
> See more details by typing `detail`.

This will tell you more about the game like seeing how many cards are in your, and your opponents, hand.

# Conclusion
With this, you can play Hearthstone.js. If you only plan to play, and not add anything to the game, like a card or a deck, you can stop here. Have fun!