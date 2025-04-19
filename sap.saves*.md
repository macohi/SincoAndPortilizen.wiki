# SaveManager.hx
The main manager of your save data

## Functions
- `setupSave` - Makes sure no save information is null
- `getDefaultSave` - Default save data
- `getLanguage` - Language save data
- `getGameplaystatus` - Gameplay information save data
- `getSettings` - Saved settings save data
- `getMedals` - Medals save data
- `getUnlockedCharacters` - Unlocked characters saved data
- `getEnabledMods` - Enabled mods save data
- `save` - This saves your game

# GameplayStatus.hx
Gameplay information like how many levels you've beat

## Functions
- `returnDefaultGameplayStatus` - Returns default gameplay information save data
- `setupGameplayStatus` - Makes sure that there is no null gameplay information save data

# SavedSettings.hx
Saved settings you have that have no way of being the correct value from one playthrough to another

## Functions
- `returnDefaultSettings` - Returns default settings save data
- `setupSettings` - Makes sure no settings save data is null

# WebSave.hx
This is purely to avoid crashes on web

## Variables
- `LEVELS_COMPLETE` - Complete medals
- `MEDALS` - Earned medals
- `CHARACTERS` - Unlocked characters

<!-- savedata markdown file generated (mostly) by QuickMarkdown.py v37 -->
<!-- Version Changes: v37 Updated "Folder markdown file" to include the actual folder path -->