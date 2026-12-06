# **Before proceeding to install Lich, please ensure you can get into the game using Wrayth without Lich**

## 1. If you are installing Lich/Ruby for the first time. Start here.
  - Windows steps
    - Requirements: Windows 11 (older versions aren't supported), and an internet connection during setup, because the installer downloads the latest Lich from GitHub. You don't need administrator rights. The installer isn't code-signed yet, so Windows SmartScreen may warn you. More detail: [Installing Ruby4Lich5](https://github.com/elanthia-online/Ruby4Lich5/wiki/Installing-Ruby4Lich5) on the Ruby4Lich5 wiki.
    1. [Download the latest Lich release for Windows](https://github.com/elanthia-online/lich-5/wiki/Downloading-the-latest-Lich-release-for-Windows)
    2. [Install Lich on Windows](https://github.com/elanthia-online/lich-5/wiki/A-visual-guide-to-installing-Lich-on-Windows)
    3. [Log into the game with Lich for the first time](https://github.com/elanthia-online/lich-5/wiki/Logging-into-Dragonrealms-or-Gemstone-with-Lich-for-the-first-time)
    4. Proceed to Game-specific procedures if playing Dragonrealms.
  - Linux steps
    - [Fedora - Detailed in the GS wiki. Applies to DR, and to GS.](https://gswiki.play.net/Lich:Software/Installation/Linux#Fedora)
    - [Ubuntu/Debian - Detailed in the GS wiki. Applies to DR, and to GS.](https://gswiki.play.net/Lich:Software/Installation/Linux#Debian,_Ubuntu_and_Chromebook)
  - Mac steps
    - [Detailed in the GS Wiki. Applies to DR, and GS. Uses Avalon as a Front End](https://gswiki.play.net/Lich:Software/Installation/macOS)

## 2. If you are upgrading Lich/Ruby from a previous version. Start here instead.
  - Universal step - If this works, skip to Front-End Procedures
    `;lich5-update --update`
  - Windows steps
    1. [Capture some useful data from your existing Lich install](https://github.com/elanthia-online/lich-5/wiki/Capturing-some-useful-data-from-your-existing-Lich-install)
    2. [Download the latest Ruby4Lich5 release for Windows](https://github.com/elanthia-online/lich-5/wiki/Downloading-the-latest-Lich-release-for-Windows)
    3. [Run the installer](https://github.com/elanthia-online/lich-5/wiki/A-visual-guide-to-installing-Lich-on-Windows) over your existing install. You don't need to uninstall first.
        - Keep the same install folder (`C:\Ruby4Lich5` by default). The new Ruby goes into its own versioned folder, such as `C:\Ruby4Lich5\4.0.10`, and `C:\Ruby4Lich5\current` and your `PATH` move to it.
        - For the Lich5 folder, pick the location your Lich5 folder was in from step 1, or use "Choose a different folder..." and point it at your existing Lich5 folder, so it gets upgraded in place. If you only want to upgrade Ruby, choose "Ruby Installation Only".
        - If the new Lich5 folder ended up somewhere else, [reconcile your settings between the old and new installs](https://github.com/elanthia-online/lich-5/wiki/Reconcile-settings-between-new-and-old-Lich-installations).
        - Once the new version works, you can delete the old Ruby version folders under `C:\Ruby4Lich5`.
    4. Proceed to Front-End Procedures if relevant, else, you're done!

## 3. Game-specific procedures
  - [Genie users need to set up paths first...](https://github.com/elanthia-online/dr-scripts/wiki/Genie)
  - [Dragonrealms](https://github.com/elanthia-online/dr-scripts/wiki/Configuring-DR%E2%80%90Scripts-with-a-new-Lich-installation)

## 4. Front-End Procedures
  - [Genie](https://github.com/elanthia-online/dr-scripts/wiki/Genie)
  - [Frostbite (on Windows or Linux)](https://github.com/elanthia-online/dr-scripts/wiki/Frostbite)
  - [Mudlet for use with screenreaders](https://github.com/elanthia-online/lich-5/wiki/Lich-and-Mudlet-for-playing-Gemstone-Dragonrealms-with-a-screen-reader)
  - [Profanity](https://gswiki.play.net/Lich:Profanity)
  - [Warlock](https://github.com/sproctor/warlock3/wiki/Lich-support)