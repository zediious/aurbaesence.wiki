## Launching Mod Organizer 2
1. Navigate to C:\tpfzs (or wherever you installed the mod list) and open ModOrganizer.exe.

2. If you don't have Microsoft VC_Redist installed, you may see an error. You can download the latest versions [here](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170)

3. A dialogue will appear and ask if you want to associate Mod Organizer with nxm links. Click **Yes.**

## ENB
ENB is not required per se to use this mod list, but many visual mods in the list rely on ENB and may not work properly without it. As such, there is currently no support for removing the ENB. It is possible to do such, by simply disabling the ENB related mods in the load order, but I cannot offer support if you do this.

As mentioned earlier, I am planning to create a "Performance Version" of this list, that will not include any taxing graphical mods (including ENB). Stay tuned for that if you cannot use ENB and do not feel comfortable modifying the list yourself.

## Launching the Game
The hard part is now over. Carry on, the end is in sight!

1. In Mod Organizer 2, select SKSE from the drop-down menu next to the Run button and click Run. You should ALWAYS run the mod list with the SKSE executable, do NOT use the Skyrim SE executable. You can create a shortcut on your desktop if you wish using the Shortcut button under the Run button.

2. Once Skyrim starts, create a new game. **Loading an old save at this point will corrupt that save, do not do this.**

3. Create your character and name them whatever you’d like.

4. **As soon as you gain control of your character, do nothing.** The mods are loading and this can take a little bit of time. You’ll see a list of mods initializing in the top left of the screen, and you will see automated messages telling you that your MCM is automatically being configured. Please, follow the instructions in these messages, and **DO NOT** do anything until notification messages have ceased. This may take a bit of time, but be patient. This only needs to happen on the first load into a new game.

5. Once you see that no more items are appearing in the list in the top left, you can proceed to the next steps.

## The MCM Settings

By default, MCM Recorder will run a custom preset that has been created for this mod list. Most MCM configuration menus will be automatically configured for you, using the recommended settings. You will, however, need to configure the MCM for three mods;

### Shadow of Skyrim

MCM Recorder successfully configures this mod most of the time, but occasionally it does not (this is being looked into). Check if it was enabled by doing the following;

1) Go to the *Shadow of Skyrim* MCM menu, open the General tab.
2) Open a different tab in the Shadow of Skyrim MCM menu.
3) Open the general tab again.

If the "Enabled" checkbox is not checked, check it and allow the mod to initialize. Then, you need to open the MCM menu again and select the following options to set the settings to what MCM Recorder is supposed to set them to.

1) Respawn Tab > Respawn Location > Set to **Last Location**
2) Developer Tab > Check Enable Developer Mode AND Alternate Start Compatibility (this is the only necessary setting)

### Thieves Guild Requirements

MCM Recorder fails to configure this mod due to some issues with how TGR has created it's MCM. The Alternate Locations for Gems setting from this mod currently has an issue where a gem in The Frozen Hearth (Winterhold inn) will be placed outside of the building bounds. This can easily be fetched using the TCL console command, but you may want to avoid this setting until I have created a patch and released a new version with that patch.

### DynDOLOD 

After you have entered an exterior world space for the first time, DynDOLOD will enable. You can then edit the MCM configuration to modify your tree render distance among other settings. These configuration options can have a drastic effect on performance, so change them wisely.

You are welcome to change the other MCM configurations as you wish, especially hotkeys. Do note, however, that some options may change the experience drastically, or introduce bugs that are alleviated by disabling that setting. If you are unsure, please ask in our Discord about the setting.

## Finalizing your Character

We use two mods that allow us to further differentiate our characters, building a backstory for them as well as defining their "class". Follow the steps below to set up and understand these two mods.

### [Dealing with Backstories](https://www.nexusmods.com/skyrimspecialedition/mods/61106)

This mod adds three powers to your Spell menu. These three powers allow you to do a few different things in terms of how you your characters backstory will be formed.

By using the power **"Forget your Past"** you will start the game like vanilla, with no additional buffs or debuffs, and with normal starting skills. This will also remove all three powers the mod adds from your powers menu.

By using the **"Let Time Pass"** power, you are able to basically wait for a significant period of time. This allows you to emulate "settling down" after accomplishing a major task such as completing a questline.

If you use the **"Remember your Past"** power, you will enter a special area where you will "write" your characters backstory. Walk up to the large tome in the center of the room and activate it with E (this does not have a visible activator text, activate it anyways). This will bring up a smithing style menu, where you can use your "resources", which represent your "trait counts" (similar to how character creation in Fallout games works) to select what traits your character has.

These traits are not made immediately obvious from the selections. This is by design, you are meant to choose options that would suit your character, which will in turn give you a set of buffs/debuffs that suit your choices. You will also receive starting skill changes based on these choices.

After you have exhausted all options in the tome, walk into the dark end of the hallway and wait. The mod takes some time to finalize everything and send you back to your original location. You can run around and look at the things that are in the hall to pass time.

This mod is mostly for role-playing, you can completely avoid the mod if it does not interest you. 

### [Sets of Skills](https://www.nexusmods.com/skyrimspecialedition/mods/55535)

This mod adds a very simple and non-intrusive class system to the game, that can work alongside Dealing with Backstories perfectly. Within this mod's MCM menu, you can select a number of classes that your character can use. Each of these classes will "level up" as you perform relevant tasks to the class while it is in use. Each of these classes provide relevant buffs, and you gain more as you level the class.

As you master classes, you will unlock new specialized classes based on the classes you have previously mastered. This can allow you to develop a very specialized character with buffs that assist your play style.

## Final Thoughts & Best Practices

- Report any bugs/issues or anything remotely odd on our [issue tracker!](https://github.com/zediious/tpfz-sprinkles/issues) Reporting issues you find helps to make this mod list better for everyone :)

- Endorse the mods that have been downloaded by this list! Without the mod authors, the list could not exist. You definitely don't have to click endorse 1500+ times in one day, but check your Nexus download history every once in a while and spend some time endorsing these mods. Wabbajack has made it incredibly easy to get the mods downloaded, but the authors deserve some commendation for their work, in my opinion. [Follow this link to get to your download history!](https://www.nexusmods.com/skyrimspecialedition/users/myaccount?tab=download+history)

- If you are not familiar with the contents of this modlist, you can view the **Notable Mods** sections in the Wiki sidebar for a full-detailed breakdown of all the important mods in this list (this section is still a WIP!). You can also view the Load Order Library list at the link in the sidebar to view the full mod list.

- Quicksaves are automatically turned into Manual Saves. It is recommended to save **early** and **often**. Every 15 minutes and before interacting with quest NPCs, quest objects, and entering new zones should be sufficient. **Old saves can be deleted, but forgetting to save loses progress forever!**

- It is recommended that you do not load autosaves as a rule. They are kept on by default, because I like to live a *little* over the edge, and want a fail-safe in the event that I forget to save. You are welcome to (and probably should) disable autosaves, and only rely on manually-initiated saves. If you want to read more about the subject, check out **mator's** [response to a discussion on the topic here](https://www.reddit.com/r/skyrimmods/comments/7bkazq/comment/dpj3cx7/)

- Wabbajack supports updating/upgrading over an existing installation, but it will automatically delete any files that aren’t used for the modlist installation. This means if you have changed the modlist in any way, Wabbajack will delete those changes and **may even delete your saves.** Keep backups of any changes you do make (as ill-advised as making changes may be).

- **NEVER** save right after a loading screen. Wait 30 seconds before saving to let scripts finish executing.