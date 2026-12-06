The Lich installer asks where to put the new Lich5 folder: the Desktop, `C:\Ruby4Lich5\Lich5`, or a folder you choose. If the new folder isn't where your original copy was, there is a need to reconcile the existing Lich5 folder with the new. At this point, make sure to [check your existing install location](https://github.com/elanthia-online/lich-5/wiki/Capturing-some-useful-data-from-your-existing-Lich-install) and note it for reference.

Before doing anything. Back up your existing Lich install. I like to make a copy of the folder, and rename it Lich5-previous.

Right-click your `Lich5` folder. Copy.
Right-click inside the same folder. Paste.
Right-click the new `Lich5 - Copy` folder. Rename. Call it something like `Lich5-previous-backup`

Next, Right-click your `Lich5` folder. Rename. Call it `Lich5-old`

Head over to where the installer put the new Lich5 folder. Right-click the new `Lich5` folder. Cut.
Head over to your existing Lich location. Right-click. Paste.

Now your new shiny Lich5 folder is where it's expected to be...

The simplest way to bring your data across is to copy the whole old `data` folder: copy everything in `Lich5-old\data` and paste it into your new `Lich5\data`, replacing files when asked, except `effect-list.xml`: keep the new one, since it ships with Lich. If you'd rather copy only the important files, these are the ones:

1. Navigate to your Old Lich data folder `Lich5-old\data` and copy the entry.yaml file. ## This file contains your saved logins. Older installs may have entry.dat instead (copy that too if you have it; Lich offers to convert it to entry.yaml).
    - Navigate to your New Lich 5 data folder `Lich5\data` and paste your entry.yaml file.
2. Navigate to your Old Lich data folder `Lich5-old\data` and copy the lich.db3 file. ## This file contains your lich/character settings.
    - Navigate to your New Lich 5 data folder `Lich5\data` and paste your lich.db3 file.
3. Navigate to your Old Lich data folder `Lich5-old\data` and copy the alias.db3 file. ## This file contains your saved lich aliases
    - Navigate to your New Lich 5 data folder `Lich5\data` and paste your alias.db3 file.
4. If you have one, copy `Lich5-old\data\frontends.yml` into `Lich5\data` too. ## This file contains your custom front-end definitions.
5. Navigate to your Old Lich scripts\custom folder `Lich5-old\scripts\custom` and copy any custom scripts you wish to bring to your new install
    - Navigate to your New Lich 5 scripts\custom folder `Lich5\scripts\custom` and paste your custom scripts.
6. If you're a DR player:
    - Navigate to your Old Lich scripts\profiles folder `Lich5-old\scripts\profiles` and copy all your YAMLs.
    - Navigate to your New Lich 5 scripts\profiles folder `Lich5\scripts\profiles` and paste all your YAMLs.
    - If you keep game-specific profiles in `Lich5-old\data\<game>` instead (for example `data\DR`) (Lich loads them from there when `base.yaml`, `base-empty.yaml` and your `<character>-setup.yaml` are in that folder), copy that folder too. Copying the whole `data` folder above already covers it.
