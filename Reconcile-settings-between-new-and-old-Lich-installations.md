The Lich installer puts the latest version of Lich5 on the desktop. If this isn't where your original copy was, there is a need to reconcile the existing Lich5 folder with the new. At this point, make sure to [check your existing install location](https://github.com/elanthia-online/lich-5/wiki/Capturing-some-useful-data-from-your-existing-Lich-install) and note it for reference.

Before doing anything. Back up your existing Lich install. I like to make a copy of the folder, and rename it Lich5-previous.

Right-click your `Lich5` folder. Copy.
Right-click inside the same folder. Paste.
Right-click the new `Lich5 - Copy` folder. Rename. Call it something like `Lich5-previous-backup`

Next, Right-click your `Lich5` folder. Rename. Call it `Lich5-old`

Head over to the Desktop. Right-click the new `Lich5` folder. Cut.
Head over to your existing Lich location. Right-click. Paste.

Now your new shiny Lich5 folder is where it's expected to be...

1. Navigate to your Old Lich data folder `Lich5-old\data` and copy the entry.dat file. ## This file contains your saved logins
    - Navigate to your New Lich 5 data folder `lich5\data` and paste your entry.dat file.
2. Navigate to your Old Lich data folder `Lich5-old\data` and copy the lich.db3 file. ## This file contains your lich/character settings.
    - Navigate to your New Lich 5 data folder `lich5\data` and paste your lich.db3 file.
3. Navigate to your Old Lich data folder `Lich5-old\data` and copy the alias.db3 file. ## This file contains your saved lich aliases
    - Navigate to your New Lich 5 data folder `lich5\data` and paste your alias.db3 file.
4. Navigate to your Old Lich scripts\custom folder `Lich5-old\scripts\custom` and copy any custom scripts you wish to bring to your new install
    - Navigate to your New Lich 5 scripts\custom folder `lich5\scripts\custom` and paste your custom scripts.
5. If you're a DR player:
    - Navigate to your Old Lich scripts\profiles folder `Lich5-old\scripts\profiles` and copy all your YAMLs.
    - Navigate to your New Lich 5 scripts\profiles folder `lich5\scripts\profiles` and paste all your YAMLs.