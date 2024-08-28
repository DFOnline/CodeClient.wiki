## /fixcc
**If something goes bad, run this**  
Arguably the most important, this puts the mod into a state where it shouldn't interfere or break stuff.  
It:
- Aborts the current action.
- Removes the tracked plot location.
- Disconnects the [api](api)
- Unloads the [actiondump](actiondump) (so it can be reloaded)
- Unloads the config (will be reloaded when needed)

## /abort
If an action goes stray, like something moving you in spawn, run this.  
This will also clear the overlay, such as if the [CCDBUG](ccdbug) overlay doesn't clear or the remove the [getactiondump](#getactiondump) overlay.

## /back
Only works in dev/build.  
If the player gets teleported (including and persisting through play mode), they can run this to try and move the player back.  
This is an action and can be cancelled by [/abort](#abort), however it's generally too fast to abort.  

Internally, if the player gets teleported, their old location is saved into the stored plot instance.  
To move the player, the mod will teleport the player in 50 block jumps, unless in dev mode into the build area where a location item is used to teleport.  

## Templates
CodeClient can store many templates as files, at `<minecraft>/codeclient/templates/`

### /save
When holding a template, saves it at the given path.

### /load
Gives given path as a template.

### /swap
Loads a folder or template, breaks templates which have their name and replaces them.  
Requires confirmation.

### /delete
Deletes the saved template or folder at given path.

### /placetemplates
Places template from given path, or if you don't give it one it will use your inventory.

## /confirmcc
Confirms a command which needs confirmation.

## /getspawn (deprecated)
Only works in dev. This is an action and can be cancelled by [/abort](#abort), if it breaks into something like spawn. It's generally too fast to abort.  
This moves you to the plot origin, where the code starts, on that corner between the code and build spaces.  
So, it moves you to the plot location 0, 50, 0.

## /getsize
Only works in dev. This is an action and can be cancelled by [/abort](#abort), however it's generally too fast to abort.  
This gets and loads the plot size, it will leave you at the far corner of the plot, between the build and code space at the top of the world.  

## /codeforme (disabled)
**Will destroy your codespace!** Only works in dev. This uses actions and can be cancelled by [/abort](#abort). The clear procedure is generally to fast to abort.  
This will clear your plot code **(there is no verification, it will just happen)**  
It will then fill your codespace with the templates in your inventory. This can be [aborted](#abort).

## /clearplot (disabled)
This was an action and could be cancelled with [/abort](#abort). It was generally too fast to abort.  
This would just clear your codespace, as seen in [/codeforme](#codeforme).

## /worldplot
`/worldplot [basic|large|massive]`.  
Sets the saved plot size, if you don't provide a parameter the size will be unloaded.  
This can automatically be done in dev mode with [/getsize](getsize).  
It is a misnomer, for a removed feature which used this command to hide the area around the plot.

## /getactiondump
Gets the [actiondump](actiondump). This must be run on a development mode or similar, primarily **beta**.  
This is because helpbot has an outdated actiondump, and doesn't have colors.  

`/getactiondump [ampersand|section]`  
If you do not parameter, the result will not have color codes.  
If you use `ampersand`, there will be color codes, using `&`.  
If you use `section`, there will be color codes, using `§`. This is the format used by the mod.  

__This will run for a bit, and stop any other connections. Just wait for it to complete.__  
It will be saved to `<minecraft directory>/codeclient/actiondump.json`

It is a wrapper for `/dumpactioninfo`, which sends the actiondump into chat.  
This will remove it from chat, remove other packets, and save it to a file.  
It's technically an action, but cancelling it will not cancel the `/dumpactioninfo`, so it will flood your chat and logs. 

## /auth
Authorizes an app connected to the [api (technical page)](api) with the permissions it requested.  
Use this if you are using an app to complete more advanced tasks, are asked in the app and have got a message in game.  
**Note which permissions you are granting the apps!**

There are also options:
`/auth [remove|disconnect]`  
No options will authorize an app as above.  
`remove` will remove any extra permissions the app has, reverting to the [default](api#scope-list) ones, and it can be reauthorized.  
`disconnect` will disconnect the app. Only one app can be connected at a time, so this can be used to disconnect it so another app can connect.  
If an app starts an action like placing code you will need to abort it afterwards.

## /search
`/search <name>`

**Command is called `/ccsearch` if recode is enabled!**

Searches the codespace for functions, processes and events with the name given.  
Clicking on the response will teleport you to it.  
**This name may be subject to change later.**

## /jump
`/jump <player|entity|func|proc> <name>`  
Teleports you to the player event, entity event, function or process with given name.  
**Aliases: /goto**