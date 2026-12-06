After [Grabbing the latest lich by following this guide...](https://github.com/elanthia-online/lich-5/wiki/Downloading-the-latest-Lich-release-for-Windows) Locate your downloaded `Ruby4Lich5.exe` installer and double click it. Setup needs an internet connection, because it downloads the latest Lich from GitHub while it runs.

> Note: the screenshots below are from an older installer (Ruby 3.3.1 and Lich 5.9.2). The current installer installs Ruby 4.0, has no welcome page, and offers a third Lich5 folder option, "Choose a different folder...". The steps are otherwise the same.

![image](https://github.com/elanthia-online/lich-5/assets/93822896/ff1327b5-eb46-4d24-b21b-686c1aa734bd)

The first page is the install folder, `C:\Ruby4Lich5` by default. Select Next. You may be prompted about an existing `C:\Ruby4Lich5` if this isn't your first time installing Lich.

![image](https://github.com/elanthia-online/lich-5/assets/93822896/0c238e0b-e7e3-4a2f-9470-8071dcb6c9e8)

Install to that folder anyway...

Choose to install both Lich and Ruby ("Both Lich and Ruby")...

![image](https://github.com/elanthia-online/lich-5/assets/93822896/5ab35446-64fc-40d5-8137-c0a1a3300fe6)

Choose where to put your Lich5 folder. None of the options is selected for you, and you must pick one:

- **Place in Desktop** (`Desktop\Lich5`): preferred for GemStone IV.
- **Place in Ruby4Lich5** (`C:\Ruby4Lich5\Lich5`): preferred for DragonRealms. Note that the DR location still works for GS, but the reverse isn't always true...
- **Choose a different folder...**: pick any folder. If you pick an existing Lich5 folder, Lich is installed straight into it, which is handy for upgrading in place. Otherwise a `Lich5` subfolder is created.

![image](https://github.com/elanthia-online/lich-5/assets/93822896/ce1a3c32-a913-424a-824b-baa76ae097b5)

Wait patiently for the installer to finish...

![image](https://github.com/elanthia-online/lich-5/assets/93822896/ad1ba4f9-fc77-4dc9-809d-56bb51f3290b)

All done!

![image](https://github.com/elanthia-online/lich-5/assets/93822896/551ed828-8332-48fe-a3b0-37f4eded7e79)

The finish page has an unchecked box, "Install Ruby DevKit (developers -- downloads MSYS2, needs network)". Leave it unchecked unless you build gems yourself; players don't need it. If the Lich download failed, the finish page says "Lich was not installed" and explains why. Ruby is still installed, and you can run Setup again.
