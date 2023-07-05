# CodeClient API
The CodeClient API allows you to connect to the game and change the code of the plot.  
It is space argument based and is found on `ws://localhost:31375`  
When you connect you are not allowed to do anything, the player in game needs to run `/auth`, they will be told this.  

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
### `place`
Initials placing code into the codespace.
#### template
After sending `place`, send `place <template>` replacing `<template>` with a template gzip+base64 data.  
Send this for each template you wish to place.  
#### `go`
Send `place go` when you are ready.
### `swap`
**UNIMPLEMENTED**

## Example
An example of a transaction would be.  
`INC` is from the game to your app  
`OUT` is from the app to your game
```
--- CONNECT TO ws://localhost:31375 ---
OUT impatient
INC noauth
---         PLAYER RUNS /auth       ---
INC auth
OUT clear
OUT size
INC BASIC
OUT place
OUT place H4sIAAAAAAAAAy3MQQqAMAxE0btk7Ql6FXGhddBgTbFGQaR3d0RXYT6P3DKkHJddQnuLjhK+Lc1/g+CEOXdfJioix/ryrrJF12xEczbsni46J4SzbQcpg9qJ4nh/q8WCUYcEqV19ANub6Ot8AAAA
OUT place H4sIAAAAAAAAAy3MQQqAMAxE0btk7Ql6FXGhddBgTbFGQaR3d0RXYT6P3DKkHJddQnuLjhK+Lc1/g+CEOXdfJioix/ryrrJF12xEczbsni46J4SzbQcpg9qJ4nh/q8WCUYcEqV19ANub6Ot8AAAA
OUT place go
INC place done
---              CLOSE              ---