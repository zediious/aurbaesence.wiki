### Please read everything in this section! There are many important things here!

## Launching Mod Organizer 2
1. Navigate to C:\tpfzs (or wherever you installed the mod list) and open ModOrganizer.exe.

2. If you don't have Microsoft VC_Redist installed, you may see an error. You can download the latest versions [here](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170)

3. A dialogue will appear and ask if you want to associate Mod Organizer with nxm links. Click **Yes.**

## ENB
ENB is not required per se to use this mod list, but many visual mods in the list rely on ENB and may not work properly without it. As such, there is currently no support for removing the ENB. It is possible to do such, by simply disabling the ENB related mods in the load order, but I cannot offer support if you do this.

As mentioned earlier, I am planning to create a "Performance Version" of this list, that will not include any taxing graphical mods (including ENB). Stay tuned for that if you cannot use ENB and do not feel comfortable modifying the list yourself.

For now, you have the option of disabling the default "Serio ENB - TPF Edits" in favor of "Ominous ENB". You can simply disable one and enable the other in the ENB mod category near the top of the left pane if you so choose.

## Check your Overwrite Directory

Occasionally, Wabbajack and/or Rootbuilder can place files that were installed by other mod lists and/or were already in your Skyrim installation folder inside the Overwrite directory for this mod list. This can cause a number of issues, including extremely long loading times or not loading at all. Perform the following steps to ensure this directory is not interfered with by other files.

