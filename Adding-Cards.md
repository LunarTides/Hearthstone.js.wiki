> Adding cards can be difficult, if you're going to add a card with logic, you should have some experience with Node.js.

In order to add a card. It is highly recommended to use the Card Creator Tool.

1. Navigate to the Hearthstone.js folder, if not there already.
2. Open the `card_creator` folder.
3. Open `setup.bat`.
4. Open Command Prompt or alternative.
5. Navigate to the `card_creator` folder.
6. Open `run.bat` from the command prompt.

# Making a card with the card creator
## Making a Minion
![](https://i.imgur.com/YKWeqNM.jpg)
1. `Type` needs to be `Minion`.
2. `Name` has to be unique. So for `Drakonid Operative`, that's not a problem, but for `Plant`, it is. If you want to use a generic name like `Plant`, set the `Name` to something like `[Minion that summons the plant] Plant` and set the `Display Name` to `Plant`.
3. `Display Name` is only used if the name of the card is common.
4. `Stats` should be `attack/health`.
5. `Description` can be whatever you want. In the picture above i use `&BBattlecry:&R If...`, the `&B` means Bold and the `&R` means reset. There are a lot more tags like this, so keep that in mind. You don't have to use tags, it just makes it look better
6. `Mana Cost` is very self explanatory.
7. `Tribe` is the text in the middle of the attack and health of a minion in Hearthstone. This can be `Dragon`, `Naga`, `Beast`, etc...
8. `Class` is the class the minion belongs to. Example: `Priest`, `Hunter`, `Mage`, etc...
9. `Rarity` is also self explanatory.
10. `Set` is the set the minion was introduced.
11. `Keywords` is the keywords a minion has. Example: `Taunt`, `Rush`, `Divine Spirit`, etc... The format looks like this: `Keyword1,Keyword2,Keyword3,...`
12. `Uncollectible` is if the card should not be allowed in a deck. Uncollectible cards can still be explicitly summoned by other minions.

After all this has been filled out, it will show you where the card file was created. If you have vim installed, it will open vim to that location. If not you need to navigate to the card file and open it with your favorite code editor.

## Making a Spell
> If a field isn't shown here, it means it works the same as in "Making a Minion".

![](https://i.imgur.com/KWagy27.jpg)
1. `Type` needs to be `Spell`.
2. `Spell Class` is a spells version of a `Tribe`. This can be `Holy`, `Shadow`, `Fire`, etc...

# Editing Logic
![](https://i.imgur.com/XJTkbX8.png)

After you have the card open in your favorite code editor, it is time to work on the logic. The card creator should have been able to detect if you want a `battlecry`, `deathrattle`, `cast`, etc... from the description of the card.

Once you are on the line shown in the image above, you can write actual logic. The `plr` is the player the card belongs to, the `game` is the entire game (you can also access the interact and functions module from this), the `self` is the actual card played. Look at the source code for different things you can do.

## Example
### One
Lets say you have a minion with the description `Battlecry: Draw a card`. The code for that would be:
```js
battlecry(plr, game, self) {
    plr.drawCard();
}
```
### Two
Lets say you have a minion with the description `Battlecry: Deal 2 damage to a minion`. The code for that would be:
```js
battlecry(plr, game, self) {
    let target = game.interact.selectTarget("Deal 2 damage to a minion.", false, null, "minion") // The first argument is the prompt, the second is if it should take `This minion can't be targetted by spells or hero powers` into account. The third is if you should be restricted to an alignment, if this is `null`, you can select your minions or your opponent's minions, if it is `friendly`, you can only select your minions, if it is `enemy` you can only select enemy minions. The fourth argument is if you should be restricted to a type of target, if it is `null`, you can select a minion or a hero, if it is `minion`, you can only select minions, if it is `hero`, you can only select heroes. The third and fourth argument work together
    if (!target) return -1; // If you didn't select a target (which means they cancelled the selection), refund the card.

    game.attack(2, target); // Deal 2 damage to the target
}
```
### Three
Lets say you have a spell with the description `Discover a minion that costs (5) or more`. The code for that would be:
```js
cast(plr, game, self) {
    // Discover needs a list to choose the 3 cards from.
    let list = Object.values(game.functions.getCards()); // This will get all the cards currently in the game, excluding uncollectible cards.
    list = list.filter(c => c.type == "Minion" && c.mana >= 5); // Filter out cards that aren't minions and that cost less than 5.
    list = list.filter(m => [plr.heroClass, "Neutral"].includes(m.class)); // Filter out cards that isn't from the player's class. Example: If the player is a Priest, only show Priest or Neutral cards.
    if (list.length == 0) return; // If there are no cards that meet this criteria, stop execution.

    // discover(prompt, listOfCardsToChooseFrom, amountOfCardsToChooseFrom = 3, addTheCardToYourHand = true, makeACopyOfTheCardBeforeAddingItToYourHand = true)
    game.interact.discover("Discover a minion that costs (5) or more", list); // Discover a card
}
```