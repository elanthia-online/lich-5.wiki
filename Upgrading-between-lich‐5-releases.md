Some of this might turn out DR specific, but let's get started.

First, run `;version` so you can get some baseline information.

In the screenshot below, we can see my `Ruby version` and my `Lich version` (along with some other data we'll reference later.

If your Ruby version is 3.2.2 (like in my screenshot) or higher, you can probably just do an in-place lich-update. See link here: <insert link here>

These instructions apply regardless of your lich version, note.

If your Lich version is 5.x, skip the next step. If your Lich version is lower than 5, note your LICH_DIR in the screenshot. You'll likely want to revisit that location to grab old settings, and scripts you might want to bring to your new Lich 5 installation, which will end up in a different directory.

![image](https://github.com/elanthia-online/lich-5/assets/93822896/5ab38024-e03c-45c6-a0a2-9ec7380832d5)

Exit the game after capturing all the info in that screenshot (maybe take a screenshot of your own for easy reference, or copy-paste the output to a text file for easy copy-paste reference...)

What we're going to be doing now is uninstalling old Lich, and then re-installing the latest lich (at time of writing, it is 5.8.1, but head over to https://github.com/elanthia-online/lich-5 and click on the link for whatever is the then-current latest release. See screenshot below.)

![lich-5-latest](https://github.com/elanthia-online/lich-5/assets/93822896/a6be9b34-df31-4a58-8671-0a1518c44404)

Uninstalling Lich

In your search bar type `programs`, which should then give you an option for the `Add or remove programs` settings page. (See screenshot below)

![add-remove-programs](https://github.com/elanthia-online/lich-5/assets/93822896/05dc6cc1-3b21-4716-8d58-fc72e90b0f9e)

You can search or you can scroll. I chose to search to keep the screenshot simple. :)

Note: You may have more than one. Uninstall them all...

![add-remove-programs](https://github.com/elanthia-online/lich-5/assets/93822896/5f2207a3-b094-4058-a8fc-cba2723720aa)

Click on `Uninstall`

![image](https://github.com/elanthia-online/lich-5/assets/93822896/0a37f4cc-be42-417a-a47f-9890ba839704)

Click on `Uninstall` again

![image](https://github.com/elanthia-online/lich-5/assets/93822896/3f166e65-9600-4f58-a189-46b59af19eaf)

Click on `Yes`

![image](https://github.com/elanthia-online/lich-5/assets/93822896/92e0442b-23f2-4063-a0f3-a9de3a5b8d10)

Wait patiently till the uninstaller finishes

![image](https://github.com/elanthia-online/lich-5/assets/93822896/27a6ee0a-7f7b-47ee-a338-bf6dba591586)

At this stage, the safest next action is to reboot.

Head back to your downloaded `Ruby4Lich5.exe` installer and double click it.

![image](https://github.com/elanthia-online/lich-5/assets/93822896/ed4f73b1-f780-4975-a667-51249a5962d0)

Select Next, you may be prompted for an existing `C:\Ruby4Lich5` 

![image](https://github.com/elanthia-online/lich-5/assets/93822896/a2de557e-e6f2-4149-97d0-d38287d9b391)

Install to that folder anyway...

![image](https://github.com/elanthia-online/lich-5/assets/93822896/e9b21550-83f5-4a6e-bf3c-d6ad902e2c85)

Choose to install Ruby and Lich Files...

![image](https://github.com/elanthia-online/lich-5/assets/93822896/fcfd9580-8a0a-4063-923e-1d16d44c8921)

Wait patiently for the installer to finish...

![image](https://github.com/elanthia-online/lich-5/assets/93822896/b43f59d4-35ea-493d-9de4-5b7408be4e67)

If you started on a lich-5 version already (Check your screenshot, or notes from the very start of this process...)

If you started on lich-4, or your lich location changed, you may want to copy over some files. Namely:
1. Navigate to your Old Lich data folder `lich\data` and copy the entry.dat file. ## This file contains your saved logins
    - Navigate to your New Lich 5 data folder `lich-5\data` and paste your entry.dat file.
2. Navigate to your Old Lich data folder `lich\data` and copy the lich.db3 file. ## This file contains your lich/character settings.
    - Navigate to your New Lich 5 data folder `lich-5\data` and paste your lich.db3 file.
3. Navigate to your Old Lich data folder `lich\data` and copy the alias.db3 file. ## This file contains your saved lich aliases
    - Navigate to your New Lich 5 data folder `lich-5\data` and paste your alias.db3 file.

At this point, everything should be updated and good to go. If you use genie, you need to update your ruby path. Run `;version` again, and copy paste that into your [relevant genie settings](https://github.com/GenieClient/Genie4/wiki/02.-Connecting-and-Profiles#lich-connect).