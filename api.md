# CodeClient API
The CodeClient API allows you to connect to the game and change the code of the plot.  
It is space argument based and is found on `ws://localhost:31375`  
When you connect you are not allowed to do anything, the player in game needs to run `auth`, they will be told this.  

Every response is in json having this pattern:
```ts
{"status":"auth","message":humanmessage} |
{"status":"error","error":action,"message":humanmessage} |
{"status":"action","action":action,"progress":"start"|"finish"|"active","message":humanmessage} |
{"status":"action","action":action,"progress":"finish","message",humanmessage,"data":data}
```
All variables are strings.  
Every error or action has a related action name, which is the same for error, infos and calling.  

# Arguments
## Clear
`clear` clears the codespace, sending progress reports on `start` and `finish`.
## Spawn
`spawn` moves the player to the plot origin, sending progress reports on `start` and `finish`.
## Place
Places code into the plot, starting from plot origin **TODO: Allow custom start position**  
You have to send a sequence of packets
### Start
Send `place`, you will get a `start` progress report.
### Add
Send `place <templatedata>` replacing `<templatedata>` with gzip base64 template data.  
You will get an `active` progress report, the humanmessage will have the the template index.  
### Code
Send `place`. **TODO: Start progress report** sends a `finish` progress report.
## Size
Gets the plot size.  
Sends a `start` and `finish` report, the finish tag having the plot size in it.  
This will move physically move the player across the whole plot.  
```
{"status":"action","action":"size","progress":"finish","data":"BASIC"|"LARGE"|"MASSIVE"}
```
## Swap
Swaps a code line, sending `swap <type> <action> <data>`, type being what's seen on the top line of the sign, and action the second.  
Data will be the base64 gzip template data.  
**THIS IS NOT IMPLEMENTED**

# Example Transaction
This ignores humanmessages
```
** CONNECT TO ws://localhost:31375
** Ask player to /auth and wait
RECI {"status":"auth"}
SEND clear
RECI {"status":"action","action":"clear","progress":"start"}
RECI {"status":"action","action":"clear","progress":"finish"}
SEND spawn
RECI {"status":"action","action":"spawn","progress":"start"}
RECI {"status":"action","action":"spawn","progress":"finish"}
SEND place
RECI {"status":"action","action":"place","progress":"start"}
SEND place H4sIAAAAAAAAAy3MQQqAMAxE0btk7Ql6FXGhddBgTbFGQaR3d0RXYT6P3DKkHJddQnuLjhK+Lc1/g+CEOXdfJioix/ryrrJF12xEczbsni46J4SzbQcpg9qJ4nh/q8WCUYcEqV19ANub6Ot8AAAA
RECI {"status":"action","action":"place","progress":"active"}
SEND place H4sIAAAAAAAAAy3blahblahblahdQnuLjhK+Lc1/g+CEOXdfJioix/ryrrJF12xEczbsni46J4SzbQcpg9qJ4nh/q8WCUYcEqV19ANub6Ot8AAAA
RECI {"status":"action","action":"place","progress":"active"}
SEND place
RECI {"status":"action","action":"place","progress":"finish"}
```