**Making simple cards (relative)**

# Blueprint
A card blueprint contains many different fields.

## Common
```ts
name: 'Example Card 1',
```
The name has to be unique for every card blueprint. So if you make two different cards, the cards can't have the same name.
If you have a common name like "Plant", use the display name field (explained down below)

```ts
displayName: 'Example',
```
This is optional. This will be used instead of the name when displaying the card for the user, and it doesn't need to be unique.

```ts
text: 'This card will bake you a cookie!',
```
The text should describe what the card does. Take inspiration from how Hearthstone by Blizzard (hereby referred to as "Vanilla") describes their cards in the card's description, giving just enough information, without the nuances.

It is also possible to add tags to text:
```ts
text: '<b>This is bold!</b> <i>This is italic</i> <bg:#FF0000>This has a red background</bg> <bg:bright:yellow>This has a bright yellow background</bg> <bg:rgb(0, 255, 0)>This has a green background</bg>',
```
More information about tags in the tags section.

```ts
cost: 1,
```
This is how much the card costs. This is usually in mana.

```js
type: 'Minion',
```
This is the type of the card. As of writing this, the valid types are: [here](https://github.com/LunarTides/Hearthstone.js/blob/d70b52e99379d0101e718a2c9aeb39838168dfe3/src/types/card.ts#L15-L21).

```ts
classes: ['Neutral'],
```
This is the classes that the card belongs to. As of writing this, the valid classes are: [here](https://github.com/LunarTides/Hearthstone.js/blob/d70b52e99379d0101e718a2c9aeb39838168dfe3/src/types/card.ts#L26-L42).

You can have multiple classes like this:
```ts
classes: ['Mage', 'Paladin'],
```

```ts
rarity: 'Legendary',
```
As of writing this, the valid rarities are: [here](https://github.com/LunarTides/Hearthstone.js/blob/d70b52e99379d0101e718a2c9aeb39838168dfe3/src/types/card.ts#L47-L52).

```ts
uncollectible: false,
```
If a card is uncollectible, you cannot add it to the deck, and it won't appear in card pools (handled by the game automatically). An uncollectible card can still be explicitly created by other cards.

```ts
id: 30,
```
The id of the blueprint. This is the same as name, as it is unique per blueprint (Very important)

All of the above fields are REQUIRED for every blueprint. If you forget one, the typescript compiler will be mad.

## Type Specific
There also exists type-specific fields. Whether these fields are required or not depends on the type of the blueprint.
If you forget one, or add one that shouldn't be there, the Blueprint Validator that runs at start will be mad.

```ts
// Required for Minions AND Weapons
stats: [1, 2],
```
This is the Attack / Health of the minion (In that order).

```ts
// Required for Minions
tribe: 'Beast',
```
This is the tribe / race of the minion. As of writing this, the valid tribes are [here](https://github.com/LunarTides/Hearthstone.js/blob/d70b52e99379d0101e718a2c9aeb39838168dfe3/src/types/card.ts#L78-L91).

```ts
// Required for Spells
spellSchool: 'Fire',
```
This is the spell school of the spell. As of writing this, the valid spell schools are [here](https://github.com/LunarTides/Hearthstone.js/blob/d70b52e99379d0101e718a2c9aeb39838168dfe3/src/types/card.ts#L65-L73).

```ts
// Required for Location Cards
durability: 2,
```
This is how many times a location card can trigger before breaking.

```ts
// Required for Location Cards
cooldown: 2,
```
This is how long you have to wait before using the location card after using it. Afaik, this is always 2 in vanilla.

```ts
// Required for Hero Cards
hpText: 'Deal 2 damage.',
```
This is the description of the hero power.

```ts
// Required for Hero Cards
hpCost: 2,
```
This is how much the hero power costs.

And that is everything you can put in a blueprint. Of course, there are more niche things you would want to do, like colossal cards. If you want to do more specific things, you need abilities.

But first, let's look at a full example card

```ts
// Created by Hand

import { type Blueprint } from '@Game/types.js';

export const BLUEPRINT: Blueprint = {
    name: 'Minion Example',
    stats: [1, 2],
    text: 'Just an example card (Does nothing)',
    cost: 1,
    type: 'Minion',
    tribe: 'None',
    classes: ['Neutral'],
    rarity: 'Free',
    uncollectible: true,
    id: 29,
};

```

## Create
Abilities will be explained in more detail later.

The first argument will be explained later so we won't use it here.
```ts
// This ability is triggered when the card is created (e.g. At the start of the game, when the player's decks are populated)
create(_, self) {
    // The first argument will be explained later so we won't use it here.
    // The second argument is the card itself (not the blueprint).

    // Let's add a keyword
    self.addKeyword('Taunt');
    self.addKeyword('Divine Shield');

    // If we want colossal
    // The '' will be replaced by this minion when this minion is later played
    // The other elements are the names (not display names) of other minions.
    self.addKeyword('Colossal', ['Top Minion', '', 'Bottom Minion']);

    self.runes = 'FFB';
}
```

## Abilites
Here is an example of a battlecry ability

```ts
// ...
text: '<b>Battlecry:</b> Gain +1/+1.',
// ...

// The player argument is the card's owner.
battlecry(plr, self) {
    self.addStats(1, 1);
},
```

That was a pretty simple ability example. Here is a more complicated one:
```ts
// ...
text: 'Deal 2 damage to a Minion',
// ...
type: 'Spell',
// ...

cast(plr, self) {
    // The `game` variable is a super-global variable (you can access it from any file without getting it from anywhere)

    // `game.interact.selectCardTarget` prompts the player to select a card target.
    // The prompt is 'Deal 2 damage to a Minion' and the player can select 'any' side.
    const target = game.interact.selectCardTarget('Deal 2 damage to a Minion', self, 'any');
    game.attack(2, target);
}
```

There is also the passive ability, which is out of the scope of this page.

Here is a finished example card (gotten from 'cards/Examples/3/2-discover.ts'):
```ts
// Created by Hand

import assert from 'node:assert';
import { type Blueprint } from '@Game/types.js';

export const BLUEPRINT: Blueprint = {
    name: 'Discover Example',
    text: 'Discover a spell.',
    cost: 1,
    type: 'Spell',
    spellSchool: 'None',
    classes: ['Neutral'],
    rarity: 'Free',
    uncollectible: true,
    id: 51,

    cast(plr, self) {
        // Discover a spell

        // The discover function needs a list of cards to choose from.
        // This list will act like a pool of cards.

        // This gets every card from the game, excluding uncollectible cards.
        let pool = game.functions.card.getAll();

        // We need to filter away any non-spell cards.
        pool = pool.filter(c => c.type === 'Spell');

        // Interact.discover(prompt, pool, ifItShouldFilterAwayCardsThatAreNotThePlayersClass = true, amountOfCardsToChooseFrom = 3)
        const SPELL = game.interact.card.discover('Discover a spell.', pool);

        // If no card was chosen, refund
        if (!SPELL) {
            return game.constants.REFUND;
        }

        // Now we need to actually add the card to the player's hand
        plr.addToHand(SPELL);
        return true;
    },

    test(plr, self) {
        plr.inputQueue = '1';
        plr.hand = [];

        for (let i = 0; i < 50; i++) {
            self.activate('cast');

            const CARD = plr.hand.pop();

            assert(CARD);
            assert.equal(CARD.type, 'Spell');
            assert(Boolean(CARD) && game.functions.card.validateClasses(CARD.classes, plr.heroClass));
        }
    },
};

```

# Tags
Tags can be used for abilities / keywords in descriptions:
```ts
text: '<b>Battlecry:</b> Gain +1/+1 and <b>Rush</b>. <i>(Gets discarded in 2 turns)</i>',
```

Tags can also be used in the `game.log` function which is a wrapper for `console.log`:
```ts
game.log("<red>Error: <yellow>%s</yellow> is not a valid answer</red>", answer);
// Outputs: (In red)Error: (In yellow){answer}(In red) is not a valid answer
```
You can also manually use it in any string you want
```ts
let textToParse = "<green>Success!</green>";
let text = game.functions.color.fromTags(textToParse);
game.log(text);
```