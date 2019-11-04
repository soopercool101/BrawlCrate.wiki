# BrawlCrate NEXT Feature Parity Checklist

Items denoted with † were already included in BrawlBox source (including due to my own merge requests), so were not needed to be reintroduced

Items with ~~strikethroughs~~ are not being included for one reason or another. These will be explained on the same line.

For bugfixes, a checkmark indicates that the indicated bug is definitively not in NEXT, not necessarily that the specific fix has been ported.

### BrawlCrate v0.26 Hotfix 2 - (7/8/2019)
- [X] Fix issue in which Shaders could be initialized with null names
- [ ] Fix crashes caused by VIS0 syncing
- [X] Fix crashes when moving vertices
- [X] Fix issue where an exported DAE could not be reimported
- [X] Fix bug in which vertex edits could not be saved
- [X] Fix bug in which Final Smash flags for Fighter Configs switched the None/Single flag
- [X] Fix bug in which generating metal materials for a model that doesn't currently have them would result in the metal texture being set to "`<null>`"
- [X] Fix bug in which exporting a model with "`<null>`" textures would crash the program
 
### BrawlCrate v0.26 Hotfix 1 - (5/16/2019)
- [X] Fix issue where shaders could not be properly selected
- [X] Property grid no longer expands all items by default
 
### BrawlCrate v0.26 - (5/16/2019)
- [X] Metal material generation should completely match Brawl
- [X] Metal Texture is now saved as a property and is used when generating metals (including using AutoMetal)
- [X] RTSC Entries now show slot # in their name
- [X] Shaders now parse with a space in their name
- [ ] ~~COLLADA dae files now serialize as v1.4.1 rather than v1.5.0~~ (Broken)
- [X] ".masq" is now a valid filetype
- [X] Property Grid now expands all submenus by default†
- [X] Property Grid now saves position when switching between two objects of the same type
- [X] Fix texture rendering to match Brawl when previewing PAT0 animations
- [ ] Fix crash bugs on model import
- [X] Add various additional shortcut keys
- [ ] Improve organization and fix typos on Model Previewer
- [ ] ~~MDL0 Mirroring functions now properly update the preview~~
- [ ] Improve text updating for entry names

### BrawlCrate v0.25c - (5/3/2019)
- [X] Spawns and Respawns now render the spawn number on top of them
- [X] Rich presence now shows the BrawlCrate program title on the tooltip
- [X] Add auto-name materials option for MDL0
- [X] Add sort materials option for MDL0
- [ ] Add more detailed information to the about form
- [X] Add setting to change the max number of recent files to track
- [X] Canary now uses AppVeyor deployment
- [ ] ~~Outdated unedited fighter lists now automatically rebuild~~ (Unnecessary, they should be updated by now)
- [X] PAT0 now properly shows SharedTEX0s in the preview
- [X] Fix crash when importing Indexed8 pngs which do not have valid palettes
- [ ] Fix crashes when previewing a MDL0 Object that has been recently edited
- [ ] Fix bug where importing a DAE could instantiate bones with NaN transform values
- [X] Fix bug where recent files list only populated when opening from File -> Open rather than opening a file directly
 
### BrawlCrate v0.25b Hotfix 1 - (4/18/2019)
- [X] Fix issue where buffers between a module's last data section and imports section wouldn't be respected
- [X] End buffers for modules can no longer be set to negative numbers
 
### BrawlCrate v0.25b - (4/17/2019)
- [X] Integrate Color Smash 3.0's variable palette count system
- [ ] ~~Fix tab behavior for two-string input dialog box~~
 
### BrawlCrate v0.25 Hotfix 1 - (4/15/2019)
- [X] Fix bug in which directly opening a file would cause crashes
 
### BrawlCrate v0.25 - (4/15/2019)
- [X] Improve parsing and editing of ItmGeneration tables
  - [X] ItmFreq nodes now use a new icon
  - [X] Swap action and subaction (were parsed as the opposite of what they are)
