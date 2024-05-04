1. Capturing some useful data from your existing install.

First, run `;version` so you can get some baseline information.

In the screenshot below, we can see my `Ruby version` and my `Lich version` and my `LICH_DIR` which is the location of my lich installation before I start the process.

If your Ruby version is 3.2.2 (like in my screenshot) or higher, stop here and just do an in-place lich-update: Login a single character and run `;lich5-update --update`

![image](https://github.com/elanthia-online/lich-5/assets/93822896/5ab38024-e03c-45c6-a0a2-9ec7380832d5)

Exit the game after capturing all the info in that screenshot (maybe take a screenshot of your own for easy reference, or copy-paste the output to a text file for easy copy-paste reference...)

2. Download new lich

Head over to https://github.com/elanthia-online/lich-5/releases/latest and download the Ruby4Lich5.exe filefor the then-current latest release. See screenshot below. (As of writing, 5.8.1 is the what the link takes me to as the latest release.)

Make a note where you've saved Ruby4Lich5.exe. I like to keep it in my Downloads folder.

![lich-5-latest](https://github.com/elanthia-online/lich-5/assets/93822896/8d966727-f0ac-41a4-8d63-688678a1ebb5)


3. Uninstalling Lich

In your search bar type `programs`, which should then give you an option for the `Add or remove programs` settings page. (See screenshot below)

![add-remove-programs](https://github.com/elanthia-online/lich-5/assets/93822896/05dc6cc1-3b21-4716-8d58-fc72e90b0f9e)

You can search or you can scroll. I chose to search to keep the screenshot simple. :)

Note: You may have more than one lich installation. Uninstall them all...

![add-remove-programs](https://github.com/elanthia-online/lich-5/assets/93822896/5f2207a3-b094-4058-a8fc-cba2723720aa)

Click on `Uninstall`

![image](https://github.com/elanthia-online/lich-5/assets/93822896/0a37f4cc-be42-417a-a47f-9890ba839704)

Click on `Uninstall` again

![image](https://github.com/elanthia-online/lich-5/assets/93822896/3f166e65-9600-4f58-a189-46b59af19eaf)

Click on `Yes`

![image](https://github.com/elanthia-online/lich-5/assets/93822896/92e0442b-23f2-4063-a0f3-a9de3a5b8d10)

Wait patiently till the uninstaller finishes

![image](https://github.com/elanthia-online/lich-5/assets/93822896/27a6ee0a-7f7b-47ee-a338-bf6dba591586)

4. Reboot

5. Install new lich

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

5. Reconcile old settings into your new folder.

As of this writing, the lich installer puts the new version of the lich5 folder in your desktop. This may not be where your original lich install is/was. If it isn't, or if this is a new installation. (Check your screenshot, or notes from the very start of this process...)

If you started on lich-4, or your lich location changed, you may want to copy over some files. Namely:
1. Navigate to your Old Lich data folder `oldlich\data` and copy the entry.dat file. ## This file contains your saved logins
    - Navigate to your New Lich 5 data folder `lich-5\data` and paste your entry.dat file.
2. Navigate to your Old Lich data folder `oldlich\data` and copy the lich.db3 file. ## This file contains your lich/character settings.
    - Navigate to your New Lich 5 data folder `lich-5\data` and paste your lich.db3 file.
3. Navigate to your Old Lich data folder `oldlich\data` and copy the alias.db3 file. ## This file contains your saved lich aliases
    - Navigate to your New Lich 5 data folder `lich-5\data` and paste your alias.db3 file.
4. If you're a DR player:
    - Navigate to your Old Lich data folder `oldlich\scripts\profiles` and copy all your YAMLs.
    - Navigate to your New Lich 5 data folder `lich-5\scripts\profiles` and paste all your YAMLs.

At this point, everything should be updated and good to go. If you use genie, you need to update your ruby path. Run `;version` again, and copy paste that into your [relevant genie settings](https://github.com/GenieClient/Genie4/wiki/02.-Connecting-and-Profiles#lich-connect).