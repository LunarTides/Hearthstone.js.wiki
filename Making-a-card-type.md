# Creating a card type:
This is one of the most complicated things you can do.

See [6c5a14a](https://github.com/LunarTides/Hearthstone.js/commit/6c5a14a9f1df17ff1a0ff14128fe31c040834b3f) for an example of a card type being added.

## Updating types
1. Add the card type to the `CardType` type in `src/types.ts`.
2. Add any card type specific fields to the `Blueprint` type in `src/types.ts`. E.g. `test?: number` after `hpCost?: number`
3. Add any card type specific abilities to the `CardAbilityReal` in `src/types.ts`

## Updating card class
1. Add any card class specific fields to the `Card` class in `src/core/card.ts`. For example, `test?: number` after `cooldown?: number = 2`.

## Updating playing cards
1. Add code for playing the card in `src/core/game.ts:playCard`.
    1. Add the card class to the switch statement in `play`
    2. Copy and paste, for example, `_playMinion` and change it to do the code you want

## Updating card creators
1. Add a default function for the card type in `cardcreator/lib.ts:getCardFunction`
2. Add a function for creating the card class in `cardcreator/custom.ts:cardTypeFunctions`. Just copy an existing one, like `Location()` and change it. (make sure it follows the naming convention. the name of the type, capitalized.)
3. If the card class exists in vanilla Hearthstone, add code for it in `cardcreator/vanilla.ts:create`.

## Other
1. Add it to `src/helper/validator.ts:requiredFieldsTable`. If your type has no specific required field, just add `"[name of type]": [],`. Otherwise, something like this: `"Test": ["test"],`.
2. If the card is going on the board, update `src/core/functions.ts:canBeOnBoard`
3. Add code for it in `src/core/interact.ts:getReadableCard`.

## Optional
1. Add an example card for it.
2. Add a card class specific command. See the `use` command for an example of how to do this.
3. Add code for it in `src/core/ai.ts` code for it. (This is optional since it is hard)

# Conclusion
Congratulations! You now have a basic card type. Of course, at this state the type doesn't do anything special. If you want the type to do more special things, you will have to basically mod the game. Feel free to use the discussions tab to ask for help.