1. If you did not perform the steps [here](https://github.com/zediious/tpfz-sprinkles/wiki/Cleaning-your-SSE-Install), you MUST do so. If you are knowledgeable, you may be able to remove files from this directory that should not be there and then simply verify your game install. If you do not understand this, PLEASE follow the directions in the link above.

2. In the left pane of Mod Organizer, scroll all the way to the bottom, where you will find an "Overwrite" mod underneath the "To Test" separator. Double click this.

3. If you have not run the game yet, this mod/directory should be *completely* empty. If it is not, *double check* that you have performed Step 1. If you have, simply select all of the files inside of the Overwrite mod, right click them, and delete.

If you are *sure* you have performed Step 1, then those file should not be in the Overwrite again. If you find this is not the case, reach out on our Discord.

The only files/directories that would be in the Overwrite mod after launching the game are as follows;
- NetScriptFramework (if you experience a crash, logs go here)
- Platform/CEFTemp/Many Files
- Root/d3dx9_42.log
- SKSE/Plugin log files

## Launching the Game (PLEASE READ THIS SECTION! IT WILL PREVENT ISSUES!)
The hard part is now over. Carry on, the end is in sight!

1. In Mod Organizer 2, select SKSE from the drop-down menu next to the Run button and click Run. You should ALWAYS run the mod list with the SKSE executable, do NOT use the Skyrim SE executable. You can create a shortcut on your desktop if you wish using the Shortcut button under the Run button.

### DEFINITELY READ THIS

At this point Mod Organizer will become "Locked", while the Skyrim executable is running. **Under NO circumstances, should you ever click the "Unlock" button while you are playing the game!** This includes immediately when it appears. Mod Organizer needs to be in this state for the mod list to launch and work properly. If you do click Unlock, you will more than likely be faced with Infinite Loading Screens, or other issues.

2. Once Skyrim starts, create a new game. **Loading an old save at this point will corrupt that save, do not do this.**

3. Currently, there is an issue where the character creation screen is too bright. [This is being looked into](https://github.com/zediious/tpfz-sprinkles/issues/8). In the meantime, you should select the Race you want your character to be, and then move on to the next step. Rarely, the bright screen issue does not occur. If you can see your character clearly, then you can fully create your character now, and skip Step 6.

4. **As soon as you gain control of your character, do nothing.** The mods are loading and this can take a little bit of time. You’ll see a list of mods initializing in the top left of the screen, and you will see automated messages telling you that your MCM is automatically being configured. Please, follow the instructions in these messages, and **DO NOT** do anything until notification messages have ceased. This may take a bit of time, but be patient. This only needs to happen on the first load into a new game.

5. Once you see that no more items are appearing in the list in the top left, you can proceed to the next steps.

6. IF you had the bright screen issue when the Race Menu first appeared, open the console with the [Tilde/Backtick Key](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fwww.theitbase.com%2Fwp-content%2Fuploads%2F2020%2F01%2FBacktick.jpg&f=1&nofb=1&ipt=bf4ef1d8142feb86fa6843d17d61250c3a057c5b11f89931a61777c20f3de676&ipo=images) below your Escape key, and enter the following command `showracemenu`. This will re-open the Race Menu screen. Create your character and name them whatever you’d like.

7. At this point, you should make a save, and reload that save before continuing.
  - Dodging will not use stamina until you reload a save on a new game.
  - Occasionally, certain UI elements will not appear until you reload a save on a new game.

### Important Notes

There is a major issue with **one** of the starting scenarios you can choose when speaking to "The Messenger". Under **NO CIRCUMSTANCES** should you select the "Dragonborn" -> "High Hrothgar" start. This scenario completes quests in ways that [At Your Own Pace](https://www.nexusmods.com/skyrimspecialedition/mods/52704) does not support, completely breaking the main quest. I won't be *too* mad if you select this start and ask about it, but I will be sad because that means you did not *read*.

If you plan to play the Dawnguard questline, there is an issue with beginning the quest in the current version. [Check this relevant issue to see how you can get around it.](https://github.com/zediious/tpfz-sprinkles/issues/75)

There is currently an issue with a World Encounter that begins at around level 20. [Follow this link to read the relevant issue and fix it](https://github.com/zediious/tpfz-sprinkles/issues/74). This will be fixed in the next version of the modpack (which will be save-unsafe)

## Main Quest and College of Winterhold Quest Changes

We use [At Your Own Pace](https://www.nexusmods.com/skyrimspecialedition/mods/52704) to modify the pacing of the main quest and the College of Winterhold questline. This mod makes changes to a LOT of familiar aspects of these quests, so you may feel like something is not working correctly at times.

In combination with [College of Winterhold - Quest Expansion](https://www.nexusmods.com/skyrimspecialedition/mods/66666), you will not be able to start Saarthal until you have completed the quests for the masters of each school of magic.

Read the mod page thoroughly to know what to expect! We are **NOT** using the Thieves Guild module of this mod.

## The MCM Settings

By default, MCM Recorder will run a custom preset that has been created for this mod list. Most MCM configuration menus will be automatically configured for you, using the recommended settings. You will, however, need to configure the MCM for a few mods;

### Valhalla Combat

IF you decide to [change the block key](https://github.com/zediious/tpfz-sprinkles/wiki/Power-Attacking-and-Blocking) from Duel Wield Parrying SKSE, you will also need to change the block key in the Compatibility section of this mod. Dual Wield Parrying uses a different system to send the blocking action to the game, and Valhalla needs to know which key is initiating this separate action to properly start a timed block. If you are not rebinding your block key, you do not need to worry about this.

### Shadow of Skyrim

1) Go to the *Shadow of Skyrim* MCM menu, open the General tab.

Check the "Enabled" checkbox and allow the mod to initialize. Make sure you see "Shadow of Skyrim Initialized" at the top left of your screen after it takes you out of the MCM menu. Then, you need to open the MCM menu again and select the following options to set the settings.

1) Respawn Tab > Respawn Location > Set to **Last Location**
2) Defeat Tab > Bleedout Style > Set to Animation(this is a vital setting)
2) Developer Tab > Check Enable Developer Mode AND Compatibility Mode AND Alternate Start Compatibility (these are vital settings)

### Thieves Guild Requirements

MCM Recorder fails to configure this mod due to some issues with how TGR has created it's MCM. The Alternate Locations for Gems setting from this mod currently has an issue where a gem in The Frozen Hearth (Winterhold inn) will be placed outside of the building bounds. This can easily be fetched using the TCL console command, but you may want to avoid this setting until I have created a patch and released a new version with that patch.

### DynDOLOD 

After you have entered an exterior world space for the first time, DynDOLOD will enable. You can then edit the MCM configuration to modify your tree render distance among other settings. These configuration options can have a drastic effect on performance, so change them wisely.

You are welcome to change the other MCM configurations as you wish, especially hotkeys. Do note, however, that some options may change the experience drastically, or introduce bugs that are alleviated by disabling that setting. If you are unsure, please ask in our Discord about the setting.

## Final Thoughts & Best Practices

- There is currently an issue with a World Encounter that begins at around level 20. [Follow this link to read the relevant issue and fix it](https://github.com/zediious/tpfz-sprinkles/issues/74). This will be fixed in the next version of the modpack (which will be save-unsafe)

- Report any bugs/issues or anything remotely odd on our [issue tracker!](https://github.com/zediious/tpfz-sprinkles/issues) Reporting issues you find helps to make this mod list better for everyone :)

- If you find a bug or anything weird in game, make sure to check the [current issues](https://github.com/zediious/tpfz-sprinkles/issues) before posting on Discord or making a new issue.

- Endorse the mods that have been downloaded by this list! Without the mod authors, the list could not exist. You definitely don't have to click endorse 1500+ times in one day, but check your Nexus download history every once in a while and spend some time endorsing these mods. Wabbajack has made it incredibly easy to get the mods downloaded, but the authors deserve some commendation for their work, in my opinion. [Follow this link to get to your download history!](https://www.nexusmods.com/skyrimspecialedition/users/myaccount?tab=download+history)

- If you are not familiar with the contents of this modlist, you can view the **Notable Mods** sections in the Wiki sidebar for a full-detailed breakdown of all the important mods in this list (this section is still a WIP!). You can also view the Load Order Library list at the link in the sidebar to view the full mod list.

- When launching the game through Mod Organizer, **NEVER** click the "Unlock" button on the small window that Mod Organizer creates. This **WILL** cause issues!

- It's recommended that after MCM configuration has finished, that you make a save, and reload that save before continuing.
  - Dodging will not use stamina until you reload a save on a new game.
  - Occasionally, certain UI elements will not appear until you reload a save on a new game.

- **NEVER** save right after a loading screen. Wait 30 seconds before saving to let scripts finish executing.

- Quicksaves are automatically turned into Manual Saves. It is recommended to save **early** and **often**. Every 15 minutes and before interacting with quest NPCs, quest objects, and entering new zones should be sufficient. **Old saves can be deleted, but forgetting to save loses progress forever!**

- It is recommended that you do not load autosaves as a rule. They are kept on by default, because I like to live a *little* over the edge, and want a fail-safe in the event that I forget to save. You are welcome to (and probably should) disable autosaves, and only rely on manually-initiated saves. If you want to read more about the subject, check out **mator's** [response to a discussion on the topic here](https://www.reddit.com/r/skyrimmods/comments/7bkazq/comment/dpj3cx7/)

- Wabbajack supports updating/upgrading over an existing installation, but it will automatically delete any files that aren’t used for the modlist installation. This means if you have changed the modlist in any way, Wabbajack will delete those changes and **may even delete your saves.** Keep backups of any changes you do make (as ill-advised as making changes may be).

## [NEXT -> Mod List Tweaks - Power Attacking and Blocking](https://github.com/zediious/tpfz-sprinkles/wiki/Power-Attacking-and-Blocking) 