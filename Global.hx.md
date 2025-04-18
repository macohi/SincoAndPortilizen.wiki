This is a class file filled to the brim with a shitload of variables and functions

# Functions
- `pass` - Dummy function mainly used for switch statements when a value doesn't have a code implementation
- `change_saveslot` - This changes up the save slot suffix and saves the game with it, recommended if you want custom saves for your mod
- `scaleSprite` - Automatically scales a sprite using `DEFAULT_IMAGE_SCALE_MULTIPLIER` while allowing for offsets from it
- `playMenuMusic` - Plays the main music for menus (22) if its null, and if there is no music playing
- `posInfoString` - Turns PosInfo data into a string readable for debugging purposes
- `playMusic` - Executes a series of sonorous compositions using acoustic or digital devices.
- `playSoundEffect` - Executes a series of short sonorous bursts of acoustic waves via digital devices.
- `hitHurt` - Uses `playSoundEffect` to play random hitHurt SFX from hitHurt1 - hitHurt4
- `beatLevel` - Controls save data for beating a level
- `changeDiscordRPCPresence` - Changes the discord rpc presence details and state
- `getCurrentState` - Returns a string value of the current state
- `getLocalizedPhrase` - Returns a key value from `LocalizationManager.TEXT_CONTENT`
- `callScriptFunction` - Calls script functions
- `setScriptVariable` - Sets script variables
- `switchState` - Switches a state with the ability for things to happen in-between
- `anyKeysPressed` - Checks if any key in an array of keys is pressed
- `keyPressed` - Checks if a key is pressed
- `anyKeysJustReleased` - Checks if any key in an array of keys was just released
- `keyJustReleased` - Checks if a key was just released
- `anyKeysJustPressed` - Checks if any key in an array of keys was just pressed
- `keyJustPressed` -  Checks if a key was just pressed

# Variables
- `DEFAULT_IMAGE_SCALE_MULTIPLIER` - This is used to scale up pixel sprites
- `SAVE_SLOT` - This is just what the save slot is called
- `SAVE_SLOT_PREFIX` - Prefix to the save slot name
- `GENERATED_BY` - This is used by the Crash handler and is just a string used as like a watermark
- `VERSION` - The version text without any extra stuff
- `VERSION_FULL` - The full version text with the "-debug" and the end, "-playtester", etc.
- `DEBUG_BUILD` - Tells if your in a debug build or not

<!-- Global.hx markdown file generated (mostly) by QuickMarkdown.py v25 -->      
<!-- Version Changes: v25: Added back the "- TBA" to the variable and function descriptions -->