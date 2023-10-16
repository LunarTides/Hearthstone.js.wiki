Adding a class in Hearthstone.js is surprisingly easy. Here's how:

1. Open the Hearthstone Runner.
2. Enable Developer Mode by typing `m`.
3. Open the Class Creator by typing `s`.
4. It will now ask you:
    1. `What should the name of the class be?`: The name of the class you want to create. This can be anything (eg: `Mage`).
    2. `What should the display name be?`: The name that you want the default hero to be named. This can be anything (eg: `Jaina Proudmoore`).
    3. `What is the description of the hero power?`: What the description of the hero power should be (eg: `Deal 1 damage.`)
    4. `How much should the hero power cost?`: What the hero power should cost. For all classes except Demon Hunter, this is 2. Just press enter to apply the default.
5. Open `cards/StartingHeroes/[class name].ts` in your favorite code editor.
6. Add logic to `heropower`

And that's it. Now if you put `Class Name` in a new card, it works.