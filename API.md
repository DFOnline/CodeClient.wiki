The **CodeClient API** allows you to connect to the game and do things like giving items, placing templates, changing modes, and much more.  
It is space argument based and is found on `ws://localhost:31375`  
When you connect you are only exposed to the [default scopes](#scopes).

## Scopes
The API operates on a scope-based system for permissions.
By default, every application that connects has access to the `default` scope (more information later).
You can request the user for more scopes ("permissions") by sending the `scopes <scopes>` command.

## Scope list:
`default`:
* [`give`](#give)
`inventory`:
* [`inv`](#inv), [`setinv`](#setinv)
`inventory`:
* [`inv`](#inv), [`setinv`](#setinv)


When you are authorized you will receive a message containing `auth`  
Once you are authorized, there are many commands you can do  
You can send them without waiting, they will be completed.  
## Commands
### `clear`
Clears the codespace
### `spawn`
Moves the player to codespace spawn
### `size`
Responds with the plot size. Wait for a response, any of  
> `BASIC`, `LARGE`, `MASSIVE`
### `scan`
Gets all the templates in the plot  
Responds with newline separated gzip+base64 data.
### `place`
Initials placing code into the codespace.  
At any time, including the first initizer you can send either `swap` or compact`.  
#### `compact`
Makes the placer place templates one after another with no space.  
Cannot be used with `swap`.  
#### `swap`
Makes the placer to swap any preexisting templates, and place any ones which don't exist.  
Cannot be used with `compact`.   
Do not use swap after compact, if a template gets longer it could get cut off.  
The most ideal use for this is a final "compilation", or you just don't have space (in which case you shouldn't be using swap).
#### template
After sending `place`, send `place <template>` replacing `<template>` with a template gzip+base64 data.  
Send this for each template you wish to place.  
#### `go`
Send `place go` when you are ready.
### `inv`
Dumps the inventory.  
The response is raw [SNBT](https://minecraft.fandom.com/wiki/NBT_format#SNBT_format), an example response would be:
```
[{Count:1b,Slot:0b,id:"minecraft:diamond_sword",tag:{Damage:0,display:{Name:'{"italic":false,"extra":[{"text":"Item"}],"text":""}'}}},{Count:1b,Slot:1b,id:"minecraft:diamond_sword",tag:{Damage:0,display:{Name:'{"italic":false,"extra":[{"text":"Item"}],"text":""}'}}}]
```
### `setinv`
Sets the inventory, including emptying slots, **if in creative mode**.  
Exact same format as gotten from [inv](#inv).  
Items need a count higher than 0.  
There is no response, unless you are not in creative, which you will get `not creative mode`.  
An example would be  
```
setinv [{Count:1b,Slot:0b,id:"minecraft:diamond_sword",tag:{Damage:0,display:{Name:'{"italic":false,"extra":[{"text":"Item"}],"text":""}'}}},{Count:1b,Slot:1b,id:"minecraft:diamond_sword",tag:{Damage:0,display:{Name:'{"italic":false,"extra":[{"text":"Item"}],"text":""}'}}}]
```

### `give`
Gives an item, **if in creative mode**.  
Format of a single item in [inv](#inv). See [this page](https://minecraft.fandom.com/wiki/Player.dat_format#Item_structure).  
Items need a count higher than 0.  
There is no response, unless you are not in creative, which you will get `not creative mode`.  
An example would be  
```
give {Count:1b,Slot:0b,id:"minecraft:diamond_sword",tag:{Damage:0,display:{Name:'{"italic":false,"extra":[{"text":"Item"}],"text":""}'}}}
```
Note the lack of `[]`.

### `mode`
Without any parameters, sends you the players mode: `spawn` | `play` | `build` | `code`  
#### mode
Send any mode which would work in the `/mode` command, so `play`, `build`, `code` and `dev`.  
Right now it doesn't send any confirmation, instead you could wait and resend `mode`.

## Example
An example of a transaction would be.  
`INC` is from the game to your app  
`OUT` is from the app to your game
```
--- CONNECT TO ws://localhost:31375 ---
---         PLAYER RUNS /auth       ---
INC auth
OUT mode code
OUT clear
OUT size
INC BASIC
OUT place
OUT place H4sIAAAAAAAAAy3MQQqAMAxE0btk7Ql6FXGhddBgTbFGQaR3d0RXYT6P3DKkHJddQnuLjhK+Lc1/g+CEOXdfJioix/ryrrJF12xEczbsni46J4SzbQcpg9qJ4nh/q8WCUYcEqV19ANub6Ot8AAAA
OUT place H4sIAAAAAAAAAy3MQQqAMAxE0btk7Ql6FXGhddBgTbFGQaR3d0RXYT6P3DKkHJddQnuLjhK+Lc1/g+CEOXdfJioix/ryrrJF12xEczbsni46J4SzbQcpg9qJ4nh/q8WCUYcEqV19ANub6Ot8AAAA
OUT place go
INC place done
---              CLOSE              ---