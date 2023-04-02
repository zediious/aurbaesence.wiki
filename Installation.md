### Skyrim Setup

*These instructions are ripped directly from Living Skyrim's installation README. No reason to fix what ain't broke*

As with any modlist, it is strongly recommended that you start with a clean, unmodified installation of Skyrim: Special Edition. To get your Skyrim SE to this state, follow these steps:

1. In Steam, uninstall Skyrim: Special Edition (Right-click > Manage > Uninstall). 
2. If there are any files leftover in the Skyrim Special Edition game folder (Right-click > Properties… > Local Files > Browse Local Files…), delete them.
3. Install Skyrim: Special Edition.
4. In Steam, set Skyrim: Special Edition to update only when opened. (Right-click > Properties… > Updates > Automatic updates > Only update this game when I launch it)
5. Launch Skyrim SE to create any INI or registry entries the game needs. Immediately exit after the launcher has successfully selected a graphics preset for your hardware. The INIs will be overwritten by the ones included in the Wabbajack installer.

You should update your Skyrim to the latest version before installing. This list runs on Skyrim 1.5.97, but expects your game to be updated to the latest version.

## Installation

1. Download the latest [Wabbajack Installer](https://github.com/wabbajack-tools/wabbajack/releases). Do not run anything until instructed to do so.
2. Create a new folder in the root of the drive where you want Wabbajack to be installed. (C:\ will be used as an example, but it can be placed in any drive.) Name this folder “Wabbajack”. **Important!:** Wabbajack must be placed in a separate folder from where the installation will occur. 
3. Create a second folder called C:\tpfzs. This folder is where everything will be installed. You can also place it where you would like and name it what you would like, but ensure the location you place it in is not under the protection of your Antivirus.
4. Ensure that the newly created directory is **completely empty.**
5. Ensure that Wabbajack.exe is placed in C:\Wabbajack.

### Wabbajack Installation
1. Download the latest [mod list .wabbajack file](https://drive.google.com/drive/folders/1T34Kdhm9UC6soylcPfMPODPD-lVpAv7o?usp=sharing). In the future, you will be able to install the modlist from the Wabbajack gallery UI, and these instructions will change.
2. Once downloaded, double click the downloaded .wabbajack file.
3. Wabbajack will open at this point. Set the Installation Location to C:\tpfzs (or wherever you created that directory). The download location does not need to be set manually unless you have drive space limitations. Downloading to a separate folder is fine (for example, on a HDD), but as before it is recommended that the actual install be placed on a SSD. **Important!:** Do not install the modlist to your Skyrim SE installation folder OR the folder that Wabbajack.exe is in. Seriously, this is VERY important. If you are at all confused by this, PLEASE reach out on our Discord!
4. Click Run.

#### With Nexus Premium
5. Wabbajack will walk you through logging into the Nexus and authorizing an API key so it can download mods if you have not done so previously.
6. Let Wabbajack do its thing. This will take a little while (usually 2-3 hours at most), so go get a snack and read a book for a bit. If you have good enough internet, YouTube is also your friend here.

#### Without Nexus Premium
5. Wabbajack will prompt you to click all the needed buttons to download the modlist. Be prepared for this to take a really long time, possibly more than one day. Also be aware that due to the amount of time required when installing this list manually, the list may update during the time it takes to install and you may need to start over if that happens. Put on some music or a TV show and make a day of it.

Once complete, Wabbajack will say “Installation complete! You may exit the program.” If it does not, visit the Wabbajack Discord server for assistance. **Don’t forget to upload your log file!**  

If Wabbajack fails to download a particular mod, it means that the mod has likely been updated. This also means that an update to the mod list is imminent. Be patient and wait for the new release. **Do not ask other people to share older files as this is a violation of the Nexus ToS.**  

## Post-Wabbajack Install

### Launching Mod Organizer 2
1. Navigate to C:\tpfzs (or wherever you installed the mod list) and open ModOrganizer.exe.
2. A dialogue will appear and ask if you want to associate Mod Organizer with nxm links. Click **Yes.**

### ENB
ENB is not required per say to use this mod list, but many visual mods in the list rely on ENB and may not work properly without it. As such, there is currently no support for removing the ENB. It is possible to do such, by simply disabling the ENB related mods in the load order, but I cannot offer support if you do this. As mentioned earlier, I am planning to create a "Performance Version" of this list, that will not include any taxing graphical mods (including ENB). Stay tuned for that if you cannot use ENB and do not feel comfortable modifying the list yourself.

### Launching the Game
The hard part is now over. Carry on, the end is in sight!

1. In Mod Organizer 2, select SKSE from the drop-down menu next to the Run button and click Run. You should ALWAYS run the mod list with the SKSE executable, do NOT use the Skyrim SE executable. You can create a shortcut on your desktop if you wish using the Shortcut button under the Run button.
2. Once Skyrim starts, create a new game. **Loading an old save at this point will corrupt that save, do not do this.**
3. Create your character and name them whatever you’d like.
4. **As soon as you gain control of your character, do nothing.** The mods are loading and this can take a little bit of time. You’ll see a list of mods initializing in the top left of the screen, and you will see automated messages telling you that your MCM is automatically being configured. Please, follow the instructions in these messages, and **DO NOT** do anything until notification messages have ceased. This may take a bit of time, but be patient. This only needs to happen on the first load into a new game.
5. Once you see that no more items are appearing in the list in the top left, you can proceed to the next steps.

### The MCM Settings

By default, MCM Recorder will run a custom preset that has been created for this mod list. Most MCM configuration menus will be automatically configured for you, using the recommended settings.

You will, however, need to configure the MCM for **Thieves Guild Requirements** yourself, as MCM Recorder fails to configure this mod due to some issues with how TGR has created it's MCM. The Alternate Locations for Gems setting from this mod currently has an issue where a gem in The Frozen Hearth (Winterhold inn) will be placed outside of the building bounds. This can easily be fetched using the TCL console command, but you may want to avoid this setting until I have created a patch and released a new version with that patch.

You are welcome to change the other MCM configurations as you wish, especially hotkeys. Do note, however, that some options may change the experience drastically, or introduce bugs that are alleviated by disabling that setting. If you are unsure, please ask in our Discord about the setting.

### Final Thoughts & Best Practices

- If you are not familiar with the contents of this modlist, you can view the **Notable Mods** sections in the Wiki sidebar. Soon, I will also create a spreadsheet where you can get direct links to all the mods in the list. You can also view the Load Order Library list at the link above to view the full mod list.
- Quicksaves are automatically turned into Manual Saves. It is recommended to save **early** and **often**. Every 15 minutes and before interacting with quest NPCs, quest objects, and entering new zones should be sufficient. **Old saves can be deleted, but forgetting to save loses progress forever!**
- Wabbajack supports updating/upgrading over an existing installation, but it will automatically delete any files that aren’t used for the modlist installation. This means if you have changed the modlist in any way, Wabbajack will delete those changes and **may even delete your saves.** Keep backups of any changes you do make (as ill-advised as making changes may be).
- **NEVER** save right after a loading screen. Wait 30 seconds before saving to let scripts finish executing.