¨![](https://www.project64-legacy.com/data/uploads/PJ64Plus_Clear.png)

# Introduction Basics

## Preparing your system for Project64 1.6 Plus

Please complete the following to prepare your system for Project64 1.6 Plus:

Make sure you have a clean and stable system, which means:

- Have all the latest drivers installed for all your hardware, especially video hardware.
- Have as few applications running as possible the emulator needs a lot of resources, the more you free the better it will perform.
- Defragment your hard drive - this could speed ROM loading and improve swap file performance.
- Temporarily disable any virus checkers or scheduled tasks - if these start while you're playing performance could suffer.

If you know your PC is not stable generally (maybe it locks up occasionally while playing PC games, or applications quit or crash for no apparent reason), stop right here and get it fixed! The emulator pushes system components hard and although it will not cause any damage, any existing stability problems that your PC may have are likely to show up when you start using the emulator.

## What is included in the package release

In simple terms, you get:

- The application (Project64 1.6 Plus.exe)
- The settings files in Config Folder:
  - Jabo.ini (Jabo video plugin-specific settings)
  - Jabo's Direct3D8 1.7.0.47c Hide Advance Settings.reg (this puts the plugin in Basic Mode)
  - Jabo's Direct3D8 1.7.0.47c Unhide Advance Settings.reg (this puts the plugin in Advanced Mode)
  - PlusBasicDInput.chm
  - Project64.cht (Cheat Database)
  - Project64.rdb (Rom Database)
  - Project64.rdx (Rom Database Xtra)
- The plugins in the Plugin folder
  - AziAudio Legacy.dll (Default Audio plugin)
  - Icepir8sLegacyLLE.dll (Default Video plugin)
  - Icepir8sLegacyRSP.dll (Default RSP plugin)
  - Jabo_Input_1.6_Plus.dll (Jabo's Direct Input plugin)
  - Jabo_Direct3D6_1.5.2c_Plus.dll (Jabo's Direct3D6 Video plugin)
  - Jabo_Direct3D8_1.6_Plus.dll (Jabo's Direct3D8 Video plugin)
  - Jabo_Dsound_1.6_Plus.dll (Jabo's Direct Sound Audio plugin)
  - Jabo's Direct3D8 1.7.0.47c.dll (Created for Project64 1.7 with Texture Pack Support)
     - Also note that this was an early beta, and has problems with any Legend of Zelda MM Games/Hacks. Use Jabo's D3D8 V1.6 Plus or Icepir8's LegacyLLE (Final) Ver. 0.3.2a
  - No audio.dll (A dummy audio plugin for use if you wish to use without any audio)
  - NRage Legacy Input.dll (NRage's Input plugin that supports both DirectInput and XInput)
  - PlusBasic_DInput.dll (This is very basic DirectInput plugin with no mempak/rumble pak support)
  - RSP_1.6_Plus.dll (Jabo & Zilmar's Reality Signal Processor)
- The language files in the Lang_Files folder (These were originally created for Project64 1.6)

TThe English, English_alternative and Swedish .pj.Lang files have been updated for Project64 1.6 Plus, the others are a wee bit outdated, so if you would like to update any language please feel free to do so. Just use the new updated English.pj.Lang as your template to add any new items added since 1.6. To use language files, simply rename this folder to Lang in the root folder with the main exe. If you wish a new language update for the project, you can submit it via the GitHub Pull Request.
- ReadMe text file (This explains all about the project in some detail and some useful information)

You do not get any games/ROMs included! Please do not ask us for games/ROMs!

## Standard Installation

Since you are reading this, you've probably done this already, but it will included here for the sake of completeness.

Project64 1.6 Plus is provided as a zip file. This is very simple, as there is no installation to do.

- Place the zip file where you intend to keep it.
- Right click on the zip file and select extract here (you grab [7zip here](https://www.7-zip.org/) if needed.
- Open the newly created folder
- Run Project64 1.6 Plus.exe to start the first setup for use.

All the necessary files to get you started and playing N64 games are included apart from the games themselves.

## Installing games (ROMs)

There are no games supplied with Project64! It is your responsibility to acquire games.

The Project64 team cannot help you find commercial games, for legal reasons. Requests for ROMs are not welcome in official Project64 areas such as forums, GitHub pages, Discord, etc.

To use a game in Project64, the ROM file of that game simply needs to be available locally on your system. This could be your hard drive (recommended) or a CD-ROM or other removable media (since removable media is generally slower, loading times will increase but performance of the emulation itself will not be affected). It is not recommended to try to load games across a network, because apart from the increased time taken, there are possibilities of corruption, although this has been found to work.

To view a ROM or collection of ROMs in the Project64 ROM browser, simply tell Project64 where your ROMs are by selecting the folder via the File menu or by right clicking in the Browser.

Points:
- Make sure that your ROMs are either uncompressed or are compressed in standard ZIP file format. No other file compression format is supported.
- The ROM file must have a standard N64 ROM file extension, such as .z64, .v64, .n64, .rom or in the case of a compressed ROM, one of these extensions inside a .zip file.
- The byte order of your ROMs is not important, Project64 can read all standard byte orders. Byte order makes no difference to emulation performance.
- If you are using zipped ROMs, there must be only one ROM per zip file, so compress your files individually (there are tools available to do this).
- ROMs in subfolders, are on by default and you can include all games in a folder and sub-folders. Project64 will search through all the subfolders and list all the ROMs together for you.
- You cannot add ROMs in separate trees. For example, if you have some ROMS on one hard drive and some more on another drive, you will have to pick one or move them together.
- There is no practical limit AFAIK to the number of ROMs you can have in your folder(s), except for the amount of storage space you have.
- Having zipped ROMs does not effect the speed a game runs at, only the loading time (which may actually be faster, depending on your system).

## Backing Up Project64 1.6 Plus

If you want to backup your Project64 installation (before formatting your hard drive for example) or move your Project64 installation to another computer etc., you need to know where all your personal settings are stored.

The Windows Registry is used for most application settings and plugin settings. You could save this data if you wanted to (although its probably easier and quicker just to set up the application and plugins again) by exporting the relevant registry keys (function of Windows built in Registry Editor).

- [-HKEY_CURRENT_USER\Software\JaboSoft\PJ64 DLL\PLUS]
- [-HKEY_CURRENT_USER\Software\N64 Emulation]


Changes to ROM Settings are saved in the ROM Database (Project64.rdb) This applies to you if you have added any ROMs to the file or changed any entries for existing ROMs.

Any cheat codes you added are saved the Cheat Code file (Project64.cht), so back that up as well if you want to keep them.

Your input configuration profiles can be saved to a file by using Save as with N-Rage or Save with Jabo.

Don't forget to also backup:

- Any 3rd party plugins in your plugins folder.
- Any save files in your Saves folder,
- Any ROM files you may have put in your Project64 folder. 

## Uninstalling or Reinstalling Project64 1.6 Plus

As mentioned during installation, Project64 does not have an install program. But it does have the ability to uninstall application settings via the Main Window Help/Uninstall Application Settings (This will removed all Project64 settings from the registry and delete the Project64.cache file) & Help/Uninstall Jabo Plugin Settings (This will removed all Jabo settings from the registry).

The following instructions will completely remove all traces of Project64 from your system, in case you ever wish to do this (although they shouldn't do any harm if not removed).

You may wish to read backing up before you begin. 

Project64 does not scatter files around your system. The only files it creates are those in its own folder, and the folders you define - there are no files added to your system folders or ROM folders, for example.

You will find the following access point in the Main Application Window Help Tab

- Help/Uninstall Application Settings
  - You will then be prompted to uninstall and close the application. Once it has closed, it is safe to re-open the application as a fresh install.

- Help/Uninstall Jabo Plugin Settings
  - You will then be prompted to uninstall and close the message dialog. No need to restart, all Jabo registry settings have been deleted.

Note that these files do NOT delete your Project64 folder on your hard drive, ONLY the Project64 registry entries. You can delete your Project64 folder with your delete key.

The uninstall process has been tested and should pose no risk to your system but backing up your Windows registry is general good practice. We, the Project64 team are not responsible for any harm that results from your use or incorrect use of these files.

Instructions to completely uninstall Project64:

- Backup anything you want saved.
- When Project64 is open, use the Help Tab options as shown above.
- You will be prompted to uninstall the settings of choice from the registry.
- You must answer "Yes".
- You will be told "Information and prompted to finish the procedure.
- Remove any 3rd party plugins you installed as per their instructions
- Remove any shortcuts you have to Project64 (Start menu, desktop shortcuts, etc.)
- Delete your root Project64 folder (e.g. C:\Project64 1.6 Plus) and you're done.

You may need to restart your system for the [ROM Shell integration](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#rom-shell-integration) to clear (if you were using [ROM Shell integration](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#rom-shell-integration)).

A re-installation of Project64 is just as easy to install, except that you carry out by launching Project64 1.6 Plus.exe and going through the set-up process again.

# Selecting Plugins
 
![](https://www.project64-legacy.com/data/uploads/user_guide/config_settings02.png)  ![](https://www.project64-legacy.com/data/uploads/user_guide/plugins_small3.png)

Options > Settings

The choice of plugins has a huge impact on the running of the emulator. It is highly recommended that people new to Project64 do not change plugins until they have used the emulator for a while and familiarized themselves with it. It is also recommended that you change one plugin at a time to start with, so you can see clearly the effects each is having on the system and trace any problems.

It is impossible for me to state here exactly which plugins you should be using, it depends on factors such as:

* What plugins are available at the time you read this!
* Which games you play
* Your system specification
* Your personal preferences

You will have to read up about the other plugins, try them, ask knowledgeable people on the internet for advice, and ultimately decide for yourself which plugins you should be using.

There are three types of plugin that can be selected in Project64. One plugin of each type can be selected at a time via the Project64 Settings dialog. (It is not possible to assign specific plugins to specific games).

1. [Video plugin](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#video-plugin-selection) (also called Graphics Plugin)
2. [Audio plugin](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#audio-plugin_selection) (also called Sound Plugin)
3. [Input plugin](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#input-plugin-selection) (also called Controller Plugin)
4. [RSP plugin](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#rsp-plugin-selection) (also called Reality Signal Processor Plugin)

After reading those sections, if none of the reasons to change plugins apply to you, stick with the defaults! If you are not sure, try the default plugins first and see how you go. There are time tested reasons for this advice.

Each plugin type has an "About" button next to the menu. When pressed, this opens a dialogue from the selected the plugin, which the author of that plugin may use to display information such as his name, the version etc. (it is not compulsory for a plugin author to provide an About box, if not the button will be greyed out - it also not compulsory to provide a configuration dialog - if not, the appropriate menu item will be greyed out).

## Video Plugin Selection

Points:

1. The video plugin interfaces with Project64's RSP. You must have the RSP configuration correct for the type of video plugin (HLE or LLE) you wish to use. Even if you are using an HLE video plugin, the RSP can still be pre-processing some graphics, for example the 2D backdrops in Zelda, this is the default situation. At the time of writing, all N64 emulators are using HLE video, there is no true LLE available.

Choose a non-default video plugin if:

* if a game is marked "Needs video plugin" and you have a 3rd party plugin which you know does support the game
* if a 3rd party plugin better supports your (probably legacy) hardware
* video plugins are extremely complicated, there could be many reasons why you would want to change.

To find out more about selectiing and configuring video plugins go to [Video (Graphics) Plugins](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#video-graphics-plugins)

## Audio Plugin Selection

Points

1. The audio plugin interfaces with Project64's RSP. You must have the RSP configuration correct for the type of audio plugin (HLE or 'LLE') you wish to use.

Open the configuration dialogue of the current audio plugin from the Options menu.

Choose the No audio plugin if:

* you have no sound card, or a non-functional sound card - select the dummy audio plugin
* you don't want audio or want to turn it off for more speed - select the dummy audio plugin
* you want to use HLE audio (perhaps for more speed)
* you want adjustable or more advanced sound buffering
* you want any filtering and advanced processing options
* you want any controls that are not offered e.g. balance or reverse stereo

Assuming all those capabilities are available in another plugin.

Note that some games will not work with a dummy sound plugin selected, for technical reasons. For compatibility it is better to simply turn the volume all the way down.

To find out more about selectiing and configuring audio plugins go to [Audio (Sound) Plugins](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#audio-sound-plugins)

## Input plugin selection

Points

1. The input plugin interfaces with the core of the emulator (it is independent of other plugins)
2. The input plugin is responsible for handling input (obviously), but also optionally the Memory Pak (depending on plugin capability and configuration) and any other type of N64 controller accessory such as the Transfer Pak or Rumble Pak.

Open the configuration dialogue of the current input plugin ](config-input)from the Options menu.

Choose a non-default input plugin if:

* you want mouse support
* you want "rapid fire" etc. capabilities, macros, etc.
* you want modifier capability (analogue movement emulation etc.)
* you want better control over e.g. range and threshold values
* you want force feedback/vibration/rumble support
* you want direct support for Rumble Pak, Transfer Pak, or Memory Pak*

Assuming all those capabilities are available in another plugin.

To find out more about selectiing and configuring input plugins go to [Input (Controller) Plugins](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#input-controller-plugins)

## RSP plugin selection

Points:

1. The Reality Signal Processor ("RSP") plugin processes most audio and some graphics (depends on game programming and also adjustable via configuration options).
2. There are 2 RSP plugins provided with Project64 1.6 Plus, which contains two cores.
3. The RSP plugin interfaces with the core, and the audio and video plugins (a three stage system).

Open the configuration dialogue of the current RSP plugin from the Options menu in the Project64 GUI.

Saving your plugin selection

After making your plugin selection, press OK. If a ROM is currently running, you will be prompted to reset the ROM, because plugins cannot be changed during execution. If you don't want to lose your game position, answer 'No', save your game, and go back to the configuration. Otherwise, answer 'Yes'. Project64 will immediately attempt to initialise all the plugins, if this is successful the game will boot with the new plugin selection. Your plugin selection is permanently saved by Project64 until you go back to the configuration and change it. If any plugin fails to initialise, you will receive an error message to this effect - consult the plugin documentation for help with 3rd party plugins.

To find out more about selectiing and configuring rsp plugins go to [RSP (Reality Signal Processor) Plugins](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#rsp-reality-signal-processor-plugins)

# Configuration: Directories

![](https://www.project64-legacy.com/data/uploads/user_guide/config_settings02.png)  ![](https://www.project64-legacy.com/data/uploads/user_guide/directories_small3.png)

Options > Settings > Directories

It is purely a matter of personal preference how you set these folders, but you must have the Plugin folder set correctly for Project64 1.6 Plus to start up properly, if valid (working) plugins aren't found at the configured path when Project64 1.6 Plus is started, you cannot start games. This is by design - plugins are an essential part of the system. You can, of course, still go into the options to correct the paths.

Project64 1.6 Plus allows you to set up to 5 different folders:

1. Plugin directory - all the plugins you want to be available to Project64 1.6 Plus must be placed together in one folder, by default \Plugin\ subfolder of main Project64 1.6 Plus folder.
2. ROM directory - by default Project64 1.6 Plus remembers the last used folder and opens to this folder, but if you want to force it to always use the same folder you can.
3. N64 saves directory - all the native save types generated will be placed together in this folder, by default \Save\ subfolder of main Project64 1.6 Plus folder.
4. Save state folder - if you use save state slots, all files generated will be placed in this folder, by default the same folder as for native saves.
5. Screenshots directory - this information is passed to the video plugin for its screenshot function, by default \Screenshots\ subfolder of main Project64 1.6 Plus folder.

Each folder can either use a default path, or one that you choose.

You can either type a path in directly, or browse to a folder by pushing the "..." button. Press OK and it will fill in the path for you.

Press OK to save your changes.

# Configuration: Options

![](https://www.project64-legacy.com/data/uploads/user_guide/config_settings02.png)  ![](https://www.project64-legacy.com/data/uploads/user_guide/app_options_defuult3_small.png)

Options > Settings > Options

1. [Pause emulation when window is not active](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#pause-emulation-when-window-is-not-active)
2. [On loading a ROM go to full screen](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#on-loading-a-rom-go-to-full-screen)
3. [Remember selected cheats](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#remember-selected-cheats)
4. [Hide Advanced Settings](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#hide-advanced-settings)

## Pause emulation when window is not active

* default setting: disabled
* generally recommended setting: user preference!

If enabled, the emulator will pause when it detects that it no longer has focus in Windows. This is useful if you are multitasking and want the emulator to pause whenever you go to another application. (This can also cause issues when using dialogs like still paused when closing them)

If disabled, the emulator will carry on running regardless of whether or not it has focus. Use this if you want Project64 to carry on running in the background while you do something else (you can still keep it always on top with the Always on Top option!). Note that if this option is unchecked the performance of Project64 will probably be lower while focus is lost because of the way Windows handles resources. This is normal and not a fault of Project64.

## On loading a ROM go to full screen

* default setting: disabled
* generally recommended setting: disabled

If enabled, Project64 will automatically instruct the video plugin to switch to fullscreen once after loading each ROM. This is good (saves you a key press) if you know a game works and doesn't need any configuration changes. You can still return to windowed mode in the usual ways (Escape, ALT+ENTER).

If disabled, games will start windowed. You can switch to fullscreen mode yourself in the usual ways (Escape, ALT+ENTER, Options menu). This is a little more work (one key press) but recommended, because you can make sure your configuration (particularly graphics plugin tabs) is correct before getting into your game.

Notes:

* The emulator actually goes fullscreen before starting emulation. This is so that plugins/hardware that only work in fullscreen can be supported. If you have such a plugin or hardware then you must enable this option!
* Don't enable this option with "Start emulation after ROMs are opened" Advanced disabled! It will go fullscreen but you your games won't start, which could be confusing...
* The RDB can override this option and prevent automatic fullscreen on a defined status (by default, games with status "Unsupported"). Hopefully it's obvious why this is done; if you don't like it you can either edit the RDB to remove the line from the status definition, or you could change the status of the game(s).

## Remember selected cheats

* default setting: enabled
* generally recommended setting: enabled (as you have to keep re-enabling after closing the emulator and re-launching)

If enabled, Project64 will save your cheat code selection between sessions. This is for your convenience, and it means that if you close the emulator and go away, then play some hours/weeks/anytime later, the same cheat codes will be applied as before... this is important to keep in mind if your games are acting strangely!

If disabled, the cheat code selection is lost as soon as you load a new ROM, or quit the application, whichever happens first.

## Hide Advanced Settings

* default setting: disabled
* generally recommended setting: For beginners this maybe should be enabled, but advanced users should leave it disabled.

This is a very important control and was new in v1.5. When enabled, most of Project64's other controls are hidden from the user. This is because casual fiddling by inexperienced users tends to result in people getting themselves into a mess. It is therefore highly recommended that new users, people with low technical/emulator expertise, and young children, to give a few examples, use the application with this option enabled - the emulator runs just as well with this on or off.

# Configuration: ROM Selection

This tab is only available when [Hide Advanced Settings](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#hide-advanced-settings) is unchecked!

![](https://www.project64-legacy.com/data/uploads/user_guide/config_settings02.png)  ![](https://www.project64-legacy.com/data/uploads/user_guide/rom_selection_small3.png)

Options > Settings > ROM Selection

* Max # of ROMs Remembered (Max 10) - These are shown in File > Recent ROMs.
* Max # of ROM Dirs Remembered (Max 10) - These are shown in File > Recent Rom Directories.
* Enable/Disable the Browser completely by toggling the Use ROM Browser checkbox.
   * this is on by default, and by un-checking, you disabled the ROM Browser and makes Project64 have to load a ROM via File/Open or [ROM Shell integration](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#rom-shell-integration) only
* Enable/Disable Directory Recursion by togging the Directory Recursion checkbox.
  * this allows all sub-folders of a chosen folder to be included and is on by default
* Add or Remove fields from the Browser by selecting (click on) the field you want to add or remove and clicking the Add or Remove button.
* Change the order of fields by clicking the field you want to move and clicking Up or Down. Top to bottom in the window represent Left to Right in the browser.

The following customizations can be made from within the browser itself:

* Resize the browser window by dragging the window edges
* Maximize/Restore the browser window with the maximize/restore button
* Resize the width of any column by dragging the edge of the column header
* Sort by any column by clicking inside the column header. You can sort in either direction by repeated clicking.

# Configuration: Advanced

This tab is only available when [Hide Advanced Settings](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#hide-advanced-settings) is unchecked!

![](https://www.project64-legacy.com/data/uploads/user_guide/config_settings02.png)  ![](https://www.project64-legacy.com/data/uploads/user_guide/advanced_small.png)

Options > Settings > Advanced

[Advanced Upper Tab](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#advanced-upper-tab)  (drop down menus):

1. [CPU core style](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#cpu-core-style)
2. [Default Memory Size](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#default-memory-size) 
3. [Self-modifying code method](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#self-modifying-code-method) 
4. [Advanced Block Linking](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#advanced-block-linking) <- Important control, read this!

[Advanced Lower Tab](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#advanced-lower-tab) (checkboxes):

1. [Start emulation when ROM is opened](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#start-emulation-after-roms-are-opened)
2. [Overwrite default settings with ones from RDB?](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#overwrite-default-settings-with-ones-from-rdb)
3. [Automatically compress instant saves](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#automatically-compress-instant-saves)

## Advanced Upper Tab

### CPU core style

* default setting: Recompiler
* generally recommended setting: Recompiler (should not matter if using RDB)

Setting explained under [ROM Settings](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#configuration-rom-settings). This setting can be overridden on a per-ROM basis (by the RDB, see [ROM settings](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#configuration-rom-settings), if [Overwrite default settings with ones from RDB?](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#overwrite-default-settings-with-ones-from-rdb) is enabled and a value is set in the RDB - this control will then be ignored.

Notes:

* Project64 1.6 Plus was only tested extensively on the Recompiler, with the Interpreter used as a backup if the Recompiler failed - if you set this to Interpreter, there is a (small but real) chance that some games with not work - be prepared to put games back to using the Recompiler on a [per ROM basis](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#configuration-rom-settings).

This is almost always set by the RDB, therefore this control is not normally used.

### Default Memory Size

* default setting: 8MB
* generally recommended setting: 4MB, But is set for New Prototypes & ROm Hacks needing the full 8MNB (Expansion PAK)

An emulated RDRAM size of 4MB is the standard amount of memory an N64 console has.

Setting explained under [ROM Settings](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#configuration-rom-settings). This setting can be overridden on a per-ROM basis (by the RDB, see [ROM settings](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#configuration-rom-settings)), if [Overwrite default settings with ones from RDB?](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#overwrite-default-settings-with-ones-from-rdb) is enabled and a value is set in the RDB - this control will then be ignored.

Memory size is almost always set by the RDB because the optimal value should be known by the RDB author. It won't be set (in Official files) if the RDB author couldn't determine the correct value (prompting you to find it yourself). Therefore it should not matter what you set this control to.


### Self-modifying code method

* default setting: Check Memory Advance
* generally recommended setting: Check Memory Advance (should not matter if using RDB)

Setting explained under [ROM Settings](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#configuration-rom-settings). This setting can be overridden on a per-ROM basis (by the RDB, see [ROM settings](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#configuration-rom-settings)), if [Overwrite default settings with ones from RDB?](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#overwrite-default-settings-with-ones-from-rdb) is enabled and a value is set in the RDB - this control will then be ignored.

Self-modifying code method is almost always set by the RDB because the optimal value should be known by the RDB author. It won't be set (in Official files) if the RDB author couldn't determine the correct value (prompting you to find it yourself). Therefore it should not matter what you set this control to.

### Advanced Block Linking

* default setting: On
* generally recommended setting: On, unless you do need extra speed for your system

Advanced Block Linking is one of Project64 1.6 Plus's speed optimisation techniques, although this is available in [ROM Settings](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#configuration-rom-settings), the setting on this tab will be in effect most of the time. Where this is the case (i.e. where ABL is not being forced by the RDB) this control is a performance option for the recompiler, where setting On gives more speed (higher maximum and overall average speed) and setting Off gives better "smoothness" (higher consistency of speed, less variation from one part of a game to another, fewer hitches and slowdowns, but a lower overall speed). The effect of having ABL on vs. off is probably most noticeable in fast moving racing games such as Diddy Kong Racing and Mario Kart.

This setting can be overridden on a per-ROM basis (by the RDB, see [ROM settings](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#configuration-rom-settings)), if [Overwrite default settings with ones from RDB?](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#overwrite-default-settings-with-ones-from-rdb) is enabled and a value is set in the RDB - this control will then be ignored.

Notes:

* Project64 1.6 Plus game compatibility was only thoroughly tested with ABL enabled, due to time constraints. If you turn ABL off, there is a possibility that some ROMs may need their settings adjusted - occasionally a higher self-modifying code method is needed. There is also a chance that some games will not work at all with ABL turned off, so be prepared to turn it back on [on a per ROM basis](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#configuration-rom-settings).
* Some background info: ABL is not new to Project64 1.4+. The emulator was always using ABL, what is new in 1.4+ is the ability for you to turn it off! During the early stages of Project64 development performance was a major concern, but we expect Project64 to perform better on future PCs without ABL.

This is NOT normally set by the RDB, therefore this control IS normally used (unlike all the other controls on Advanced tab).

### Advanced Lower Tab

### Start emulation after ROMs are opened

* default setting: enabled
* generally recommended setting: enabled, unless you want to edit RDB before boot (see below)

If enabled, Project64 1.6 Plus will (always) begin emulation immediately after a ROM has finished loading. This is usually what you would want to happen, it saves you having to press "Start Emulation" in the file menu every time you want to play a new game.

If disabled, the emulator will wait, with the ROM loaded, until you press Start Emulation to boot the ROM, or do something else. This is to allow you to edit ROM settings before booting the ROM (otherwise you would need to edit settings while the ROM is running and then reset it, which is normally OK but creates a catch 22 if, with the current settings, the ROM is not bootable!).

Changes take effect at next ROM boot.

### Overwrite default settings with ones from RDB?

* default setting: enabled
* generally recommended setting: enabled

If enabled, the Project64 core will use the settings defined in the RDB for each ROM, unless no entry exists, or the settings in the RDB are "Default" or "Global", in which case the settings defined on the lower half of this tab will still be used.

If disabled, the core settings defined in the RDB will be ignored, and all the default settings defined on the lower half of this tab will be used, for every game. Settings that cannot be defined on this tab will take the default values as explained in [ROM Settings](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#configuration-rom-settings).

Notes:

* If you want to see which value is actually being used at any particular time, check the ROM Settings tab while the game is running.
*There is little reason why you should ever turn this option off - Project64 requires carefully considered per-game settings for good results, and many important options (e.g. Register Caching) can only be set by the RDB file. This option is included mainly for the developers and advanced users testing games. Changes take effect on the next ROM boot, or when current ROM is reset.

### Automatically compress instant saves

* default setting: enabled
* generally recommended setting: enabled

If enabled, Project64 1.6 Plus will zip compress state save files (Slots and Save As...). This may increase the time taken to complete save operations, but the advantage is the reduced hard drive space usage per save (typically half to a third the space).

If disabled, Project64 1.6 Plus will write normal (uncompressed) state save files. This may be quicker, depending on your system, but will definitely use more storage space (files will be 4MB or 8MB depending on whether or not the Expansion Pak is enabled).

Notes

* this setting makes no difference to the loading of state saves - you can still load a compressed state if this is disabled.
* you cannot adjust the level of compression, a medium level was chosen by the authors.
* there is no compression for native saves, the files are so small the authors decided it wasn't worth the extra hassle for them or the user.

Changes take effect immediately, or when the next state save is made.

# Configuration: ROM Settings

This tab is only available when [Hide Advanced Settings](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#hide-advanced-settings) is unchecked!

![](https://www.project64-legacy.com/data/uploads/user_guide/config_settings02.png)  ![](https://www.project64-legacy.com/data/uploads/user_guide/rom_settings_small.png)

Options > Settings > ROM Settings

This page covers configuration of ROM Settings for each individual ROM. 

[Settings Upper Tab](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#settings-upper-tab)

1. [CPU core style](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#cpu-core-style-1)
2. [Memory size](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#memory-size)
3. [Self-modifying code method](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#self-modifying-code-method-1)
4. [Advanced Block Linking](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#advanced-block-linking-1)
5. [Game save type](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#game-save-type)
6. [Counter Factor](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#counter-factor)

[Settings Lower Tab](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#settings-lower-tab)

1. [Larger Compiler Buffer](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#larger-compiler-buffer)
2. [Use TLB](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#use-tlb)
3. [Register Caching](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#register-caching)
4. [SP Hack](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#sp-hack)
5. [RSP Audio Signal](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#rsp-audo-signal)
6. [Delay SI interrupt](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#delay-si-interrupt)
7. [Delay RDP interrupt](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#delay-rdp-interrupt)
8. [Delay RSP interrupt](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#delay-rsp-interrupt)
9. [Emulate AI](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#emulate-ai)

Points

It is highly recommended that you do not make any changes here unless you understand exactly what you are doing. Understanding what you are doing takes experience that cannot be obtained from this manual alone. You are likely to reduce performance and/or stability.
The emulator is (hopefully!) supplied with the optimal configuration for (almost) every game!
When you make changes here, you are actually editing the Project64 ROM Database (the file Project64.rdb). You can also edit this file directly in a text editor - advanced users only! If you get in a mess, the only way to go back to the supplied settings is to replace Project64.rdb (from the original downloaded archive). There is no "reset to defaults" button or similar.

## Settings Upper Tab

### CPU core style

1. Default
2. Interpreter
3. Recompiler

* default setting: Recompiler
* generally recommended setting: Recompiler if it works

The Recompiler and Interpreter are two seperate cores in the emulator (although the Recompiler implementation is based on the Interpreter). Generally, any game that works on the Recompiler will also work on the Interpreter, but not always vice-versa. Explaining the difference between a Recompiler and an Interpreter in a general sense is beyond the scope of this document, suffficient to say that the Recompiler is (usually much) faster but (a little) less compatible, the Interpreter (usually much) slower but (a little) more compatible. If you have a fast enough PC that peformance is not an issue for you, you can probably use the Interpreter all the time, but i wouldn't recommend it since it generally shouldn't offer much advantage.

Note that if you are using the Interpreter, the following settings are ignored (they are only relevant to the recompiler):

* [Self-modifying code Method](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#self-modifying-code-method-1)
* [Advanced Block Linking](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#advanced-block-linking-1)
* [Larger Compile Buffer](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#larger-compiler-buffer)
* [Register Caching](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#register-caching)

### Memory size

1. Default
2. 4MB
3. 8MB

* default setting: 8MB (this is needed for Most ROM Hacks & some prototypes).
* generally recommended setting: 4MB (unless Expanison is supported or it is a ROM Hack, Prototype).

An emulated RDRAM size of 4MB is the standard amount of memory an N64 console has.

An emulated RDRAM size of 8MB represents an N64 console with the 4MB memory expansion accessory installed, plus the original 4MB. This results in larger state saves and can lower performance. Most games do not benefit at all from the Expansion Pak. Some games require the Expansion Pak (e.g. Zelda2), some games give you more with it (e.g. Perfect Dark), some games just use it to raise resolution (in which case we recommend you don't use the Expansion Pak since graphics are HLE anyway, see below).

Notes:

* if a game supports the Expansion Pak as an option it will usually tell you in its introduction screens (usually two lines, like "Expansion Pak supported, Expansion Pak detected"). If a game doesn't support the Pak, or absolutely requires it, it probably won't say anything.
* you gain nothing by using the Expansion Pak on a game that doesn't support it - you just waste resources.
further, if a game has optional Expansion Pak support where the Pak is used only to raise screen resolution, it is generally recommended you set this to No, because there's no point wasting resources on higher native resolutions when the graphics are high level emulated (hence largely resolution independent) anyway, also it can often cause severe aspect ratio problems in the video plugin.
* in rare cases, for reasons unknown to me, the Project64 video plugin requires the Expansion Pak to avoid an Access Violation (even in games that don't use the Expansion Pak). The RDB is already set up for this for all known cases.
* the above two points explain why the setting may sometimes appear to be logically incorrect - it has been set that way for a good reason!
*this setting should already be correctly configured for every game by the RDB, don't change it unless you know what you're doing!

### Self-modifying code method

1. Default
2. None
3. Cache
4. Check Memory & Cache
5. Check Memory Advance
6. Change Memory & Cache
7. Protect Memory

* default setting: Check Memory Advance
* generally recommended settings: highly game dependant! (see below)

Many games use "self modifying code". In a nutshell, this makes them harder to keep running during play. Project64 has several methods of dealing with these situations, which range from fast at one end to more secure (stable) at the other. In order from fastest to most secure these are:

None > Cache > Check Memory and Cache > Check Memory Advance > Change Memory and Cache > Protect Memory

If a game does not use self modifying code (e.g. Mario64) this can be set to None (but read notes below). A typical self modifying code game such as Zelda (and many others) are optimal on "check memory and cache" or "change memory and cache" or "check memory advance" (depends on game). Some games will only run stable on "protect memory", which is a very secure method. Some trial and error is needed for you to find out which setting is best - you are looking for the fastest method that doesn't crash.

Notes:

* Which is most secure out of Check Memory Advance and Change Memory & Cache depends very much on the particular game, sometimes one is more secure, sometimes the other.
* In general, Check Memory (either variant) and Change Memory & Cache are the most useful self. mod code methods, offering a good balance of performance and stability.
* Unfortunately sometimes a game will be fine on one method (e.g. Check Memory & Cache) except for one single point where it fails, and Protect Memory is needed. If you find this is the case, and Protect Memory is significantly slower, try changing back to Check Memory and Cache after you have passed the point.
* For reasons unknown to me, if you aren't using Advanced Block Linking, some games that don't use self mod. code need a self mod code method set. Cache is sufficient. This should already be set by RDB, this is just a warning.
* Protect Memory can cause severe slowdown, either all the time a game is running, or during particular periods, and in rare cases a game will not work at all with it. Only use Protect Memory when necessary.

### Advanced Block Linking

1. Default
2. On
3. Off

* default setting: On
* generally recommended setting: highly game dependant! (see below)

Advanced Block Linking is one of Project64's speed optimisation techniques - it usually provides a speed vs. smoothness tradeoff that you'd want to set globally (for all games), according to whether you have a fast or slow PC. On is usually (often significantly) faster than Off but may be less smooth. This depends on the game. Afew games run particularly badly with this On, or may require this to be On or Off, which is why the RDB sometimes does set this control.

### Game Save type

1. Use First Used Save Type
2. 4kbit EEPROM
3. 16kbit EEPROM
4. 32kbyte SRAM
5. 128kbyte FlashRAM

* default setting: Use First Used Save Type
* generally recommended setting: Use First Used Save Type (unless game uses 16kbit EEPROM or a copy protection system that tries to trick the emulator into using the wrong save type)

You can set any of the four possible native cartridge save types here, but the only one that should be needed is 16kbit EEPROM, because it is not possible for the emulator to detect the difference between a game asking for 16kbit and a game asking for 4kbit - Project64 assumes 4kbit, the more common size. If a game actually needs 16kbit it will either fail to save or not boot unless set to 16kbit EEPROM. The other settings are included for the rare possibility that the autodetect goes wrong - generally, don't set them. Note that MemPak is treated seperately and will work in addition to whatever is selected here.

### Counter Factor

1. Default
2. 1
3. 2
4. 3
5. 4
6. 5
7. 6

* default setting: 2.
* generally recommended setting: 1 or 2 (possibly 3, see below).

Counter Factor effects the timing in the core, it's a difficult option to explain, what you need to know is that 2 is the default and best speed you can get in most games without causing problems like missing video frames, 1 is required by some games to prevent flicker or optionally to increase smoothness, and 3 is a possibility for some games to improve performance. Values higher than 3 are likely to cause severe frame loss, leading to instability. But in the hands of experienced users this setting can be used as a crude form of frame-skip. Experienced users only!

## Settings Lower Tab

### Larger Compiler Buffer

* default setting unchecked
*  generally recommended setting: unchecked (unless needed)

Some games generate particularly complex code structures which tend to overlow the default 20MB compiler buffer and temporarily stall the system, causing a pause in gameplay. By enabling this a game will be given a 50MB buffer, which obviously increases resource usage but may help reduce occurence of overflows and thus improve performance. Most games do not need more than 20MB hence this will usually only waste resources.

### Use TLB

* default setting: checked
* generally recommended setting: unchecked (if not needed).

This is another highly technical core feature, it's part of the N64 CPU, used extensively by some games (Goldeneye, Mario etc) and not at all by others (Zelda, Banjo etc). If a game uses the TLB (end user can't tell this without knowing or by trial and error) then this must be enabled or the game will fail with various error messages, usually soon after boot. TLB is an option mainly because you can gain some performance by turning it off where not needed.

### Register Caching

* default setting: checked
* generally recommended setting: checked, (uncheck if it causes a failure).

Probably the recompiler's most significant optimisation technique, register caching usually dramatically improves the efficiency of the recompiler, and usually without side effects. The reason this is included as an option is that sometimes register caching will produce an error in a game. Register caching can cause many kinds of obscure errors, such as events in a game not triggering, or a game becoming stuck in a loop, or graphics being messed up, aswell as obvious errors such as a crash. If you find you are having stability problems with the recompiler and not the interpreter, try disabling register caching to see if you can get past the point/game with at least some of the performance of the recompiler.

### SP hack

* default setting: unchecked
* generally recommended setting: unchecked (unless needed)

This option was added in v1.5 simply as a performance feature - enabling it gives typically 5% more speed from the core, however a large number of games will not be stable with it enabled, therefore it's not set often. Try it if you are desperate for speed, but for most people most of the time it's recommended you leave it off.

### RSP Audo Signal

* default setting: unchecked
* generally recommended setting: unchecked (but enabled for certain specific games).

This option has allowed for some once unsupported Musyx games like: Hydro Thunder, NBA Showtime, Disney’s Tarzan  to be playable with either loading with sound available or now accessing speech although not perfect in games such as The World is Not Enough and Resident Evil 2.

### Delay SI interrupt

* default setting: unchecked
* generally recommended setting: unchecked (unless needed).

This option was added in v1.5 to help a small number of games that were broken in v1.4. It's simply either needed (for example Cruis'N USA) or it isn't. Usually it isn't. 

### Delay RDP interrupt

* default setting: unchecked
* generally recommended setting: unchecked (unless needed).

This option was added in v1.6.1 to help a number of games that were broken. It's needed for games such as  (example Ide Yousuke no Mahjong Juku, Kirby 64 - The Crystal Shards, Taz Express, Top Gear / Hyper Bike / Overdrive) 

### Delay RSP interrupt

* default setting: unchecked
* generally recommended setting: unchecked (unless needed)

This option was added in v1.6.1 to help a small number of games that were broken. It's needed for games such as: (example NFL Quarterback Club 98) 

### Emulate AI

* default setting: unchecked
* generally recommended setting: unchecked (unless needed).

This option was added in v1.6.1 to help a small number of games that had issues with no sound or speech issues such as: (example Hydro Thunder, Disney's Tarzan, Top Gear Rally, Res Evil2, TWINE)


# Configuration: ROM Notes

This tab is only available when [Hide Advanced Settings](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#hide-advanced-settings) is unchecked!

![](https://www.project64-legacy.com/data/uploads/user_guide/config_settings02.png)  ![](https://www.project64-legacy.com/data/uploads/user_guide/rom_notes_small3.png)

Options > Settings > ROM Notes 

Controls available:

1. [ROM Status](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#rom-status) (menu)
2. [Core Note](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#core-note) (text box)
3. [Plugin Note](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#plugin-note) (text box)	

Points

1. When you make changes here, you are actually editing the Project64 ROM Database Settings (the file Project64.rdb). You can also edit this file directly in a text editor - advanced users only! If you get in a mess, the only way to go back to the supplied settings is to replace Project64.rdb (from the original downloaded archive). There is no "reset to defaults" button or similar.

## ROM Status

This menu shows a list of all the status categories found in the RDB. You may choose any of these. To add or edit categories, you must edit the RDB in a text editor.

## Core Note

This is simply a text field which edits the line Core Note= for the current ROM in the RDB.

## Plugin Note

This is simply a text field which edits the line Plugin Note= for the current ROM in the RDB.

You must refresh the ROM Browser for any changes to any of these fields to take effect.


# Configuration: Shell Integration

This tab is only available when [Hide Advanced Settings](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#hide-advanced-settings) is unchecked!

![](https://www.project64-legacy.com/data/uploads/user_guide/config_settings02.png)  ![](https://www.project64-legacy.com/data/uploads/user_guide/shell_integration_small3.png)

Options > Settings > Shell Integration

Associating your ROM files with Project64 1.6 Plus

In Windows 10 and higher, Make sure you right click on Project64 1.6 Plus.exe and start as Administrator. You will now be able to use the function as intended.

1. Go Options menu > choose Settings > Shell Integration tab.
2. Check each box that has a file extension your would like associated with Project64. Press OK.
3. All your file icons may flash a few times - this is normal.
4. In Windows, you will see your ROM icons change to the Project64 1.6 Plus icon.
5. You can now start a game by double clicking a ROM in Windows.

Removing ROM file associations from Project64 1.6 Plus

1. Go Options menu > choose Settings > Shell Integration tab.
2. Uncheck each box that has a file extension you don't want associated with Project64.
    Press OK.
3. All your file icons may flash a few times - this is normal.
4. In Windows, you will see your ROM files lose their Project64 1.6 Plus icon.
5. You cannot now start a game by double clicking a ROM in Windows.

# Configuration: Language

![](https://www.project64-legacy.com/data/uploads/user_guide/lang_1_small.png)

File > Language

The first time Project64 is started, it asks you to choose a language. The choices available depend on the contents of the \Lang folder. You can find them in Lang_Files folder provided. (Rename to Lang if you wish to use languages).

To change languages at a later date, use the Language menu under the File menu in Project64. Simply click an entry in the list and you should see the GUI text update immediately.

# Video (Graphics) Plugins

![](https://www.project64-legacy.com/data/uploads/user_guide/config_settings02.png)  ![](https://www.project64-legacy.com/data/uploads/user_guide/plugins_small3.png)

Options > Settings > Plugins > Input (controller) plugins:

![](https://www.project64-legacy.com/data/uploads/user_guide/jabo_d3d8_Plus_small3.png)  ![](https://www.project64-legacy.com/data/uploads/user_guide/Icepir8sLegacyLLE_small3.png)

Here you can select between Jabo or icepir8 Video  Plugins.

# Jabo's Direct3D8 Graphics plugin


![](https://www.project64-legacy.com/data/uploads/user_guide/config_gfx2.png)  ![](https://www.project64-legacy.com/data/uploads/user_guide/jabo_d3d8_Plus_small3.png)

Options > Configure Graphics Plugin

Because the video plugin has so many options, I have divided the topic by the tab of the plugin config. dialogue. To access all tabs, you must uncheck the Hide Advance Settings checkbox.

![](https://www.project64-legacy.com/data/uploads/user_guide/jabo_d3d8_Plus_small3.png)

[Jabo D3D8 Settings](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#jabo-d3d8-settings) | [Jabo-D3D8-Advanced](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#jabo-d3d8-advanced) | [Jabo D3D8 ROM Settings](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#jabo-d3d8-settings) | [Jabo D3D8 Troubleshooting](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#jabo-d3d8-troubleshooting)

Below all the tabs are three buttons, OK, Cancel and Apply. Hopefully the first two are self-explanatory - cancel closes discarding changes, OK closes keeping changes (but they aren't actually written to registry (disk) until you close Project64. The Apply button (new in v1.4) is to allow you to see the effects of changes to graphics configuration in real time, while a game is running (only for controls which take effect instantly, which is most of them in 1.4; this is detailed with every control), without the awkwardness of having to go back to the dialogue every time. This button does not save changes to the registry - saving to the registry is done on application exit. Therefore its a good idea to restart Project64 once after making a lot of changes that you want to keep, just in case anything crashes.

## Jabo D3D8 Settings

Direct3D8 Video Configuration - Settings tab

![](https://www.project64-legacy.com/data/uploads/user_guide/jabo_d3d8_Plus_small3.png)

1. [Video Card](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#video-card) (label)
2. [Windowed Resolution](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#windowed-resolution) (menu)
3. [Fullscreen Resolution](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#fullscreen-resolution) (menu)
4. [Full Screen Sync](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#full-screen-sync]) (menu)
5. [Anisotropic filtering](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#anisotropic-filtering) (slider)
6. [Full Scene Antialiasing](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#full-scene-antialiasing) (slider)
7. [Brightness](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#brightness) (slider)
8. [Super2xSaI textures](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#super2xsai-textures) (checkbox)
9. [Always use texture filter](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#always-use-texture-filter) (checkbox)
10. [Hide Advanced Settings](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#hide-advanced-settings) (checkbox)

### Video Card

This is your graphics card name as known by Windows - in v1.6 the plugin is autodetecting a number of features based on your hardware capabilities, although the name is not used directly, this is simply here as a reminder for you when you are configuring the plugin.

### Windowed Resolution

The menu lists all standard resolution from 320x240 up to 1600x1200.

* default setting: 640x480
* generally recommended setting: 640x480, or your preference.

This control sets the resolution of the window, or to put it another way (since your screen resolution is not changed) the size of the window.

Notes:

* plugin window resolution and position is independent of the Project64 ROM Browser window resolution and position. This is by design, it may seem strange to you at first.
* large windowed resolutions can reduce performance, it's usually better to go fullscreen. See points at top about resolution choices.

About resolution selection:

* The N64 has a low native resolution compared to typical PC resolutions, N64 games are designed in the range 320x240 - 640x480. This means that choosing high resolutions can create a noticeable distinction between 3d parts and 2d (pre-rendered bitmap) parts of a scene, in games that mix the two (e.g. Zelda). Arguably the best appearance is achieved by using a "low" resolution such as 640x480 and a high level of FSAA.
* Although the plugin allows you to set any resolution, you should really only use ones that are exact multiples of native n64 resolution (which you can assume is 320x240), such as 640x480 and 1280x960. Using other resolutions, particularly ones with non 4:3 aspect ratios (4:3 is the aspect ratio of a conventional TV set), can lead to image distortion that is very noticeable in some games. The decision is left up to you however.

Changes take effect immediately.

Widescreen Window Resolutions

848x480, 1024x576 and 1380x768 (depending on your desktop full screen resolution) will make Project64 GUI act like a widescreen view for a delightful new gaming concept and although still in its experimental stage! Try playing Zelda Ocarina of Time or Majora's Mask without loving it.

### Fullscreen Resolution

What is available in this menu depends on what is detected on your system. If a mode that you wish to use is not available, consult your graphics card documentation, because it's a problem with your graphics card or drivers, they either cannot do the mode or the drivers are reporting wrongly.

* default setting 640x480 16-bit 60 Hz (Refresh Rate)
* generally recommended setting: 640x480 32-bit, 1280x960 32-bit or your desktop resolution (see below)

The plugin enumerates and lists all available modes on your system in this menu, in the format: (Horizontal Resolution) x (Vertical Resolution) x (Color Bit Depth)

Notes:

* If 24 bit color modes are listed, do not select them. Most graphics cards cannot render 3D in 24-bit color, or they are slower - choose a 32-bit color mode instead.
* Do not select a mode that you know your graphics card cannot render 3D in (as a limitation of your graphics card) - for example any 32 bit color mode on a 3dfx Voodoo3.
* if you match the fullscreen resolution to your Windows desktop resolution and color depth, you will be able to switch the emulator quickly between windowed and fullscreen mode without your monitor having to re-synchronize. However, your desktop resolution may not be a good choice...I happen to use 1280x960x32 as my normal windows resolution.
* see points at top about resolution choices.

Changes take effect next time you go fullscreen.

See points under "Windowed Resolution" above!

### Full Screen Sync

What is available in this menu depends on what is detected on your system, out of a maximum 5 possible settings. If you want to use a setting not available, consult you graphics card documentation.

1. Transfer Memory
2. Double Buffer V-sync
3. Triple Buffer V-sync

* default setting: Transfer Memory
* generally recommended setting: Triple Buffer

Transfer memory means use no extra buffering. This saves video card memory and may be the best option on cards with limited memory. However, all modern cards should be able to buffer without penalty, I suggest you try triple buffering. The other choice is whether you want V-sync or not (see Glossary), I personally prefer not to use V-sync. Note that use of V-sync also depends on your graphics card driver settings, it may already be forced on or off there.

Changes take effect next time you go fullscreen. This control does not apply to windowed modes.

### Anisotropic filtering

If the checkbox is greyed out, the plugin has detected that your system (hardware/drivers) is not capable of any level of anisotropic filtering. If the slider remains greyed when the checkbox is enabled, the plugin has detected that your system is only capable of one level of anisotropic filtering (2x - this is true of all GeForce1 and GeForce2 class systems). The range of anisotropic filtering levels available depends on your hardware and drivers. Consult system documentation if you need further assistance.

* default setting: Off
* generally recommended setting: enabled and as high as possible without losing performance.

If enabled, the plugin instructs your graphics card drivers to use anisotropic filtering. This can improve texture filtering quality dramatically, with a possible performance cost. (A good place to see this difference is e.g. on the grass in Zelda, looking in the mid to far distance).

If disabled, you will get standard bilinear texture filtering from your graphics card.

### Full Scene Antialiasing

If this option is greyed out, the plugin has detected that your system (hardware/drivers) is not capable of any level of anti-aliasing. Consult system documentation if you need assistance.

* default setting: Off
* generally recommended setting: enabled

Usually referred to as "FSAA" (Full Scene Anti-Aliasing), this option simply instructs your video card drivers to enable anti-aliasing. The results (performance and quality effects) depend on your hardware capabilities, drivers and configuration. Consult your system documentation for further information.

Notes:

* Nvidia's drivers appear not to support this function in DX6. If you have Nvidia hardware you will probably need to force anti-aliasing using via your driver controls or a driver tweak utility.
* This control will work both windowed and fullscreen, provided your graphics card is capable of both.
* Some graphics cards may require a particular Buffer Display Mode selected for FSAA to work when in fullscreen (e.g. the Voodoo5 probably won't give you FSAA if set to Transfer Memory).

Setting may require restart of ROM or App for changes to take effect

### Brightness

* default setting: Off (100% game default)
* generally recommended setting: user preference (ideal for dark games likes Doom64, Quake II etc.) GF2 cards or lower are not supported on this function.

### Super2xSaI textures

* default setting: disabled
* generally recommended setting: disabled \ user preference

doubles the size of textures using a special enhancement filter so you can get the best overall experience with it. there may be a small performance hit when you use this enhancement but the effect in most cases would be worth it.

### Always use texture filter

* default setting: disabled
* generally recommended setting: disabled, for most games

Forces rendered primitives to be alpha tested for transparency, then blended with the frame buffer. Generally, this causes more problems than it fixes, even within one game, but it can sometimes help, particularly with sprite edges. See browser notes for occasional advice as to when this is required (rare).

### Hide Advanced Settings

* default setting: enabled
* generally recommended setting: disabled once you have read all this documentation!

When enabled both the Advanced and ROM Settings tabs of the video plugin configuration dialog are hidden from the user. This is to make Project64 easier and "safer" for beginners to use. You will probably find you need to disable this at some point to get access to the full range of controls, however note that casual fiddling with the options will cause problems, so don't touch anything you don't understand, and remember what you changed!

## Jabo D3D8 - Advanced tab

This tab is only available when [Hide Advanced Settings](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#hide-advanced-settings) is unchecked!

![](https://www.project64-legacy.com/data/uploads/user_guide/jabo_d3d8_Plus_Advance_small3.png)

All settings on this tab are saved in the registry and apply globally i.e. to all games.

Rendering:

1. [Adjust game aspect ratio to match yours](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#adjust-game-aspect-ratio-to-match-yours) (checkbox)
2. [Use legacy pixel pipeline](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#use-legacy-pixel-pipeline) (checkbox)
3. [Force alpha blending](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#force-alpha-blending) (checkbox)
4. [Wireframe Rasterization](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#wireframe-rasterization) (checkbox)
5. [Use Direct3D transformation pipeline](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#use-direct3d-transformation-pipeline]) (menu)
6. [Force Z compare](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#force-z-compare) (checkbox)
7. [Copy framebuffer to RDRAM](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#copy-framebuffer-to-rdram) (checkbox)

Points

1. As the tab name suggests, these options have some quite difficult to understand effects. Do not turn any of these option on unless you've first read and understood the explanations below.
2. These options are all OFF by default for a good reason - in general they cause more problems than they fix!
3. If you turn any of these things on, don't forget that you've done it! What works in one game may cause problems in another.

### Adjust game aspect ratio to match yours

* default setting: disabled
* generally recommended setting: disabled.

if the game doesn't support the aspect ratio for the display you have chosen this will change it manually but may cause problems

### Use legacy pixel pipeline

* default setting: disabled
* generally recommended setting: disabled

Use this option on high end video cards if you experience problems with coloration or blending

### Force alpha blending

* default setting: disabled
* generally recommended setting: disabled, for most games

Forces rendered primitives to be alpha tested for transparency, then blended with the frame buffer. Generally, this causes more problems than it fixes, even within one game, but it can sometimes help, particularly with sprite edges. See browser notes for occasional advice as to when this is required (rare).

### Wireframe Rasterization

* default setting: disabled
* generally recommended setting: disabled

If enabled, all graphics in the scene will be rendered as triangle edges only. This is mainly a novelty feature for the end user, with one particular use to gamers - it allows you to see objects that would normally be hidden behind others. Some games (e.g. Mario64) "smear" with Wireframe Rasterization, others work as expected.

If disabled, graphics are rendered normally, i.e. solid with lighting etc.

Setting only holds for the current session (until you End Emulation).

### Use Direct3D transformation pipeline

* default setting: disabled
* generally recommended setting: disable

The internal pipeline has been improved to the point where it almost always works, therefore this control is reserved mostly for debugging purposes.

If unchecked, the plugin will use it's own geometry transforms engine developed by the plugin author. This is usually more accurate (than the alternative, see below), and is required by some games, but it may be slower, depending on system. It is also missing some standard geometry engine features, and therefore requires your hardware to perform certain tasks that not all hardware can do (guard band etc.). The internal pipeline has border control, meaning the edges of games with borders should be kept clean.

If checked, the plugin will use standard DirectX transforms. This could be faster on some systems, and should work on all graphics cards, but it's less accurate, hence not recommended. Some games will not work at all with external transforms. The external pipeline does not have border control so the screen edges may get messy.

### Force Z compare

* default setting: disabled
* generally recommended setting: disabled

This forces the relevant depth buffer operation to execute even if the N64 turns them off. This can solve some game or system compatibility issues. It is highly game and situation dependent, refer to browser notes for any games or situations that require this enabled (they are sometimes referred to as FDE/FDC). Try enabling if you notice depth problems, i.e. objects being front of objects that they should be hidden behind. Do not leave these controls enabled generally however, they are known to cause complications with many games.

### Copy framebuffer to RDRAM

* default setting: disabled
* generally recommended setting: disabled

This is a framebuffer control. Some games use the screen itself as a texture within the game. A classic example is the board ("jumbotron?") above the bridge in the first level of Mario Kart 64. This has a very serious performance impact, due to PC architecture (data must be copied from video card back into system memory every frame) so if enabled it will make the game run very slow and you will be better off without that kind of loss to performance.

## Jabo D3D8 - ROM Settings tab

![](https://www.project64-legacy.com/data/uploads/user_guide/jabo_d3d8_Plus_Rom_Set_small3.png)

All settings on this tab are saved in the RDB and are specific to each ROM. The controls on this tab are only available when a ROM is loaded, and will only affect the currently loaded ROM. Unlike core ROM Settings, all changes take effect instantly. The emulator should be supplied with the correct settings for each ROM - do not make any changes here unless you understand what you are doing. If you mess up the settings, you must reinstall Project64 (or at least, revert to the original (or better yet, the latest official) RDB - there is no "return to defaults" button, so remember what you changed!

1. [Emulated Width](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#emulated-width) (text box)
2. [Emulated Height](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#emulated-height) (text box)
3. [Direct3D Clear Mode](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#direct3d-clear-mode) (menu)

Note that there is one further setting that you should be aware of that cannot be controlled from this tab, because it works not on a per-ROM basis but on a per-calculated-uCode-CRC basis: this is detection of the RSP code simulation, or uCode detect for short , I'll cover it [here](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#ucode) this page.

### Emulated Width

This refers to the native horizontal resolution of the game. This is normally autodetected correctly by the plugin, however in some cases this can go wrong, hence this control is available to allow you to force any resolution. Values must be integers (whole numbers). A sensible place to start is 320, the horizontal resolution of most N64 games.

Note that this control cannot be used effectively when a game has dynamic or mixed resolution!

### Emulated Height

Exactly as per "Emulated Width", except for vertical resolution, tends to be used more often to correct PAL resolution problems, and has a typical value of 240.

Note that this control cannot be used effectively when a game has dynamic or mixed resolution!

### Direct3D Clear Mode

Possible settings:

* Default (0)
* Only per frame (1)
* Always (2)

The default setting ("default") means none and was always used in previous versions of the plugin.

* "Only per frame" is a possible solution for games suffering from the "black layer" problem, where the whole screen is hidden behind a black layer. This was added in v1.5 for Chameleon Twist 2 and is also used for several other games.

* "Always" is a possible solution for games suffering from screen clearing problems within a particular part of the screen. It was added in v1.5 for the sky in Perfect Dark, and is also used for several other games.

Non-default settings can cause problems with some games and should only be enabled if needed.

Setting up microcode detect references

Microcodes are nearly always detected correctly internally by the plugin and therefore it should not be something a user has to think about. However, the database is probably not complete and in v1.6 games can switch microcodes at any time during execution, thus the probability of a detect failure somewhere is rather high. We cannot force a particular microcode per ROM, so now the RDB file header is used. If you suffer a uCode detection failure, please refer to the RDB for an example of how to set this up.

### uCode 

uCode ID | uCode | example(s)
-- | -- | --
0 | RSPSW | Mario64, most early games
1 | RSPSW_EXT | Star Wars - Shadows of the Empire
2 | RSPSW_GE | Goldeneye 007
3 | RSPSW_PD | Perfect Dark
4 | RSPSW_DKR | Diddy Kong Racing
5 | RSPSW_RARE4 | Jet Force Gemini
6 | S1DEX | (sprite microcode)
7 | F3DEX1 | (most later games are either this...
8 | F3DEX2 | ... or this)
9 | F3DZEX2 | Zelda
10 | F3DEXGB2 | Conker's Bad Fur Day
11 | S2DEX | (sprite microcode)


These are all the different microcodes supported by the graphics plugin. Note 
  that these are the real names for the microcode as taken from the game code. 
  This is a technical subject beyond the scope of this document, it's enough for 
  the user to know that if detect fails you should first seek an updated RDB file. 
  Advanced users can add references themselves via the RDB. You must set the correct 
  uCode - you either know, you ask someone who knows, or you find out by trial 
  and error

## Jabo D3D8 Troubleshooting

Troubleshooting graphics problems

The first thing to understand is what level of graphics quality to expect. Games marked compatible should look generally good and not have any flaws serious enough to stop you playing the game. The screenshots you see on the internet should give you some idea what to expect. Perfection is not realistic to expect, regardless of how good a system you have, because the emulation isn't perfect, and nor are the APIs used (and, interestingly... nor are the games themselves).

Before you ask for help, please take yourself through the following questions:

1. Is the problem a limitation of your video hardware? Do you meet the recommended specification? Remember that different games and different parts of games use different hardware features - only the recommended or better hardware can display everything the plugin is capable of. If you have poorer hardware, you may be able to get better results from older versions of the video plugin, which use less complex effects. You can see whether any problem is a limitation of your system or a bug in the emulator by selecting Reference Rasterizer in the video plugin options and comparing the result to normal Direct3D HAL - if the problems disappears in Reference Rasterizer, it's your fault, if it doesn't, it's the emulator's fault. Basically.
2. Does the problem lie with your video hardware drivers or driver configuration? Try newer drivers (or sometimes older drivers help). Be wary of tweak utilities and beta/leaked drivers. Make sure you uninstall drivers properly when changing them. For example, the ATI Radeon hardware is capable of drawing everything that PJ64 asks, but many of ATI's drivers aren't, and your system is only as strong as the weakest 'link in the chain'.
3. Is it a problem with your video plugin configuration? Have you changed anything from the defaults?
4. Is there an instruction you have to follow to configure the emulator specifically for that ROM? Check the ROM Browser Notes. e.g. Aidyn Chronicles needs Display List Culling disabled.
5. Is the problem a known game specific issue? Check the ROM Browser Notes e.g. the Conker's Bad Fur Day has a problem with the pause screen. You can't do anything about known issues, except look out for an updated or better emulator.
6. Is the game using a framebuffer effect at that particular point? Try all the framebuffer options to find out. The framebuffer can be used for all sorts of things that are not obvious to the user e.g. one of the gun scopes in CBFD multiplayer.
7. Is the problem a known general plugin issue? e.g. the near clipping plane problem, you may only notice this in Extreme-G but its a general limitation of the API that effects all games.

Remember graphics problems are not necessarily the fault of the video plugin, they could also, though it less usual, be caused by faults in the core or RSP of the emulator you are using. If you are using Jabo's plugin with the core of another emulator, try with the complete Project64 package first.

# Icepir8's Legacy LLE Graphics plugin

![](https://www.project64-legacy.com/data/uploads/user_guide/config_gfx2.png) ![](https://www.project64-legacy.com/data/uploads/user_guide/Icepir8sLegacyLLE_small3.png)

Options > Configure Graphics Plugin

Below all the tabs are three buttons, OK, Cancel and Apply. Hopefully the first two are self-explanatory - cancel closes discarding changes, OK closes keeping changes (but they aren't actually written to file until you close Projecxt64 1.6 Plus. The Apply button is to allow you to see the effects of changes to graphics configuration in real time, while a game is running. This button does not save changes to file - saving to file is done on application exit. Therefore its a good idea to restart Projecxt64 1.6 Plus once after making a lot of changes that you want to keep, just in case anything crashes.

General

1. [Multithread rendering](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#multithread-rendering) (checkbox)
2. [Threads](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#threads) (range 0=auto-128)
3. [Compatibilty](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#compatibilty) (dropdown)
4. [Capture Format](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#capture-format) (dropdown)

## General

## Multithread rendering

* default setting: enabled
* generally recommended setting: enabled

when enabled, it will use the amount of threads displayed in the [Threads](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#threads)section below.

If Multithread rendering is unchecked, the rendering speed will be very slow. When it is checked as it is by defualt, the speed is musch faster because multiple threads are used to render the graphics.

## Threads

* default setting: 0 =auto
* generally recommended setting: 0

If 0 is used, it will automatically select the best amount of threads for your system to handle . You can also select your own amount that you input yourself to decide on the best for your system. Manually you can choose between 0-128.

## Compatibility

* default setting: Moderate, some glitches
* generally recommended setting: default.

There are three settings to choose from:

* Fast, most glitches
* Moderate, some glitches (default)
* Slow, few glitches.

Compatibility lets you select to trade compatibility for speed of rendering. If your system can handle the more compatible setting, use it. You can see the effect of this setting in the Intro for Mario Tennis when the trophy is shown. When less compatible mode is selected the highlights on the trophy are not correct.

## Capture Format

* default setting: PNG
* generally recommended setting: User's choice.

There are three options to choose from:

1. [Png](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#PNG) (.png) - (default)
2. [Bitmap](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#Bitmap) (.bmp)
3. [Jpeg](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#JPEG) (.jpg)

To take a screenshot you can use System>Screenshot Capture or F3 Shortcut when a game is running.

It is really up to the user to decide which format they prefer for Screenshots, but to help you decide we have broken them down for you to consider.

## PNG

PNG (.png) or Portable Network Graphics files are a lossless image format. It was designed to replace gif format as gif supported 256 colors unlike PNG which support 16 million colors.

## Bitmap

Bitmap (.bmp) Bit Map Image file is developed by Microsoft for windows. It is same as TIFF due to lossless, no compression property. Due to BMP being a proprietary format, it is generally recommended to use TIFF files.

## JPEG 

JPEG (.jpg, .jpeg) Joint Photographic Experts Group is a loss-prone (lossy) format in which data is lost to reduce the size of the image. Due to compression, some data is lost but that loss is very less. It is a very common format and is good for digital cameras, non-professional prints, E-Mail, PowerPoint, etc., making it ideal for web use.

## Video Interface

1. [Window mode resolution](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#window-mode-resolution) (dropdown)
2. [Output mode](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#output-mode) (dropdown)
3. [Interpolation](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#Interpolation) (dropdown)
4. [16:9 widescreen](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#16:9-widescreen) (checkbox)
5. [Hide Overscans](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#Hhde-overscans) (checkbox)
6. [Exclusive fullscreen](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#exclusive-fullscreen) (checkbox)
7. [Enable VSync](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#enable-vsync) (checkbox)

## Video Interface: 

## Window mode resolution

* default setting: 320x240
* generally recommended setting: Users choice.

Here is where you chose you designed Emulation Window mode size. This is left to the requirements to decide.

Window mode resolution is the size of the window used to display the graphics. The graphics are rendered at the native N64 resolution internally. If the two are different the internal graphics will be resized by your video card.

## Output Mode

* default setting: Filtered
* generally recommended setting: Filtered

There are three settings to choose from:

1. [Filtered](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#filtered) (default)
2. [Unfiltered](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#unfiltered)
3. [Depth](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#depth)
4. [Coverage](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#coverage)

Filtered, uses Interpolation when rendering to screen.

Unfiltered, is basically the same as nearest neighbor.

Depth, outputs the depth buffer to the screen. closer objects are darker and further objects are lighter. Interesting but not useful for game play. This could be very useful if you are making a homebrew rom and are having perspective issues.

Coverage, shows what areas have been rendered to. It is interesting to see but it is not very useful.

## Interpolation

* default setting: Nearest-neighbor
* generally recommended setting: default.

This the method your video card will use to resize the image when resizing.

There are two settings to choose from:

1. [Nearest-neighbour](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#nearest-neighbour) (default)
2. [Linear](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#linear)

Nearest-neighbor (default), is the fastest. Unless you are using a very low power video card it will not be noticeable.

Linear, uses bi-linear scaling to smooth the image as it resizes the output image. This looks better and is the recommended setting.

## 16:9 widescreen

* default setting: disabled
* generally recommended setting: Users choice.

This forces the video resolution to 16:9 widescreen, especially useful is the original screen is from a PAL region of 4:3.

## Hide Overscans

* default setting: disabled
* generally recommended setting: Users choice.

This does what it says on the tin to coin  a phrase. To hide or not to hide? To help you decide, we have given a description as to what Overscan is to  assist you.

"Overscan" is the term used to describe the practice of TVs hiding the extreme edges of the picture they receive. In old CRT TVs this was because the edge of the tube would have produced a bad image, so the viewable area was reduced. This has since become a broadcast standard so there is often garbage and computer signals carried on the border of television broadcasts, so even HDTVs presume these extreme edges should be hidden.

## Exclusive fullscreen

* default setting: disabled
* generally recommended setting: Users choice.

Ice can explain this option in detail for advantages and benefits.

## Enable V-Sync

* default setting: enabled
* generally recommended setting: Users choice.

What is V-Sync? To help you we have described it below for for you to add up the Pro and Cons so you can decide.

V-Sync (Vertical Synchronization), Is the process of timing a graphics card sends each frame to wait until the monitor is ready to start drawing the next frame (this is not necessary - the graphics card can updated frames at any stage during the cycle, which causes image tearing as two consecutive frames are shown at once, the top of one and the bottom of the other). A Project64 video plugin option (display tab), also system dependent. There are advantages and disadvantages to using Vertical Sync. 

When Enable V-Sync is checked, rendering speed can be impacted. If a frame finishes just after V-Sync occurs the plugin has to wait for the next V-Sync to display the frame. This adds time to render frames. With some ROMs this is very noticeable effect.

Settings from the plugin are saved globally, in the Icepir8LLE-config.ini file.

# Audio (Sound) Plugins

![](https://www.project64-legacy.com/data/uploads/user_guide/config_settings02.png)  ![](https://www.project64-legacy.com/data/uploads/user_guide/plugins_small3.png)

Options > Configure Audio Plugin

![](https://www.project64-legacy.com/data/uploads/user_guide/Jabo_Dsound.png)  ![](https://www.project64-legacy.com/data/uploads/user_guide/azi_audo1_small.png)

[Jabo Direct Sound Plugin](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#jabos-directsound-plugin) | [Azimer's Legacy Audio](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#azimers-legacy-audio)

Here you can select between Jabo or Azimer Audio Plugins. (No sound is for no audio at all).


# Jabo's DirectSound plugin

![](https://www.project64-legacy.com/data/uploads/user_guide/config_audio2.png) ![](https://www.project64-legacy.com/data/uploads/user_guide/Jabo_Dsound.png)

Options > Configure Audio Plugin

This page covers configuration of Jabo's DirectSound v1.6 Plus

1. [Volume](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#volume)
2. [Audio Logging](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#audio-logging)
3. [Sync game to Audio](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#sync-game-to-auddio)

Points

1. The audio plugin does not include an audio emulator! It must be used in conjunction with the RSP plugin. The RSP plugin must be configured with "send Audio Lists to Audio Plugin" disabled or the audio plugin will receive no audio data and hence you will hear no sound!
2. The audio plugin uses a fixed audio buffer, size chosen carefully by the author.

## Volume

* default setting: 100%
* generally recommended setting: user preference!

This control was added in v1.5 mainly as a way to balance Project64 against other applications. It's function should be fairly obvious. You can use the Up and Down arrows and Page Up and Page Down keys and mouse wheel as shortcuts. Setting all the way down is equivalent to muting the emulator.

This setting is global (applies to all ROMs), takes effect instantly, and is saved in the registry.

## Audio Logging

This control has two buttons, Start and Stop.

If you want to save all the audio produced by the emulator to your hard drive, press Start. You will be prompted for a path and filename. You can close the dialog. When you want to stop logging, go back to the dialog and press Stop. Don't forget to stop recording, or you may get a corrupt .wav file!

Notes:

* You can record for as long as you have hard drive space available.
* You cannot record particular parts of the audio (background music, sound effects etc.)
* Note that the file written is a simple waveform (data rate similar to a CD), so it uses a large amount of hard drive space.
* You could edit the resulting file in any standard waveform editor, compress it to MP3 format, etc., as you wish.

## Sync game to Audio

* default setting: disabled
* generally recommended setting: disabled

If disabled, the audio plugin will output the audio stream as it is supplied. There will be some degree of "popping" or clicking" as the core speed fluctuates slightly, but the core (and hence gameplay) is not interrupted. The benefits of this - smoother gameplay - probably outweigh the drawbacks for you.

If enabled, the audio plugin will stall (momentarily stop) the emulator when audio data is being supplied faster than it can output cleanly. This will prevent some artifacts, but will have a slight to severe effect on the performance of the whole system. There are three degrees of severity to the side effects that enabling Sync can produce, which applies depends entirely on the game:

1. slight (I would think noticeable to most people) loss of smoothness of the whole system* (e.g. Super Mario 64, Zelda, most games)
2. lowering in VI/s (reduction in speed of whole system*) from the normal value (e.g. 60FPS) to a new value (e.g. 45FPS) (e.g. Ridge Racer, Mario Party 2)
3. complete stall of the whole system* (e.g. Turok 2) (whole system" means the whole emulator, not your PC!)

Notes:

* If you enable Sync game to Audio you will not be able to use the speed limiter disable (System menu, shortcut F4) as a "fast forward".
* Sync game to Audio is very useful in one particular situation: if you want a clean logged audio file (see below).
* In v1.5 the "Sync game to Audio" setting is saved per-ROM in the registry.

## Troubleshooting sound problems

The first thing to understand is what to expect. Games marked Compatible should sound generally good with only minimal and barely noticeable (to most people) cracking/popping/clicking. Major stuttering or distorted sound, or missing parts of sound, is not normal. Perfection is not realistic to expect - occasional stuttering at a few points in a game is normal (although not necessarily un-preventable), often as the core slows down. Also a mild general stutter may be noticeable in some background music etc... this sort of problem is usually fixed by sync (but read the warnings carefully!)

Before you ask for help, please take yourself through the following questions:

1: Are you running the game at the correct speed*? If the answer to this question is no, and you are below the correct speed, you have a performance problem, not an audio problem. If the answer to this question is no, and you are above the correct speed, you have almost certainly turned off the speed limiter (system menu, shortcut: F4) and must turn it back on in order to get good audio.
2. Are there known game specific audio issues? Check the ROM browser and read the notes provided.
3. Are you using the audio plugin or the RSP for audio emulation? Read RSP configuration if you don't understand the distinction. We recommend RSP low-level emulation.
4. Are you using Sync game to audio? This option may be exactly what you need or it may be a disaster, please read the information there carefully.
5. Has another application taken control of your sound card? Some cards can only play one stream at once, or another app may be interfering.

NTSC games should be running at 60VI/s, PAL games at 50VI/s. If they are not running at exactly this speed or within a few VI/s of it (e.g. 57-61 is a reasonable range for an NTSC game) then there is no way you can get good audio (this is just a basic truth, not a flaw in the emulator).

# Azimer's Legacy Audio

![](https://www.project64-legacy.com/data/uploads/user_guide/config_gfx2.png) ![](https://www.project64-legacy.com/data/uploads/user_guide/azi_audo1_small.png)

Options > Configure Audio Plugin

This page covers configuration of Azimer's Legacy Audio  0.70.10.c

## Settings Tab (Default)

![](https://www.project64-legacy.com/data/uploads/user_guide/azi_audo1_small.png)

1. [Game Profile](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#game-profile)
2. [Output Devices](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#output-devices)
3. [Backend Sound Driver](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#backend-sound-driver)
4. [Volume](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#volume-1)
5. [Mute](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#mute)

Points

* The audio plugin includes a high-level emulator for RSP audio. The RSP plugin may be configured with "send Audio Lists to Audio Plugin" to enable HLE or disabled to use LLE.

## Game Profile

This setting is disabled (greyed out) and serves no function currently.

## Output Devices

This enables you to output the sound to whatever device may be listed in the dropdown list of available devices.

## Backend Sound Driver


1. DirectSound 8 Driver (Sound output through DirectSound 8 API - Recommended default for Windows XP)
2. DirectSound 8 Legacy Driver (Windows XP using the Legacy driver - Use only if DirectSound 8 does not work properly)
3. No Sound Driver  (Sound emulation without any sound output - Recommended if you do not have sound.)
4. WASAPI Driver (experimental) -  (Sound output through Windows Audio Session API - Not the recommended as default)
5. WaveOut Driver (Sound output through WaveOut Audio API - Not Recommended but is most Windows compatible)
6. XAudio 2 Driver (default setting) -  (Sound output through XAudio 2.7 API - Recommended for Windows Vista or better Recommended - Required DirectX components installed)
7. XAudio 2 Legacy Driver (XAudio 2.7 driver using the Legacy driver - Not Recommended)


By default the XAudio2 Driver is selected. But the user can use any option via a dropdown menu.

## Volume

* default setting: 100%
* generally recommended setting: user preference!

 It's function should be fairly obvious. You can use the Up and Down arrows and Page Up and Page Down keys and mouse wheel as shortcuts. Setting all the way down is equivalent to muting the emulator.

This setting is global (applies to all ROMs), takes effect instantly, and is saved in the AzimersLegacyAudio.ini.

## Mute

This check box is a simple check on/off to mute or unmute sound. The only function it serves is as following:

* Check to Mute
* Un-check will return to original position when dialog is still open

If you mute and then click OK and close however, when you next load and un-check, it will be still on the zero. Use the volume slider to adjust the volume once again to your desired setting. 

## Advanced Tab 

![](https://www.project64-legacy.com/data/uploads/user_guide/azi2_small.png)

### [Buffer Options](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#buffer-options-1)

1. [Prevent Buffer Overruns](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#prevent-buffer-overruns)
2. [Force Old Audio Sync](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#force-old-audio-sync)
3. [Buffer FPS](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#buffer-fps) (Slider)
4. [Backend FPS](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#backend-fps) (Slider)
5. [Buffers](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#buffers) (Slider)

### [Emulation Options](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#emulation-options-1)

#### [Emulate Audio Interface](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#emulate-audio-interface) (Checkbox)

### Playback Tweaks

1. [Frequency](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#frequency) (Greyed out)
2. [Disallow Thread Yielding DSB](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#disallow-thread-yielding-dsb) (Checkbox)
3. [Disallow Thread Yielding XA2](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#disallow-thread-yielding-xa2) (Checkbox)

## Buffer Options

### Prevent Buffer Overruns

This will cause the emulation thread to slow down when the audio buffer overruns. It will pause the thread until the buffer isn't full.

### Force Old Audio Sync

This will cause the emulation thread to slow down when the audio buffer overruns. This is different from overrun as it will copy the entirety of the buffer into output locking the thread until it is able to.

### Buffer FPS

The number of milliseconds (frames) to buffer audio in the secondary buffer.

### Backend FPS

The number of milliseconds (frames) to buffer audio in the primary buffer (API level).

### Buffers

The number of buffers available to buffer the audio.

## Emulation Options 

### Emulate Audio Interface

Emulate Audio Interface will always be enabled and will only be skipped when the emulator does it's own audio emulation.
 

## Playback Tweaks 

### Frequency

This setting is disabled (greyed out) and serves no function currently.

### Disallow Thread Yielding DSB

A hack used to prevent the yielding of the audio thread for DirectSound8. This may smooth out audio issues.

### Disallow Thread Yielding XA2

A hack used to prevent the yielding of the audio thread for XAudio2. This may smooth out audio issues.


## Input (Controller) Plugins

![](https://www.project64-legacy.com/data/uploads/user_guide/config_settings02.png)  ![](https://www.project64-legacy.com/data/uploads/user_guide/plugins_small3.png)


Options > Settings > Plugins > Input (controller) plugins:

![](https://www.project64-legacy.com/data/uploads/user_guide/Jabo_DInput_small.png)  ![](https://www.project64-legacy.com/data/uploads/user_guide/NRage_Legacy_Input_Controls_small.png)

Here you can select between Jabo or N-Rage Legacy Input  Plugins.

## Jabo's LegacyInput plugin

![](https://www.project64-legacy.com/data/uploads/user_guide/config_controller2.png)  ![](https://www.project64-legacy.com/data/uploads/user_guide/Jabo_DInput_small.png)

Options > Configure Controller Plugin

This page covers configuration of Jabo's Legacy DirectInput 1.6 Plus plugin.

1. [Player1|Player2|Player3|Player4](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#player1player2player3player4) (tabs)
2. [Game Device](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#game-device) (drop down box)
3. [dead zone of X%](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#deadzone-of-x) (slider)
4. [Plugged In](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#plugged-in) (checkbox)
5. [Controller Pak](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#controller-pak) (drop down box)
6. [Range](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#range) (drop down box)
7. [Load Profile](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#load-profile) (button)
8. [Save Profile](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#save-profile) (button)
9. [Defaults](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#default) (button)
10. [Setup](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#setup) (button)

### Player1|Player2|Player3|Player4

The system supports four independent simultaneous sets of input, select the one you wish to configure by clicking the appropriate tab. Each is identical, but the four players correspond to the four physical ports on an N64 system, so you usually must use Player1 for a single player game, Player1 and Player2 for a two player game and so on.

### Game Device

* default setting: None
* generally recommended setting: whichever input device (gamepad etc.) you wish the current player to use!

### dead zone of X%

* default setting: 25
* generally recommended setting: as low as is possible with your input device

This slider allows you to set the dead zone in 1% increments from 0 to 100.

A sensible range would be from 5% (a good quality controller) to 25% (a poor quality) controller.

The lower the dead zone, the potentially better your fine control, but the more likely you are to suffer from "ghost" movements and other input errors that arise from the less than perfectly accurate physical reading mechanism your device employs. A device read optically (such as a genuine N64 controller, on a USB port adapter) is likely to be more accurate (so you can use a smaller dead zone) than a device read by potentiometer (such as most current low-cost PC gamepads).

Dead zone only applies to analogue input devices! Leave it at default for digital devices.

### Plugged In

* default setting: enabled on Player1, disabled on all other players
* recommended setting: enabled for each player you wish to participate

If enabled, the plugin indicates to the core (which indicates to the game) that there is a controller present on the relevant port (players1-4 correspond to ports1-4)

If disabled, the game will not find a controller present on the relevant port and any settings for that player are ignored.

### Controller Pak

* default setting: Memory Pak
* recommended setting: enabled

If  None is selected, the plugin indicates that there is no Controller or Rumble Pak present (an empty controller slot). You will not be able to save a game that uses Memory Paks.

If Rumble Pak is Selected, the plugin indicates to the application that there is a rumble pak present. This enables the use of Rumble (Force Feedback) for games and Controllers that support this, but it also means that you will not be able to save a game that uses Memory Paks until you change the setting back.

### Range

* default setting: 100
* generally recommended setting: around 65% (see below)

New in v1.5, this sets the outer limit of your analogue movement, but like dead zone, a smaller value gives better control. If you set this too low you will find that e.g. you cannot run fast in Mario64, if you set it too high, you will use up all your available range too early in the stick's travel (so you would find it harder to walk slow). This control is probably easiest to understand by experimentation. I have found values around 65% seem to be best, so that may be a good starting point.

### Load Profile

press to open a file browser to select and load a a complete controller profile for the current player, that you saved earlier, or copied from another location (see below).

### Save Profile

press to save the complete configuration for the current player to a file. you will be prompted for path and filename.

### Default

After installing Project64 you will find Player1 already given a basic keyboard control setup:

* Analogue

   * L - left arrow
   * R - right arrow
   * U - up arrow
   * D - down arrow

* C-buttons

   * L - delete
   * R - page down
   * U - home
   * D - end

* Digital

   * L - Numpad 4
   * R - Numpad 6
   * U - Numpad 8
   * D - Numpad 2

* Buttons

   * A - X
   * B - C
   * S - Enter
   * L - A
   * R - S
   * Z - Z

Players 2-4 are not pre-configured (or enabled)

Depending on your keyboard layout, personal preferences, and what input devices you have available, you will probably want to change this (see below).

### Setup

Instructions for setting keys:

1. Choose the N64 control that you wish to set (e.g. the "A" button)
2. Decide which keyboard key or gamepad button you wish to assign to it. If it's not a keyboard key, make sure you have the correct device selected under "Game Device".
3. Press the small square button to the right of the control.
4. You will see "Press Key..." and a countdown in seconds appear in the title bar.
5. During this time, press the button on your input device that you wish to assign to that control. The first input detected is used.
6. If you make a mistake or wish to change a control, repeat steps 1-5 for each control that you wish to change.

L, R, U, D denotes Left, Right, Up, Down directions respectively for each set of controls.

Analogue Stick [4 buttons and indicators] and "Range"

In order to allow people without analogue input devices to use Project64, the plugin accepts 4 buttons as a substitute for two axes.

If you have an analogue stick, set it in exactly the same way, but make sure the positive and negative direction of each axes is correctly mapped to a pair, i.e. L and R or U and D. Analogue input detected will be described as "Joy ..." e.g. Joy Left.

C-Buttons [4 buttons and indicators]

This is the four yellow buttons on the right of an N64 controller. Set in exactly the same way as "Analogue Stick"

Digital [4 buttons and indicators]

This is the d-pad (4 way direction pad, cross-pad) on the left of an N64 controller. Set in exactly the same way as "C-buttons".

Other buttons

The remaining 6 controls correspond the remaining 6 buttons on the N64 controller (all are digital controls):

* A and B are the main (blue and green) buttons.
* L and R are the two "shoulder" buttons, on the top of the controller.
* S is the recessed red START button in the center of the controller.
* Z is the grey "trigger" button underneath the controller.

## N-Rage Legacy Input 1.6.2 plugin

![](https://www.project64-legacy.com/data/uploads/user_guide/config_controller2.png)  ![](https://www.project64-legacy.com/data/uploads/user_guide/NRage_Legacy_Input_Controls_small.png)

Options > Configure Controller Plugin

This page covers configuration of N-Rage Legacy Input 1.6.2 plugin.

Because the input plugin has so many options, they have been divided by the plugins tabs, config. dialogue. To access all tabs, you must uncheck the Hide Advance Settings checkbox.

[Controls](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#n-rage-legacy-input-controls-tab) | [Devices](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#n-rage-legacy-input-devices-tab) | [Modifiers](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#n-rage-legacy-input-modifiers-tab) | [Controller Pak](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#n-rage-legacy-input-controller-paks-tab) | [Shortcuts](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#n-rage-legacy-input-shortcuts-tab)

## N-Rage Legacy Input Controls Tab

![](https://www.project64-legacy.com/data/uploads/user_guide/NRage_Legacy_Input_Controls.png)


### Basic Configuration

Most important are the three buttons at the bottom marked "Save", "Use", and "Cancel ". "Save" stores all the settings you've marked and closes the window, kinda like "OK". "Cancel" discards the changes you've made. Use is a bit odd; you can only use it when the emulator is running, and it lets you temporarily try out some settings without saving them permanently. The catch is that the changes are lost if you close the ROM, reset, or if the emulator loads a save state. So if you click "Use" to try some settings and you want to keep them, make sure you open the configuration screen up again and save the changes.

Next to those is a drop-down list at the bottom where you can select your language, if you've installed a language pack. Just pick the language from the list, click Save, and then open up the configuration screen again. The language won't change until you save and open up the configuration screen, but you don't have to restart the emulator.
Controllers support both DirectInput and XInput

By default, DirectInput is selected for configuration.

You'll notice in the above example that we've got Controller 1 selected, and that the Controls tab is selected. Each Controller tab has a few buttons and doodads to play with.

Plugged means whether the emulator sees the controller as plugged in or not. If this is unchecked, the N64 emulator will not see any data or button inputs. Each controller tab has one; generally, if you're using that controller for input, you want to check this box. By default, Controller 1 is "plugged" and all others are "unplugged".

Background Input allows the input to be used while main window isn't in focus.

XInput allows the configuration and use of an XInput compatible controllers. Once the checkbox is selected, the configuration will change to the XInput display.

N64 Mouse allows the use of an N64 mouse control.

Clear Controller lets you clear out all the controls, modifiers, and other settings that may have gotten set. It will "unbind" all keys and buttons, and is useful if you want to start your button assignments from scratch.

Default Config restores all the default button assignments as shown above. It also resets controller pak assignments, modifiers, and all the sliders to defaults. It won't erase any Memory Pak games or anything, but it's helpful if you just want a reasonable set of default keys.

Load Profile loads a controller configuration (.cpf) file. Unfortunately, it won't load controller profiles from 1.83 or earlier. Also a bit of warning: if you had assigned controls to a gamepad or other device and try to load a file without that device plugged in, the buttons will not be bound properly. So make sure you leave your gamepads plugged in when you click Load Profile.

Save Profile stores a controller configuration to a file. If you want to switch back and forth between a keyboard/mouse and gamepad configurations, you can save them to files and load them back later. Or, if you want to save a configuration and use it on a friend's computer, you can use this. This does not save your shortcuts, but it saves all controller specific information, including ranges, force-feedback settings, controller pak settings, and modifiers. 

Finally, we have the tabs labelled "Controls", "Devices", "Modifiers", "Controller Pak" and "Shortcuts".
Controls

To assign something to a button or to the analog stick, click on the name of the N64 button or direction. For example, if you want to reassign the Start button, click "Start". Then before the countdown expires, press the input you want to assign it to. If it's a key on your keyboard or a mouse button or a gamepad button, press it. You can also assign things like mouse movement (X and Y directions) and gamepad directions. If you want to unbind the button, press the ESC key on your keyboard while the countdown is going. Obviously this means you can't assign the ESC key to anything.

Rapid Fire controls, well, rapid fire. The slider controls how fast the buttons turn on and off. As for the checkbox... well, it turns on rapid fire for ALL buttons on the N64. To be honest, I don't know why it's there, but someone must have wanted it there.

Under Analog Stick you may notice the Range slider. On a real N64, each axis theoretically goes from -32768 to 32767 with 0 being the middle. However, the physical stick when pushed all the way to the right or left doesn't go that far, and most games are programmed with the assumption that about 20000 or so indicates the stick being pushed all the way. Generally, you should leave this as it is. But, for example, if Mario isn't running when you push the stick all the way, you should increase this. If he runs when you push the stick just a little bit and you want to increase the usable range of your joystick, you can lower it.

Real N64 Range also emulates a quirk of the physical N64 controller. The range of motion of a real N64 stick falls within a circle, because of how the controller is designed. However, Windows calibrates joysticks to within a square. Most people want to leave this on.

Finally, you'll see Config 1 and Config 2 bubbles. For the analog stick (and only the analog stick) you can set two different controls and switch between them with modifiers. We'll discuss how this can be useful later on in the Modifiers section. If you're not using modifiers, just make sure it's set to Config 1.

## N-Rage Legacy Input Devices Tab

![](https://www.project64-legacy.com/data/uploads/user_guide/NRage_Legacy_Input_Devices.png)


### Devices Configuration

This tab lets you set some device-specific settings. You can leave it alone, or you can tweak things. Here's what each slider and button does.

Mouse Sensitivity X and Y adjust how sensitive the mouse is in each direction. People who want a small movement of the mouse to translate to a large movement on screen should move these sliders to the right. People who want a less twitchy mouse should move them to the left.

The bubbles for Deadpan, Buffered, and Absolute take a bit of explanation. Each changes how the mouse inputs are translated to joystick inputs.

Deadpan: the joystick is set off-center as long as the mouse is in motion. As soon as you stop moving the mouse, the joystick immediately centers itself.
Buffered: similar to deadpan, except that large mouse movements are "distributed" over several frames. It works quite well for first-person shooters, but tends to feel more "drifty" than a native PC game. This is the default.
Absolute: an imaginary "center point" is chosen. Moving the mouse away from this point holds the joystick in that direction. If you're moving an onscreen cursor (like the aiming mode of GoldenEye) you want to use this mode.

Keyboard Absolute X and Y are a different way of handling N64 analog stick inputs. Normally, the joystick is held in a direction as long as you press the keyboard key. Using Absolute Keyboard settings, the keys will control the absolute position of the joystick. This means if you hold the "right" key for a while, the virtual N64 joystick moves to the right. When you let go, it stays there. To move it back to the center, you have to press and hold the "left" key for a short time (but if you hold it too long, the joystick will be pressed left).

Finally, Gamepad dead zone controls how far you can move a gamepad control before it registers as having moved. If you're using a high quality gamepad, you can theoretically move this to 0%. If your character is having spasms without you touching the controller, set this higher. Setting it too high sacrifices fine grain control, making it harder to sneak around in games that require you to press the joystick just a little bit.

## N-Rage Legacy Input Modifiers Tab

![](https://www.project64-legacy.com/data/uploads/user_guide/NRage_Legacy_Input_Modifiers.png)

### Modifiers Configuration

This tab can be a bit confusing, but allows you to do very powerful things once you figure it out.

At first, everything will be grayed out except New Modifier and Delete Modifier . Let's start by playing around a bit.

New Modifier creates a modifier, obviously. So let's try that. Click it once. Now select the modifier you've just created. The right half labelled "Adjust Modifier " should activate to let you know you've selected a modifier. It should look like this:

![](https://www.project64-legacy.com/data/uploads/user_guide/NRage_Legacy_Input_Modifiers_None.png)

Okay, we've got a modifier, but it's not assigned to any key and it doesn't do anything. Let's take a look at what we can change.

First off, there's the "Assign Mod " button. This lets us bind a key to the modifier. It works exactly like binding a button in the Controls tab.

Then there's Mod Type , which is now set to "None". This lets you select different types of modifiers; we'll get into this shortly.

To the right of that is a checkbox marked "Toggle". If this is unchecked, the modifier will only activate as long as the button is held down. If it is checked, one press of the button will activate it and the next will deactivate it.

Below that is the Apply Changes button. If you change anything in the Adjust Modifier panel, you must click Apply Changes for the changes to take effect. Before selecting another modifier, or selecting another tab, or clicking Save, make sure that you've applied the changes! When you apply changes, the list of modifiers will update to let you know that the changes took effect.

Reset will revert all changes to the modifier since you've pressed the "Apply Changes" button. It has the same effect as deselecting the modifier from the list and selecting it again.

Here are the types of Modifiers and what they do:

Movement: lets you set a multiplier for analog stick movements, or invert axes
Macro: lets you press multiple N64 buttons and/or axes with one input, and also lets you create rapid-fire buttons
Configuration: lets you change N64 analog stick configurations. You can switch between Config 1 and Config 2 (from the Controls tab). The "Switch ?-Mode" under "Mouse" switches between Buffered and Absolute mouse modes (under Devices), and the "Switch ?-Mode" under "Keyboard" toggles Absolute Keyboard modes.

Let's try something. Select the new modifier that we created before. Assign the modifier to the "Shift" key, set the mod type to Configuration, and toggle the "Switch X-mode" and "Switch Y-mode" buttons. Now hit Apply Changes. If you've done it right, the modifier in the list should change to match, and it should look like this:

![](https://www.project64-legacy.com/data/uploads/user_guide/NRage_Legacy_Input_Modifiers_Config.png)

What we've done is created a modifier that when held down will change the mouse mode from Buffered to Absolute, and when released will change it back. I use this modifier (along with the R-trigger assigned to the same Shift key) in Perfect Dark, so that when I hold down the "aim" key I can use the mouse to target a point on the screen. It makes sniping a breeze.

Modifiers let you do things like bind a keyboard key AND a gamepad button to the same N64 button (bind one in Controls and create a Macro Modifier for the other). There are no limits on how many modifiers you can have bound to a single key or button, but you are limited to a maximum of 255 modifiers total per controller. There are a lot of things you can do with modifiers, and I'll leave it up to you to experiment!

## N-Rage Legacy Input Controller Paks Tab

![](https://www.project64-legacy.com/data/uploads/user_guide/NRage_Legacy_Input_Controller_Pak_1.png)

### Controller Paks Configuration

One of the coolest features on the original N64 was the addition of modules that plugged into a port on the bottom of each controller. N-Rage DirectInput natively supports Memory Paks, the Rumble Pak, and the Transfer Pak; it also should support any pak through a real N64 controller hooked up to your computer through an Adaptoid. You can select the type of controller pak you want the emulator to see as plugged in to your controller.

There is one setting common to all controller paks, and that is the "RawMode" checkbox. If this is checked, it means that the N-Rage plugin will handle all controller pak data. If it is not checked, it means that your N64 emulator is responsible for handling all controller pak data. Most people will want to leave this checked. It is also probably a very bad idea to toggle this while a game is running, so if you do want to change it, use a save state, stop emulation, and then change it.

If "RawMode" is unchecked, you won't be able to set anything here besides the pak type. If it's checked, you'll see some options for the pak type you've selected (if you've selected one).

None means that no pak will be plugged in. The N64 will see that there is no peripheral connected to the controller.

![](https://www.project64-legacy.com/data/uploads/user_guide/NRage_Legacy_Input_Controller_Pak_2.png)

#### Mem Pak

Mem Pak lets you choose a memory pak directory, choose a memory pak (by clicking on it in the list), create new memory paks in the selected directory, and delete memory paks. If you select a memory pak in the box on the left, the box on the right will show what save games are present on that pak, as well as how many blocks each one uses (out of a maximum 123 blocks) and the region of the game that saved it. In the example above, I've selected a memory pak with Japanese save games; as you can see, the names still show up properly. Format Memory Pak will completely erase the memory pak, so be careful. The other three buttons allow you to export and import "notes" in a64 format, and also delete them. A "note" is like a game save file on a memory pak; each memory pak can have at most 16 notes. Be aware that a few games have certain expectations about their save games being stored in a certain order or in a set. Messing around with individual notes shouldn't cause problems in most cases, but has the potential to crash games and at worst delete your save games; to be safe, make a backup of your memory pak file before you try to modify it.

![](https://www.project64-legacy.com/data/uploads/user_guide/NRage_Legacy_Input_Controller_Pak_3.png)

#### Rumble Pak

Rumble Pak lets you set options for force feedback, if you have a device that supports it. The drop-down list will show any detected force feedback devices compatible with DirectInput. As you can see from the picture, if you haven't selected a compatible device then only Visual Rumble can be toggled. After selecting a device, the relevant options will become available. Constant Force uses one fixed value for the rumble strength, while Ramp Force starts with a fixed value and quickly drops off. "Constant Force" is closer to the original N64 controller, but some people like the feel of "Ramp Force" better. Direct Rumble will only be enabled if you have an Adaptoid plugged in, and sends rumble commands directly to the Adaptoid driver; if you're using a real N64 controller, you should use this or set the pak type to Adaptoid. The "Visual Rumble" check box flashes the LEDs on your keyboard if possible when a rumble command is sent by the N64. Rumble Strength sets the relative strength of the controller rumble, and Test Rumble tries to send a rumble command to make sure your controller is set up properly. DirectInput force feedback can be a bit quirky, so if you have trouble please see the separate troubleshooting section

![](https://www.project64-legacy.com/data/uploads/user_guide/NRage_Legacy_Input_Controller_Pak_4.png)

#### Transfer Pak

Transfer Pak lets you choose Gameboy files for transfer pak emulation. The transfer pak is used to allow you to load character data or enable special features in certain N64 games. Select matching ROM (Gameboy cart) and RAM (save data) files. For some games, like Perfect Dark, you only need the ROM, but for games that read character data you will need both, because the N64 game reads from the ROM header to figure out what game pak you have plugged in. You will need to use a separate Gameboy emulator to play the Gameboy games (and they should create the RAM files when they first run.) Transfer pak emulation works quite well, but as with memory pak files you should always keep backups, just in case.

Adaptoid Pak will only appear if you have an Adaptoid plugged in when the configuration screen is opened. It lets you use your real N64 controller with real native paks. Why wouldn't you just use the Adaptoid plugin built into your emulator? Well, because with NRage you can use an Adaptoid on controller 1, a PC gamepad on controller 2, and a keyboard and mouse on controller 3.

## N-Rage Legacy Input Shortcuts Tab

![](https://www.project64-legacy.com/data/uploads/user_guide/NRage_Legacy_Input_Shortcuts.png)


### Shortcuts Configuration

To the right of the four controller tabs is a tab labelled "Shortcuts ". Shortcuts are generic buttons you can use for changing pak types on the fly, and for "locking" the mouse. The former are pretty self-explanatory; they change the pak type to the indicated type. For the buttons that "switch" between memory pak and another type of pak, pressing the button while a memory pak is plugged in will switch to that other pak; if any other pak is plugged in, the key will switch to the memory pak. Mouse locking is set whenever any control is assigned to the mouse; it ensures that when you're clicking madly in windowed mode you won't inadvertently click on any menus. However, to turn it off to select from the menus in your emulator you'll need to use it, defaulted to the TAB key. Finally, there's a check box labelled "Show messages". If it is on, a message box will overlay on top of the emulator window when a shortcut is used. It can cause graphical anomalies and crashes with some graphics plugins, so if this happens turn it off.

You can also save and load your shortcuts to files, as well as restore their defaults, just like controller configurations. 

## RSP (Reality Signal Processor) Plugins

![](https://www.project64-legacy.com/data/uploads/user_guide/config_settings02.png)  ![](https://www.project64-legacy.com/data/uploads/user_guide/plugins_small3.png)

Options > Settings:

There are two RSP plugins provided with Project64 1.6 Plus, which contains two cores.

![](https://www.project64-legacy.com/data/uploads/user_guide/Jabo_RSP_small.png)  ![](https://www.project64-legacy.com/data/uploads/user_guide/Icepir8sLegacyRSP_1.png)

### Reality Signal Processor plugin

![](https://www.project64-legacy.com/data/uploads/user_guide/config_rsp2.png)  ![](https://www.project64-legacy.com/data/uploads/user_guide/Jabo_RSP_small.png)

Options > Configure RSP Plugin

This page covers configuration of Jabo's Project64 1.6  Reality Signal Processor plugin.

1. [send Audio Lists to Audio Plugin](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#send-audio-lists-to-audio-plugin)
2. [send Display Lists to Display Plugin](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#send-display-lists-to-display-plugin)
3. [CPU core style](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#cpu-core-style-2)

Points:

* The Reality Signal Processor ("RSP") plugin processes most audio and some graphics (depends on game programming and also adjustable via configuration options).
* The RSP plugin interfaces with the core, and the audio and video plugins (a three stage system).

Open the RSP plugin configuration dialogue from the Options menu in the Project64 GUI. Each available configuration option is explained below.

### send Audio Lists to Audio Plugin

* default setting: disabled
* generally recommended setting: disabled

If disabled, the RSP will process Alists (provide low level emulated audio output). This generally provides good compatibility and quality.

If enabled, Alists are passed to the audio plugin (for high level emulation). This may provide better performance or extended capabilities, depending on your [choice of audio plugin](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#audio-sound-plugins).

Changes take effect instantly.

This setting is saved (globally, in the registry) between settings

### send Display Lists to Display Plugin

* default setting: enabled
* generally recommended setting: enabled

If enabled, Dlists will be passed to the video plugin (for high level emulation). This is almost always the preferred solution, for speed and quality with the default plugins.

If disabled, the RSP will process Dlists (provide low level emulated graphics output). This is not usually successful with the default plugins.

Changes take effect instantly.

This setting is NOT saved between sessions.

### CPU core style"

 * default setting: Recompiler
* generally recommended setting: Recompiler

If Recompiler selected, the RSP will use a separate (low level) recompiling core. This provides far superior performance. In theory the recompiler is slightly less compatible than the interpreter but it has been improved in v1.5 to the point where there are no known limitations, so you should never need to use the interpreter!

If Interpreter selected, the RSP will use a separate (low level) interpretive core. Performance is generally significantly lower. See above about compatibility.

Tip: It follows that any time you do use the RSP interpreter for any reason, you are probably also going to want to use HLE audio to avoid such a severe speed penalty.

Changes take effect instantly.

This setting is saved (globally, in the registry) between settings

## Icepir8's Legacy RSP plugin

![](https://www.project64-legacy.com/data/uploads/user_guide/config_rsp2.png)  ![](https://www.project64-legacy.com/data/uploads/user_guide/Icepir8sLegacyRSP_1.png)

Options > Configure RSP Plugin

This page covers configuration of Icepir8's Legacy RSP plugin. 

1. [Core](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#core)
2. [Use HLE Graphics](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#use-hle-graphics)
3. [Use HLE Audio](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#use-hle-audio)
4. [Enable Cycle Count](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#enable-cycle-count)

Points:

* The Reality Signal Processor ("RSP") plugin processes most audio and some graphics (depends on game programming and also adjustable via configuration options).
* The RSP plugin interfaces with the core, and the audio and video plugins (a three stage system).

Open the RSP plugin configuration dialogue from the Options menu in the Project64 1.6 Plus GUI. Each available configuration option is explained below.

### Core

* default setting: Interpreter
* generally recommended setting: Recompiler

If Recompiler selected, the RSP will use a separate (low level) recompiling core. This provides far superior performance. In theory the recompiler is slightly less compatible than the interpreter, so you should never need to use the interpreter!

If Interpreter selected, the RSP will use a separate (low level) interpretive core. Performance is generally significantly lower. See above about compatibility.

Tip: It follows that any time you do use the RSP interpreter for any reason, you are probably also going to want to use HLE audio to avoid such a severe speed penalty.

### Use HLE Graphics

* default setting: disabled
* generally recommended setting: enabled if using Jabo D3D video plugins or more for getting speed from icepir8 LLE

If enabled, Dlists will be passed to the video plugin (for high level emulation). This is almost always the preferred solution, for speed and quality with the default plugins. This is also to be enabled if using Jabo D3D video plugins, as they are not LLE and will not work correctly without it.

If disabled, the RSP will process Dlists (provide low level emulated graphics output). This is not usually successful with the default plugins.

Changes take effect instantly.

### Use HLE Audio

* default setting: disabled
* generally recommended setting: disabled

If disabled, the RSP will process Alists (provide low level emulated audio output). This generally provides good compatibility and quality.

If enabled, Alists are passed to the audio plugin (for high level emulation). This may provide better performance or extended capabilities, depending on your [choice of audio plugin](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#audio-sound-plugins)

### Enable Cycle Count

* default setting: disabled
* generally recommended setting: disabled

This setting enables using cycle counting in the RSP so that the core CPU and the RSP execute code concurrently.
Project 64 Legacy has supporting code to utilize this feature (other emulators may not).

When this is checked the RSP will execute the number of opcodes that the core wants executed and then returns control back to the CPU core.
Then the CPU core will execute its code for a number of cycles and call the RSP to run more cycles.
This is repeated until RSP code has completed its task. This gives a more accurate emulation of the N64 hardware.

When unchecked (default) , the RSP executes microcode that will run until the task has completed. This is the default mode of most emulators. 

Changes take effect instantly.

This setting is saved globally, in the /Config/Icepir8sRSP.dat


# Using Project64 1.6 Plus

This section will take you through using Project64 1.6 Plus.

![](https://www.project64-legacy.com/data/uploads/user_guide/Plus_1_small.png)

## Main window

Should be straightforward enough - starting from the top:

Title bar, showing the internal name of the loaded ROM, followed by the app title and version number. A minimize button and maximize button (only available in the ROM Browser) and exit button.

File menu - deals with all ROM loading tasks, Start/End emulation and language selection.

System menu - only available while emulator is running, everything you will need while running games.

Options menu - all configuration is done from here, including access to main settings dialog and plugin selection.

Help menu - access to documentation and About information.

At lower left, the status bar, provides feedback on the current state of the emulator, and is also used for the CPU load statistics if enabled.

At the bottom right, the FPS counter.. note that this displays current VI/s or you can think of it as "Fields Per Second" of the CPU core, not Frames Per Second from the graphics plugin.

## Using the ROM Browser

1. [Status and color coding](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#status-and-colour-coding)
2. [Notes fields](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#notes-fields)
3. [Navigation, Sorting, Configuration](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#navigation-sorting-configuration)
4. [Shortcut keys](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#shortcut-keys) 

Points:

* Games that are not in the RDB (Rom Database), will be displayed as it's "File Name" And a Status of "Unknown" in the ROM Browser. It is up to the user to add the game settings for these New (ROM Hacks) or Prototypes, by checking the retail versions in the Browser and adding them to the new ROM. Remember if it is a ROM Hack it will need to have a RDRAM memory size of 8MB. You can also just leave the settings as default as it will probably play the game straight off but may a few tweaks for optimum performance.
* ROMs are identified in the Browser by a pair of CRCs in their header and a country code, which references a pair of CRCs and a country code in the RDB. This means that bad ROMs, ROM Hacks with codes that match good ROMS will be identified as their good counterparts! See point 1.
    Status categories, colors and notes come from the RDB file. This is supplied with Project64 but you may edit or change it (advanced users only).
* Any ROM with status "Unknown" Means 1. It is not in the RDB and you need to add it or 2. It has not been tested and verified as working.
* The Browser uses a cache (it creates a file in the Project64 1.6 Plus Config folder) to speed loading between sessions. Don't forget to refresh if the ROM folder contents have changed! Project64 does not do this for you.

## Status and color coding

You are probably familiar with the terms "Playable" and "Not playable" from other emulators. Although these words are easy for beginners, they have limitations which the authors of Project64 wanted to avoid (such as being open to a very large degree of personal opinion). Project64 uses the term "Status". "Status" is a category (the categories are explained below) giving a summary judgement about the compatibility of particular game with Project64 as a whole. Normally this is accompanied with notes if needed in the core notes and plugin notes field. Status is a field in the RDB which the RDB author defines based on his and other peoples' experience of the compatibility of each game (this is where some human error inevitably comes in). Project64 uses the Status field to define a color for each row in the ROM Browser. By default (with the RDB supplied) you will come across some or all of the following colors (depending, of course, on which games you actually have!):

## Compatible (green)

The game is, to the best of our knowledge, fully playable, with no issues severe enough to seriously effect gameplay. Some judgement exercised here; being green does not equal "flawless", only the original console will guarantee that. Note that system requirements are variable within this category - minimum spec may not be enough to run all "Compatible" games. There is also the possibility of mistakes, because not all games can have been fully tested. However, a lot of these games have been completed in Project64, you should be reasonably confident that you can do the same.

## Issues (core)/Issues (plugin), Prototype, iQue-No-Save, Hack, Aleck64, Issues (64DD)" (muddy yellow)
These games can be played, but they have moderate to severe issues that may effect your enjoyment of the game. If a game is marked "Issues (plugin)" then switching to another more suitable plugin could resolve the issue. If a game is marked "Issue (core)" then you can't do anything about the problem short of rewriting parts of the core (out of the question for most people!) or looking for a newer/different version or a different emulator altogether. "Issues (mixed)", as you might guess, means that the game shows both core and plugin issues.

## Needs video plugin (turquoise)
These games are (we believe) supported on the core of the emulator, but are known to have serious enough problems with the default plugins that they cannot be considered playable (although often it's just the menu portion of the game that's missing, and if you can get past this you might be OK). Because of this, and the obvious problems in testing a game we cannot see properly, you should consider core status on these games as being somewhat uncertain also. You need to find a suitable 3rd party video plugin to be able to play this game - one may or may not exist. Check your favorite emulation news sites.

## Needs audio plugin (turquoise)
As for "Needs video plugin"(see above) but the issue is with the audio plugin rather than the video plugin. This situation is very rare.

## Use (a certain named) plugin (purple)
As for "Use (a certain named)  plugin"(see above) lets the user know that the plugin named here will give the best results for the particular game.

## Needs audio plugin (turquoise)
As for "Needs video plugin"(see above) but the issue is with the audio plugin rather than the video plugin. This situation is very rare.

## Shared CRC (Dusty Blue)
This is a game (ROM) sharing the same CRC (cyclic redundancy check) as another ROM. This mainly happens with ROM Hacks and some Versions of Retail Games. You cannot add this into the RDB as it will change every game to that current name in the ROM Browser.

## Unsupported (dark red)
These games are known to not work on the core of the emulator. No amount of plugin switching or settings fiddling will help you here, further (probably highly difficult!) development of the core would be required to get these games working.

## Broken (core)/Broken (plugin) (brown)
You are advised to use an older version of either the Project64 application or a Project64 plugin to play this game. See Notes for details. Important! See which field the recommended is in. For example, if it says "use older version" in the Notes (default plugins) field, you only have to use an older plugin, NOT an older version of the Project64 application! Remember you can mix and match plugins and executables. Similarly, if it says "use older version" in the Notes (core) field, you should only have to use an older version of the Project64 application - you can continue to use the newer plugins! This way you are not missing out on all the other benefits of the newer versions.

## Region issue (blue)
This is to let you know that although this ROM doesn't work properly, there is another version of it (i.e. the same game) that does work. Read the note to learn which area of the emulator has the problem and which version of the ROM you should use instead.

## Interpreter only (medium green)
This is to let you know that although this ROM works, it only runs on Interpreter core.

## Uncertain (black)
It could not be determined before release exactly what the status of this game was... you'll have to try it and see for yourself how well it works... check for an updated RDB.

## Unknown (grey)
This ROM has not been found in the RDB, OR there is no status defined in the RDB by the RDB author. A ROM is marked Unknown probably because it is not a known good GoodN64 ROM, and hence hasn't been included. There is also a chance that the reason you are seeing Unknown status is that you have a New Prototype or Hack etc. that the RDB at the time was not aware of. If the ROM is still marked Unknown, you are advised to check it is a good rom or add it yourself.

## Notes fields

Notes (sometimes called "Comments" in other emulators ) are split into two fields in Project64 to reflect the fact that the core and the plugins are separate and have separate compatibility. (Each game's [status](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#rom-status) is derived from both the core and the default plugin compatibility considered together).

When reading both Notes fields it will help you to keep this in mind:

* most text is explaining known issues, such as a graphics glitch, that you cannot prevent.
* most instructions to the user start "use..." - pay attention!
* if the notes are particularly complex i preferred to just refer you to the GameFAQ, where i have more space to explain things properly. The GameFAQ is accessible from the Help menu.

Some abbreviation was necessary to keep the notes within the space:

*the colon ":" is used to give an explanation, it stands for "for" e.g. "Framebuffer:flare" is shorthand for "enable Framebuffer for flare".
*the semicolon ";" is used as "therefore" or "so" e.g. "doesn't start; use PAL version" means "the game does not start, so you are advised to use the PAL version (which does)".

some common abbreviations:

* "res." = resolution
* "v." or "ver" = version
* (E), (U) etc. are standard GoodN64 country codes.
* "NTSC" means US, Jap etc.
* "PAL" means Europe, Australia etc.
* ? = RDB author was not sure about something!

## Navigation, Sorting, Configuration

You can sort by any column by clicking in the header of that column - click once to sort descending, subsequent clicks reverse the direction of sort.

The browser is highly [configurable](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#configuration-rom-selection).

In addition to using the mouse to move around the Browser (scroll bars, mouse wheel and buttons), you may find the [shortcut keys](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#keyboard-shortcuts) speed up your navigation.

## Shortcut keys

Notes:

1. Remember you can also navigate the menus with the ALT+(key) indicators, e.g. by default ALT+F opens the file menu, then pressing S would
2. Start Emulation (these keys are set up by the language file so they depend on the file and your current language selection).
3. Note that CTRL+ key combinations open dialogues while F(function) keys have instant effects. F-key shortcuts are available while fullscreen but CTRL+keys are not.
4. You cannot change the shortcut keys in Project64 (but if you have a gamepad with lots of buttons and good software you could map to those).

### Available in browser and during emulation

* Open ROM dialog | CTRL+O
* Settings dialog | CTRL+T
* Quit application | ALT+F4
* Start emulation | F11
* End emulation | F12

### Available during emulation

* Switch fullscreen/windowed | Esc (Escape) / ALT+ENTER
* Reboot ROM | F1
* Pause/resume emulation | F2
* Generate screen shot | F3*
* Enable/disable speed limiter | F4*
* State quick save | F5
* State save dialog | CTRL+S
* State quick load | F7
* State load dialog | CTRL+L
* Select quick state save slot | 0-9
* Always on top toggle | CTRL+A
* Cheat dialog | CTRL+C
* Edit cheats | right mouse button*
* GameShark button | F9

### Available in ROM Browser

* Refresh | F5
* Jump to top | Home
* Jump to bottom | End
* Up one page | Page Up
* Down one page | Page Down
* Up one line | Up arrow
* Down one line | Down arrow
* Jump to ROM starting with... | 0-9 A-Z
* Start selected game | Enter
* Open menu | right mouse button

'*' is only available in Advanced mode

## Start / Stop / Reset Games

This section will take you through starting, stopping, changing & resetting games in Project64 1.6 pLUS

### Starting Games

There are several ways to start a game in Project64 1.6 Plus:

1. [The ROM Browser](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#the-rom-browser)
2. [File > Open ROM](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#file--open-rom)
3. [Recent ROM menu](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#recent-rom-menu)
4. [ROM Shell integration](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#rom-shell-integration)

### The ROM Browser

This is the generally recommended method of starting games, for many reasons, [read about the ROM Browser here](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#using-the-rom-browser).

### File > Open ROM

It is possible to use a standard Windows file open dialogue to start games. Go File > Open ROM, browse to your ROM file and double click the file - with the default settings the game will load and emulation will start automatically. If you are using this method, you won't have the feedback provided by the Browser, so you should be sure that you are opening a supported game and be aware of possible issues etc.

### Recent ROM menu

Most users will have a small number of games that they play regularly. To make it easy for you to access these games without wading through all your games, Project64 1.6 Plus saves a list of the most recently opened ROMs in the File menu, under "Recent ROMs". Every time a game is started, (unless it's already the most recent) it's added to the top of the list, and the others are all pushed down one place, so the most recent game will always be at the top, the second most recent second in the list, and so on.

By default the list shows 10 most recently started games, but this is [adjustable](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#configuration-rom-selection)

### ROM Shell integration

If you have [associated your ROM files with Project64 1.6 Plus](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#configuration-shell-integration) you can start a game simply by double clicking the ROM file you want to start in Windows Explorer. Project64 will start and load the appropriate ROM automatically, bypassing the Project64 1.6 Plus ROM Browser.
Stopping & changing games

If you are finished playing and want to leave Project64 you can simply close the emulator like any normal Windows application (use the X, or File > Exit [shortcut](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#shortcut-keys). There is no need to End Emulation etc. before you quit. If you are going to be away for a short period of time you could leave the emulator paused (be [default](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#configuration-options) losing window focus or minimising the window will automatically pause for you).

Project64 does not prompt you to save and does not save automatically on exit, so do not forget to make a [state save](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#state-save) if you want to be able to pick up exactly where you left off. You'll probably want to make a named save, so go System > Save As [shortcut](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#shortcut-keys) to open the dialogue and type in a path and name you'll remember.

If you want to play a different game, you can go back to the ROM browser to make your selection by choosing File > End Emulation, or you can go ahead and load it directly from File > Open or the Recent ROM menu, even while the old game is running. Project64 will automatically End Emulation of the old game and load and start the new one (without any prompts, be careful!).
Resetting games

In case you are not familiar with the N64 console, it has a reset button. Pressing this is equivalent to turning the power off and back on - it's just smoother and quicker. Of course there is no direct power button equivalent on Project64, but the reset is emulated - go System > Reset ROM.
Keyboard shortcut: F1

Some points to note about reset

1. There is no prompt to reset, so be careful, it happens instantly. Make sure you save your game if you want to, there is no way to go back (undo).
2. On reset, Project64 checks all core settings, so if you have made any changes to the RDB or general options they will take effect now.
3. After resetting, PJ64 has no memory of any state loads before the reset. In other words, the RDRAM (the game's memory space) is totally wiped clean. This is significant if you are using hacks/cheat codes or have core errors - do a native save, reset the ROM, and load through the game menus. This is a smart dodge that can save you when your states go bad or a combination of cheat codes ruins your game.

## Saving & loading game progress

This section will take you through saving & loading game progress in Project64 1.6 Plus

* [native saves](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#native-saves)
* [state saves](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#state-saves)
* [importing and exporting](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#importing-and-exporting-saves)

Points

1. It is highly recommended that you make regular native saves. Although state saves usually work OK, this is not guaranteed due to many things that can go wrong in the core and memory of the emulator. Native saves are more reliable (and smaller!) than state saves. By using both methods (rather than just state saves) you have a backup if anything goes wrong.
2. For state saving to work the ROMs must be identical - that is, the ROM that the game was saved from must match exactly the one that the state is loaded into. You may be able to share native saves between different versions of a game, but you cannot ever do this with state saves. Project64 tags state files with ROM header information and will check for and prompt you on violation of this rule.
3. Native save files must not be Read Only, games need to be able to read/write at any time. for example if you back up your save files to a CDR, when you copy them back to your hard drive they may still be marked read-only - you must change the attributes with Windows Explorer. Project64 does not do this automatically, in case you don't want your file to be updated for any reason.

### Native Saves

To understand the game data saving and loading of Project64, you must also understand the N64's own saving and loading systems (if you aren't already familiar with them), because Project64 emulates all those systems.

There are four types of save system used on the N64...

* EEPROM (a cartridge save type), which comes in two sizes:
  * 4Kbit EEPROM
  * 16Kbit EEPROM
* SRAM (a cartridge save type)
* FlashRAM (a cartridge save type)
* MemPak (an optional hardware accessory for the N64, plugs into controller*)

which we will call the "native" N64 save systems (to differentiate them state saving, which is something entirely different, see below).

The cartridge save types use either non-volatile memory (EEPROM, FlashRAM) or a battery (SRAM) to keep a small amount of writeable memory intact inside the actual game cartridge, when the power to the console is off. Although it is on the same PCB, this save memory is physically separate from the game ROM chips - Project64 does not write to the ROM file or anything like that. You don't have to worry about the difference between EEPROM, SRAM and FlashRAM, because all three are handled the same from your point of view. You should be aware that MemPaks, unlike that other save types, can be handled by input plugins, which is logical if you consider the original system again.

1. Whenever an N64 game would save to or load from its game cartridge, Project64 automatically updates a file called {internal ROM name}.{type} on your hard drive (you can [configure folders](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#configuration-directories) to choose the location). If this file does not exist, it is created as soon as the ROM is first booted, and is the only file Project64 will use for this game.
2. Whenever the N64 game would save to a Controller Pack (MemPak), either Project64 creates a file on your hard drive, or the input plugin manages the saving process, depending on the capabilities and configuration of the input plugin (see [plugin selection](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#selecting-plugins).

The resulting save files will be compatible with both other N64 emulators and a real N64 system (if you possess the means to insert and extract them (see importing and exporting).

Memory pak is required by some games to save, is an optional extra in some games, is not used at all in some games. Any particular game can use any one cartridge save type, and/or the Controller Pak. This is normally handled transparently by the emulator.

for example, you are playing the game Mario64. Mario 64 uses the EEPROM save type, and your ROM has the internal name "SUPER MARIO 64". Therefore the save file automatically created and managed by Project64 will be called "SUPER MARIO 64.eep" in your [configured folder](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#configuration-directories).

### State Saves

In addition to emulating the native save types, Project64 is also capable of saving the entire state of itself - everything that it needs to know to recreate an exact point in time during the emulation of a particular game.

can be broken down into two types:

* slot saves ("Quick Save")
* named saves ("Save As..."

A game saved and loaded in this way does not "know" that it has been saved and loaded - it is as if the interruption never happened. This is clearly something quite different to what you can do a real N64. This is called "state saving", the resulting file is a "state save" or "saved state", and will be relatively large compared to a native save file.

State save files will not be compatible with other N64 emulators unless they explicitly support the Project64 state save file format (at the time of writing, several do). It is worth noting that a state save file will also save any errors that may have occurred and be present in the memory of the emulator, and for this reason, state saves are generally less reliable than native saves, especially over a long period of time playing.

To provide you with more flexibility in state saving, a number of "slots" are provided. A "slot" is simply a number, which is associated with a particular keyboard key so that you can select the file with a single button press. The advantage of slots is that you save switch between quickly, the disadvantage is that you might have trouble remembering what you put in each slot! Every region and version of a game, has its own independent set of 20 slots, so don't worry about one game overwriting another.

* Default Slot0  "Game Name.pj0.zip" with a shortcut of 0

* Slot1  "Game Name.pj1.zip" with a shortcut of 1, all the way to,

* Slot 9 Game Name.pj9.zip, with a shortcut of 9. 

Then the cycle begins over but with Shift+number for:

* Slot 10 Game Name.pj10.zip, with a shortcut of Shift+0, all the way to,

* Slot 19 Game Name.pj19.zip, with a shortcut of Shift+9

Save As... just means you can choose a filename and location for your state save file. This is good when you finish a session and want to make a note of where you were in the game.

It is normal for the system to pause for a short while while generating, compressing and writing the save file. The quicker your system, the shorter the pause.

### Importing and Exporting saves

* to and from other emulators
* to and from a real N64 system

Project64 is compatible with the N64 saves (not necessarily state saves) from other N64 emulators and a real N64 system, but you may need to byteswapp the files (use e.g. [Azimer's saveswapper utility](http://www.apollo64.com/files/saveswap.zip)) and you will definitely need to rename the files to what Project64 expects (see your existing save folder for the correct file name - if you are not sure what the filename should be, save in the game anywhere a file will be created and you can use that name). The format is also explained under "native saves" above.

## Taking Screenshots

This section will take you through taking screenshots in Project64 1.6 Plus

There are two ways to capture screenshots from Project64:

1. The standard Windows Printscreen function (PRTSCRN or ALT+PRTSCRN, these are keys on your keyboard!)
2. The internal Project64 screenshot function (System > Screen Capture, shortcut F3)

What's the difference?

* The Windows function copies the whole desktop (PRTSCRN) or the current window (ALT+PRTSCRN) to the clipboard, you must then paste the data into a suitable application such as Paint or Photoshop. The "clipboard" as it's known can only (usually) hold one shot at a time, so if you take another you overwrite the first. If you take shots while windowed, ALT+PRTSCRN will include the Project64 GUI.
* The Project64 D3D6 F3 function writes sequentially numbered Bitmap Image files (snap0000.bmp, snap0001.bmp ... snap9999.bmp) and D3D8 F3 function writes sequentially numbered JPEG Image files (ROM File Name snap0000.jpg, ROM file name snap0001.jpg ... ROM file name snapsnap9999.jpg) into the [current Screenshots folder](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#configuration-directories). If you take shots while windowed, it will not include the Project64 GUI. You can press the button as many times as you like (given enough storage space, up to 10,000 captures!)

Points:

1. There is no included way to capture a video clip or animation sequence from Project64. You could try an external capture utility such as is provided by Microsoft.
2. Bitmap and JPEG Image files written from the internal function will have the same color depth as Project64 is currently running in.
3. All screenshots from Project64 or the video plugin(s) published should credit Project64 and contain a link to the [Project64 1.6 Plus GitHub page](https://github.com/pj64team/Project64-1.6-Plus)

## Multiple instances

This section will take you through multiple instances of Project64 1.6 Plus


You can have more than one copy of Project64 open and running at the same time!

The ability to have multiple instances can be a good thing, if you want to compare two windows side by side for example, or a bad thing, if you don't understand that there can be complications, or do it accidently! (i.e. if you start another instance without noticing you already have one running).

Points:

1. Only one instance can have access to a particular save file at a time. So if you try to open the same game twice, you can expect the second instance to be denied access to the save data.
2. Plugins could act in unexpected ways, depending on how they are written, for example, an audio plugin may only give sound from the first instance, or an input plugin may only send keypresses to the instance that has focus. The default plugins should work with all instances.
3. Following on from the point above, this could also be complicated by your DirectX and hardware and driver capabilities, for example, the number of 3D rendering surfaces your graphics card can manage, or the number of audio streams your sound card can handle. These may or may not be issues on your system.
4. Because the application uses a centralized database, you cannot keep configurations separate for multiple instances of the same version of Project64. (This was partly an intended effect).
5. Clearly, running more than one instance of Project64 increases the system requirements dramatically. Don't expect any instance to run as well as it would on its own, unless you pause the others (if you only have one instance actually running at a time, and have sufficient memory, you shouldn't notice performance problems).

## Using Cheats

![](https://www.project64-legacy.com/data/uploads/user_guide/cheat_1_small.png) ![](https://www.project64-legacy.com/data/uploads/user_guide/cheat_2_small.png)

On the Rom Browser you can right click on the game you want to play and select edit cheats. This will then open the cheat menu ready to enable or disable cheats before you even start the game!

![](https://www.project64-legacy.com/data/uploads/user_guide/cheat_3_small.png) ![](https://www.project64-legacy.com/data/uploads/user_guide/cheat_4_small.png)

You can also load the game you want to play and then press Ctrl C or go to System > Cheats to open the cheat menu!

![](https://www.project64-legacy.com/data/uploads/user_guide/cheat_5_small.png) ![](https://www.project64-legacy.com/data/uploads/user_guide/cheat_6_small.png) ![](https://www.project64-legacy.com/data/uploads/user_guide/cheat_7_small.png)


Cheats with (=> ?) at the end of them, they are called Options and they allow you to select a pre determined selection.
Just double click on that cheat (anywhere on the name) and it will open another pop-up window. Make your selection and then click OK.
Now click on the checkbox left of that cheat to enable it.

![](https://www.project64-legacy.com/data/uploads/user_guide/cheat_8_small.png) ![](https://www.project64-legacy.com/data/uploads/user_guide/cheat_9_small.png)

Cheats with a + at the left hand side of the name is a Tree or Grouping of many cheats under the same section. Click on the + and it will open that section to then select whatever you would like to. Just do what you did before and click on the check box to enable your selection.

 ![](https://www.project64-legacy.com/data/uploads/user_guide/cheat_10_small.png)  ![](https://www.project64-legacy.com/data/uploads/user_guide/cheat_11_small.png)


For cheats with just a check box, simply click on the cheat you would like to enable and then when you are done, click on the top right hand side X to close the menu.

If you wanted to disable all cheats for a game, just open the cheat menu and click on the Unmark all button and then close the menu.

## Troubleshooting stability problems

Stability problems can be broadly broken down into four categories, reflecting the complex nature of an emulator:

1. [System failures](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#system-failures)
2. [Application failures](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#application-failures)
3. [Game failures](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#game-failures)
4. [Troubleshooting speed problems](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#troubleshooting-speed-problems)

### System failures

This type of problem refers to a complete lock up of your PC or an operating system STOP error (BSOD), usually requiring a hard reset of the system.

There are no known bugs in Project64 (we cannot vouch for 3rd party plugins, of course) that would cause a system crash/lockup/other form of operating system failure. If you experience such a problem while using Project64, it is very likely that you have a hardware or driver or directx or operating system problem. Run diagnostic software and check that your system is stable in other Direct3D applications, games, benchmark utilities etc. Find some torture-testing utilities. Consult hardware documentation if you need further help. You could try changing plugins, and use dummy plugins to see if you can narrow down to one area thats causing the problem (doesn't mean its necessarily a fault in that area of the emulator, but that area of the complete system).

* Check that other applications are not leaving your system (particularly video and DirectX) in an unusable state, by starting the OS with no other applications.
* Check that the problem is not bad drivers, for example we have seen STOP errors being caused by drivers froma specific hardware company - use Project64 on any other company's hardware and in the same situation it works fine. Contact the appropriate organisation for technical support.

#### Why has the app been flagged as Malware/Virus and blocked by Windows Defender, SmartScreen, or Antivirus?

* One of the reasons for this false alarm is that the application adds entries to the registry. Windows doesn't “like” this.
* Another reasons for this false alarm is that Project64 1.6 Plus has an embeeded manifest for ulimate UI look and experience on you system.

This is also a common issue that persists every time a new app is released that Microsoft is unaware of. You can however submit the executable to Microsoft. Usually, it takes up to 72 hours for Microsoft to remove the detection. It helps if more users [submit the app for malware analysis](https://www.microsoft.com/en-us/wdsi/filesubmission)

Meanwhile, as a workaround, you can [add an exclusion to Windows Security](https://support.microsoft.com/en-us/windows/add-an-exclusion-to-windows-security-811816c0-4dfd-af4a-47e4-c301afe13b26)

### Application failures

This type of problem refers to an actual crash or hang in the Project64 application, resulting in a generic Windows error messsage "this program has peformed an illegal operation" or "this program is not responding" etc. The exact type of message depends on your version of Windows, but the point is that you are seeing a Windows error message not a Project64 error message - in other words, Project64 has failed to handle an error, which could indicate a bug in Project64 or a system failure:

* Are you running a supported game with the correct ROM settings? A small number of games can cause Project64 to fail under some conditions.
* Is your hardware OK? Memory problems, overclocking etc. can cause applications to fail.

### Game failures

This type of error refers to an error in the Project64 application or plugin(s) that is handled succesfuly by the application or plugin error handlers. a good example of this is the "UnHandled OpCode" error (OK, the OpCode itself is unhandled, but the situation is handled - you can end emulation, reboot the game, or play another game, without Project64 crashing). Another example is a graphics Access Violation. This type of error neary always indicates a bug or a configuration error in the emulator.

* Are you running a supported game with the correct ROM settings? Almost any game will crash without the correct configuration.
* Anything you can do to improve core security ([ROM Settings](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#configuration-rom-settings) may prevent the problem

### Troubleshooting speed problems

The first thing to understand is what speed to expect from Project64 - as a rough guide, the following specifications should be just fast enough for each game at full speed with the default configuration:

* Mario64 - P2-450Mhz ?
* Zelda - Athlon 800Mhz ?
* Perfect Dark - Athlon 1.2Ghz ?

Points:

1. Not all the suggestions below will improve performance for you. Some will only reduce quality, stability etc. You have to try them and see the effects for yourself.
2. Some of these suggestions have the potential to do damage to your hardware or software or data or all three. Any such damage that results from your following the suggestions listed on this page is entirely your own responsiblity - take care and don't do anything you are no confident you understand - seek advice from hardware internet sites etc. if you need to.
3. As a general rule, FPS in Project64 depends on your CPU, not your graphics card, because most users are CPU limited, not graphics card limited, but the graphics card can become the limiting factor at high resolutions with high levels of FSAA, or if you have a below minimum spec graphics card.
4. The generally most significant factors are listed first, descending to the least significant (i.e. the most to the least likely to help, in my opinion and experience).

Check problem is not being caused by one of your plugins - plugins can stall the emulator by design or due to bugs in their coding.

#### Hardware level

* increase CPU clock rate or upgrade CPU
* increase font side bus/RAM clock rate
* add RAM if you are short*
* choose a CPU with SSE (& MMX!) capability
* adjust RAM timings, cache timings etc.*
* increase graphics card clock rates*
* use PCI rather than ISA sound card
* disable any unneeded ports/hardware
* avoid IRQ sharing*
* use USB rather than Gameport input devices

#### Driver level

* update drivers, video card drivers, chipset drivers, sound drivers*
* use 16 bit colour desktop rather than 24/32*
* use lower level of anti-aliasing, or none at all*
* disable Vsync
* disable multi-display if your system supports it*
* use 16 bit z buffer (rather than 24/32)*
* use texture compression*
* lower or raise monitor refresh rate*

#### Operating System level

* shut down all non essential (background) processes
* disable findfast/file indexing/system restore/task scheduler etc.
* adjust process priorities
* use Win2K/XP series OS if you have enough RAM (192MB+)
* update DirectX version
* just rebooting Windows can help free resources
* clean reinstall Windows in extreme problem cases
* compact memory
* fix pagefile size
* move pagefile to fastest drive*
* defragment hard drive
* lower debug levels on DirectX
* don't use debug (usually beta) builds of drivers or DirectX

#### Application level

* don't run [multiple instances](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#multiple-instances) of Project64
* fullscreen modes may be considerably faster than windowed modes*

#### Emulator core

* use [Recompiler](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#cpu-core-style-1) instead of Interpreter**
* disable Limit FPS - System > Limit FPS (This will uncap the speed to that specific region)
* enable[ Register Caching](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#register-caching)**
* enable[ Advanced Block Linking](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#advanced-block-linking-1)**
* enable[ Larger Compiler Buffer](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#larger-compiler-buffer)**
* use less secure[ method to handle self-modifying code](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#self-modifying-code-method-1)**
* don't enable the[ expansion pack 8MB Memory](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#memory-size) if it's not needed**
* [ state saving and loading](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#saving--loading-game-progress) sometimes helps the recompiler**
* disable[ TLB](https://github.com/pj64team/Project64-1.6-Plus/wiki/Project64-1.6-Plus-User-Guide#use-tlb) (but only if not needed!)**

#### Plugins

* use the RSP recompiler core rather than interpreter core
* don't use any form of Framebuffer emulation
* don't enable Audio Sync on either audio plugin
* use a lower resolution
* use 16 bit color modes rather than 24/32
* if you want true color, use 32 bit rather than 24*

* '*' effectiveness depends on system (hardware)
* '**' effectiveness depends on game