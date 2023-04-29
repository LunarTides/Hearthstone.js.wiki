Adding a class in Hearthstone.js is surprisingly easy. Here's how:

## Automatic Way (Recommended)
1. Open the Hearthstone Runner.
2. Enable Developer Mode by typing `m`.
3. Open the Class Creator by typing `s`.
4. It will now ask you:
    1. `What should the name of the class be?`: The name of the class you want to create. This can be anything (eg: `Mage`).
    2. `What should the display name be?`: The name that you want the default hero to be named. This can be anything (eg: `Jaina Proudmoore`).
    3. `What is the description of the hero power?`: What the description of the hero power should be (eg: `Deal 1 damage.`)
    4. `How much should the hero power cost?`: What the hero power should cost. For all classes except Demon Hunter, this is 2. Just press enter to apply the default.
5. Open `cards/StartingHeroes/[class name].js` in your favorite code editor.
6. Add logic to `heropower`

## The Manual Way
1. Navigate to the Hearthstone.js folder.
2. Go to the `cards` folder.
3. Go to the `StartingHeroes` folder.
4. Copy and paste a file and rename it to what the new class should be named: Example `gnome_hunter.js`.
5. Open the file in your favorite editor and change:
    1. `name` to `[Class name] Starting Hero`. Example: `Gnome Hunter Starting Hero`.
    2. `displayName` to anything you want. Example: `Hunter Gnomingstein`.
    3. `desc` to anything you want, it won't be seen anyway.
    4. `class` to the class name. Example: `Gnome Hunter`.
    5. `hpDesc` to the description of what the hero power does.
    6. `hpCost` to how much the hero power costs. If you don't put this here, it default's to 2.
6. Add logic to `heropower`

And that's it. Now if you put `Class Name` in a new card, it works.