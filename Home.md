Welcome to HarryPotterUnrealWiki! This is a wiki for both general and Harry Potter Unreal Engine modding information and resources.  
The Harry Potter Modding Discord server- https://discord.gg/th3K6Epnug

there's gonna be more stuff here I promise c:

## Helpful Shortcut Commands
These following shortcut commands go on the end of the target bar of a shortcut, you can have one and/or multiple shortcuts commands.
* `-window/-windowed`: Starts the game in windowed mode instead of fullscreen, only `-windowed` works for UE2 games. 
* `-nofrontend`: Bypasses the front end and menus for certain games.
* `mapname.unr`: Loads the specified map straight away

## Debug and Savestate Hotkeys
The `User.ini` file can be used to add debug and savestate hotkeys which can be used for convenience when modding, debugging or even for casual use.   
Add the following hotkeys to a key of your choice in `User.ini` for HP1, HP2 and HP3:

### Debug
**HP1**  
To turn on- `set HPBase.baseConsole bDebugMode true` (or type `harrydebugmodeon` in game)  
To turn off- Press `F7`in game  

**HP2**  
To turn on- `set HGame.baseConsole bDebugMode true`  
To turn off- `set HGame.baseConsole bDebugMode false` 

**HP3**  
To turn on- `set KWVersion bDebugEnabled true | set windowconsole bshowconsole true`  
To turn off- `set KWVersion bDebugEnabled false | set windowconsole bshowconsole false` 

### Savestate
Replace `X` with any number you wish.
  
**HP1**  
To save- `savegame X`  
To load- `open saveX`  

**HP2**  
To save- `savegame X`  
To load- `loadgame X` 

**HP3**  
To save- `savegame X00`  
To load- `loadgame X00`

## Friends of Harry Potter Modding
Their Discord servers:  
* Harry Potter Speedrunning- https://discord.gg/EEQskwrE8M   
* Harry Potter Games Archive Project- https://discord.gg/u5x2mKQE96
* Star Wars Republic Commando Modding- https://discord.gg/YvWaqpB
