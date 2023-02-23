Adding a class in Hearthstone.js is surprisingly easy. Here's how:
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