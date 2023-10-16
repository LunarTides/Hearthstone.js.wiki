> Adding cards can be difficult, if you're going to add a card with logic, you should have some experience with Node.js.

In order to add a card. It is highly recommended to use the Card Creator Tool.

If you plan on adding a card that is already implemented in Hearthstone. Skip this section and go to "Adding a Vanilla card"

# Adding a Custom card
1. Open the Hearthstone.js Runner again by opening "run.bat" in the Hearthstone.js folder.
2. Type "m" to enable Developer Mode.
3. Type "c" to open the card creator.
4. Type "c" again to make a custom card.

## Making a card with the card creator
### Making a Minion
![](https://i.imgur.com/YKWeqNM.jpg)
> NOTE: This picture is outdated and runs the card creator directly instead of using the runner.

1. `Type` needs to be `Minion`.
2. `Name` has to be unique. So for `Drakonid Operative`, that's not a problem, but for `Plant`, it is. If you want to use a generic name like `Plant`, set the `Name` to something like `[Minion that summons the plant] Plant` and set the `Display Name` to `Plant`.
3. `Display Name` is only used if the name of the card is common.
4. `Stats` should be `attack/health`.
5. `Description` can be whatever you want. In the picture above i use `&BBattlecry:&R If...`, the `&B` means Bold and the `&R` means reset. There are a lot more tags like this, so keep that in mind. You don't have to use tags, it just makes it look better.
6. `Mana Cost` is very self explanatory.
7. `Tribe` is the text in the middle of the attack and health of a minion in Hearthstone. This can be `Dragon`, `Naga`, `Beast`, etc...
8. `Class` is the class the minion belongs to. Example: `Priest`, `Hunter`, `Mage`, etc...
9. `Rarity` is also self explanatory.
10. `Set` is the set the minion was introduced. **(NOTE: This was removed in commit `af61ea3`)**
11. `Keywords` is the keywords a minion has. Example: `Taunt`, `Rush`, `Divine Spirit`, etc... The format looks like this: `Keyword1, Keyword2, Keyword3, ...`.
12. `Uncollectible` is if the card should not be allowed in a deck. Uncollectible cards can still be explicitly summoned by other minions.

After all this has been filled out, it will show you where the card file was created. If you have vim installed, it will open vim to that location. If not you need to navigate to the card file and open it with your favorite code editor.

### Making a Spell
> If a field isn't shown here, it means it works the same as in "Making a Minion".

![](https://i.imgur.com/KWagy27.jpg)
1. `Type` needs to be `Spell`.
2. `Spell Class` is a spells version of a `Tribe`. This can be `Holy`, `Shadow`, `Fire`, etc...

# Adding a Vanilla card
1. Open the Hearthstone.js Runner again by opening "run.bat" in the Hearthstone.js folder.
2. Type "m" to enable Developer Mode.
3. Type "c" to open the card creator.
4. Type "v" to make a vanilla card.
5. It will ask if you want the card to actually be created. If not, it will only tell you what the card _would_ look like if it was created. This is useful for debugging.
6. Type in the name of the card as it is in Hearthstone.
7. If there are multiple cards with the same name, it will ask you to choose one.
8. It will then ask you for a `override name`. This is like the opposite of `display name` as described in "Making a Custom card". If you put something in here, the name of the card would instead be its display name. Let's say you wanted to add `Plant` from Hearthstone. You would then set `override name` to something like `<card that summoned it> Plant` instead, and `Plant` becomes it's display name.
9. Open the file created in your favorite code editor.
10. Go to "Editing Logic"

# Editing Logic
![](https://i.imgur.com/XJTkbX8.png)
> This picture is heavily outdated, but the code part should be similar.

After you have the card open in your favorite code editor, it is time to work on the logic. The card creator should have been able to detect if you want a `battlecry`, `deathrattle`, `cast`, etc... from the description of the card.

Once you are on the line shown in the image above, you can write actual logic. The `plr` is the player the card belongs to, the `game` is the entire game (you can also access the interact and functions module from this), the `self` is the actual card played. Look at the source code for different things you can do.

More accurately:
1. The `plr` variable is an instance of the `Player` class as defined in `src\player.js`, look in there for the different functions you can call.
2. The `self` variable is an instance of the `Card` class as defined in `src\card.js`.

## Example
> If you want more examples, there is an example folder in the cards folder that shows you some basics. I highly recommend checking that out. If there is anything you need that isn't shown in the example cards, consult the cards that are already implemented. ~They are not documented, but are still supported. You can also look at the test cards, but i'd advise against it since they are: undocumented and outdated, but are more concentrated on the specific topic.~ (No longer applies as of the 2.0 update) You can also open an issue / discussion to ask me directly.
### One
Lets say you have a minion with the description `Battlecry: Draw a card`. The code for that would be:
```ts
battlecry(plr, self) {
    plr.drawCard();
}
```
### Two
Lets say you have a minion with the description `Battlecry: Deal 2 damage to a minion`. The code for that would be:
```ts
battlecry(plr, self) {
    // `game` is a global variable that you can always use.

    // selectCardTarget(prompt, theCardThatCalledTheFunction, theSideOfTheBoard: 'any' | 'friendly' | 'enemy')
    const target = game.interact.selectCardTarget('Deal 2 damage to a minion.', self, 'any');

    // If you didn't select a target (which means they cancelled the selection), refund the card.
    if (!target) {
        return game.constants.refund;
    }

    game.attack(2, target); // Deal 2 damage to the target
}
```
### Three
Lets say you have a spell with the description `Discover a minion that costs (5) or more`. The code for that would be:
```ts
cast(plr, self) {
    // Discover needs a list to choose the 3 cards from.

    // This will get all the cards currently in the game, excluding uncollectible cards.
    let list = game.functions.card.getAll();

    // Filter the cards so that only minions that cost 5 or more remains.
    list = list.filter(card => card.type == 'Minion' && card.cost >= 5);

    // If there are no cards that meet this criteria, stop execution.
    if (list.length == 0) {
        return;
    }

    // Discover filters out cards that arent from the player's class. Example: If the player is a Priest, only include Priest and Neutral cards. You can disable this using the flag after `list`.
    // discover(prompt, listOfCardsToChooseFrom, filterOutCardsWithANonMatchingClass = true, amountOfCardsToChooseFrom = 3)
    let minion = game.interact.discover('Discover a minion that costs (5) or more', list);

    // Make a copy of the card. This is important to prevent "linking".
    minion = minion.imperfectCopy();
    plr.addToHand(minion);
}
```