- [X] Add metal material previewing (press "M" in the model viewer)
- [X] Add support for editing of Masquerade structures
- [X] Can now open linked costume files directly from CSSC files
- [X] Can now associate the program with generic dat and bin files
- [X] Add birthday easter eggs (try using the program on April 8th!)
- [X] Improve CSSC implementation
- [X] Update collision material names
- [X] ComboBoxes in the collision editors now properly stretch
- [X] Various Canary improvements
- [X] Fix various issues with the fighter list (it's recommended to delete yours to allow the program to initialize a new one)
- [X] Fix bug in which opening a recent file that no longer exists would softlock the program
- [ ] Fix bug in which exporting a model without a valid skeleton as a dae would crash the program
- [ ] Fix Force Delete option for MDL0 Objects doing a regular delete call instead
- [X] Fix various issues surrounding Discord Rich Presence
 
### BrawlCrate v0.24 Hotfix 1 - (3/21/2019)
- [X] Fixes bug in which installation paths with spaces would always fail Color Smashing
 
### BrawlCrate v0.24 - (3/21/2019)
- [X] ArcEntry Groups are now reflected in the node name for all automatically named ArcEntries
- [X] Redirect Nodes now redirect to a specific node, rather than a static index (helps prevent Redirect corruption)
- [X] Add ability to add new Redirect Nodes to an ARC
- [X] Redirect Nodes are given better names to more properly show what they do
- [X] Texture renderer updated to be more Brawl accurate
  - [X] Textures are now loaded locally from the containing ARC
  - [X] Textures now only load from BRRES's of the same group
  - [X] If textures aren't found in an MDL0's containing BRRES, textures now only load from Texture Datas (or Texture Data Redirects)
- [X] Previewing a Collision Data now only shows models from the same ARCEntry Group (with redirect support)
- [X] HavokData is now parsed as "Havok Data"
- [X] AutoMetal setting for models moved to the "G3D Model" section
- [X] Fix bug in which the Color Smash Utility wouldn't work if the program wasn't opened directly from the executable
- [X] Fix bug where disabling documentation updates would prevent any future updates from being recieved by the program
- [X] Fix bug in which if an in-progress download of update files was interrupted, your installation would be deleted
 
### BrawlCrate v0.23 Hotfix 2 - (3/8/2019)
- [X] Update documentation to v0.23.1
- [ ] ~~Size calculation is now disabled in Compatibility mode~~
- [X] Size calculation no longer breaks REL Section 5 population
- [X] Size calculation for ARCs no longer rebuilds certain ARC Entries
 
### BrawlCrate v0.23 Hotfix 1 - (2/27/2019)
- [X] Add sorting option to MDL0 Groups as well as animations
- [X] Add uncompressed size listing in bytes for all resource nodes
- [X] Import Existing Object for MDL0s moved into Import Asset submenu
- [X] Cull Mode is now set to Cull_Inside for new materials
- [X] Color Smash import uses new method by default
- [X] Update documentation to v0.23.0
- [X] Material Culling description updated to a more detailed one by Xen
- [X] Rich Presence DLL now deleted by the updater
- [X] Fix bug where Color Smash utility would be corrupted in certain builds
- [X] Fix bug in which subsequent color smash temp files would not be deleted if any output file failed
- [X] Add various cases to ensure Discord Rich Presence terminates properly
  - [X] Always clear presence before shutting down
  - [X] Shutdown when crash reporter sends a force close
  - [X] If there's only one BrawlCrate process, attempts to refresh presence to prevent doubling up
 
### BrawlCrate v0.23 - (2/23/2019)
- [X] Add Discord Rich Presence (customizable via the settings menu)
- [X] Add experimental AutoMetal option, which automatically updates metal materials as you work on a model
- [ ] ~~Add force delete option to MDL0 Objects~~
- [X] ~~Can now switch forks with Canary~~ (Note: Functionality exists but is disabled)
- [ ] ~~Stock icons now always suggest CI4 encoding~~
- [X] ~~Switching branches or repos with Canary now prompts to update~~ (Note: Functionality exists but is disabled)
- [ ] Update text for blender bone fix
- [ ] About form now shows additional information
- [X] Model stripping no longer prompts to remove shaders (done automatically again)
- [X] Fix bug where switching to/from Canary would update twice
 
### BrawlCrate v0.22 - (2/6/2019)
- [ ] Add Blender Bone Fix setting when importing DAE files (Removes armature and end bones)
- [X] Fighter PACs and PCSs now immediately set proper compression and flag as changed when settings are active for it
- [X] When deleting a material from a model, prompts to delete the relevant shader if it would go unused
- [X] When deleting an object, now prompts to delete the relevant material if it would go unused
- [X] When deleting an object, now properly deletes vertices and normals
- [X] Updated info on SubItem ID to reflect current understanding
- [ ] ~~OpenTK reverted to v1.1.0.0 to increase compatibility~~ Keeping latest version for the rewrite.
- [X] Updater's batch file cmd window is now hidden
- [X] Improve texture importing's detection of inverted alpha
- [ ] ~~Speed up and improve CHR0 from bone position generation~~
- [ ] No longer imports null bones that don't have a skin wrap
- [X] Fixes in-game crashes with the metal generation script
- [ ] ~~Files are now deleted before export to potentially prevent overwriting issues~~
- [X] Fix crashes when adding animations from the preview window
 
### BrawlCrate v0.21 Hotfix 3 - (1/29/2019)
- [X] Add direct import for Color-Smashable textures
- [ ] Allow DAE imports to have user-defined defaults for wrapping and filtering
- [X] Fix major issue where exes could potentially get corrupted when overwritten by the updater
- [X] Replacing textures from the model preview window no longer throws an error
- [X] Deleting a PLT0 before deleting the related TEX0 no longer prompts to delete the PLT0 again
- [X] Fix minor issues with the Canary branch-switching functionality
 
### BrawlCrate v0.21 Hotfix 2 - (1/24/2019)
- [ ] ~~Fixes issue where old Color Smash method no longer worked~~ (Use a brand new method)
- [X] Fixes module compression setting having the opposite effect as intended
 
### BrawlCrate v0.21 Hotfix 1 - (1/20/2019)
- [X] Adds warning to module compressor setting
- [X] Fixes issue where creating a new Classic Stage Table would add two (hiding one until reopening)
- [X] Fixes issue where FCFG/FITC names were pulled from Kirby hat rather than fighter pac
- [ ] Fixes issue where materials in daes with undefined wrapping and filtering would lose their texture references upon import
- [X] Fixes issue where changelog would display separate from main window
 
### BrawlCrate v0.21 - (1/14/2019)
- [X] Add support for native Color Smashing of files
  - [X] Color Smashing can now be properly reverted
- [X] Added support for BrawlEx 50CC
  - [X] Improved support for CSSC
- [X] (Re)Add compatibility mode which prevents breaking for older models
- [X] Adds various settings related to compression
- [X] Adds setting to auto-play audio nodes
- [X] Interpolation Editor now saves selected type when scrolling between nodes
- [X] Dragging in an image to replace a TEX0 now shows the texture conversion options
- [X] Re-encoding a TEX0 in a way that makes it no longer use a palette now deletes unused palettes
- [ ] Updated license information
- [X] Various 50CC fixes
- [X] Fix issue where certain modules could not be opened
- [X] Fix corruption/crashing when cancelling a change for BRSAR sounds
- [X] Fix CSSC nodes crashing when encountering an unrecognized color
- [X] Fix issue where sorting a BRRES folder would not properly flag a node as needing saving
- [ ] ~~Fix crashing errors when importing/exporting sawnd files~~
 
### BrawlCrate v0.20 - (12/28/2019)
- [X] Added complete support for DukeItOut's 50 Costume Code featured in Legacy TE 2.1
  - [X] Right click a stock texture in Info.pac to convert between the two systems
 
### BrawlCrate v0.19 Hotfix 1 - (12/27/2018)
- [X] Fix issue where InfoIndex editing for BRSAR entries only worked up to 255 (0x000000FF) 
- [X] Improve branch-switching functionality for Canary (blocking infinite branch-switching issue)
 
### BrawlCrate v0.19 - (12/25/2018)
- [X] Greatly improved settings menu organization
- [X] Improved Classic mode parsing
  - [X] Can now directly edit battle types (Free-for-all, Teams, or Horde battles)
  - [X] Parses Ally flag for CPUs
  - [X] Parses CPU Level for AI
  - [X] Better parsing for AI Type flags
  - [X] Replacing fighters will no longer crash the editor
- [X] Canary system overhauled to use a more stable hook
 
### BrawlCrate v0.18 Hotfix 1 - (12/21/2018)
- [X] Display IDs for all relevant BRSAR subnodes
- [X] Speed up number entry for Module Editor
- [X] Fix "Save As" functionality not working at all
- [X] Fix volume settings not being saved between sessions (despite visually showing them as saved)
- [X] Fix broken "Close All Open Windows" functionality in updater
 
### BrawlCrate v0.18 - (12/10/2018)
- [ ] ~~Adds support for sawnd importing and exporting for a BRSAR~~
- [X] Files now open temporary duplicates, and do not writelock the original file
- [X] Group ID is now displayed for RSAR groups
- [X] Now shows when an ARC is detected to be a special type (Stage, Fighter, or Item Generation)
- [X] Improves PAT0 Generator for Stocks
- [X] Adds Binary Flags editor type for stage tables
- [ ] ~~Decreased splash screen size~~
- [X] Section Editor's annotation viewer can now be properly resized
- [X] Fixes bug where saving a fighter PCS as a PAC would save it with PCS compression
- [X] Fixes bug in which Stage Table attribute descriptions could be covered up by the attribute type buttons
- [X] Fixes bug where documentation releases could not be downloaded if the documentation folder was deleted
 
### BrawlCrate v0.17 Hotfix 3 - (11/26/2018)
- [ ] Fixes bug where systems with high DPI scaling settings would have window resizes when viewing models
- [X] Fixes bug in which switching to Canary and switching back could cause Canary to be enabled again when updating the stable build
- [X] Various Canary quality of life improvements
 
### BrawlCrate v0.17 Hotfix 2 - (11/25/2018)
- [X] Fixes bug in which hex viewing being active would crash the program on BRSTM creation
 
### BrawlCrate v0.17 Hotfix 1 - (11/25/2018)
- [X] Fixes various issues when opening files with spaces in the directory
- [X] Fixes bug in which older versions of Windows would crash when viewing hex
- [ ] ~~Splash screen no longer shows white pixels around it~~
 
### BrawlCrate v0.17 - (11/24/2018)
- [ ] ~~BrawlCrate now shows a splash screen while booting~~ Removed due to faster boot
- [X] Updater now shows a download progress bar
- [X] Updater now detects when multiple windows of the same installation are open, and allows the user to close them before updating (or cancel the update)
- [X] Updater can now receive warnings which when received will force manual input before automatically updating
- [X] Added support for switching to BrawlCrate Canary builds (Which get recompiled almost every commit to source)
- [X] "Sub Item ID" now parsed as "Costume ID", matching BrawlBox v0.78†
- [ ] ~~"Sort Items" now uses Ctrl+I as a shortcut~~
- [X] OpenTK updated from v1.1.0.0 to v3.0.1.0
- [X] Octokit updated from v0.5.2.0 to v0.32.0.0
- [X] Improve general updater speed
- [X] Changelog window is now shown at the same time as the main window, rather than before
- [ ] Fix bug in which settings from old versions would not upgrade properly when opening a GCT
- [X] Fix bug in which an unsuccessful save would prevent the user from saving until more edits are made
- [X] Fix bug in which env mapping could crash the model viewer
- [X] Fix bug in which "No Updates Found" message would not show when manually checking for updates
- [X] Fix bug in which updater would somewhat regularly encounter GitHub's API call limits
- [X] Fix bug in which model previewers would lag when the alt key is pressed†
- [X] Fix bug in which viewing `<Null>`-named ARCs would crash the model viewer
- [X] Fix bug in which closing multiple BrawlCrate windows at once would throw an error
- [X] Fix bug in which documentation updated success message would parse incorrectly
- [X] Fix rare bug in which auto-updater could cause bootlock unless booting without internet
 
### BrawlCrate v0.16 Hotfix 1 - (11/15/2018)
- [X] Fix various updater bugs present in the last patch
 
### BrawlCrate v0.16 - (11/14/2018)
- [X] Improved Collada import/export†
  - [X] Now respects multiple subentries for materials
  - [X] Now respects wrapping and filtering for material entries
- [X] Issues now get reported to https://github.com/BrawlCrate/BrawlCrateIssues/issues
- [X] Fixes bugs in which open models would crash when stripped
- [X] Fixes bugs in which older MDL0 with messed-up normals would crash when exporting to dae
- [X] Slightly improve updater speed and lower GitHub API calls made by it (making it and the issue reporter more reliable)
 
### BrawlCrate v0.15 - (11/10/2018)
- [X] Now includes option to install updates automatically, displaying a changelog whenever an update is first opened.
- [X] Improved editor tools for MSBin/MSG files
  - [X] Adding a line now inserts it after the selected line
  - [X] Lines can now be moved up and down
- [X] "Save As" now uses Ctrl+Shift+S as a shortcut, rather than Ctrl+A
- [X] Export All now puts BRRES's in subfolders to minimize overwrites (Now works for Smashville, for instance)†
- [X] Added option to strip a model down to its bones (useful for skeleton stage creation)
- [X] Fixed DPI bug when importing PNGs with palettes on certain systems
- [X] Removed option to disable palette imports for PNGs (No longer necessary now that the implementation is bug-free)
- [X] Fixed bug in which BrawlCrate could only properly be updated on the C:/ drive
- [X] Fixed bug where newer installations of Windows 10 would incorrectly display hex values
- [X] Documentation "version.txt" now includes a documentation changelog
- [ ] Fixed Export All for U8 and U8 folders to no longer crash and to match the current implementation
- [ ] Fixed bug in which Export All would crash if any Null-named nodes are present
 
### BrawlCrate v0.14 Hotfix 3 - (10/29/2018)
- [X] Updater no longer requires admin approval (unless of course you installed BrawlCrate somewhere that needs admin privileges to write to)
- [X] Fixes bug in which documentation updates were being downloaded even when the program said it was going to download the actual update
- [X] Documentation updates now give a success message on completion
- [X] Improved wording on documentation updater
- [X] Deleting an annotation's description now properly clears the annotation
 
### BrawlCrate v0.14 Hotfix 2 - (10/26/2018)
- [X] Updater now reopens the program after installation
- [X] "Update.exe" is now deleted when the program opens to conserve space
- [X] Fixes bug in which not choosing whether or not to save fast enough would break the update sequence
- [X] Fixes bug in which pre-release version check for module documentation would in rare cases not work
 
### BrawlCrate v0.14 Hotfix 1 - (10/26/2018)
- [X] No longer requires user input (excluding admin access) when updating
 
### BrawlCrate v0.14 - (10/26/2018)
- [ ] ~~Added Right-Click menu to model preview window on Collision Editor~~ (Incompatible with model viewer changes)
- [X] Added support for receiving documentation updates (can be turned off in the settings)
- [X] Added Big Blue STDT documentation
- [X] Improved STDT documentation on Spear Pillar
- [X] Improved rendering for item spawn zones, including support for single-point item spawns
- [X] Fixed issue in which the "Delete" button in the collision editor would never activate
- [X] Fixed issue where under certain condititions module annotations would not save when they should
- [X] Fixed issue where if a save was unsuccessful, the program would not allow saving again unless something was changed.
- [X] Fixed issue where resizing the section editor window while annotations are shown would not resize the hex view window
- [X] Fixed issue in which updates with shorter patch notes would not get properly retrieved by the updater
- [X] No longer shows "Unable to connect to internet" message on startup if updater fails to connect
 
### BrawlCrate v0.13 Hotfix 3 - (10/18/2018)
- [X] Added module annotations for:
  - [X] Brinstar Section [1]
  - [X] Rainbow Cruise Section [4]
  - [X] Spear Pillar Section [1]
  - [X] Target Test Section [1]
- [X] Fixed bug in which Module Section [5] no longer properly parsed objects
- [X] Fixed bug in which if multiple collision links not directly connected by a plane could not be properly deleted
- [X] Fixed bug in which deleting collision links would not flag a CollisionNode as needing saving
- [X] Settings are now saved using the "BrawlCrate" namespace rather than "BrawlBox"
- [ ] Settings will now be transferred to newer versions (starting now)
 
### BrawlCrate v0.13 Hotfix 2 - (10/18/2018)
- [X] Fix display bug for hex viewers on older versions of Windows
- [X] Improve byte selection when searching by annotations
 
### BrawlCrate v0.13 Hotfix 1 - (10/18/2018)
- [X] Greatly improved save/load of module annotations to use less diskspace
 
### BrawlCrate v0.13 - (10/18/2018)
- [ ] ~~Added "Custom Metal Generator", which allows usage of a custom texture~~ Depreciated in favor of AutoMetal functionality
- [X] Added Module Annotation System
  - [X] Modules can now be labelled in-editor and saved to or loaded from txt files
  - [X] Includes default annotations for STGDONKEY Section[1] and [4], STGDXPSTADIUM Section[4], and STGTARGET Section [4]
- [X] Added default STDT documentation for the following vBrawl stages:
  - [X] STGCRAYON
  - [X] STGDOLPIC
  - [X] STGDONKEY
  - [X] STGDXGARDEN
  - [X] STGDXGREENS
  - [X] STGDXONETT
  - [X] STGFAMICOM
  - [X] STGGREENHILL
  - [X] STGHALBERD
  - [X] STGHOMERUN
  - [X] STGMANSION
  - [X] STGMARIOPAST
  - [X] STGMETALGEAR
  - [X] STGNORFAIR
  - [X] STGPALUTENA
  - [X] STGPICTCHAT
  - [X] STGPLANKTON
  - [X] STGSTADIUM
  - [X] STGTENGAN
  - [X] STGVILLAGE
- [X] Added JOJI Soundbank Expansion Calculator in-editor for RSAR files
- [X] Added 1 and 2 byte edit modes to the Section Editor
- [X] Saving Stage Table txt files now goes in /InternalDocumentation/ folder before being placed in their respective subfolders
- [X] Stage Tables can now be parsed as Colors or in pure hexadecimal
- [X] Stage Table values that are floats now display buttons to set as +/-Infinity without having to copy/paste
- [X] Improved Stage Table auto-detection
- [X] Improved Stage Table description format to allow for multi-line descriptions
- [X] Allow clicking of links from Stage Table descriptions

### BrawlCrate v0.12 - (10/2/2018)
- [X] Added support to offset a particular frame on a PAT0, moving frames after it
- [X] PAT0 animation preview now checks the preview loop contextually
- [X] Inputting a single number into a Vector will now fill all values for the vector with the inputted value
- [X] Contextual loop checking is now a setting in the model viewer settings
- [X] Added toggle (5 key) to turn on/off all overlays in the model viewer
- [ ] Export all now asks for Model format if there are any models
- [X] Collision Editor improvements
  - [X] Collision planes which are not interactable by characters are now rendered as more transparent than those which are
  - [X] No longer automatically snaps to the first group of collision objects upon opening a Collision Data
  - [X] Collision Targets now have their own separate category. The flags have been rearranged to compensate for this change
  - [X] Camera view buttons now properly display as toggles
  - [X] Reset Camera button is now accessible from the default window size
  - [X] Added toggles for the StagePosition overlays (Boundaries is on by default)
  - [X] Improved CollisionLink rendering (now will only render each one once and will render all sides)
  - [X] Control+Delete now deletes the currently selected CollisionObject, and deleting a CollisionObject now selects the next one.
  - [X] Fixed bug in which opening the collision editors before previewing the models would not properly move bone-mapped collision objects
  - [X] NaN inputs are no longer allowed in the non-advanced collision editor
  - [X] Right clicking in the collision objects sidebar when there are no selected objects no longer shows irrelevant functions
  - [X] Advanced collision editor has been redone as a derived class from the default one, which lowers filesize and ensures both implementations more closely match
- [X] Improved Stage Parameter parsing
  - [X] Value42 -> OlimarFinalCamAngle
  - [X] Value43 -> IceClimbersFinalPosX
  - [X] Value44 -> IceClimbersFinalPosY
  - [X] Value45 -> IceClimbersFinalPosZ
  - [X] Value46 -> IceClimbersFinalScaleX
  - [X] Value47 -> IceClimbersFinalScaleY
  - [X] Value48 -> PitFinalPalutenaScale
- [X] Can no longer delete nodes using Control+Delete when the main window is not active
- [X] InfoIndex for RSAR is now parsed as hex rather than decimal
- [X] Languages which use "," as a decimal separator can now properly edit vectors and matrices
- [X] Mass material edits no longer crash when used on models with no materials
- [ ] ~~Setting to import PNGs with Palettes is now on by default (this allows for Color Smash)~~
- [X] STDT will now properly autodetect values of +/-Infinity as floats
- [X] Fixed bug in which rendering a gif would always change the loop preview for the animation to off

### BrawlCrate v0.11 - (9/18/2018)
- [X] Added support to generate a PAT0 by right clicking a texture in "name.#" format
- [X] Added support to save ARCs as multi-file stages (STGMARIOPAST, STGMETALGEAR, STGVILLAGE, STGTENGAN)
- [X] Add support for GET1 and GNDV editing
- [X] Add support for Version and ExtParam editing for BLOC files
- [X] REL improvements
  - [X] Allow adding relocation commands to all selected words
  - [X] Display imported modules for information purposes
  - [X] No longer crashes if section[5] contains no valid objects
  - [X] End buffers for module sections can now be edited (if setting to something that isn't a multiple of 0x4, will warn the user)
- [X] Opening a BRSTM now sets the loop preview option to the loop value of the BRSTM
- [X] Linking a bone to a collision no longer improperly writes to the raw value of collision links
- [X] Linking or unlinking a bone to/from a collision now properly updates the collision viewer window
- [X] Merge, Split, and Flip buttons on the collision editor now properly mark the collision node as in need of saving
- [X] Deleting a TEX0 now prompts you to choose whether you'd like to delete the associated PLT0 if one exists
- [ ] ~~Fixed bug in which the "Import PNGs with Palettes" setting does not set properly in the settings~~ Setting removed
- [X] Removed MRGC save option from ARCs (was not set up to do anything at all)
 
### BrawlCrate v0.10 Hotfix 1 - (9/9/2018)
- [X] Added "Replace Camera" option to STPM files
- [X] Fixed issue in which "Disable Bones on Play" could not be enabled from the Model Viewer Settings†
- [ ] ~~Fixed issue in which stock textures would sometimes not sort properly~~ This algorithm never really worked properly
- [X] Fixed issue in which the "Sort" implementation for BRESGroups would create a hidden duplicated BRESGroup (visible when saving and reopening)
 
### BrawlCrate v0.10 - (8/30/2018)
- [X] Updated name and iconography (StageBox -> BrawlCrate)
- [X] Fix instabilities with model counters
- [X] Added automatic generation of SpyCloak materials for characters
- [X] Loop Previewing now defaults to what the selected animation's loop value is
- [X] Restored BoneFlag editing from BrawlBox v0.67b
- [X] Added basic sorting functionality to folders (note, simple alphabetical sort. Need to come up with a better algorithm that works with multiple digit numbers)
- [ ] ~~Added easy imports of commonly used files from https://github.com/soopercool101/BrawlCommonFiles/~~ No longer uses the internet
  - [X] Static Model
  - [X] Stage Shadow Texture
  - [X] SpyCloak Textures
- [ ] Added 1:1 stage template imports from https://github.com/soopercool101/Stage-Templates-1to1s/
  - [ ] Project M 3.6
    - [ ] Battlefield
    - [ ] Delfino's Secret
    - [ ] Final Destination
    - [ ] Fountain of Dreams
    - [ ] Green Hill Zone
    - [ ] Pokémon Stadium 2
    - [ ] Smashville (with or without villagers)
    - [ ] Wario Land
  - [ ] Vanilla Brawl
    - [ ] Battlefield
    - [ ] Final Destination
    - [ ] Smashville (with or without villagers)
  - [ ] Custom
    - [ ] Sky Sanctuary Zone
- [X] Event Match fighter nodes now properly update name when fighter ID is changed
- [X] Classic Mode fighter nodes now initialize to "none" when using ID 0xFF
- [X] Additional GEG1 parsing (AdditionalHP and StartingAction)
- [X] Fixed bug in which importing a png texture would resize the UI improperly on select systems
- [X] Fixed bug in which .tga files would not import correctly unless they had the case-sensitive ".tga" suffix
 
### StageBox v0.9 Hotfix 3 - (8/16/2018)
- [X] Fixed bug in which v0.9 Hotfix 2 would crash on 32-bit systems
 
### StageBox v0.9 Hotfix 2 - (8/16/2018)
- [X] Fixed bug in which PAT0 nodes would not function properly when an ARC is opened
- [X] Fixed saving of Common2MiscDataNodes to match Brawl's implementation
- [X] Added parsing for GIB2 (Item Boxes) nodes in SSE files
- [X] Improved parsing for GEG1 nodes
  - [X] "DifficultyID" renamed to "SpawnID"
  - [X] "Flag0x0D" parsed as "Connected Enemy ID"
- [X] Added icons for the following SSE files: GCAM, GIB2, GITM
 
### StageBox v0.9 Hotfix 1 - (8/10/2018)
- [X] Fixed bug in which opening files directly (open the editor by using open with on a file) would cause a new customlists folder to be generated in the location of the file itself
 
### StageBox v0.9 - (8/10/2018)
- [X] Fixed BrawlBox bug in which saving an edited module would change offsets due to buffers not being maintained
- [X] Added support to read custom stage and fighter lists from a .txt file to populate lists in relevant places
  - [X] Will be generated whenever the program is opened if they do not exist
- [X] Added support to edit BrawlEx configuration files
  - [X] COSC (Cosmetic Config)
  - [X] CSSC (CSS Slot Config)
  - [X] FCFG (Fighter Config)
    - [X] Fixed issue from BrawlEx Config Utility where certain flags were not properly respected
    - [X] Improved parsing of Fighter Name compared to BrawlEx Config Utility to ensure that files conform to the style guide of the original files
  - [X] RSTC (Roster Config)
  - [X] SLTC (Slot Config)
- [X] More Subspace Emissary BLOC parsing
  - [X] GDOR (Subspace Door)
    - [X] Updated variables with current knowledge
  - [X] GDBF (Factory Door)
    - [X] Parsed and made editable and addable to BLOCs (Same basic format as GDOR)
  - [X] GWAT (Swimmable Water)
    - [X] Parsed and made editable and addable to BLOCs
  - [X] GSND (Sound Effects)
    - [X] Fixed bugs with adding entries to a new GSND
  - [X] GEG1 (Enemy Spawns)
    - [X] Parsed more variables and made them addable to BLOCs
  - [X] GCAM (Animated Camera)
    - [X] Parsed and made editable and addable to BLOCs
  - [X] GITM (Fighter Trophy)
    - [X] Parsed and made it editable and addable to BLOCs
  - [X] GMOV (Movable Ground)
    - [X] Parsed path index
- [X] Interpolition reverted to BrawlBox v0.71, where it correctly maintains some animation quirks present in game that don't appear in-editor for newer versions
- [X] Added support for adding new entries to the Classic Stage Table
- [X] Updated icons for users with dark themes
- [X] Fixed crash when viewing rel entries when hex viewer is active
- [X] Fixed glitch in which closing a file in-editor would not remove the file path from the title bar†
- [X] Fixed glitch in which returning to the "Find" menu from the Section Editor would not correctly allow you to type in hex values if hex was the last selected option
- [X] Fixed crash when pasting hex into find window on the Section Editor
 
### StageBox v0.8 Hotfix 1 - (7/17/2018)
- [X] Added compatibility mode setting, as stages with corrupted models would have those models broken immediately on open, or wouldn't open at all, due to the model counter from v0.8
- [ ] ~~Switched Zelda/Sheik and Samus/ZSS in the fighter list~~ (Redundant with new Fighter List functionality)
- [ ] ~~Added Project M's Mewtwo and Roy, as well as BrawlEx IDs to the Fighter List (excluding 48, 49, 4A, which are used elsewhere)~~ (Redundant with new Fighter List functionality)
- [X] Added additional Classic Mode parsing
  - [X] Fighter Scale
  - [X] Handicap
  - [X] AI type
  - [X] Offense Ratio
  - [X] Defense Ratio
  - [X] Costume ID
  - [X] Number of stocks
  - [X] Status (Normal/Metal/Invisible)
 
### StageBox v0.8 - (7/15/2018)
- [X] Model viewer now defaults to a black background on stages *(Note: Now a setting)*
- [X] ARC and BRRES files now show a total for models, facepoints, vertices, triangles, and nodes within them
- [X] Added error handling on regular collision editor to only allow ledges where they make sense
- [X] Splitting a collision plane with a new point properly maintains the collision's properties for both sides
- [X] Improved updater's showing of the description to be more natural
- [X] Improved Hex Viewer stability
- [X] Rotating collisions are no longer oriented automatically when changing collision type in the regular editor
- [X] Added "Flip" option to collision editor to easily change which way collisions are facing
- [X] The player spawn overlay now correctly draws as green when on the edge of a floor (fixes spawns appearing invalid on stages like Battlefield)
- [X] Compression window now no longer shows the cancel button (was greyed out anyway)
- [X] Backported Texture Matrices handling from the dev build of BrawlBox†
- [X] Backported Common2 editing functionality from the dev build of BrawlBox†
 
### StageBox v0.7 - (7/10/2018)
- [X] Issue reporter now also links to the Discord (It's more helpful to me to know more specifics of what causes the crashes)
- [X] Improved texture renderer to match Brawl's implementation
  - [X] Textures now load from the BRRES containing the model before checking anywhere else in the ARC
  - [X] Textures are now case-sensitive
  - [X] Textures will not be loaded from different ARCs than the model
  - [X] After the initial check for textures within the BRRES, now only searches within TextureDatas ~~(Has this behavior on stages only; not sure if this is the implementation for all of Brawl's files)~~
- [X] Improved both collision editors
  - [X] Both collision editors both update planes immediately when grabbable ledges are changed
  - [X] Both collision editors no longer crash when drawing a new collision from two or more points when no planes are selected. Now draws collision planes from each selected point to the target (merges them if they are all from the same collision object)
  - [X] Regular Collision Editor:
    - [X] Now has support for the four currently unknown collision flags
    - [X] Now has error checking that prevents users from editing collisions in ways that are redundant, unnecessary, or known to be glitchy
      - [X] Will uncheck the opposite grabbable ledge when one is selected (having both selected causes a glitch in which you can ledgeguard from either side of a collision)
      - [X] Will disable grabbable ledges and fall-through on non-floors that aren't flagged as "Rotating"
      - [X] Will disable "NoWalljump" on non-wall collisions that aren't flagged as "Rotating"
      - [X] The "Characters" flag, as it allows collision for both Pokemon Trainer and Items as well, cannot be selected at the same time as either of those flags (Those flags can still be selected at the same time as each other)
      - [X] Only allows ledge flags, the fall-through flag, and the no walljump flag if the collision is marked as "Characters"
- [X] Updated Stage Parameters with more known values†
  - [X] "Value20" -> "StarKOCamTilt"
  - [X] "Value21" -> "FinalSmashCamTilt"
  - [X] "Value22" -> "CameraRight"
  - [X] "Value23" -> "CameraLeft"
  - [X] "Value59" -> "EchoMultiplier"
- [ ] Fixed issue where if the ModelViewer glitched out during vertex editing, the program would crash (now just deselects vertices)
- [X] Added initial parsing/editing/saving for GEG1 files in Subspace. Allows editing of which and how many enemies spawn
- [X] Added very basic parsing/editing/saving for GFG1 files in Subspace (not too much is known for these files, so the current descriptions may not be perfect)
- [X] Added new setting to show a hex view of files without previews (off by default)
- [X] "Show Property Box" setting is now on by default
- [ ] ~~REL Section Editor now properly uses StageBox icon instead of BrawlBox~~ (StageBox iconography is depreciated)
- [X] Updated all audio handling to BrawlBox's latest version†
- [X] "Export All" for ARCs now correctly asks how to export textures if there are textures in BRRESs in the ARC
- [ ] "Export All" no longer exports palette files unless ".tex0" is selected for the texture output
- [X] Updater now pulls the description from the GitHub release
 
### StageBox v0.6 - (5/26/2018)
- [ ] ~~Issue reporter functionality restored. Sends issues to https://github.com/StageBoxBrawl/StageBoxIssues/issues~~ (Repo has been changed to match the new name)
- [X] Adds right-click menu functionality to automatically convert a given MDL0 into a stage shadow model
- [X] Automatic file compressor now works if the parent ARC's name begins with "stg" or "Stg", along with the original "STG"
- [X] BrawlBox improvements ported in from main branch†
  - [X] RSTM Updates
    - [X] ADPCM encoding fixed to match Nintendo's implementation
    - [X] ADPC Header built properly for BRSTMs with more or less than 2 channels
    - [X] Proper track data saved in mono and stereo BRSTMs
  - [X] Audio Playback Updates
    - [X] Audio playback panel no longer crashes with Mono sound playing
    - [X] Properly ensures audio provider is loaded before buffering
    - [X] Doesn't use DirectSound if running in 64-bit mode
  - [X] Texture converter updates
    - [X] Add "Swap RGB" functionality
    - [X] Add "Swap Alpha" functionality
    - [X] Add "Swap Alpha with RGB" functionality
 
### StageBox v0.5 - (5/18/2018)
- [X] StageBox can now be associated with any file formats BrawlBox v0.77 could be
- [X] Texture recommending reverted to BrawlBox v0.77 behavior
- [X] Added "Duplicate" functionality to the following file formats:
  - [X] ARC
  - [X] BRRES
  - [X] CHR0
  - [X] CLR0
  - [X] COLL
  - [X] MDL0
  - [X] MSBin
  - [X] PAT0
  - [X] SCLA
  - [X] SHP0
  - [X] SRT0
  - [X] STDT
  - [X] STPM
  - [X] TBCL
  - [X] TBGC
  - [X] TBGD
  - [X] TBGM
  - [X] TBLV
  - [X] TBRM
  - [X] TBST
  - [X] VIS0
- [X] Collisions with the pass-through flag that are not floors now render as yellower versions of their original color
- [X] Renamed some more collision materials:†
  - [X] "Unknown1" -> "UnknownDustless"
  - [X] "Unknown2" -> "Unknown0x19"
- [X] Added support for CollEx (Collision Expansion) in the Advanced Collision Editor
  - [X] Allows usage of "CollEx32" through "CollEx255". CollEx material names are based on their IDs in decimal.
- [ ] ~~Added support to generate new expanded SCLA files for CollEx compatibility~~ Unimportant. BrawlAPI can do this if for whatever reason users want to. Otherwise it's best to simply add collisions you use.
- [ ] ~~Added support to Fill (Expanded) on existing SCLA files for CollEx compatibility~~
- [X] Fill and Fill (Expanded) for SCLA now place missing subentries at their proper spot†
 
### StageBox v0.4 Hotfix 2 - (5/12/2018)
- [X] Fixed bug in which the regular collision editor set an Unknown flag instead of the Rotating flag
 
### StageBox v0.4 Hotfix 1 - (5/10/2018)
- [X] Rearranged collision flags based on usefulness 
- [X] "Unknown Flag 2" now listed as "Rotating" and is moved to where the other unknown flag was on the regular previewer
 
### StageBox v0.4 - (5/10/2018)
- [X] Shows boundaries, spawns/respawns, and item spawn zones by default when viewing ARC files
- [X] Restore, Replace, and Delete now become properly disabled for SCLA and STPM files
- [X] Merge option for collisions moved to a more standard location to match "Edit" functionality on MDL0 or CHR0
- [ ] ~~Bones can now be viewed during animations if the Bone option is checked~~ (Was already a setting that I missed at the time)
- [X] Renamed some collision materials to make usage clearer†
  - [X] "Ice" -> "Slippery"
  - [X] "Ice2" -> "SubspaceIce"
  - [X] "Crash2" -> "Hazard2SSEOnly"
  - [X] "Crash3" -> "Hazard3SSEOnly"
- [X] Coll files are now deleted with "Control+Delete" again. ~~Collision Objects now use "Shift+Delete"~~
- [X] Added "Advanced Collision Editor"
  - [X] Support for four new theoretical collision flags
  - [X] Support for flagging collision planes as multiple collision types
 
### StageBox v0.3 Hotfix 1 - (5/3/2018)
- [X] Added "Auto-Name Objects" functionality to MDL0 Objects
- [ ] ~~Added Stage Expansion stages to the stage list, allowing them to be chosen for Event Matches/Classic Mode~~ (Redundant with custom list functionality)
- [X] Fixed previewing when opening MDL0 files directly
- [X] Fixed exporting of SRT0 entries not saving properly
- [X] Fixed SCLAs marking themselves as needing saving whenever they were initialized
- [X] StageBox is now built as a 32-bit program (matching BrawlBox)
 
### StageBox v0.3 - (4/26/2018)
- [X] Fixed glitch in which attempting to encode a texture as CI4 or CI8 from a 64 bit operating system would crash the program†
- [X] Fixed glitch in which incorrect Right-Click menu options were being disabled for Collisions, SCLAs, and MDL0s
- [X] Added "New" functionality for the following formats
  - [X] STDT
  - [X] TBCL
  - [X] TBGC
  - [X] TBGD
  - [X] TBGM
  - [X] TBLV
  - [X] TBRM
  - [X] TBST
- [X] Added "Import" functionality for Coll files
- [X] MDL0 Materials, Shaders, ~~and Bones~~ now import/export with file extensions
- [X] Added "Repeat", "Reverse", and "Reverse to Loop" functionality to CHR0 animations
- [X] Edited BrawlBox updater to work with StageBox
 
### StageBox v0.2 - (4/21/2018)
- [X] Added support for Brawl Stage Table types
  - [X] TBCL (Found in Pictochat)
  - [X] TBGC (Found in Smashville)
  - [X] TBGD (Found in Smashville)
  - [X] TBGM (Found in Norfair)
  - [X] TBLV (Found in Norfair)
  - [X] TBRM (Found in Hanenbow)
  - [X] TBST (Found in Flat Zone 2)
- [X] Added support for newly discovered collision flags and redesigned collision editor to compensate†
  - [X] Pokémon Trainer
  - [X] Unknown (Used in the SSE)
- [ ] Added auto-generate keyframes from bones functionality to CHR0 animations
- [X] Fixed Merge functionality for CHR0 animations
- [ ] Fixed Merge functionality for MDL0s
- [X] Added Merge functionality to Collision Datas
- [X] Control+Delete now deletes Collision Objects
- [ ] ~~Control+Shift+Delete now deletes Collision Datas to prevent accidental deletion~~ Unnecessary with delete changes
- [ ] Added Mirror by Scale and Mirror by Position functionality for MDL0 files
- [ ] Added Mirror collision functionality
- [X] Fixed editing of collisions linked to bones to have collision go where intended†
- [ ] ~~Added transparency fix option for MDL0s (renames to gr2_)~~ Too useless to keep
- [X] SCLANode->Unknown1 now parsed as "CreatesDust"†
- [X] SCLANode generation's default values now based on those of Unknown2†
- [X] Automatic compressor no longer compresses empty files
- [ ] ~~Texture importing no longer will default to CI4 or CI8~~ Used to fix a bug which is no longer present
 
### StageBox v0.1 Beta Hotfix 1 - (4/8/2018)
- [X] ExtendedLZ77 autocompressor now works correctly on release builds
- [X] ExtendedLZ77 autocompressor now only works on subnodes of ARCs that have names starting with "STG"
 
### StageBox v0.1 Beta - (4/8/2018)
- [X] Resources originally saved with LZ77 will be saved as ExtendedLZ77 when the stage is saved (Being saved as LZ77 also marks archives as needing saving) _*Note: Now settings-based_
- [X] Used spaces instead of CamelCase for data
- [X] Collision Files are now displayed in-editor as "Collision Data [X]", where "X" is the FileIndex†
- [X] Fixed collision node not saving when deleting collision objects or linking/unlinking bones†
- [X] Added Perspective and Orthographic camera buttons to the collision editor†
- [X] Added support for collision types 0x1E (WaterNoSplash) and 0x1F, which were not recognized by BrawlBox†
- [X] Renamed collision materials to better describe what they do
- [X] Uses extensions when importing and exporting Stage Parameters (.stpm), SCLA files (.scla), and STDT files (.stdt)†
- [ ] ~~Only will open files used for Brawl Stages by default~~ (Unnecessary for new scope of program)
- [X] SCLA is now recognized as a readable filetype with its own icon†
- [X] SCLA files are now displayed in-editor as "Stage Collision Attributes [X]", where "X" is the FileIndex†
- [X] Can now add new SCLA and STPM files to an ARC
- [X] Can now import SCLA, STDT, and STPM files directly into an ARC
- [X] Can now add entries to SCLA files†
- [X] Can now automatically fill SCLA files†
- [X] SCLA Entry variables renamed with known values†
  - [X] "ID" -> "CollisionMaterialID"
  - [X] "Unknown1" -> "Traction"
  - [X] "Unknown2" -> "HitDataSet"
- [X] SCLA Entries renamed to match collision types†
- [X] SCLA Subentries and their variables renamed with known values†
  - [X] "SubEntry1" -> "WalkRun"
  - [X] "SubEntry2" -> "JumpLand"
  - [X] "SubEntry3" -> "TumbleLand"
  - [X] "Unk1" - "Unk3" -> "Unknown1" - "Unknown3"
  - [X] "Unk4" -> "GFXFlag"
  - [X] "Index1" - "Index4" -> "SFXFlag"
- [X] Stage Parameter values renamed to match current understanding†
   - [X] CameraAngle -> CameraFOV
   - [X] Value15 -> HorizontalRotationFactor
   - [X] Value16 -> VerticalRotationFactor
   - [X] Value17 -> CharacterBubbleBufferMultiplier
   - [X] Value19 -> CameraSpeed
 - [X] Stage Parameter files are now displayed in-editor as "Stage Parameters [X]", where "X" is the FileIndex†
 - [X] STDT files are now displayed in-editor as "Stage Trap Data Table [X]", where "X" is the FileIndex†
 - [ ] ~~Disabled Crash Report Functionality as to not spam Brawlbox devs~~ (Unnecessary, BrawlCrate now has its own bug report system)